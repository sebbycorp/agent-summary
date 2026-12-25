# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-25

**Bottom line:** 7 reports arrived today; 2 need action, led by Argo CD and FortiOS findings that affect running versions on omni-viper.

### Action needed
- **k8s-cve** - Running `quay.io/argoproj/argocd:v3.5.3` matches GHSA-fmxq-cgp8-87wp (CVE-2026-145491, CVE-2026-77459) and GHSA-j6cw-g6p4-7hch (CVE-2026-55797), both fixed in 3.5.4; the same scan also flagged CoreDNS `v1.12.3`, Flannel `v0.27.2`, and Kubernetes `v1.36.4` / kube-proxy `v1.34.11`. [Details](reports/k8s-cve/latest.md)
- **fortiguard-cve** - FortiOS `v7.4.11 build 2878` is affected by FG-IR-26-288 / CVE-2026-142392; the report says FortiOS 7.4.0 through 7.4.12 are affected and fixed in 7.4.13 and above. [Details](reports/fortiguard-cve/latest.md)

### Worth knowing
- **kagent-updates** - `doc2vec` shipped [v2.23.0](https://github.com/kagent-dev/doc2vec/releases/tag/v2.23.0); [PR #165](https://github.com/kagent-dev/doc2vec/pull/165) adds rich per-chunk metadata for better downstream retrieval and filtering. [Details](reports/kagent-updates/latest.md)
- **agentgateway-updates** - No release shipped; only 2 low-risk maintenance PRs landed, while [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1) remains the newest track with substantive LLM/API work. [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** - No new upstream activity landed; latest packaged upstream remains [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1). [Details](reports/agentdesktop-updates/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | no new door today | [2026-12-25](reports/advent-of-cve/2026/2026-12-25.md) | [all](reports/advent-of-cve/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | OK | No new upstream activity; nothing new to retest for agentgateway integrations. | [2026-12-25](reports/agentdesktop-updates/2026/2026-12-25.md) | [all](reports/agentdesktop-updates/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | No releases shipped; 2 low-risk maintenance PRs landed with no obvious demo-impacting change. | [2026-12-25](reports/agentgateway-updates/2026/2026-12-25.md) | [all](reports/agentgateway-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | healthy — CPU, memory, and disk usage are all below 80%. | [2026-12-25](reports/fortigate-health/2026/2026-12-25.md) | [all](reports/fortigate-health/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | 2 advisories apply to FortiOS 7.4.11; no Fortinet outbreak alerts were found. | [2026-12-25](reports/fortiguard-cve/2026/2026-12-25.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | action needed: Argo CD, CoreDNS, Flannel, Kubernetes and kube-proxy were flagged. | [2026-12-25](reports/k8s-cve/2026/2026-12-25.md) | [all](reports/k8s-cve/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | Quiet upstream day; doc2vec v2.23.0 shipped with richer chunk metadata. | [2026-12-25](reports/kagent-updates/2026/2026-12-25.md) | [all](reports/kagent-updates/) |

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
| `advent-of-cve` | unknown | extra | https://adventofcve.com puzzles and answers |

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.
