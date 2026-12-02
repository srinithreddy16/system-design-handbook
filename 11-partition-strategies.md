# Partition Strategies

Completeness takes care of itself: every record belongs to some partition. Even distribution does not. The strategies below decide which node a record lives on, and how a query finds it without turning one node into the only busy one.

## 1. Partition by key range

Assign each partition a range of the key. A user table that can hold 100,000 users is cut in half:

| Partition | Keys |
| --- | --- |
| Partition 1 | user 1 to user 50,000 |
| Partition 2 | user 50,001 to user 100,000 |

A lookup is direct. The user id says which partition owns the row.

The ranges look even, and the traffic on them depends on who those users are.

**Both nodes stay busy.** Users 1–50,000 are a mix of India and the US, and users 50,001–100,000 are the same mix. Requests arrive at both partitions.

**One node becomes the busy one.** Partition 1 holds the India users and partition 2 holds the US users. The app is popular in the US and quiet in India. Partition 1 gets about 100 requests per second. Partition 2 gets about 10,000. The key ranges are equal, and the load is not.

### Hotspot

A hotspot is the partition that receives far more requests than the others. Left alone, it fails under that load. Recovery then means splitting its data again, moving rows to another node, and reconfiguring the cluster. The goal is to keep any one node from becoming that partition.

Traffic shows the imbalance. Attach a timestamp to each request and watch where those requests land. If almost all of them hit one node, the key ranges are a poor split and the rows need to be arranged another way.

## 2. Partition by hash of the key

Place the row by a hash of the id, rather than by the id itself. A hash function turns each id into a number, and that number picks the partition.

```
user 1  --hash-->  1  -->  partition 1
user 2  --hash-->  2  -->  partition 2
user 3  --hash-->  1  -->  partition 1
```

The numbers can also be grouped into ranges: hash values 1–10 go one way, 11–15 go the other.

Hashing scatters sequential ids, so neighboring users land on different nodes. A flood of requests can still land on one partition. When it does, the rows have to be rearranged, same as with key ranges. The hotspot is still the problem to solve.

## How one database avoids a full scan

On a single database the same problem shows up as a slow filter, and the fix is a secondary index.

A products table has name, color, price, and material. Those columns are what queries filter on. Build a secondary index on material, on color, and on price (price is usually a range, and it can still be indexed).

A search for `material = wood` reads the material index, collects the matching row ids, and fetches those rows. The query never walks the whole table. It asks the index whether the value exists and where the rows are.

Partitioned data uses that same index in two layouts: one index inside every partition, or one index shared by all of them.

## 3. Local secondary index

Each partition keeps secondary indexes for the rows it stores. Cassandra and Elasticsearch work this way.

Two partitions of cars:

**Partition 1, ids 200–400**

| Color | Car ids |
| --- | --- |
| blue | 209, 305 |
| red | 350, 359 |

**Partition 2, ids 500–700**

| Color | Car ids |
| --- | --- |
| blue | 509, 609 |
| red | 610, 690 |

A query for blue cars reads the color index on each partition and returns 209, 305, 509, and 609. A query for a silver car finds no silver entry, so that partition returns nothing and its rows are left unscanned.

The index is local, so the only way to learn that a partition has no match is to ask it. The request still goes to every partition, including partitions that have no silver car and nothing to contribute. That extra fan-out is the cost: many nodes do work for a query that only a few of them can answer.

## 4. Global secondary index

Keep one secondary index for the whole dataset, on a chosen partition or in one data center, instead of an index inside every partition. Each entry records the row and the partition that owns it.

```
blue →  209, 305 on partition 1
        509, 609 on partition 2
```

A request for blue cars reads that index first and goes only to partition 1 and partition 2. Partition 3, partition 4, and the rest never see the request, so they stay free for other work.

Reads improve because only the partitions that hold a match are contacted.

Writes get harder. Inserting car 1011, color blue, into its data partition is only half of the write. The global index has to learn that 1011 is blue and which partition stores it. Every write now touches the data partition and the shared index.

## Choosing a strategy

| Strategy | Where a row goes | How a read finds it | What a write updates | Where it strains |
| --- | --- | --- | --- | --- |
| Key range | A range of the raw key | The key names the partition | That one partition | Sequential or regional keys pile onto one partition |
| Hash of key | A hash of the key | The same hash names the partition | That one partition | Keys spread out; a hot hash range can still pile up |
| Local secondary index | By the primary key; each partition indexes its own rows | Every partition is asked, then its local index answers | The row and that partition's index | Requests reach partitions that have no match |
| Global secondary index | By the primary key; one shared index maps values to partitions | The index names the partitions, and only those are asked | The row and the shared index | Reads skip empty partitions; every write also updates the index |
