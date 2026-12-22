# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-22

**Bottom line:** 7 reports arrived today, 2 need action, and the top priority is that omni-viper is still running Argo CD 3.5.3 with a CRITICAL advisory fixed in 3.5.4.

### Action needed
- **k8s-cve** - omni-viper on Kubernetes `v1.36.4` reports Argo CD 3.5.3 vulnerable to GHSA-fmxq-cgp8-87wp (aliases: BIT-argo-cd-2026-145491, BIT-argo-cd-2026-77459, CVE-2026-145491, CVE-2026-77459, GO-2026-6784) and GHSA-j6cw-g6p4-7hch (aliases: BIT-argo-cd-2026-55797, CVE-2026-55797, GO-2026-6701), both fixed in 3.5.4. It also flags Flannel 0.27.2 and CoreDNS 1.12.3 advisories, plus Kubernetes GO-2025-3521 and GO-2025-3547. [Details](reports/k8s-cve/latest.md)
- **fortiguard-cve** - FortiOS v7.4.11 build 2878 on fw-maniak-hq is listed as affected by FG-IR-26-288 / CVE-2026-142392, FG-IR-26-289 / CVE-2026-144390, and FG-IR-26-287 / CVE-2026-142391; FG-IR-26-291 / CVE-2026-149133 is also in scope and marked check advisory. [Details](reports/fortiguard-cve/latest.md)

### Worth knowing
- **kagent-updates** - `kagent` [v1.0.3](https://github.com/kagent-dev/kagent/releases/tag/v1.0.3) shipped as a 1.0.x backport, while upstream `main` changed telemetry from `a2a.method` to `a2a.method.name` in [kagent PR #4086](https://github.com/kagent-dev/kagent/pull/4086); validate dashboards, OTEL transforms, runtime TLS, and WorkerPool behavior before pulling newer bits. [Details](reports/kagent-updates/latest.md)
- **agentgateway-updates** - No new release shipped, but docs now reflect that Gemini and Vertex Interactions API requests route as `Detect`, so prompt guardrails and format conversion do not apply there; website docs also added `If-Match` / `revision` conflict handling with `412` on stale writes. [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** - `agentdesktop` merged PR [#355](https://github.com/agentdesktop-dev/agentdesktop/pull/355) to persist enrollment-token claims on devices and added DB migration `0010`, so upgraded controllers should be retested for enrollment and future policy targeting flows before demos. [Details](reports/agentdesktop-updates/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | no new door today | [2026-12-22](reports/advent-of-cve/2026/2026-12-22.md) | [all](reports/advent-of-cve/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | enrollment-token claims now persist on devices; no new release yet. | [2026-12-22](reports/agentdesktop-updates/2026/2026-12-22.md) | [all](reports/agentdesktop-updates/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | docs added Detect routing and If-Match conflict behavior; no release. | [2026-12-22](reports/agentgateway-updates/2026/2026-12-22.md) | [all](reports/agentgateway-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | healthy; resource usage is low and nothing is above 80%. | [2026-12-22](reports/fortigate-health/2026/2026-12-22.md) | [all](reports/fortigate-health/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS v7.4.11 is affected by 3 recent PSIRT advisories; one more needs advisory check. | [2026-12-22](reports/fortiguard-cve/2026/2026-12-22.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | Argo CD 3.5.3, Flannel 0.27.2, CoreDNS 1.12.3, and Kubernetes 1.36.4 have advisories. | [2026-12-22](reports/k8s-cve/2026/2026-12-22.md) | [all](reports/k8s-cve/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | kagent v1.0.3 shipped; mainline telemetry and Substrate install behavior changed. | [2026-12-22](reports/kagent-updates/2026/2026-12-22.md) | [all](reports/kagent-updates/) |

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
