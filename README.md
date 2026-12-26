# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-26

**Bottom line:** 8 reports arrived today, 2 need action, and the top priority is patching FortiOS 7.4.11 for three new FortiGate PSIRT advisories affecting the running version.

### Action needed
- **fortiguard-cve** - FortiOS 7.4.11 is affected by FG-IR-26-288 (CVE-2026-142392), FG-IR-26-289 (CVE-2026-144390), and FG-IR-26-287 (CVE-2026-142391). Review FortiGuard guidance and patch the running FortiGate 80F. [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - Argo CD 3.5.3 has GHSA-fmxq-cgp8-87wp (CVE-2026-77459, CVE-2026-145491) and GHSA-j6cw-g6p4-7hch (CVE-2026-55797), both fixed in 3.5.4; CoreDNS 1.12.3 also has multiple advisories with fixes up to 1.14.5. [Details](reports/k8s-cve/latest.md)

### Worth knowing
- **kagent-updates** - No new upstream changes landed today, but kagent v1.1.1 remains newer than the omni-viper baseline and includes RFC 8693 Actor JWT token exchange backports; keep testing auth, egress, session, and workspace behavior. [Details](reports/kagent-updates/latest.md)
- **agentgateway-updates** - No new release or merged PR landed, but stable v1.8.1 remains the demo baseline while v1.9.0-alpha.1 is still the active pre-release with Gemini and Vertex Interactions support. [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** - No new upstream changes landed; latest stable remains agentdesktop v0.8.1 with the gateway OIDC repeated-tab fix and Cursor policy/telemetry hooks. [Details](reports/agentdesktop-updates/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | no new door today | [2026-12-26](reports/advent-of-cve/2026/2026-12-26.md) | [all](reports/advent-of-cve/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | OK | No new upstream changes; nothing new to retest for agentgateway integrations. | [2026-12-26](reports/agentdesktop-updates/2026/2026-12-26.md) | [all](reports/agentdesktop-updates/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | OK | No releases or merged PRs landed; demo baselines remain unchanged. | [2026-12-26](reports/agentgateway-updates/2026/2026-12-26.md) | [all](reports/agentgateway-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | Healthy; CPU, memory, disk, and session rates are all below thresholds. | [2026-12-26](reports/fortigate-health/2026/2026-12-26.md) | [all](reports/fortigate-health/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | 3 FortiOS/FortiGate PSIRT advisories from the last 30 days affect FortiOS 7.4.11. | [2026-12-26](reports/fortiguard-cve/2026/2026-12-26.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | Argo CD 3.5.3 and CoreDNS 1.12.3 have OSV-listed vulnerabilities. | [2026-12-26](reports/k8s-cve/2026/2026-12-26.md) | [all](reports/k8s-cve/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | No new upstream changes; 1.1.x auth/egress and session changes still exceed the current baseline. | [2026-12-26](reports/kagent-updates/2026/2026-12-26.md) | [all](reports/kagent-updates/) |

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
| `advent-of-cve` | unknown | extra | https://adventofcve.com |

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.
