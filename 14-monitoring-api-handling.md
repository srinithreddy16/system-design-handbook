# API Handling Monitoring

How well a service handles requests: throughput, error codes, health checks, and latency.

## 2.1 Throughput

Throughput = how many requests the server can handle (for example, 10,000 requests per second).

- If the server is already at 8k or 9k requests per second, we're close to the limit.
- Set an alert when throughput nears the limit, so we can move traffic to other servers and keep this one alive.

## 2.2 Error Codes

Track how many responses are:

| Code | Meaning |
| --- | --- |
| 2xx | Success |
| 3xx | Redirects |
| 4xx | Client errors |
| 5xx | Server errors |

- A spike in errors means we need the root cause, so logging must be in place for developers to investigate.
- Set alerts when error counts cross a threshold.

## 2.3 Health Checks

Keep monitoring the 200 (success) responses to confirm each component is working and returning positive replies. Health checks can be passive or active (covered in the load balancer notes).

## 2.4 Latency

Latency = how long a response takes. It's one of the best measures of system performance.

### Why average is misleading

Say we measure 10 requests (response time in seconds):

```
1, 2, 3, 3, 4, 5, 6, 8, 12, 24
```

| Measure | Value |
| --- | --- |
| Average | 6.8 s |

The average looks bad, but most requests were actually much faster. A few very slow requests pull the average up and give a wrong impression.

The numbers above are a sample I built to match the speaker's example (average 6.8 s, P50 = 4 s, P90 = 12 s).

### Percentiles (P values)

P = percentile. P90 = 12 s means 90% of requests finish in 12 seconds or less.

To calculate: sort the response times from fastest to slowest, then read the value at that position.

| Percentile | Meaning | Value in the example |
| --- | --- | --- |
| P50 | 50% of requests are faster than this | 4 s |
| P90 | 90% of requests are faster than this | 12 s |
| P99 / P99.9 | Used in large systems with many calls | (not shown) |

### How to use them

- A big gap between P50 (4 s) and P90 (12 s) means something is off. Find the APIs taking around 12 seconds and optimize them.
- Percentiles show how the system behaves for the majority of users.
- Comparing different P values helps you optimize code and performance.
- Set alerts too: if P90 is normally 12 s but responses suddenly take 50 s, that's unusual and needs attention.
