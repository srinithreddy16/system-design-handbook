# Load Balancer Health Checks

## Health Checks

The second job: make sure requests only go to healthy servers.

### Two approaches

| | Passive | Active |
| --- | --- | --- |
| How | The load balancer observes how servers respond to real user requests | The load balancer sends its own test requests to each server |
| Extra load on servers? | No | Yes, a little |
| Detects a failure when... | A real request fails or stops responding | The test request fails |

### Why health checks matter

- Stop sending traffic to broken servers
- Show patterns that tell you when to scale up or down

Example: an India-only app is busy in the daytime and evening but quiet at night. You can scale down at night to save cost.

### Health check parameters

| Parameter | Meaning | Example |
| --- | --- | --- |
| Interval | How often to check | Every 5 seconds |
| Timeout | How long to wait for a response before calling it a failure | A server that normally takes 50 ms to 5 s suddenly takes 10 s, which is a red flag |
| Unhealthy threshold | How many failures before a server is marked unhealthy | Alert after 20 failed calls |
| Healthy threshold | How many successes before a server is marked healthy again | After 100 good calls, it's confirmed fine |

A few failures are normal in any app. The threshold tells you when it has become serious enough to investigate.

When a server slows down, ask: Is it a code issue? A bad request? A configuration change? Another task eating its resources?

## Key Takeaways

- A load balancer sits between clients and servers, and DNS points to it.
- It does two things: chooses a server and checks server health.
- Algorithms: round robin, weighted round robin, geo-based, least connections, least response time, IP hash.
- Real systems use hybrid algorithms.
- Health checks are passive (observe) or active (probe), tuned by interval, timeout, and thresholds.
- Health data also helps decide when to scale up or down.

The transcript ends as the next topic begins, so these notes cover everything up to that point.
