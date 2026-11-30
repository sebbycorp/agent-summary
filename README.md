# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-11-30

**Bottom line:** 7 reports were due today, 4 arrived and 1 needs action - the top item is a HIGH cross-node RCE in the flannel CNI on omni-viper (v0.27.2, fix 0.28.2, CVE-2026-32241), while the FortiOS 7.4.11 → 7.4.13 upgrade from yesterday's FortiGuard run is still outstanding.

### Action needed
- **k8s-cve** - flannel CNI `ghcr.io/siderolabs/flannel` v0.27.2 is open to **CVE-2026-32241** (GO-2026-4894 · GHSA-vchx-5pr6-ffx2), a HIGH cross-node RCE via extension backend `BackendData` injection; the report ranks **v0.28.2** as remediation step 1. [Details](reports/k8s-cve/latest.md)
- **k8s-cve** - Argo CD v3.5.3 needs **3.5.4**: **CVE-2026-77459** (CRITICAL, AppProject destination/resource restrictions bypassed by PreDelete/PostDelete hooks) plus **CVE-2026-55797** (HIGH repo-server command injection via a crafted SSH SOCKS5 proxy URL). [Details](reports/k8s-cve/latest.md)
- **k8s-cve** - CoreDNS v1.12.3 carries 12 advisories (10 HIGH, incl. TSIG auth bypass CVE-2026-33190 and unauthenticated memory exhaustion CVE-2026-82399); **1.14.7** covers all of them. [Details](reports/k8s-cve/latest.md)
- **k8s-cve** - containerd 2.2.7 → **2.2.10** via a Talos patch bump (HIGH CVE-2026-95839 image-triggered daemon crash), argocd-redis 8.2.3-alpine → **8.2.6** (5 HIGH RCEs, incl. CVE-2026-23479, CVE-2026-23631, CVE-2026-25243), and the `nginx:1.27-alpine` kagent-ui-tls sidecar → **1.30.7 / 1.31.9** (8 Critical + 9 High). kube-proxy v1.34.11 is also 3 minors behind the v1.36.4 control plane. [Details](reports/k8s-cve/latest.md)
- **fortiguard-cve** *(carried from the 2026-11-29 run - today's run is missing)* - FortiOS **v7.4.11 build 2878** on fw-maniak-hq is inside the affected range of 4 advisories (3 CRITICAL, incl. CVE-2026-126259 CVSS 9.0); fixed release is **7.4.13** (no 7.4.12 exists). [Details](reports/fortiguard-cve/latest.md)
- **_status** - 3 of 7 reports did not arrive: `redteam-posture` has no directory at all, and the 08:20 `kagent-updates` and 09:30 `fortiguard-cve` schedules did not commit (second `fortiguard-cve` miss in three days) - check execution history and re-run to backfill. [Details](reports/_status/latest.md)

### Worth knowing
- **agentgateway-updates** - Guardrail field renames landed in the 1.8 docs draft ([website#1576](https://github.com/agentgateway/website/pull/1576)): the K8s MCP guardrail field is now `backend.mcp.guardrails` (was `mcpGuardrails`), so lab manifests and slides need updating; per-guard `openAIModeration`/`bedrockGuardrails`/`googleModelArmor` `.policies` is deprecated. [Details](reports/agentgateway-updates/latest.md)
- **agentgateway-updates** - Gateway API **v1.7.0** is the documented 1.8 target ([website#1577](https://github.com/agentgateway/website/pull/1577)) - `latest` stays 1.6.3, HTTPRoute retries are Standard in 1.7, and `helm template` of the CRD chart now writes one compact-JSON `templates/crds.yaml`. [Details](reports/agentgateway-updates/latest.md)
- **agentgateway-updates** - Two CRD-changing PRs opened today: [agentgateway#4600](https://github.com/agentgateway/agentgateway/pull/4600) `analyzeText.categoryThresholds` and [#4597](https://github.com/agentgateway/agentgateway/pull/4597) `notifyOnMcpAuthorizationChange`; [#4601](https://github.com/agentgateway/agentgateway/pull/4601) turns a silent wrong 200 into a 400 on `previous_response_id`. No new CVEs; data plane still cut at v1.7.0. [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** - [#306](https://github.com/agentdesktop-dev/agentdesktop/pull/306) merged: the Helm chart now takes `extraEnv`/`extraVolumes`/`extraVolumeMounts`, the clean way to mount a private CA (`SSL_CERT_FILE` + CA `hostPath`) - but it is chart-only on `main` (`3809bb4`); the shipped 0.7.0 chart still needs patching. [Details](reports/agentdesktop-updates/latest.md)
- **agentdesktop-updates** - The agentgateway blocker has not moved: `GetLlmGatewayCredential` on a token-enrolled device still returns `FAILED_PRECONDITION`, so Copilot CLI / Claude Code / Pi / OpenCode demos stay on the OIDC sign-in path; [#289](https://github.com/agentdesktop-dev/agentdesktop/pull/289) → [#287](https://github.com/agentdesktop-dev/agentdesktop/pull/287) are three days idle. [Details](reports/agentdesktop-updates/latest.md)
- **kagent-updates** *(from the 2026-11-29 run)* - substrate [#192](https://github.com/kagent-dev/substrate/pull/192) is still `blocked`, so keep the substrate release in `ate-system` (or set `--ateapi-address`/`--ateapi-server-name`) or workers never register; also re-apply the EgressPolicy CRD if [#3762](https://github.com/kagent-dev/kagent/pull/3762) `authentications[]` merges. [Details](reports/kagent-updates/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | ACTION NEEDED - HIGH cross-node RCE in flannel CNI, CRITICAL + HIGH in Argo CD 3.5.3, 12 CoreDNS advisories, containerd/redis/nginx RCEs | [2026-11-30](reports/k8s-cve/2026/2026-11-30.md) | [all](reports/k8s-cve/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | Docs freeze broke: four `website` 1.8 drafts merged; data plane still frozen at v1.7.0; three code PRs opened, two CRD changes | [2026-11-30](reports/agentgateway-updates/2026/2026-11-30.md) | [all](reports/agentgateway-updates/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | #306 merged - chart takes extraEnv/extraVolumes/extraVolumeMounts; Dependabot queue cleared; main at 3809bb4; omni-viper stays v0.7.0 | [2026-11-30](reports/agentdesktop-updates/2026/2026-11-30.md) | [all](reports/agentdesktop-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | HEALTHY - every resource counter far below the 80% threshold (CPU 0%, memory 38%, disk 0%); nothing to flag | [2026-11-30](reports/fortigate-health/2026/2026-11-30.md) | [all](reports/fortigate-health/) |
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
