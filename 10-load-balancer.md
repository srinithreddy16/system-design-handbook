# Load Balancer

Why we need a load balancer, the algorithms it uses to pick a server, and how it checks that servers are healthy.

## What is a Load Balancer?

### The problem: one server has limits

So far the flow is:

```
Client (web / mobile) ──> DNS ──> Server ──> Database
```

This works fine until one server can't handle the load. Even a powerful server (say 128 GB RAM) has a ceiling. If your app suddenly gets traction worldwide, you must scale.

### The fix: multiple servers

Instead of one server, run several (Server 1, Server 2, Server 3...). But now: how does the client decide which server to call?

### Enter the load balancer

- DNS now returns the IP address of the load balancer, not of an actual server.
- The load balancer sits in front of the servers and decides which server gets each request.

```
Client ──> DNS ──> Load Balancer ──┬──> Server 1 ──┐
                                   ├──> Server 2 ──┼──> Database(s)
                                   └──> Server 3 ──┘
```

The servers may share one database, or use separate databases kept in sync through replication, partitioning, or migration (covered later).

### The two jobs of a load balancer

| # | Job | Goal |
| --- | --- | --- |
| 1 | Choose a server for each request | No server overloaded, none sitting idle, fast responses |
| 2 | Health checks | Only send requests to servers that are working well |
