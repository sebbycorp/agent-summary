# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-24

**Bottom line:** 7 reports arrived today, 2 need action, and the top priority is upgrading Argo CD `v3.5.3` to `3.5.4` to address two advisories in omni-viper.

### Action needed
- **k8s-cve** - omni-viper on Kubernetes `v1.36.4` reports Argo CD `v3.5.3` vulnerable to GHSA-fmxq-cgp8-87wp (aliases: CVE-2026-145491, CVE-2026-77459) and GHSA-j6cw-g6p4-7hch (aliases: CVE-2026-55797), both fixed in `3.5.4`. It also flags Dex `v2.45.1` and Kubernetes `1.36.4` advisories GO-2025-3521 and GO-2025-3547. [Details](reports/k8s-cve/latest.md)
- **fortiguard-cve** - fw-maniak-hq is running FortiOS `v7.4.11 build 2878`, and FG-IR-26-287 / CVE-2026-142391, FG-IR-26-288 / CVE-2026-142392, and FG-IR-26-289 / CVE-2026-144390 all list FortiOS 7.4 as affected. FG-IR-26-291 / CVE-2026-149133 lists 7.4 as not affected. [Details](reports/fortiguard-cve/latest.md)

### Worth knowing
- **kagent-updates** - [v1.1.1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.1) shipped with RFC 8693 actor-token exchange backports, while upstream also added embedded-controller auth hooks, share-link forking, and workspace git-history depth controls. [Details](reports/kagent-updates/latest.md)
- **agentgateway-updates** - [agentgateway#5112](https://github.com/agentgateway/agentgateway/pull/5112) added `bodyExpression` for customizable guardrail rejection bodies, which matters for structured error payloads without buffering streamed LLM traffic. [Details](reports/agentgateway-updates/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | no new door today | [2026-12-24](reports/advent-of-cve/2026/2026-12-24.md) | [all](reports/advent-of-cve/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | OK | No new upstream activity; no releases, PRs, or commits to retest. | [2026-12-24](reports/agentdesktop-updates/2026/2026-12-24.md) | [all](reports/agentdesktop-updates/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | Guardrail rejection bodies are now customizable; no release shipped. | [2026-12-24](reports/agentgateway-updates/2026/2026-12-24.md) | [all](reports/agentgateway-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | Healthy; resource usage is normal and no counters exceed 80%. | [2026-12-24](reports/fortigate-health/2026/2026-12-24.md) | [all](reports/fortigate-health/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS 7.4.11 is affected by 3 recent FortiOS/FortiGate advisories. | [2026-12-24](reports/fortiguard-cve/2026/2026-12-24.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | Argo CD 3.5.3, Dex 2.45.1, and Kubernetes 1.36.4 have advisories. | [2026-12-24](reports/k8s-cve/2026/2026-12-24.md) | [all](reports/k8s-cve/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | kagent v1.1.1 shipped with token exchange and other upstream changes. | [2026-12-24](reports/kagent-updates/2026/2026-12-24.md) | [all](reports/kagent-updates/) |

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
