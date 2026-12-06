# Machine Monitoring

Monitoring the hardware that runs our services.

| Metric | What to watch | Example alert |
| --- | --- | --- |
| CPU usage | How much processing power is being consumed | Alert at 75% (or 70% / 90%, depending on your choice) |
| Memory usage | How much memory is used | At 90%, the database may not be able to hold more data, so scale up or investigate |
| Disk I/O | Read and write operations on disk | Alert when it exceeds the limit |
| Network | Network traffic and usage | Alert when it exceeds the limit |

For each metric, set a limit and send an alert when it's crossed.
