# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-01

**Bottom line:** 6 of 7 reports arrived, 2 need action - top item is FortiOS **v7.4.11 -> 7.4.13** on fw-maniak-hq, which alone clears four advisories, three CRITICAL (CVSS up to 9.6).

### Action needed
- **fortiguard-cve** - FortiOS **v7.4.11 build 2878** on fw-maniak-hq is inside `>=7.4.0|<=7.4.12` for FG-IR-26-268 (**CVE-2026-126254**, 9.6), FG-IR-26-267 (**CVE-2026-126253**, 9.3), FG-IR-26-273 (**CVE-2026-126259**, 9.0) and FG-IR-26-269 (**CVE-2026-126255**, 7.4); **FortiOS 7.4.13** fixes all four - there is no fixed 7.4.12. Interim: HA `set encryption enable`/`set authentication enable` + IPS virtual patch `FG-VD-61445.0day.` (FMWP 26.082). [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - Argo CD `quay.io/argoproj/argocd:v3.5.3 -> v3.5.4`: **CVE-2026-77459** (CRITICAL, AppProject restrictions bypassed via PreDelete/PostDelete hooks) + **CVE-2026-55797** (HIGH, repo-server command injection via a crafted SSH SOCKS5 URL). [Details](reports/k8s-cve/latest.md)
- **k8s-cve** - Replace `nginx:1.27-alpine` on `kagent-ui-tls` (8 Critical + 9 High, e.g. CVE-2026-123007, CVE-2026-123633, CVE-2026-121810) with **1.30.x / 1.31.x**; argocd-redis `redis:8.2.3-alpine -> 8.2.6-alpine` (CVE-2026-23631, CVE-2026-23479, CVE-2026-25243). [Details](reports/k8s-cve/latest.md)
- **k8s-cve** - CoreDNS **v1.12.3 -> 1.14.7** (min 1.12.4, CVE-2025-58063), **kube-proxy v1.34.11 -> v1.36.4**, Talos **v1.13.10 -> 1.14.x** (CVE-2026-77564), Flannel 0.28.2 (CVE-2026-32241). [Details](reports/k8s-cve/latest.md)

### Worth knowing
- **agentgateway-updates** - **v1.8.0** shipped 12-01 00:01Z (Bedrock native endpoints, MCP Skills, compression, 5 advisories fixed) with **4 breaking changes** - Bedrock IAM needs `bedrock:InvokeModel[WithResponseStream]` (revert: `AGENTGATEWAY_BEDROCK_RUNTIME_CONVERSE=true`), `agentgateway.user` prefers `jwt.email`; `website` has no v1.8.0 tag, so `latest` docs still describe 1.7. [Details](reports/agentgateway-updates/latest.md)
- **agentgateway-updates** - Webhook guardrail **fail-open hole closed** ([#4593](https://github.com/agentgateway/agentgateway/pull/4593)): `failOpen` had forwarded unmasked content; fix is `main`-only (`:latest-dev`). [Details](reports/agentgateway-updates/latest.md)
- **kagent-updates** - 22 PRs merged 11-30/12-01 (optional UI #3527, IPv6 Services #3678/#3839, glibc fix #3838) but **zero releases**; substrate [#192](https://github.com/kagent-dev/substrate/pull/192) is still `blocked`, keeping the non-`ate-system` installer bug live on omni-viper. [Details](reports/kagent-updates/latest.md)
- **agentdesktop-updates** - #289 merged (revoked token -> `PERMISSION_DENIED`, device keeps its identity), #259 shipped fail-closed `allowedGatewayOrigins`; [#287](https://github.com/agentdesktop-dev/agentdesktop/pull/287) rebased onto `main` at `762b116`. Still v0.7.0 - all `main`-only. [Details](reports/agentdesktop-updates/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | ACTION NEEDED - FortiOS 7.4.11 in range of 4 advisories, 3 CRITICAL; fix is 7.4.13 | [2026-12-01](reports/fortiguard-cve/2026/2026-12-01.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | ACTION NEEDED - unpatched CRITICAL in Argo CD 3.5.3; HIGH/CRITICAL in redis, nginx, CoreDNS | [2026-12-01](reports/k8s-cve/2026/2026-12-01.md) | [all](reports/k8s-cve/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | v1.8.0 shipped: 5 advisories fixed, 4 breaking changes | [2026-12-01](reports/agentgateway-updates/2026/2026-12-01.md) | [all](reports/agentgateway-updates/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | 22 PRs merged, no releases; substrate #192 still blocked | [2026-12-01](reports/kagent-updates/2026/2026-12-01.md) | [all](reports/kagent-updates/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | #289, #259 merged; #287 rebased; no release, still v0.7.0 | [2026-12-01](reports/agentdesktop-updates/2026/2026-12-01.md) | [all](reports/agentdesktop-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | HEALTHY - no counter at or above 80% (CPU 0%, mem 38%) | [2026-12-01](reports/fortigate-health/2026/2026-12-01.md) | [all](reports/fortigate-health/) |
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
