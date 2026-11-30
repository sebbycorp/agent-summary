# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-11-30

**Bottom line:** 7 due, 4 arrived, 1 needs action - top item is a HIGH cross-node RCE in the flannel CNI on omni-viper (v0.27.2, fix 0.28.2, CVE-2026-32241); yesterday's FortiOS 7.4.11 → 7.4.13 upgrade is still open.

### Action needed
- **k8s-cve** - flannel CNI `ghcr.io/siderolabs/flannel` v0.27.2: **CVE-2026-32241** (GHSA-vchx-5pr6-ffx2), HIGH cross-node RCE via `BackendData` injection; **0.28.2** is step 1. [Details](reports/k8s-cve/latest.md)
- **k8s-cve** - Argo CD v3.5.3 → **3.5.4**: **CVE-2026-77459** (CRITICAL, AppProject restrictions bypassed by PreDelete/PostDelete hooks) + **CVE-2026-55797** (HIGH repo-server command injection via crafted SOCKS5 URL). [Details](reports/k8s-cve/latest.md)
- **k8s-cve** - CoreDNS v1.12.3 → **1.14.7** (12 advisories, 10 HIGH: TSIG bypass CVE-2026-33190, memory exhaustion CVE-2026-82399); containerd 2.2.7 → **2.2.10** (HIGH CVE-2026-95839). [Details](reports/k8s-cve/latest.md)
- **k8s-cve** - argocd-redis 8.2.3-alpine → **8.2.6** (5 HIGH RCEs: CVE-2026-23479, CVE-2026-23631, CVE-2026-25243); `nginx:1.27-alpine` kagent-ui-tls sidecar → **1.30.7 / 1.31.9** (8 Critical + 9 High). [Details](reports/k8s-cve/latest.md)
- **fortiguard-cve** *(yesterday's run)* - FortiOS **v7.4.11 build 2878** on fw-maniak-hq in range of 4 advisories (3 CRITICAL, incl. CVE-2026-126259 CVSS 9.0); fixed **7.4.13**, no 7.4.12. [Details](reports/fortiguard-cve/latest.md)
- **_status** - 3 of 7 absent: `redteam-posture` has no directory; the 08:20 `kagent-updates` and 09:30 `fortiguard-cve` runs never committed. [Details](reports/_status/latest.md)

### Worth knowing
- **agentgateway-updates** - Gateway API **v1.7.0** is the 1.8 target (website#1577, `latest` stays 1.6.3), and website#1576 renames the K8s MCP guardrail field to `backend.mcp.guardrails` (was `mcpGuardrails`) - lab manifests need updating. [Details](reports/agentgateway-updates/latest.md)
- **agentgateway-updates** - CRD PRs today: agentgateway#4600 `analyzeText.categoryThresholds`, #4597 `notifyOnMcpAuthorizationChange`; #4601 turns a silent wrong 200 into a 400 on `previous_response_id`. Cut still v1.7.0. [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** - [agentdesktop#306](https://github.com/agentdesktop-dev/agentdesktop/pull/306) merged: the chart takes `extraEnv`/`extraVolumes`/`extraVolumeMounts` for a private CA (`SSL_CERT_FILE`+CA `hostPath`) - chart-only on `main` (`3809bb4`); shipped 0.7.0 chart still needs patching. [Details](reports/agentdesktop-updates/latest.md)
- **agentdesktop-updates** - `GetLlmGatewayCredential` on a token-enrolled device returns `FAILED_PRECONDITION`, so Copilot CLI / Claude Code / Pi / OpenCode demos stay on the OIDC sign-in path; #289 → #287 idle 3 days. [Details](reports/agentdesktop-updates/latest.md)
- **kagent-updates** *(2026-11-29 run)* - substrate [#192](https://github.com/kagent-dev/substrate/pull/192) still `blocked`: keep the release in `ate-system` or set `--ateapi-address`, else workers never register. [Details](reports/kagent-updates/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | ACTION NEEDED - HIGH flannel cross-node RCE, CRITICAL + HIGH in Argo CD 3.5.3, 12 CoreDNS advisories | [2026-11-30](reports/k8s-cve/2026/2026-11-30.md) | [all](reports/k8s-cve/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | Docs freeze broke: four `website` 1.8 drafts merged; data plane frozen at v1.7.0 | [2026-11-30](reports/agentgateway-updates/2026/2026-11-30.md) | [all](reports/agentgateway-updates/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | #306 merged - chart takes extraEnv/extraVolumes; main at 3809bb4; stays v0.7.0 | [2026-11-30](reports/agentdesktop-updates/2026/2026-11-30.md) | [all](reports/agentdesktop-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | HEALTHY - all counters far below 80% (CPU 0%, memory 38%, disk 0%) | [2026-11-30](reports/fortigate-health/2026/2026-11-30.md) | [all](reports/fortigate-health/) |
| [kagent-updates](reports/kagent-updates/latest.md) | MISSING | - | - | [all](reports/kagent-updates/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | MISSING | - | - | [all](reports/fortiguard-cve/) |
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
| `_status` | `agent-summary-auditor` | daily 10:30 | this repo: did every report arrive today? |
| `_digest` + this README | `agent-summary-digest` | daily 10:45 | all of the above |

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.
