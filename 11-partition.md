# Partition

Replication copies the full dataset onto another node. That copy helps when a node fails or when reads need to be shared, and it stops helping in two cases.

**The data no longer fits on one node.** Copying a dataset that is already too big produces another copy that is just as big. Both nodes run out of room.

**Search keeps getting slower.** Secondary indexes help, and they still have to cover every row. As the table grows, finding one record takes longer on every copy, because every copy holds everything.

Partitioning splits the dataset so each node stores only a piece. A node might be allowed to hold 10,000 records. At that limit, new records go into a new partition, or the existing records are divided (for example into two groups of 5,000). Each piece is small enough to store, index, and replicate on its own.

```mermaid
flowchart LR
    data["Full dataset"] --> p1["Partition 1\npart of the rows"]
    data --> p2["Partition 2\nanother part"]
    p1 --> r1["Replica of partition 1"]
    p2 --> r2["Replica of partition 2"]
```

Replication still applies after the split. Each partition is copied, and each copy is of a smaller dataset, so it stays manageable.

## Two conditions

A split is valid only when both of these hold.

**1. The pieces recombine into the full dataset.** Put every partition back together and every record is there. Nothing is dropped and nothing is left out. This is the one rule partitioning has to satisfy on its own: the system must not lose data.

**2. The pieces are about the same size.** One node holding 90% of the rows and another holding 10% misses the point of the split. Partitioning exists so every node stores a share of the data and stays busy serving it. A node that is almost empty, or a node that is almost full, brings the original problem back.

The first condition is the definition of a correct split. The second is what the partitioning strategies are built to protect: no node overloaded, and no node left idle.
