# Server Watchdog

Bash + systemd tooling that records server health every minute into a rotating log,
so a failure can be analysed post-mortem even when the network is down.

## What it records
- load average
- conntrack count / max
- memory usage
- kernel errors: OOM kills, fork failures, conntrack table full

## Components
- `watch.sh` — cron job, one snapshot per minute, log rotation at 5 MB
- `diagnose.sh` — one-shot full diagnostic dump (network, ports, resources, services, logs)

## Usage

```bash
/root/watch.sh
bash /root/diagnose.sh
```

## Why
When a server becomes unreachable, the interesting question is what happened in the minute
before it went silent. A local, append-only snapshot log answers that without requiring
network access to the machine.

## Status
Personal non-commercial learning project.
