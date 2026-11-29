# Distributed Databases

Why we need more than one database, and the two main techniques for spreading data across them: replication and partitioning.

## 1. Why Scale the Database?

We scale servers with load balancers, but databases need to scale too.

The problem: Data keeps growing (100 GB, then 1 TB, then 100 TB...). A single database eventually fills up, and there's a limit to how far you can expand it vertically (adding more storage or power to one machine).

At that point you must add more databases.

## 2. Servers in Different Regions

Servers can be placed in different regions (for example India and US).

One shared database for everyone:

```
India Server ──┐
               ├──> Single Database
US Server    ──┘
```

- Fine when users and requests are few.
- As users, traffic, and data grow, one database can't serve all servers well.

Better: split the data across multiple databases:

```
India Server ──> India Database
US Server    ──> US Database
```

- Requests are faster (each database serves a smaller, closer group).
- Data is easier to maintain.

This simple split assumes the two databases hold different data. In real systems that's usually not the whole story.

## 3. Why Multiple Databases Even in the Same Region?

Suppose you have several servers in the India region only, all using one database.

If that single database fails, there's nowhere to recover the data from.

So we keep multiple databases even for one region. This gives us:

- Recovery: data survives if one database fails
- Efficiency: requests can be shared, which lowers latency
- Flexibility: some data in one place, some in another

Two techniques make this possible: replication and partitioning.

## 4. Replication

Copy the same data from one database to another.

```
Database 1  ──(copy)──>  Database 2
 (original)               (replica)
```

Benefits:

- If Database 1 fails, retrieve the data from Database 2.
- If Database 1 is handling too many requests, redirect some requests to Database 2.

## 5. Partitioning

Divide the data so each database holds only a part of it.

```
Full data  ──>  Part A → Database 1
           └──>  Part B → Database 2
```

Benefit: requests for different parts of the data go to different databases, so each request is handled by the database that owns that data, and the load is spread out.

## 6. Replication vs Partitioning

| | Replication | Partitioning |
| --- | --- | --- |
| What it does | Copies the same data to multiple databases | Splits the data into parts across databases |
| Each database holds | The full data (a copy) | Only a portion |
| Main goal | Reliability, backup, sharing read load | Handling large data and spreading requests |
| If one database fails | Data is still available from a copy | The part held by that database must be recovered |

They are often used together: split the data into partitions, then replicate each partition.

## 7. Key Takeaways

- A single database can't grow forever, so we add more.
- Separate databases per region make requests faster and data easier to manage.
- One database is a single point of failure, so we keep more than one.
- Replication = copies of the same data (safety and shared load).
- Partitioning = dividing the data into parts (scale and speed).

The transcript ends as the speaker says replication and partitioning will each be covered in detail in the coming videos.
