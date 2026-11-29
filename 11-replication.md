# Replication

Replication means keeping a copy of the same data on more than one database.

## Why we copy the data

**No single point of failure.** If the only database fails, the system should not collapse. Another database is already holding the data, so the system keeps working.

**Availability.** Copies in more than one database, and in different data centers, keep the system available.

**Performance.** A database placed in the same region as the servers keeps the data close. Reads come back faster.

**Read throughput.** One database might serve 10,000 requests per second. Two databases holding the same data can serve about twice that.

```
Database 1 (original) ──copy──> Database 2 (replica)
```

How the copy is made is covered by three algorithms: single-leader, multi-leader, and leaderless.
