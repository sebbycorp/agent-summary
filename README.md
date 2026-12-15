# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-15

**Bottom line:** 7 reports, 3 need action, and the top item is FortiOS v7.4.11 is affected by 6 recent FortiGuard advisories.

### Action needed
- **fortiguard-cve** - `fw-maniak-hq` is running **FortiOS v7.4.11 build 2878**, and the report says 7 recent FortiGuard PSIRT advisories in the last 30 days affect FortiOS 7.4.11, explicitly including FG-IR-26-280 `CVE-2026-142383`, FG-IR-26-287 `CVE-2026-142391`, FG-IR-26-288 `CVE-2026-142392`, FG-IR-26-289 `CVE-2026-144390`, FG-IR-26-293 `CVE-2026-149135`, and FG-IR-26-295 `CVE-2026-149137`. [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - Kubernetes `v1.36.4` returned OSV entries `GO-2025-3521 (CVE-2025-1767)` and `GO-2025-3547 (CVE-2024-7598)`, and Argo CD `3.5.3` is directly in affected `3.5.x` with fixes listed at `3.5.4` for `GHSA-fmxq-cgp8-87wp (CVE-2026-77459, CVE-2026-145491)` and `GHSA-j6cw-g6p4-7hch (CVE-2026-55797)`. [Details](reports/k8s-cve/latest.md)
- **kagent-updates** - [kagent PR #3762](https://github.com/kagent-dev/kagent/pull/3762) extends `EgressPolicy` to support an `authentications[]` array and deprecates the single `authentication` field, and the report says CRD/API compatibility plus any Enterprise overlays should be retested on omni-viper. [Details](reports/kagent-updates/latest.md)

### Worth knowing
- **agentgateway-updates** - `agentgateway` added [`otelAttributeNames`](https://github.com/agentgateway/agentgateway/pull/4823) with phased migration modes (`legacy`, `duplicate`, `latest`) for OTel output, plus stricter MCP routing/session header handling in [#4940](https://github.com/agentgateway/agentgateway/pull/4940). [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** - No new upstream activity since the last report; latest stable remains [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1), with no new releases, merged PRs, or commits across `agentdesktop` and `website`. [Details](reports/agentdesktop-updates/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | no new door today | [2026-12-15](reports/advent-of-cve/2026/2026-12-15.md) | [all](reports/advent-of-cve/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | OK | No new upstream activity; latest stable remains v0.8.1. | [2026-12-15](reports/agentdesktop-updates/2026/2026-12-15.md) | [all](reports/agentdesktop-updates/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | Observability migration knob, MCP hardening, and docs updates landed. | [2026-12-15](reports/agentgateway-updates/2026/2026-12-15.md) | [all](reports/agentgateway-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | healthy; all key resource metrics are healthy and below 80%. | [2026-12-15](reports/fortigate-health/2026/2026-12-15.md) | [all](reports/fortigate-health/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS 7.4.11 is affected by recent FortiGuard advisories. | [2026-12-15](reports/fortiguard-cve/2026/2026-12-15.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | OSV matches hit Kubernetes 1.36.4, Argo CD 3.5.3, and External Secrets 2.9.0. | [2026-12-15](reports/k8s-cve/2026/2026-12-15.md) | [all](reports/k8s-cve/) |
| [kagent-updates](reports/kagent-updates/latest.md) | ACTION | kagent beta2 and substrate rc.3 landed; EgressPolicy API changed. | [2026-12-15](reports/kagent-updates/2026/2026-12-15.md) | [all](reports/kagent-updates/) |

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
