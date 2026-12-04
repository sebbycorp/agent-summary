# fortiguard-cve - 2026-12-04

**VERDICT: ACTION NEEDED** — FortiOS **7.4.11** on fw-maniak-hq is inside the affected range of 3 CRITICAL + 1 HIGH FortiOS PSIRT advisories published in the last 30 days; all four are fixed in **FortiOS 7.4.13**. Plan an upgrade to 7.4.13 (or later supported 7.4.x).

## Asset under review (read-only facts)

| Field | Value | Source |
|---|---|---|
| Hostname | fw-maniak-hq | `fg_system_status` |
| Model | FortiGate 80F (FGT80F) | `fg_system_status` |
| Serial | FGT80FTK22061709 | `fg_system_status` |
| FortiOS | **v7.4.11 build 2878** | `fg_system_status` |
| vDOM | root | `fg_system_status` |
| Load | CPU 0% (8 cores idle), mem 1.52 GB / 3.90 GB used | `fg_system_status` performance |
| FortiAP firmware | not reported by the status tool - no FortiAP firmware version supplied in this run's context | see note below |

## Feed status

| Feed | URL | Result | Feed last-modified |
|---|---|---|---|
| PSIRT IR advisories | https://filestore.fortinet.com/fortiguard/rss/ir.xml | OK (HTTP 200, 50,791 B, 50 items) | 2026-12-04 14:15:11 UTC |
| Outbreak Alerts | https://filestore.fortinet.com/fortiguard/rss/outbreakalert.xml (page: https://fortiguard.fortinet.com/outbreak-alert) | OK (HTTP 200, 18,078 B) | 2026-12-04 14:15:10 UTC |
| Per-advisory CSAF JSON (filestore) | https://filestore.fortinet.com/fortiguard/psirt/csaf_*.json | OK (50/50 downloaded; used to read exact affected/fixed version ranges) | - |

Both feeds reachable - no gaps. Items kept: published or revised on/after **2026-11-04** (trailing 30 days from 2026-12-04).

## PSIRT advisories affecting FortiOS / FortiGate / FortiAP / FortiProxy

Affected ranges taken verbatim from each advisory's CSAF `product_status.known_affected` / remediation text.

| Date (pub / rev) | Advisory | CVE id | Product | Affects 7.4.11? | CVSS | Link |
|---|---|---|---|---|---|---|
| 2026-11-10 / 2026-11-16 | FG-IR-26-273 - Unauthenticated adjacent command execution via HA | CVE-2026-126259 | FortiOS | **YES** (known_affected `FortiOS >=7.4.0<=7.4.12`; fixed 7.4.13) | 9.0 CRITICAL | https://fortiguard.fortinet.com/psirt/FG-IR-26-273 |
| 2026-11-10 / 2026-11-13 | FG-IR-26-268 - Numeric truncation error (bgp daemon) | CVE-2026-126254 | FortiOS, FortiSASE | **YES** (`FortiOS >=7.4.0<=7.4.12`; fixed 7.4.13) | 9.6 CRITICAL | https://fortiguard.fortinet.com/psirt/FG-IR-26-268 |
| 2026-11-10 / 2026-11-10 | FG-IR-26-267 - Authentication bypass by primary weakness (ospf daemon) | CVE-2026-126253 | FortiOS, FortiSASE | **YES** (`FortiOS >=7.4.0<=7.4.12`; fixed 7.4.13) | 9.3 CRITICAL | https://fortiguard.fortinet.com/psirt/FG-IR-26-267 |
| 2026-11-10 / 2026-11-12 | FG-IR-26-269 - Path traversal in sshd (auth bypass) | CVE-2026-126255 | FortiOS, FortiSASE, FortiPAM | **YES** (`FortiOS >=7.4.0<=7.4.12`; fixed 7.4.13) | 7.4 HIGH | https://fortiguard.fortinet.com/psirt/FG-IR-26-269 |
| 2026-10-13 / **2026-12-04 (revised today)** | FG-IR-26-182 - Double free in signal handler (newcli) | CVE-2026-106175 | FortiOS, FortiProxy, FortiSwitch | **YES** (`FortiOS 7.4 all versions`; 7.4 = "migrate to a fixed release") | 2.1 LOW (local, authenticated CLI) | https://fortiguard.fortinet.com/psirt/FG-IR-26-182 |
| 2026-11-10 / 2026-11-12 | FG-IR-26-193 - SSLVPN improper certificate validation | CVE-2026-121528 | FortiOS SSL-VPN | **NO** (affected `FortiOS >=7.4.0<=7.4.9`; fixed in 7.4.10) | 7.7 HIGH | https://fortiguard.fortinet.com/psirt/FG-IR-26-193 |
| 2026-11-10 / 2026-11-10 | FG-IR-26-195 - Broken access control in RADIUS admin TFA | CVE-2026-121530 | FortiOS | **NO** (affected `FortiOS >=7.6.0<=7.6.6`; CSAF lists "FortiOS 7.4 all versions" as known_not_affected / "Not Applicable") | 5.9 MEDIUM | https://fortiguard.fortinet.com/psirt/FG-IR-26-195 |
| 2026-11-10 / 2026-11-24 | FG-IR-26-225 - Template-engine injection in FortiManager -> super admin on managed FortiGates | not stated in feed | FortiManager / FortiManager Cloud (target: managed FortiGate) | **CHECK ADVISORY** - FortiOS itself is not in the affected product list; exposure exists only if fw-maniak-hq is under FortiManager | 8.4 | https://fortiguard.fortinet.com/psirt/FG-IR-26-225 |
| 2026-11-10 / 2026-11-10 | FG-IR-26-275 - FGFM elevation before registration password verified | not stated in feed | FortiManager (FGFM port) | **NO** for FortiOS (CSAF affected list is FortiManager only) - relevant if the FGFM port (541) is reachable | 9.0 | https://fortiguard.fortinet.com/psirt/FG-IR-26-275 |

FortiAP: **zero** advisories in the 50-item IR feed name FortiAP / FortiWiFi / FortiLink in this window, so there is no FortiAP item to assess. The status tool exposes only the FortiGate's FortiOS version, and no FortiAP (e.g. FP231F v7.4.x) firmware version was supplied in this run's context - confirm the managed FortiAP firmware separately against https://fortiguard.fortinet.com/psirt before treating it as clean.

## Other FortiOS-adjacent advisories in the window (third-party components - FortiOS/FortiGate not in the CSAF product list)

| Date (pub / rev) | Advisory | CVE ids | Component | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-18 / 2026-11-30 | FG-IR-26-278 - Java4Shell | CVE-2026-114938 | Oracle Java SE / GraalVM | CHECK ADVISORY (CSAF product tree empty - feed text names only Oracle Java versions; FortiOS 7.4.11 not listed) | https://fortiguard.fortinet.com/psirt/FG-IR-26-278 |
| 2026-11-20 / 2026-11-24 | FG-IR-26-279 - NGINX vulnerabilities | CVE-2026-113425, CVE-2026-118899, CVE-2026-120967, CVE-2026-120993, CVE-2026-121810, CVE-2026-123007, CVE-2026-123633, CVE-2026-123634, CVE-2026-123640, CVE-2026-125283 | NGINX OSS | CHECK ADVISORY (feed states no Fortinet product uses NGINX Plus; no FortiOS version range given) | https://fortiguard.fortinet.com/psirt/FG-IR-26-279 |
| 2026-11-02 / 2026-11-18 (rev in window) | FG-IR-26-188 - Linux kernel RCE | CVE-2026-98432 | Linux kernel (tcp_v4 / inet_opt) | CHECK ADVISORY (published 2026-11-02, just outside the 30-day window, revised 2026-11-18; CSAF product tree empty - no FortiOS version named) | https://fortiguard.fortinet.com/psirt/FG-IR-26-188 |
| 2026-10-26 / 2026-11-18 (rev in window) | FG-IR-26-187 - Node2Shell CVEs | CVE-2026-105481, CVE-2026-105482, CVE-2026-105483, CVE-2026-106069, CVE-2026-106070, CVE-2026-106071, CVE-2026-106072, CVE-2026-106073, CVE-2026-106074, CVE-2026-111497 | Node.js / Brotli decoder | CHECK ADVISORY (CSAF product tree empty - no FortiOS version named) | https://fortiguard.fortinet.com/psirt/FG-IR-26-187 |

Remaining 41 IR items in the window list only FortiManager, FortiManager Cloud, FortiAnalyzer / Cloud / BigData, FortiMail, FortiAuthenticator, FortiSASE-Sovereign, FortiRecorder or FortiVoice as affected products - no FortiOS / FortiGate / FortiAP / FortiProxy, so they do not apply to this device.

## Outbreak Alerts (last 30 days)

No Outbreak Alert published in the last 30 days concerns a Fortinet product - all are third-party / threat-campaign reports, so there is no FortiOS or FortiAP exposure to score.

| Date | Alert | CVE | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-12-01 | React2Shell Remote Code Execution | none named in feed | React Server Components / Flight protocol / Next.js (not Fortinet) | NO | https://fortiguard.fortinet.com/outbreak-alert/react2shell-rce |
| 2026-11-19 | PHP2Shell Remote Code Execution Vulnerabilities | none named in feed | PHP applications (not Fortinet) | NO | https://fortiguard.fortinet.com/outbreak-alert/php2shell |
| 2026-11-18 | Refrigeration Control Systems Attack | none named in feed | Danfoss AK-SM/AK-SC, Copeland/Dixell XWEB ICS (not Fortinet) | NO | https://fortiguard.fortinet.com/outbreak-alert/refrigeration-control-systems-attack |

(For reference, the nearest Fortinet-adjacent older alert is Node2Shell Remote Code Execution, 2026-10-27 - outside the 30-day window - https://fortiguard.fortinet.com/outbreak-alert/node2shell.)

## Actions recommended (human to execute - this agent is read-only)

1. **Upgrade fw-maniak-hq from FortiOS 7.4.11 build 2878 to 7.4.13 or later** - closes CVE-2026-126259, CVE-2026-126254, CVE-2026-126253, CVE-2026-126255 and the still-open 7.4 "migrate to a fixed release" item CVE-2026-106175.
2. Until patched, confirm the FortiGuard IPS/firmware database is current so the FG-IR-26-273 virtual patch (`FG-VD-61445.0day.`, FMWP db update 26.082) is active; that advisory names HA FGSP + standalone-config-sync / autoscale as the attack vector.
3. If the 80F runs any HA / FGSP / standalone-config-sync / autoscale, apply the advisory's hardening on the fixed version: `config system ha` -> `set password`, `set encryption enable`, `set authentication enable` (plus `set psksecret` for standalone-cluster / autoscale).
4. If OSPF or BGP is enabled on this gate, treat FG-IR-26-267 (ospf, CVSS 9.3) and FG-IR-26-268 (bgp, CVSS 9.6) as highest priority - both are CRITICAL and reachable from adjacent/peering networks.
5. Review exposed management surfaces: admin SSH (FG-IR-26-269 auth bypass) and the SSL-VPN portal (FG-IR-26-193 already fixed in 7.4.10, so 7.4.11 is not affected).
6. If fw-maniak-hq is centrally managed, check the FortiManager version against FG-IR-26-225 (8.4) and FG-IR-26-275 (9.0).
7. Confirm the managed FortiAP firmware (e.g. FP231F v7.4.x) directly on the FortiGate/AP controller - not visible via the available read-only FortiGate status tools.

*Generated read-only by fortiguard_cve_watch on 2026-12-04 (America/Toronto). Every advisory id, CVE id and version range above was taken from ir.xml, outbreakalert.xml and the linked CSAF JSON files fetched during this run; nothing was inferred from memory.*
