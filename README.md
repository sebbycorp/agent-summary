# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-08

**Bottom line:** 8 reports, 2 action items - upgrade fw-maniak-hq FortiOS **7.4.11** -> **7.4.13 or above** to clear four in-range PSIRT advisories incl. CVSS 9.0 CVE-2026-126259, and patch the open Argo CD / local-path-provisioner CRITICALs from k8s-cve; 3 scheduled runs never published.

### Action needed
- **fortiguard-cve** - fw-maniak-hq (FortiGate 80F, FortiOS v7.4.11 build 2878) is inside the 7.4.0-7.4.12 range of four 2026-11-10 advisories: CVE-2026-126259 / FG-IR-26-273 (CVSS 9.0, unauthenticated HA command execution as super admin), CVE-2026-126254 (9.6, bgp), CVE-2026-126253 (9.3, ospf), CVE-2026-126255 (7.4, sshd). Fix: **7.4.13 or above**; until then IPS virtual patching, FMWP db **26.082**+ (`FG-VD-61445.0day.`). [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - newest scan is 2026-12-07 (no run today) and still has open CRITICALs on omni-viper: Argo CD v3.5.3 -> **3.5.4** (hooks bypass AppProject restrictions), local-path-provisioner v0.0.31 -> **0.0.36+**, plus 12 HIGH CoreDNS advisories on bundled v1.12.3 -> **1.14.7+**. [Details](reports/k8s-cve/latest.md)

### Worth knowing
- **agentgateway-updates** - performance day: [4744](https://github.com/agentgateway/agentgateway/pull/4744) (+8-13% RPS), [4746](https://github.com/agentgateway/agentgateway/pull/4746) (-43% route-match cost at 500 routes), MCP list caching [4679](https://github.com/agentgateway/agentgateway/pull/4679), Substrate token exchange [4676](https://github.com/agentgateway/agentgateway/pull/4676); no release, latest stable v1.8.1. [Details](reports/agentgateway-updates/latest.md)
- **agentgateway-updates** - test the 4744 behavior change (`Cookie` headers with no reserved cookies now forward byte-for-byte); [4735](https://github.com/agentgateway/agentgateway/pull/4735) brings `hickory-resolver` 0.26.4 (DNSSEC validation-bypass fixes, GHSA-qgw4-m8xx-p695). [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** - Cursor [#323](https://github.com/agentdesktop-dev/agentdesktop/pull/323) went human-reviewed; the fail-open bug where a `preToolUse` hook exit 2 denied *every* Cursor tool call is fixed in `d071b0f`. No merges or releases, `main` at `50e84d1` inside v0.8.0. [Details](reports/agentdesktop-updates/latest.md)
- **agentdesktop-updates** - [#326](https://github.com/agentdesktop-dev/agentdesktop/pull/326) stops gateway OIDC reopening login tabs on transient refresh failures (with [#288](https://github.com/agentdesktop-dev/agentdesktop/pull/288), top pair for omni-viper kiosks). [Details](reports/agentdesktop-updates/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| redteam-posture | MISSING | - | - | - |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | Performance: 4744, 4746, MCP list caching, token exchange; stable v1.8.1. | [2026-12-08](reports/agentgateway-updates/2026/2026-12-08.md) | [all](reports/agentgateway-updates/) |
| [kagent-updates](reports/kagent-updates/latest.md) | MISSING | - | - | [all](reports/kagent-updates/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | Cursor #323 human-reviewed, fail-open hook bug fixed in d071b0f; no merges or releases. | [2026-12-08](reports/agentdesktop-updates/2026/2026-12-08.md) | [all](reports/agentdesktop-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | HEALTHY - every fg_resource_usage counter far below the 80% threshold (CPU 0%, memory 33%, disk 0%). | [2026-12-08](reports/fortigate-health/2026/2026-12-08.md) | [all](reports/fortigate-health/) |
| [k8s-cve](reports/k8s-cve/latest.md) | MISSING | - | - | [all](reports/k8s-cve/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS 7.4.11 is inside four PSIRT advisories (7.4.0 through 7.4.12); fix is 7.4.13+. | [2026-12-08](reports/fortiguard-cve/2026-12-08.md) | [all](reports/fortiguard-cve/) |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | No new door today - only the unscored warm-up unlocked; Doors 00 and 01 solved 2/2. | [2026-12-08](reports/advent-of-cve/2026/2026-12-08.md) | [all](reports/advent-of-cve/) |

Audit: [reports/_status/latest.md](reports/_status/latest.md) - Past digests: [reports/_digest/](reports/_digest/)

## How it works

| Report | Agent | Schedule (America/Toronto) | Sources |
| --- | --- | --- | --- |
| `redteam-posture` | `redteam-posture` | daily 07:00 (paused) | read-only attack-path review of omni-viper |
| `agentgateway-updates` | `oss-update-watcher` | daily 08:00 | github.com/agentgateway: releases, merged PRs |
| `kagent-updates` | `oss-update-watcher` | daily 08:20 | github.com/kagent-dev: releases, merged PRs |
| `agentdesktop-updates` | `oss-update-watcher` | daily 08:40 | github.com/agentdesktop-dev: releases, merged PRs |
| `fortigate-health` | `fortigate` | daily 09:00 | FortiGate `fg_resource_usage`, `fg_system_status` |
| `k8s-cve` | `k8s-cve-checker` | daily 09:15 | Kubernetes version + images -> OSV.dev |
| `fortiguard-cve` | `fortigate-cve-watch` | daily 09:30 | FortiOS version -> FortiGuard PSIRT + Outbreak Alerts |
| `advent-of-cve` | (unscheduled extra) | - | adventofcve.com doors via `aoc_list_doors` |
| `_status` | `agent-summary-auditor` | daily 10:30 | this repo: did every report arrive today? |
| `_digest` + this README | `agent-summary-digest` | daily 10:45 | all of the above |

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.
