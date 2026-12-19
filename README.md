# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-19

**Bottom line:** 7 reports arrived today, 3 need action, and the most urgent item is Argo CD 3.5.3 carrying CRITICAL GHSA-fmxq-cgp8-87wp / CVE-2026-145491 with a fixed version at 3.5.4.

### Action needed
- **k8s-cve** - Argo CD (`quay.io/argoproj/argocd`) 3.5.3 is affected by GHSA-fmxq-cgp8-87wp (aliases: CVE-2026-145491, CVE-2026-77459, GO-2026-6784) with fixed version 3.5.4, and GHSA-j6cw-g6p4-7hch (aliases: CVE-2026-55797, GO-2026-6701) also fixed in 3.5.4. [Details](reports/k8s-cve/latest.md)
- **fortiguard-cve** - fw-maniak-hq is running FortiOS v7.4.11 build 2878, and FG-IR-26-288 (CVE-2026-142392), FG-IR-26-289 (CVE-2026-144390), and FG-IR-26-287 (CVE-2026-142391) affect 7.4.11. [Details](reports/fortiguard-cve/latest.md)
- **kagent-updates** - kagent 1.1.0 and Substrate 1.1.0 shipped and the report calls for retesting controller TLS on `8444`, cross-namespace WorkerPool/watch-scope behavior, private token exchange CA trust, and EgressPolicy `[]authentications`. [Details](reports/kagent-updates/latest.md)

### Worth knowing
- **agentgateway-updates** - `agentgateway` released [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1) and removed `/api/config/effective` in [#5017](https://github.com/agentgateway/agentgateway/pull/5017), so demo tooling and setup flows should be rechecked before 1.9 testing. [Details](reports/agentgateway-updates/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | no new door today | [2026-12-19](reports/advent-of-cve/2026/2026-12-19.md) | [all](reports/advent-of-cve/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | OK | No upstream changes; nothing new to retest for agentgateway integrations. | [2026-12-19](reports/agentdesktop-updates/2026/2026-12-19.md) | [all](reports/agentdesktop-updates/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | agentgateway shipped v1.9.0-alpha.1 plus ongoing LLM translation and demo-facing changes. | [2026-12-19](reports/agentgateway-updates/2026/2026-12-19.md) | [all](reports/agentgateway-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | Healthy: CPU, memory, disk, and session/setup counters are within normal range. | [2026-12-19](reports/fortigate-health/2026/2026-12-19.md) | [all](reports/fortigate-health/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS v7.4.11 is affected by 3 recent FortiOS PSIRT advisories. | [2026-12-19](reports/fortiguard-cve/2026/2026-12-19.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | Argo CD 3.5.3 has OSV-listed advisories; other checked components had no hits. | [2026-12-19](reports/k8s-cve/2026/2026-12-19.md) | [all](reports/k8s-cve/) |
| [kagent-updates](reports/kagent-updates/latest.md) | ACTION | kagent 1.1.0 and Substrate 1.1.0 shipped; retest TLS, WorkerPools, and token exchange. | [2026-12-19](reports/kagent-updates/2026/2026-12-19.md) | [all](reports/kagent-updates/) |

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
| `advent-of-cve` | unknown | unknown | https://adventofcve.com puzzles |

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.
