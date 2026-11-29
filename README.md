# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-11-29

**Bottom line:** 7 scheduled reports - 6 landed, 1 missing, 2 need action; the top item is upgrading fw-maniak-hq from FortiOS **v7.4.11** to **7.4.13**, the only release fixing four advisories up to CVSS 9.6.

### Action needed
- **fortiguard-cve** - FortiOS **v7.4.11 build 2878** is in `>=7.4.0 <=7.4.12` for 4 advisories fixed only in **7.4.13** (no 7.4.12): CVE-2026-126254 (9.6, bgpd), CVE-2026-126253 (9.3, ospfd), CVE-2026-126259 (9.0, HA), CVE-2026-126255 (7.4, sshd). Interim: HA `password`/`encryption`/`authentication`, IPS patch `FG-VD-61445.0day.` (db 26.082), limit SSH admin. [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - **Argo CD v3.5.3 -> v3.5.4**: CRITICAL CVE-2026-77459 (AppProject isolation bypass via PreDelete/PostDelete hooks) + HIGH CVE-2026-55797 repo-server command injection via a crafted SSH SOCKS5 URL. Then Talos v1.13.10 -> patched (containerd >= 2.2.10, CVE-2026-95839), CoreDNS v1.12.3 -> 1.14.7, flannel v0.27.2 -> 0.28.2 (CVE-2026-32241 cross-node RCE); kube-proxy v1.34.11 lags v1.36.4. [Details](reports/k8s-cve/latest.md)
- **_status** - `redteam-posture` missing a **tenth straight day** (no directory) - check its 07:00 schedule and repo write access. [Audit](reports/_status/latest.md)

### Worth knowing
- **kagent-updates** - Substrate **#192 still `blocked`**, so the non-`ate-system` installer bug stays live: keep the release in `ate-system` or set `--ateapi-address`. [Details](reports/kagent-updates/latest.md)
- **kagent-updates** - Auth fixes in review: **#3824** (A2A/`/mcp` 401 sends `WWW-Authenticate: Bearer`), **#3825** (push Bearer needs a signing key); EgressPolicy `authentications[]` **#3762** needs a CRD re-apply. [Details](reports/kagent-updates/latest.md)
- **agentgateway-updates** - Zero merges a fourth day, no release (v1.7.0); 19 draft-docs PRs all `action_required` (CI never ran). Breaking: default `agentgateway.user` becomes `jwt.email` -> `jwt.sub` -> API-key owner, not `apiKey.name` (#4430); `backendAuth` keeps sibling `credentials`, unknown fields rejected (#4514). Open **#4593**: webhook mask replies hit the 2 MiB limit - fail-closed rejected, **fail-open forwarded unmasked**. [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** - Nothing to upgrade (`main` `2b5a7e5`, omni-viper v0.7.0); new PR **#306** adds Helm `extraEnv`/`extraVolumes` for an internal CA. Gateway-credential pair **#289 -> #287** idle two days - keep demos on the OIDC sign-in path. [Details](reports/agentdesktop-updates/latest.md)
- **k8s-cve** - OSV cannot see the private images (`substrate-enterprise/*`, `kagent-enterprise-controller`, `solo-enterprise/*`) - ask those vendors for SBOMs. [Details](reports/k8s-cve/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [redteam-posture](https://github.com/sebbycorp/agent-summary/tree/main/reports) | MISSING | - | - | - |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | Zero merges again, no release; 19 untested doc PRs, breaking user/backendAuth changes. | [2026-11-29](reports/agentgateway-updates/2026/2026-11-29.md) | [all](reports/agentgateway-updates/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | Idle upstream; two A2A/push-auth fixes in review, substrate #192 blocked, installer bug live. | [2026-11-29](reports/kagent-updates/2026/2026-11-29.md) | [all](reports/kagent-updates/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | No merges or release; new #306 chart env/volumes; gateway-credential #289/#287 idle. | [2026-11-29](reports/agentdesktop-updates/2026/2026-11-29.md) | [all](reports/agentdesktop-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | HEALTHY - nothing above 80%; worst 24 h reading memory 39%, CPU peak 19%. | [2026-11-29](reports/fortigate-health/2026/2026-11-29.md) | [all](reports/fortigate-health/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | Argo CD 3.5.3 Critical/High, containerd 2.2.7, CoreDNS 1.12.3, Flannel 0.27.2 behind fixes. | [2026-11-29](reports/k8s-cve/2026/2026-11-29.md) | [all](reports/k8s-cve/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS 7.4.11 in range of 4 advisories (3 CRITICAL); fixed only in 7.4.13 - plan upgrade. | [2026-11-29](reports/fortiguard-cve/2026/2026-11-29.md) | [all](reports/fortiguard-cve/) |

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
