# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-21

**Bottom line:** 8 reports were expected, 2 need action today, and the top priority is that Argo CD 3.5.3 on omni-viper has a CRITICAL advisory fixed in 3.5.4.

### Action needed
- **k8s-cve** - omni-viper on Kubernetes v1.36.4 has Kubernetes GO-2025-3521 (aliases: CVE-2025-1767, GHSA-3wgm-2gw2-vh5m) and GO-2025-3547 (aliases: CVE-2024-7598, GHSA-r56h-j38w-hrqq). Argo CD 3.5.3 is affected by GHSA-fmxq-cgp8-87wp (aliases: CVE-2026-145491, CVE-2026-77459, GO-2026-6784) and GHSA-j6cw-g6p4-7hch (aliases: CVE-2026-55797, GO-2026-6701), both fixed in 3.5.4. [Details](reports/k8s-cve/latest.md)
- **fortiguard-cve** - fw-maniak-hq is running FortiOS 7.4.11 build 2878, and 6 FortiOS PSIRT advisories from the last 30 days indicate 7.4.11 is affected, including FG-IR-26-288 / CVE-2026-142392, FG-IR-26-289 / CVE-2026-144390, and FG-IR-26-287 / CVE-2026-142391. [Details](reports/fortiguard-cve/latest.md)
- **redteam-posture** - No report for 2026-12-21; check the schedule's execution history in the kagent UI and confirm the agent wrote reports/redteam-posture/2026/2026-12-21.md and refreshed latest.md. [Details](reports/_status/latest.md)

### Worth knowing
- **agentgateway-updates** - No new release landed; [agentgateway#5065](https://github.com/agentgateway/agentgateway/pull/5065) fixed Windows LLM test-fixture LF line endings after the earlier API-translation work, reducing false CI failures on Windows. [Details](reports/agentgateway-updates/latest.md)
- **kagent-updates** - No new upstream changes landed, but field validation still centers on kagent [v1.1.0](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0) for controller TLS, cross-namespace WorkerPools, and private token-exchange trust on omni-viper. [Details](reports/kagent-updates/latest.md)
- **agentdesktop-updates** - No new upstream changes landed; latest stable remains [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1), so current demos still track Cursor policy/telemetry hooks and gateway OIDC sign-in fixes. [Details](reports/agentdesktop-updates/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | no new door today | [2026-12-21](reports/advent-of-cve/2026/2026-12-21.md) | [all](reports/advent-of-cve/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | OK | No new upstream changes; nothing new to retest for agentgateway integrations. | [2026-12-21](reports/agentdesktop-updates/2026/2026-12-21.md) | [all](reports/agentdesktop-updates/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | Quiet upstream day; one merged PR fixed Windows LLM test-fixture line endings. | [2026-12-21](reports/agentgateway-updates/2026/2026-12-21.md) | [all](reports/agentgateway-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | healthy; current CPU, memory, disk, and session rates are normal. | [2026-12-21](reports/fortigate-health/2026/2026-12-21.md) | [all](reports/fortigate-health/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS 7.4.11 is affected by 6 recent FortiOS PSIRT advisories. | [2026-12-21](reports/fortiguard-cve/2026/2026-12-21.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | Kubernetes 1.36.4 and Argo CD 3.5.3 have reported advisories; Argo CD fixes land in 3.5.4. | [2026-12-21](reports/k8s-cve/2026/2026-12-21.md) | [all](reports/k8s-cve/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | No new changes landed; focus stays on kagent 1.1.0 validation. | [2026-12-21](reports/kagent-updates/2026/2026-12-21.md) | [all](reports/kagent-updates/) |
| [redteam-posture](reports/redteam-posture/latest.md) | MISSING | - | - | [all](reports/redteam-posture/) |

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
| `_status` | `agent-summary-auditor` | daily 10:30 | this repo: did every report arrive today? |
| `_digest` + this README | `agent-summary-digest` | daily 10:45 | all of the above |
| `advent-of-cve` | unknown | unknown | https://adventofcve.com |

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.
