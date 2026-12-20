# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-20

**Bottom line:** 7 of 7 reports arrived; 2 need action today, with the highest-priority issue that FortiGate 80F on FortiOS 7.4.11 build 2878 is affected by FG-IR-26-288 / CVE-2026-142392.

### Action needed
- **fortiguard-cve** - fw-maniak-hq running FortiOS 7.4.11 build 2878 is affected by FG-IR-26-288 / CVE-2026-142392; the report says FortiOS 7.4.0 through 7.4.12 are affected and 7.4.13 and later are not affected. [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - omni-viper on Kubernetes v1.36.4 still shows Kubernetes GO-2025-3521 (CVE-2025-1767) and GO-2025-3547 (CVE-2024-7598); Argo CD 3.5.3 is affected by GHSA-fmxq-cgp8-87wp (CVE-2026-77459, CVE-2026-145491) and GHSA-j6cw-g6p4-7hch (CVE-2026-55797), fixed in 3.5.4, and flannel 0.27.2 is affected by GHSA-vchx-5pr6-ffx2 (CVE-2026-32241), fixed in 0.28.2. [Details](reports/k8s-cve/latest.md)

### Worth knowing
- **kagent-updates** - No new upstream changes landed today, but the current field focus remains kagent [v1.1.0](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0) / Substrate [v1.1.0](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0) validation for controller TLS, cross-namespace WorkerPools, and token-exchange CA trust on omni-viper. [Details](reports/kagent-updates/latest.md)
- **agentgateway-updates** - No new release landed, but [agentgateway#5062](https://github.com/agentgateway/agentgateway/pull/5062) changed Chat Completions to Responses backend interop through the IR, and [website#1819](https://github.com/agentgateway/website/pull/1819) updated model policy and guard docs. [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** - No new upstream changes landed; latest stable remains [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1), so demo testing still tracks the existing Cursor hook and gateway OIDC sign-in behavior. [Details](reports/agentdesktop-updates/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | no new door today | [2026-12-20](reports/advent-of-cve/2026/2026-12-20.md) | [all](reports/advent-of-cve/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | OK | No upstream changes landed; nothing new to retest for agentgateway integrations. | [2026-12-20](reports/agentdesktop-updates/2026/2026-12-20.md) | [all](reports/agentdesktop-updates/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | Quiet day upstream, but one important LLM-interop change landed and docs caught up. | [2026-12-20](reports/agentgateway-updates/2026/2026-12-20.md) | [all](reports/agentgateway-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | healthy - Resource usage is low and no monitored counter is above 80% right now. | [2026-12-20](reports/fortigate-health/2026/2026-12-20.md) | [all](reports/fortigate-health/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS 7.4.11 build 2878 is affected by FG-IR-26-288 / CVE-2026-142392. | [2026-12-20](reports/fortiguard-cve/2026/2026-12-20.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | Kubernetes v1.36.4, Argo CD 3.5.3, and flannel 0.27.2 have reported CVEs. | [2026-12-20](reports/k8s-cve/2026/2026-12-20.md) | [all](reports/k8s-cve/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | No new changes landed; focus stays on kagent 1.1.0 / Substrate 1.1.0 validation. | [2026-12-20](reports/kagent-updates/2026/2026-12-20.md) | [all](reports/kagent-updates/) |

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
