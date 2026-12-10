# fortigate-health - 2026-12-10

**Verdict: HEALTHY** — all counters well under the 80% watch threshold; no metrics to flag.

## Device context

| Field | Value |
| --- | --- |
| Hostname | fw-maniak-hq |
| Model | FortiGate 80F (FGT80F) |
| Serial | FGT80FTK22061709 |
| FortiOS | v7.4.11 build 2878 |
| VDOM | root |
| Sample time | 2026-12-10 14:00:05 UTC (2026-12-10 09:00:05 EST) |
| Source | read-only `fg_resource_usage` + `fg_system_status` (+ `fg_log_state` for disk/log context) |

## Resource usage (live FortiMonitor counters)

| Metric | Current | 1-min avg | 24-h max | Threshold 80% | Status |
| --- | --- | --- | --- | --- | --- |
| CPU (%) | 0 | 0 | 21 | below | OK |
| Memory (%) | 33 | 33 | 34 | below | OK |
| Disk (%) | 0 — disk log device not available | 0 | 0 | n/a | OK |
| Sessions IPv4 (count) | 1,085 | 1,045 | 2,877 | n/a | OK |
| Sessions IPv6 (count) | 10 | 6 | 21 | n/a | OK |
| Session setup rate IPv4 (cps) | 0 | 5 | 82 | n/a | OK |
| Session setup rate IPv6 (cps) | 0 | 0 | 9 | n/a | OK |
| NPU-offloaded sessions IPv4 | 508 | 489 | 2,043 | n/a | OK |
| NPU-offloaded sessions IPv6 | 0 | 0 | 0 | n/a | OK |
| NTurbo sessions IPv4 | 2 | 2 | 3 | n/a | OK |
| NTurbo sessions IPv6 | 0 | 0 | 0 | n/a | OK |
| FortiCloud log rate (msg/s) | 20 | 12 | 60 | n/a | OK |
| Local disk log rate (msg/s) | 0 | 0 | 0 | n/a | OK |
| FortiAnalyzer log rate (msg/s) | 0 | 0 | 0 | n/a | OK |
| FortiAnalyzer-cloud log rate | 0 | 0 | 0 | n/a | OK |

## Memory detail

| Field | Bytes | Human |
| --- | --- | --- |
| Total | 3,897,774,080 | 3.63 GiB |
| Used | 1,316,757,504 | 1.23 GiB (33.8%) |
| Free | 2,184,769,536 | 2.03 GiB |
| Freeable (cache) | 396,247,040 | 378 MiB |

## CPU detail (8 cores)

All 8 cores report 100% idle at sample time (core 7 briefly 1% system). No user, nice, or iowait pressure. 30-min peak 8%, 1-hour peak 12%, 12-hour peak 19%, 24-hour peak 21%.

## Log / disk posture

- `log_disk_status: not_available` — no local disk log device on this unit, so disk utilization is reported as 0% by the monitor API and is effectively **not applicable** rather than a healthy 0.
- Active log destination: **FortiCloud** (memory logging enabled, default). FortiAnalyzer: available but disabled.
- FortiCloud quota: 500,000,000 bytes, used 0 bytes (0%).

## Flags (>80%)

None. Highest utilization observed in the last 24 hours was memory at 34% and CPU at 21%.

## Notes

- Session load is normal for this lab: ~1.1k IPv4 sessions live, roughly half (~508) NPU-offloaded, setup rate single-digit cps with a short 24-h spike to 82 cps.
- Read-only check: no configuration, policy, address, or interface state was modified.
