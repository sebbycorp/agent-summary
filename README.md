# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-11-28

**Bottom line:** 7 scheduled reports - 5 landed, 2 missing, 2 need action; the top item is still upgrading fw-maniak-hq from FortiOS **v7.4.11** to **7.4.13**, the only fix for four advisories up to CVSS 9.6.

### Action needed
- **fortiguard-cve** *(`latest.md` is the 11-27 run; today's 09:30 run never published)* - FortiOS **v7.4.11 (build 2878)** is inside the affected range `>=7.4.0 <=7.4.12` of 4 PSIRT advisories fixed only in **FortiOS 7.4.13**: CVE-2026-126254 (9.6, bgpd), CVE-2026-126253 (9.3, ospfd auth bypass), CVE-2026-126259 (9.0, unauthenticated HA command execution), CVE-2026-126255 (7.4, sshd path traversal). Interim: HA `password`/`encryption`/`authentication` + `psksecret`, restrict admin SSH/HTTPS, FMWP virtual patch "FG-VD-61445.0day." (db 26.082). [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - Argo CD **v3.5.3 -> v3.5.4**: CRITICAL CVE-2026-77459 (AppProject restrictions bypassed via PreDelete/PostDelete hooks) plus HIGH CVE-2026-55797 repo-server command injection - repo-server is reachable from Git data. Also flannel **v0.27.2 -> >=0.28.2** (CVE-2026-32241 cross-node RCE), CoreDNS **v1.12.3 -> >=1.14.7** (10 HIGH). [Details](reports/k8s-cve/latest.md)
- **_status** - `redteam-posture` is absent a **ninth consecutive day** (no `reports/redteam-posture/` directory - check its 07:00 history and repo write access) and `fortiguard-cve` never ran today, leaving the FortiOS gap unchecked - re-run `fortigate-cve-watch`. Delete stray `reports/kagent-updates/2026-11-27.md`. [Audit](reports/_status/latest.md)

### Worth knowing
- **kagent-updates** - Idle upstream since 11-27, but 10 new PRs in 36h; substrate **#192** is still `blocked`, so the non-`ate-system` installer bug stays live - keep the release in `ate-system`. [Details](reports/kagent-updates/latest.md)
- **agentgateway-updates** - Zero merges for a third day, no release (v1.7.0), but 4 new PRs, all LLM-billing/auth: Realtime usage accounting (#4589), LiteLLM Vertex credential import (#4590), per-model tokenizers (#4586), docs fixes (#1625). [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** - Nothing to upgrade (v0.7.0, `main` at `2b5a7e5`); the agentgateway unblock is only reviewer time on **#289** (rebase-clean) then **#287**. Until they merge keep demos on an OIDC-signed-in device; token-enrolled VMs re-enrol once after #289. [Details](reports/agentdesktop-updates/latest.md)
- **k8s-cve** - OSV cannot see the private platform images (`substrate-enterprise/*`, `kagent-enterprise-controller`, `solo-enterprise/*`) - ask those vendors for their SBOM/advisory feed. [Details](reports/k8s-cve/latest.md)
- **fortigate-health** - HEALTHY: CPU 0% (20% 24h peak), memory 39%, 1,034 IPv4 sessions - nothing near 80%; 0% disk is expected on the 80F (logs go to FortiCloud). [Details](reports/fortigate-health/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [redteam-posture](https://github.com/sebbycorp/agent-summary/tree/main/reports) | MISSING | - | - | - |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | Zero merges again, no release (v1.7.0); 4 new LLM-billing/auth PRs. | [2026-11-28](reports/agentgateway-updates/2026/2026-11-28.md) | [all](reports/agentgateway-updates/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | Idle upstream since 11-27, 10 new PRs in 36h; substrate #192 blocked, installer bug live. | [2026-11-28](reports/kagent-updates/2026/2026-11-28.md) | [all](reports/kagent-updates/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | No merged PRs or release; gateway-credential unblock awaits #289 then #287. | [2026-11-28](reports/agentdesktop-updates/2026/2026-11-28.md) | [all](reports/agentdesktop-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | HEALTHY - every counter far below the 80% threshold; nothing above 40% in 24h. | [2026-11-28](reports/fortigate-health/2026/2026-11-28.md) | [all](reports/fortigate-health/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | Argo CD 3.5.3 (CRITICAL + HIGH), flannel 0.27.2 (HIGH RCE), CoreDNS 1.12.3 all have fixes. | [2026-11-28](reports/k8s-cve/2026/2026-11-28.md) | [all](reports/k8s-cve/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | MISSING | - | - | [all](reports/fortiguard-cve/) |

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

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.
