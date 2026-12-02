# fortigate-health - 2026-12-02

**Verdict: HEALTHY** — all counters well within limits; nothing above 80%.

- **Device:** fw-maniak-hq — FortiGate 80F (FGT80F), serial FGT80FTK22061709
- **Firmware:** FortiOS v7.4.11 build 2878
- **VDOM:** root
- **Sample time:** 2026-12-02 09:00:34 EST (14:00:34 UTC)
- **Collection:** read-only (`fg_system_status`, `fg_resource_usage`) — no changes made

## Resource usage

| Counter | Current | 1-min avg/max | 1-hour max | 24-hour max | Status |
| --- | --- | --- | --- | --- | --- |
| CPU (all 8 cores) | 0% (idle 100%) | 0% / 0% | 10% | 20% | OK |
| Memory | 39% — 1.42 GiB used / 3.63 GiB total | 38% / 38% | 39% | 40% | OK |
| Disk | n/a (no local log disk) | 0 / 0 | 0 | 0 | See note |
| Sessions (IPv4) | 774 | 765 / 790 | 1676 | 1697 | OK |
| Sessions (IPv6) | 10 | 11 / 16 | 23 | 23 | OK |
| Session setup rate (IPv4) | 6 /sec | 4 /sec / 13 | 130 | 130 | OK |
| Session setup rate (IPv6) | 0 /sec | 0 / 0 | 8 | 8 | OK |
| NPU-offloaded sessions (v4) | 436 (~56% of IPv4 table) | 430 / 447 | 676 | 1096 | OK |
| NPU-offloaded sessions (v6) | 0 | 0 / 0 | 0 | 0 | OK |
| NTurbo sessions (v4) | 34 | 34 / 37 | 49 | 96 | OK |
| NTurbo sessions (v6) | 0 | 0 / 0 | 0 | 0 | OK |
| Log rate — disk | 0 /sec | 0 / 0 | 0 | 0 | See note |
| Log rate — FortiAnalyzer | 0 /sec | 0 / 0 | 0 | 0 | See note |
| Log rate — FortiGuard (faz_cloud) | 0 /sec | 0 / 0 | 0 | 0 | OK |
| Log rate — FortiCloud | 10 /sec | 12 / 28 | 54 | 98 | OK |

## Per-core CPU snapshot

| Core | user | system | nice | idle | iowait |
| --- | --- | --- | --- | --- | --- |
| 0 | 0% | 0% | 0% | 100% | 0% |
| 1 | 1% | 0% | 0% | 99% | 0% |
| 2-7 | 0% | 0% | 0% | 100% | 0% |

## >80% flags

- **None.** Highest sustained utilisation is memory at 39% (24 h peak 40%). CPU peaked at 20% once in the last 24 h and is currently 0%. No session, setup-rate, or log-rate counter is near the 80F's limits.

## Notes / caveats

- **Disk not reportable:** `fg_system_status` returns `log_disk_status: not_available`, and the disk / disk-log-rate / FortiAnalyzer counters are all 0. This unit has no local log disk in use; logging is flowing to **FortiCloud** (~10-12 logs/sec, 24 h peak 98/sec). So "disk 0%" means *not measured*, not *healthy full/empty* — treat disk as unverified for this run.
- Session mix is IPv4-dominant (774 vs 10 IPv6); ~56% of IPv4 sessions are NPU-offloaded and 34 are NTurbo-accelerated, so CPU cost is low — consistent with 0% CPU.
- Traffic is bursty but shallow: the 1-hour session peak (1676) and setup-rate spike (130/sec) are transient and both settled back to baseline within minutes.
- No configuration was read for policy/VPN/route state in this run and nothing was modified.

## Suggested follow-up (no action taken)

- Confirm intended log destination: if a local log disk is expected, `log_disk_status: not_available` should be investigated.
