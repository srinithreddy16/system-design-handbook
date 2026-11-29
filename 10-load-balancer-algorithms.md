# Load Balancing Algorithms

## Load Balancing Algorithms

How does the load balancer choose? There are several algorithms, and real systems usually combine them.

### 1. Round Robin

Requests are sent to servers one by one, in order, then the cycle repeats.

```
Request 1 → Server 1
Request 2 → Server 2
Request 3 → Server 3
Request 4 → Server 1   (back to the start)
Request 5 → Server 2
Request 6 → Server 3
```

**Pros**

- The simplest to implement. It only needs a counter.
- Requests are shared equally.

**Cons**

Ignores server capacity. If the servers differ in power, the weaker ones get overloaded.

| Server | RAM | Storage | CPU |
| --- | --- | --- | --- |
| S1 | 4 GB | 100 GB | 16 cores |
| S2 | 8 GB | 200 GB | 32 cores |
| S3 | 16 GB | 500 GB | 64 cores |

With round robin all three get the same load, so S3 sits mostly idle while S1 struggles.

### 2. Geo-Based

Sends the user to the server closest to their location.

```
User in India ──> India server    (faster)
User in US    ──> US server       (faster)
```

**Pros**

- Lower latency, because the data travels a shorter distance.
- The same user keeps hitting the same regional server, so session data stays in sync.
- Used by global apps like Google and Facebook.

**Cons**

- The load balancer must track user locations and server locations.
- Each region needs its own database, which means replication and partitioning work.
- If a regional server fails, traffic must be rerouted to another server that already has the needed data.
- VPNs and proxies can hide the real location and mislead routing.

### 3. Least Connections

Sends the next request to the server with the fewest active connections.

```
S1: 30 connections    S2: 50 connections    → next request goes to S1
```

Good for: sticky sessions and long-lived connections, such as WebSockets, chat apps, video streaming, and gaming.

**Cons**

- It counts connections but not how heavy they are. S1's 30 connections might be heavy AI calls while S2's 50 are light REST calls, yet S1 still gets the next request.
- The load balancer must constantly update connection counts for every server, which is tedious work.
- It ignores server power. A weak server with 8 connections may be struggling more than a strong server with 16.

### 4. Least Response Time

Sends the next request to the server with the lowest average response time.

```
S1: avg 50 ms    S2: avg 10 ms    → next request goes to S2
```

A fast response time usually means a stronger or less busy server, so this algorithm reflects actual server performance.

Good for: latency-sensitive apps such as trading apps and search engines.

**Cons**

- The load balancer must calculate average response times continuously, which is complex.
- A sudden spike on a server can distort the calculation.

### 5. IP Hash

The user's IP address is run through a hash function, and the result decides which server handles it.

```
Hash result 1–10  → Server 1
Hash result 11–20 → Server 2

User IP ──hash──> 5  → always Server 1
```

Since a user's IP rarely changes, they land on the same server for the whole session. Session data doesn't need to be copied to other servers.

**Cons**

- Hard to scale. Adding or removing a server changes the hash ranges, so users get reassigned.
- If the session breaks or a server crashes, the user lands on another server without their session data unless it was replicated.

Today: mostly used in older, monolithic or legacy apps. Modern systems keep sessions using JWT tokens and shared stores like Redis, so any server can recognize the user and IP hash isn't needed.

### 6. Weighted Round Robin

An upgrade to round robin: each server gets a weight based on its capacity.

| Server | RAM | Weight |
| --- | --- | --- |
| S1 | 8 GB | 1 |
| S2 | 16 GB | 2 |
| S3 | 32 GB | 3 |

Higher weight means more requests. Of every 6 requests, S3 gets about 3, S2 about 2, and S1 about 1. This fixes round robin's "equal load on unequal servers" problem.

### Hybrid Approach

In real systems, no single algorithm is used alone. Load balancers combine them, for example:

- IP hash + round robin
- Least connections + least response time

## Algorithms Compared

| Algorithm | Picks server by | Best for | Main weakness |
| --- | --- | --- | --- |
| Round Robin | Simple rotation | Equal servers, simple setups | Ignores server power |
| Weighted Round Robin | Rotation with capacity weights | Unequal servers | Weights are set manually |
| Geo-Based | User location | Global apps | Complex, VPNs mislead it |
| Least Connections | Fewest active connections | Long-lived connections (chat, streaming) | Ignores request weight and server power |
| Least Response Time | Fastest average response | Latency-critical apps (trading, search) | Complex to calculate, spikes distort it |
| IP Hash | Hash of user IP | Sticky sessions in legacy apps | Hard to scale |
