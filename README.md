# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-06

**Bottom line:** 8 reports tracked, 7 arrived today, 2 need action; top item is three CRITICAL FortiGate PSIRT advisories covering our running FortiOS v7.4.11, all closed by 7.4.13.

### Action needed
- **fortiguard-cve** - Four PSIRT advisories cover FortiOS >=7.4.0 <=7.4.12, our v7.4.11 - three CRITICAL (FG-IR-26-273 / CVE-2026-126259 HA FGSP, FG-IR-26-267 / CVE-2026-126253 ospfd, FG-IR-26-268 / CVE-2026-126254 bgpd) plus HIGH FG-IR-26-269 / CVE-2026-126255 sshd. Upgrade to 7.4.13 next window; IPS/FW package 26.082+ gives virtual patch FG-VD-61445.0day meanwhile. [Details](reports/fortiguard-cve/latest.md)
- **fortiguard-cve** - Also patch the FortiManager for FG-IR-26-225 (CVE-2026-126180) / FG-IR-26-275 (CVE-2026-126261) - both escalate privileges on this FortiGate; FG-IR-26-182 (LOW) has no fixed 7.4 release yet. [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - Argo CD v3.5.3: CRITICAL AppProject restriction bypass (CVE-2026-145491 / CVE-2026-77459) and a HIGH repo-server command injection - bump to >= v3.5.4. [Details](reports/k8s-cve/latest.md)
- **k8s-cve** - `kube-system`: CoreDNS 1.12.3 is 13 HIGH advisories behind (>= 1.14.7), Flannel 0.27.2 has HIGH cross-node RCE CVE-2026-32241 (>= 0.28.2), Talos 1.13.10 one LOW. [Details](reports/k8s-cve/latest.md)

### Worth knowing
- **kagent-updates** - **v0.10.8 still uncut** with the 9 OpenSSL CVEs + GHSA-xh24-9qpg-8w28 (fix at `f8c8874`); substrate #192 still the namespace blocker. [Details](reports/kagent-updates/latest.md)
- **kagent-updates** - PR #3894: orphaned remote A2A sub-agent runs (>8000 s burn after cancel); #3654/#3653 in review. [Details](reports/kagent-updates/latest.md)
- **agentgateway-updates** - In review: #4721 per-connection worker SPIFFE SAN checks (kills TLS resumption, partitions pools) and #4723, stopping stateless-MCP fan-out of `notifications/initialized`. Stay on v1.8.1. [Details](reports/agentgateway-updates/latest.md)
- **agentgateway-updates** - Docs debt: CRD/API reference refresh #1701 open while CRD fields changed - install the current CRD first. [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** - PR #323 (Cursor policy + hooks) blocks a 350-device macOS fleet; reviewer promised 12-04. Do not demo Cursor via agentgateway off this PR. [Details](reports/agentdesktop-updates/latest.md)
- **agentdesktop-updates** - Un-smoke-tested since v0.8.0: `notify` 8.2.2 -> 9.0.0 in #309 changed watch/debounce semantics - re-verify harness discovery. [Details](reports/agentdesktop-updates/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | Four PSIRT advisories hit FortiOS v7.4.11, three CRITICAL; upgrade to 7.4.13. | [2026-12-06](reports/fortiguard-cve/2026/2026-12-06.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | Argo CD 3.5.3 CRITICAL bypass; CoreDNS, Flannel HIGH behind. | [2026-12-06](reports/k8s-cve/2026/2026-12-06.md) | [all](reports/k8s-cve/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | Quiet; no merges or releases; v0.10.8 CVE fix uncut. | [2026-12-06](reports/kagent-updates/2026/2026-12-06.md) | [all](reports/kagent-updates/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | Quiet weekend; no releases, one merged PR org-wide. | [2026-12-06](reports/agentgateway-updates/2026/2026-12-06.md) | [all](reports/agentgateway-updates/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | Quiet; no merges since 12-03; #323 Cursor blocks a fleet. | [2026-12-06](reports/agentdesktop-updates/2026/2026-12-06.md) | [all](reports/agentdesktop-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | HEALTHY - all metrics under the 80% threshold. | [2026-12-06](reports/fortigate-health/2026/2026-12-06.md) | [all](reports/fortigate-health/) |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | No new door; only the warm-up unlocked. | [2026-12-06](reports/advent-of-cve/2026/2026-12-06.md) | [all](reports/advent-of-cve/) |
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
| `advent-of-cve` | unscheduled extra | – | adventofcve.com door status |
| `_status` | `agent-summary-auditor` | daily 10:30 | this repo: did every report arrive today? |
| `_digest` + this README | `agent-summary-digest` | daily 10:45 | all of the above |

Layout: `reports/<report>/latest.md` is newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.
