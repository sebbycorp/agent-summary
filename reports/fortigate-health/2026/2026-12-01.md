# fortigate-health - 2026-12-01

**Verdict: HEALTHY** — all resource counters well within limits; nothing at or above 80%.

## Device context

| Field | Value |
| --- | --- |
| Hostname | fw-maniak-hq |
| Model | FortiGate 80F (FGT80F) |
| Serial | FGT80FTK22061709 |
| FortiOS | v7.4.11 build 2878 |
| VDOM | root |
| Sample time | 2026-12-01 09:00:05 EST (America/Toronto) / 14:00:05 UTC |
| Sources | `fg_system_status`, `fg_resource_usage` (read-only) |

## Resource usage

| Metric | Current | 1 h avg / max | 24 h min / avg / max | Above 80%? |
| --- | --- | --- | --- | --- |
| CPU (all cores) | 0% (user 0 / sys 0 / iowait 0, 8 cores all 100% idle) | 0 / 6% | 0 / 0 / 18% | No |
| Memory | 38% — 1,449 MiB used / 3,717 MiB total (free 1,894 MiB, freeable 373 MiB) | 38 / 39% | 38 / 38 / 39% | No |
| Disk | 0% (`log_disk_status: not_available` — no local log disk) | 0 / 0% | 0 / 0 / 0% | No |
| Sessions (IPv4) | 779 | 878 / 1,873 | 482 / 814 / 1,873 | n/a (count) |
| Sessions (IPv6) | 11 | 9 / 20 | 3 / 9 / 21 | n/a (count) |
| NPU-offloaded sessions (v4 / v6) | 480 / 0 | 447 / 899 (v4) | 258 / 412 / 899 (v4) | n/a (count) |
| NTurbo sessions (v4 / v6) | 29 / 0 | 27 / 68 (v4) | 15 / 24 / 83 (v4) | n/a (count) |
| Session setup rate (IPv4) | 9 sessions/s | 4 / 99 | 0 / 3 / 105 | n/a (rate) |
| Session setup rate (IPv6) | 0 sessions/s | 0 / 7 | 0 / 0 / 8 | n/a (rate) |
| FortiCloud log rate | 13 logs/s | 11 / 70 | 3 / 10 / 89 | n/a (rate) |
| Local disk log rate | 0 logs/s | 0 / 0 | 0 / 0 / 0 | n/a (rate) |
| FortiAnalyzer log rate | 0 logs/s | 0 / 0 | 0 / 0 / 0 | n/a (rate) |
| FortiAnalyzer-to-cloud log rate | 0 logs/s | 0 / 0 | 0 / 0 / 0 | n/a (rate) |

## Flags (threshold: anything above 80%)

- None. Highest values in the last 24 h: CPU 18%, memory 39%, disk 0%.

## Notes

- CPU headroom is essentially unlimited: 0% instantaneous on all 8 cores, 24 h peak only 18%.
- Memory is flat at 38% across every window (24 h peak 39%) — no upward drift, no leak signature.
- Session table is at a normal daily level (779 vs 24 h peak 1,873) and is largely hardware-offloaded: 480 of 779 IPv4 sessions in the NPU, plus 29 in NTurbo, so the CPU stays out of the datapath.
- Brief spikes in the last hour (peak 1,873 sessions, 99 setups/s) resolved on their own; current setup rate 9/s — no sustained pressure.
- Log forwarding to FortiCloud is active (currently 13 logs/s, 24 h avg 10); local disk and FortiAnalyzer log rates are 0, consistent with `log_disk_status: not_available`. If local logging is expected, verify separately with `fg_log_state`.
- Read-only check — no configuration on the firewall was changed.
