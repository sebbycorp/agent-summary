# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-14

**Bottom line:** 7 reports, 2 need action, and the top item is FortiOS v7.4.11 still affected by 3 FortiGuard PSIRT advisories.

### Action needed
- **fortiguard-cve** - Device `fw-maniak-hq` (FortiGate 80F) is running **FortiOS v7.4.11 build 2878**, and the report says 3 advisories affect 7.4.11: FG-IR-26-288 `CVE-2026-142392`, FG-IR-26-289 `CVE-2026-144390`, and FG-IR-26-287 `CVE-2026-142391`. [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - Kubernetes **1.36.4**, Argo CD **3.5.3**, Dex **2.45.1**, and Flannel **0.27.2** have OSV matches; Argo CD advisories `GHSA-fmxq-cgp8-87wp` and `GHSA-j6cw-g6p4-7hch` list fixed version **3.5.4**, and Flannel `GHSA-vchx-5pr6-ffx2` lists fixed version **0.28.2**. [Details](reports/k8s-cve/latest.md)

### Worth knowing
- **agentgateway-updates** - `website` merged an automated reference-docs refresh in [#1776](https://github.com/agentgateway/website/pull/1776); no releases shipped in-window, and latest stable remains [agentgateway v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1). [Details](reports/agentgateway-updates/latest.md)
- **kagent-updates** - No new kagent-dev releases or merged PRs since 2026-12-12, so omni-viper stays pinned to kagent [v1.1.0-beta1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-beta1) / [v1.0.2](https://github.com/kagent-dev/kagent/releases/tag/v1.0.2) and substrate [v1.1.0-rc.1](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.1). [Details](reports/kagent-updates/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | no new door today | [2026-12-14](reports/advent-of-cve/2026/2026-12-14.md) | [all](reports/advent-of-cve/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | OK | No new upstream activity; latest stable remains v0.8.1. | [2026-12-14](reports/agentdesktop-updates/2026/2026-12-14.md) | [all](reports/agentdesktop-updates/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | Only website docs refreshed; no releases, agentgateway still v1.8.1. | [2026-12-14](reports/agentgateway-updates/2026/2026-12-14.md) | [all](reports/agentgateway-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | healthy; all key resource metrics are normal and below 80%. | [2026-12-14](reports/fortigate-health/2026/2026-12-14.md) | [all](reports/fortigate-health/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS 7.4.11 is affected by 3 recent FortiGuard advisories. | [2026-12-14](reports/fortiguard-cve/2026/2026-12-14.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | OSV matches hit Kubernetes, Argo CD, Dex, and Flannel. | [2026-12-14](reports/k8s-cve/2026/2026-12-14.md) | [all](reports/k8s-cve/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | No new upstream changes; baseline stays v1.1.0-beta1 / v1.0.2. | [2026-12-14](reports/kagent-updates/2026/2026-12-14.md) | [all](reports/kagent-updates/) |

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
| `advent-of-cve` | (unscheduled extra) | - | adventofcve.com doors |
| `_status` | `agent-summary-auditor` | daily 10:30 | this repo: did every report arrive today? |
| `_digest` + this README | `agent-summary-digest` | daily 10:45 | all of the above |

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.
