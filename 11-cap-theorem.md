# CAP Theorem

Once data is spread across multiple nodes, we can't have everything. The CAP theorem explains the trade-off we must make.

## 1. Background

We now know a single database can't scale forever, so data is split across multiple nodes. That creates a new problem: keeping those nodes in agreement while the system stays responsive.

## 2. What CAP Stands For

| Letter | Term | Meaning |
| --- | --- | --- |
| C | Consistency | Every user gets the latest data |
| A | Availability | Every request gets a response (never an error or a wait) |
| P | Partition Tolerance | The system keeps working even if the network between nodes breaks |

CAP theorem: you can fully guarantee only two of the three.

## 3. The Three Terms Explained

Imagine two nodes, Partition 1 (P1) and Partition 2 (P2).

### Consistency

Data is updated on P1, and someone reads it from P2 right after. Copying the update from P1 to P2 takes a little time.

To stay consistent, the system makes the reader wait ("data is loading...") until P2 has the latest value.
So we give up some availability to guarantee fresh data.

### Availability

Same situation, but the system always answers immediately.

The reader gets a response right away, but it may be stale (old) data.
So we give up some consistency to keep responding.

### Partition Tolerance

The connection between nodes breaks, so one node can't receive updates from the others. We have two options:

- Wait until the connection is fixed (and refuse to serve in the meantime), or
- Keep serving, knowing the data may be stale.

## 4. The Three Combinations

### CA: Consistency + Availability (no partition tolerance)

Possible only with a single database / single node.
With multiple nodes, an update takes a moment to reach the others. If someone reads in that moment, you must either show possibly old data (lose consistency) or make them wait (lose availability). You can't have both.
Works for small applications with one database. Once the system scales, this option is gone.

### CP: Consistency + Partition Tolerance (sacrifice availability)

```
Node 1 (latest data)  ──X broken X──  Node 2 (missing the update)
```

- The out-of-date node refuses requests until it has caught up.
- Requests are redirected to nodes that have the latest data.
- Result: data is always correct, but some requests may be delayed or rejected.

### AP: Availability + Partition Tolerance (sacrifice consistency)

```
Node 1 (latest data)  ──X broken X──  Node 2 (missing the update)
```

- Both nodes keep answering, even Node 2, which may return stale data.
- Result: the system is always responsive, but some users may see slightly old data.

## 5. Summary Table

| Combination | Gives you | Gives up | When partition happens | Typical use |
| --- | --- | --- | --- | --- |
| CA | Consistency + Availability | Partition tolerance | Not possible (single node) | Small apps with one database |
| CP | Consistency + Partition tolerance | Availability | Node waits or rejects requests until synced | Banking, payments |
| AP | Availability + Partition tolerance | Consistency | Node keeps serving, possibly stale data | Social media, feeds |

## 6. Real-World Examples

### Instagram: AP

If you post a photo, your followers don't need to see it instantly. A delay of a second or two is fine. Availability matters more than consistency.

### Banking app: CP

If you send ₹100 to someone, the transaction must be fully processed and correct before anyone sees the new balance. Waiting is acceptable. Consistency matters more than availability.

### Small app with one database: CA

Works fine at small scale. Once you scale to multiple nodes, you can't choose CA anymore. You must choose between C and A.

## 7. Why CAP Matters

Every distributed system must make trade-offs. CAP helps you decide what to prioritize based on what your application needs.

| If your app needs... | Choose |
| --- | --- |
| Always-correct data (money, inventory) | CP |
| Always-responsive service (feeds, likes, notifications) | AP |

## 8. Key Takeaways

- C = latest data, A = always responds, P = works despite broken connections between nodes.
- You can fully guarantee only two out of three.
- CA works only on a single node.
- Once the system is distributed, you choose between consistency (CP) and availability (AP).
- Choose by use case: banking → CP, Instagram → AP.

Note: In real distributed systems, network failures will eventually happen, so partition tolerance is effectively required. The practical choice is C vs A when a partition occurs.

The transcript ends as the speaker begins the next topic.
