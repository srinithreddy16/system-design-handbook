# Monitoring and Observability

Building a product is different from maintaining it. After deployment, we must keep watching the system so we can catch problems early and fix them fast.

## 1. Why Monitor?

After a product is deployed, we don't add many features. Instead, we keep checking whether it's working fine. We need to answer:

- Are there errors in the system?
- Is every component (servers, databases, queues) working?
- What is the health of each server and component?
- Are errors and edge cases being recorded?
- Do we have logs so each customer request can be traced?
- Can we find the RCA (Root Cause Analysis) of an error so developers can debug it?
- If a component goes down, is there a backup to take over?
- Do we have alerts so we hear about problems before they become serious?

## 2. What to Monitor: Two Areas

Take a microservice. It can either:

- Handle a request itself, or
- Redirect the request to another microservice

So we watch two things at the same time:

| Area | What we watch |
| --- | --- |
| APIs | How well the service handles requests |
| Machine (hardware) | How much strain those requests put on the server |

API metrics (throughput, error codes, health checks, latency) are in [API Handling](14-monitoring-api-handling.md). Machine metrics (CPU, memory, disk, network) are in [Machine Monitoring](14-monitoring-machine-monitoring.md).

## 3. Summary

| Category | Metric | Why it matters |
| --- | --- | --- |
| API | Throughput | Know when you're nearing capacity |
| API | Error codes (3xx, 4xx, 5xx) | Spot problems and find root causes |
| API | Health checks | Confirm components are alive |
| API | Latency (P50, P90, P99) | Measure real performance |
| Machine | CPU usage | Avoid overload |
| Machine | Memory usage | Avoid running out of space |
| Machine | Disk I/O | Detect storage bottlenecks |
| Machine | Network | Detect network bottlenecks |

### Key Takeaways

- Maintaining a system means constantly watching it.
- Monitor both APIs and machines.
- Use logs to trace requests and find the root cause of errors.
- Alerts let you react before users are affected.
- Prefer percentiles (P50, P90, P99) over averages to measure latency.
- Set thresholds for CPU, memory, disk, and network, and alert when they're crossed.

The transcript ends
