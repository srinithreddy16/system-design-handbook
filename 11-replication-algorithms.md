# Replication Algorithms

Three ways to copy data: one leader, many leaders, or no leader.

## 1. Single-leader replication

One database is the leader. Every write goes to the leader. The leader copies that write to the follower databases. Clients never write to a follower directly.

Example: a user changes their profile picture. The client talks to a server, and the server sends the write only to the leader.

```mermaid
flowchart LR
    user["User"] --> server["Server"]
    server -->|"write"| leader["Leader"]
    leader -->|"replicate"| f1["Follower 1"]
    leader -->|"replicate"| f2["Follower 2"]
```

### Async replication

The leader saves the change and tells the user the task is done. It does not wait for the followers. The followers apply the same change in the background and report back later.

```mermaid
sequenceDiagram
    participant User
    participant Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    User->>Leader: Update profile picture
    Leader-->>User: Done
    Leader->>F1: Replicate
    Leader->>F2: Replicate
    F1-->>Leader: Updated later
    F2-->>Leader: Updated later
```

If Follower 1 or Follower 2 fails, the user has already been told the write succeeded. When a follower recovers, the missed operations are applied again so it catches up.

| | Async |
| --- | --- |
| Advantage | Nothing is blocked waiting on followers, so the response is fast |
| Disadvantage | A read against a follower can return stale data until the copy arrives |

### Sync replication

The leader sends the update to every follower and waits. It tells the user the task is done only after every follower replies OK.

```mermaid
sequenceDiagram
    participant User
    participant Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    User->>Leader: Update profile picture
    Leader->>F1: Replicate
    Leader->>F2: Replicate
    F1-->>Leader: OK
    F2-->>Leader: OK
    Leader-->>User: Done
```

| | Sync |
| --- | --- |
| Advantage | Every follower has the new value. If the leader fails, any follower can become the leader because they all have the current data |
| Disadvantage | The wait grows with the number of followers and how far away they are. The leader holds the resource until they answer, so other work on that resource waits too |

Waiting for every follower before answering the user is impractical. Async replication is the one we use.

### Adding a new follower

Follower 3 must start with the same data as the leader. Take a snapshot from the leader, or from one follower. If the snapshot comes from Follower 2, keep using Follower 2 for the catch-up, because that is the copy you measured.

1. At 12:55, snapshot the whole state of Follower 2 and load it into Follower 3.
2. That copy can take hours when the data is large. Follower 2 keeps receiving new writes during that time.
3. Take a second snapshot of only the changes since 12:55, and load those into Follower 3.
4. Follower 3 now matches Follower 2, and Follower 2 already matches the leader. Connect the leader to Follower 3.

```mermaid
flowchart LR
    f2["Follower 2"] -->|"1. full snapshot at 12:55"| f3["Follower 3"]
    f2 -->|"2. changes since 12:55"| f3
    leader["Leader"] -->|"3. replicate from now on"| f3
```

Two tools show up in this process:

- **FS image:** a full snapshot of the metadata
- **Edit log:** the list of changes since that snapshot

The same pair is used when adding a follower and when choosing a new leader.

### When the leader fails

```mermaid
flowchart LR
    leader["Leader"] --> f1["Follower 1"]
    leader --> f2["Follower 2"]
```

The leader stops. A new leader is chosen in two steps:

1. Compare Follower 1 and Follower 2 by the timestamp of their latest update. The one with the newer data becomes the leader.
2. Point the remaining follower at that new leader.

```mermaid
flowchart LR
    f1["Follower 1, now the leader"] --> f2["Follower 2"]
```

## 2. Multi-leader replication

Each data center has its own leader and its own followers. A write in a data center goes to that center's leader. The leader updates its own followers, and it also sends the write to the leader in the other data center. That leader updates its followers. Leaders talk to leaders, not to every node in the other center.

```mermaid
flowchart LR
    subgraph ds1["Data center 1"]
        l1["Leader 1"] --> f1a["Follower"]
        l1 --> f1b["Follower"]
    end
    subgraph ds2["Data center 2"]
        l2["Leader 2"] --> f2a["Follower"]
        l2 --> f2b["Follower"]
    end
    l1 -->|"replicate writes"| l2
    l2 -->|"replicate writes"| l1
```

- A failed leader does not stop writes. Another data center still has a leader.
- Two people can edit the same document at once, the way two people edit one Google Sheet. One write does not lock the resource for everyone else.

### Conflicts

Both leaders accept writes, so they can disagree.

User 1 and User 2 both open file A. User 1 renames it to B through Leader 1. User 2 renames it to C through Leader 2. With async replies, each user is told their rename worked. Then the leaders exchange updates: Leader 1 says the name is B, Leader 2 says the name is C.

```mermaid
sequenceDiagram
    participant U1 as User 1
    participant L1 as Leader 1
    participant L2 as Leader 2
    participant U2 as User 2
    U1->>L1: Rename A to B
    U2->>L2: Rename A to C
    L1-->>U1: OK, name is B
    L2-->>U2: OK, name is C
    L1->>L2: Set name to B
    L2->>L1: Set name to C
```

Three ways to settle it:

| Rule | What happens |
| --- | --- |
| Last write wins | The later write is kept. If the rename to C happened after the rename to B, the file is named C |
| Higher replica ID wins | Each leader has an ID, for example Leader 1 is 10 and Leader 2 is 11. The higher ID wins, even if its write was earlier |
| Ask the user | Like a git merge. The system tells the user the file is now C and their change was B, and the user picks which name to keep |

## 3. Leaderless replication

No node is the leader. A write is sent to every node, and each node answers on its own. There is no single reply you can trust the way you trust a leader.

```mermaid
flowchart LR
    user["User"] -->|"update profile picture"| n1["Node 1"]
    user --> n2["Node 2"]
    user --> n3["Node 3"]
```

Reads go to more than one node as well. Those nodes may disagree: one returns the new profile picture, another still has the old one. The client has to decide which value to keep.

Amazon Dynamo, Riak, Cassandra, and Voldemort use this setup.

### Quorum

Waiting for every node is too slow. A quorum is an answer from more than half of the nodes.

With `n` nodes, a read and a write each need more than `n / 2` replies. For 3 nodes, 2 replies are enough.

```mermaid
sequenceDiagram
    participant User
    participant N1 as Node 1
    participant N2 as Node 2
    participant N3 as Node 3
    User->>N1: Write
    User->>N2: Write
    User->>N3: Write
    N1-->>User: OK
    N2-->>User: OK
    Note over User: 2 of 3 replied. Do not wait for Node 3.
    User-->>User: Profile picture is updated
```

A later read can still see a mix of old and new values. If two nodes disagree, ask the third. Two updated copies against one stale copy means the updated value is the one returned. A timestamp can break the tie the same way.

```mermaid
flowchart LR
    user["Reader"] --> n1["Node 1: new picture"]
    user --> n2["Node 2: old picture"]
    user --> n3["Node 3: new picture"]
    n1 --> result["2 of 3 are new, so return the new picture"]
    n3 --> result
```

The user never waits for every node. A perfect tie, half the nodes saying the write finished and half saying it did not, is rare once a system has 10 or 12 nodes instead of 3.
