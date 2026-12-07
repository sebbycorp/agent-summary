# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-07

**Bottom line:** 8 reports, 7 arrived, 2 need action - top item: fw-maniak-hq needs FortiOS 7.4.13 to close four PSIRT advisories, three at CVSS >= 9.0.

### Action needed
- **fortiguard-cve** - fw-maniak-hq's FortiOS **v7.4.11 (build 2878)** is in the affected range 7.4.0 - 7.4.12 of FG-IR-26-268 / CVE-2026-126254 bgpd 9.6, FG-IR-26-267 / CVE-2026-126253 ospfd 9.3, FG-IR-26-273 / CVE-2026-126259 HA 9.0, FG-IR-26-269 / CVE-2026-126255 sshd 7.4. Upgrade to **FortiOS 7.4.13+**; interim: HA/FGSP psk+encryption mitigation + virtual patch FG-VD-61445.0day (FMWP db 26.082). [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - Argo CD **v3.5.3**, CRITICAL: CVE-2026-145491 / CVE-2026-77459 (GHSA-fmxq-cgp8-87wp) - PreDelete/PostDelete hooks bypass AppProject namespace/resource limits - plus HIGH repo-server SSH/SOCKS5 injection (CVE-2026-55797). Bump to **v3.5.4+**. [Details](reports/k8s-cve/latest.md)
- **k8s-cve** - local-path-provisioner **v0.0.31**, CRITICAL: path traversal via `parameters.pathPattern` (GHSA-jr3w-9vfr-c746) + helper-pod template injection (GHSA-7fxv-8wr2-mfc4), reaching host paths. Bump to **v0.0.36+**. [Details](reports/k8s-cve/latest.md)
- **k8s-cve** - CoreDNS **v1.12.3** on omni-viper (K8s v1.36.4, Talos v1.13.10): 12 HIGH advisories, mostly DoH/DoQ/TSIG paths; bump to **1.14.7+** (plugin-dependent). [Details](reports/k8s-cve/latest.md)

### Worth knowing
- **kagent-updates** - #3914 (merged 12-07) gives each agent its own `gen_ai.conversation.id`, not one collapsed conversation; rebuild alpha12 from `6997dd3` before a traces demo. [Details](reports/kagent-updates/latest.md)
- **kagent-updates** - Open #3917 fixes the controller `CrashLoopBackOff` on the `dial ate-api` startup race; v0.10.8 / v1.0.2 stay untagged, OpenSSL / GHSA-xh24-9qpg-8w28 unreleased; #3913 allows google-adk-python `>=2.16.0,<3`. [Details](reports/kagent-updates/latest.md)
- **agentgateway-updates** - #1701 merged 12-07 regenerates the CRD/Helm/metrics/`agctl` reference from `main`; no code commits; stay on **v1.8.1** (no 1.9 RC). Watch #4732 (`AgentgatewayModel.spec.custom.model` -> `CustomProvider`; a `virtualModel` sends `qwen--a` upstream, rejected by providers) & #4734 (OTLP access-log retry/timeout configurable). [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** - PR #323 (Cursor policy + telemetry hooks, gating the next ~350 macOS devices) is review-clean - `8f73074` fixed Copilot's 1 high + 2 medium findings, only a human approval left; no agentgateway path for Cursor. [Details](reports/agentdesktop-updates/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS v7.4.11 in four advisories, three CVSS >= 9.0; upgrade to 7.4.13+. | [2026-12-07](reports/fortiguard-cve/2026-12-07.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | 2 CRITICAL (Argo CD 3.5.3, local-path-provisioner 0.0.31), 12 HIGH CoreDNS. | [2026-12-07](reports/k8s-cve/2026/2026-12-07.md) | [all](reports/k8s-cve/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | Telemetry fix #3914, adk 2.16.0; no releases; CVE fixes uncut. | [2026-12-07](reports/kagent-updates/2026/2026-12-07.md) | [all](reports/kagent-updates/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | Docs regenerated; no code merged; stay on v1.8.1. | [2026-12-07](reports/agentgateway-updates/2026/2026-12-07.md) | [all](reports/agentgateway-updates/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | Quiet; #323 Cursor review cleared, awaiting approval. | [2026-12-07](reports/agentdesktop-updates/2026/2026-12-07.md) | [all](reports/agentdesktop-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | HEALTHY - CPU 0%, memory 39%, disk 0%. | [2026-12-07](reports/fortigate-health/2026/2026-12-07.md) | [all](reports/fortigate-health/) |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | No new door; only the unscored warm-up unlocked. | [2026-12-07](reports/advent-of-cve/2026/2026-12-07.md) | [all](reports/advent-of-cve/) |
| redteam-posture | MISSING | - | - | - |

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
| `advent-of-cve` | unscheduled extra | - | adventofcve.com door status |
| `_status` | `agent-summary-auditor` | daily 10:30 | this repo: did every report arrive today? |
| `_digest` + this README | `agent-summary-digest` | daily 10:45 | all of the above |

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.
