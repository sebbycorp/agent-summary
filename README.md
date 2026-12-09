# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-09

**Bottom line:** 8 reports, 2 need action - patch fw-maniak-hq FortiOS **v7.4.11 → 7.4.13** (5 advisories, 3 CRITICAL at CVSS 9.0-9.6), on top of the cluster's CRITICAL Argo CD and local-path-provisioner upgrades; redteam-posture never arrived.

### Action needed
- **fortiguard-cve** - fw-maniak-hq (FortiGate 80F, FortiOS **v7.4.11 build 2878**) is in the `>=7.4.0 <=7.4.12` range of 5 advisories: CVE-2026-126254 (9.6, bgpd), CVE-2026-126253 (9.3, ospfd), CVE-2026-126259 (9.0, unauth HA command execution), CVE-2026-126255 (7.4, sshd), CVE-2026-106175. Fix: **FortiOS 7.4.13**; interim IPS virtual patch `FG-VD-61445.0day` (FMWP db **26.082**). [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - omni-viper (Kubernetes **v1.36.4**): Argo CD `v3.5.3` → **3.5.4** (CVE-2026-145491 CRITICAL AppProject bypass, CVE-2026-55797 repo-server injection); local-path-provisioner `v0.0.31` → **≥ 0.0.36** (CVE-2025-62878 CRITICAL); containerd `2.2.7` → **≥ 2.2.10** (CVE-2026-95839); CoreDNS `v1.12.3` → **≥ 1.14.7** (9 HIGH); flannel `v0.27.2` → **0.28.2** (CVE-2026-32241). [Details](reports/k8s-cve/latest.md)

### Worth knowing
- **agentgateway-updates** - the LLM IR landed: [4704](https://github.com/agentgateway/agentgateway/pull/4704) routes Chat Completions ⇄ Messages through one shared model, [4748](https://github.com/agentgateway/agentgateway/pull/4748) fixes the OTLP audit-log-loss bug - both `main`-only, stable still **v1.8.1**. [Details](reports/agentgateway-updates/latest.md)
- **kagent-updates** - **v1.1.0-alpha1** ships `kagent session upgrade` and MCP URL elicitations as A2A `auth-required`; the Go **1.27.5** fix for CVE-2026-97054 post-dates alpha1 and v1.0.x/v0.10.x are still uncut - rebuild scanned images at `cf13f1b`. [Details](reports/kagent-updates/latest.md)
- **agentdesktop-updates** - **v0.8.1** published today with [#323](https://github.com/agentdesktop-dev/agentdesktop/pull/323) (Cursor policy + fail-open telemetry hooks) and [#326](https://github.com/agentdesktop-dev/agentdesktop/pull/326) (no repeat gateway-OIDC tabs); bump image/chart tag `0.8.1` and demo the tag. [Details](reports/agentdesktop-updates/latest.md)
- **_status** - `redteam-posture` (07:00) has never published, missing 12-04 → 12-09; check its schedule history and repo write access, then re-run manually. [Details](reports/_status/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| redteam-posture | MISSING | - | - | - |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | ACTION NEEDED - FortiOS 7.4.11 hit by 5 in-range PSIRT advisories, 3 CRITICAL; fix is 7.4.13. | [2026-12-09](reports/fortiguard-cve/2026/2026-12-09.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | ACTION NEEDED - 1 CRITICAL + multiple HIGH across Argo CD, local-path-provisioner, containerd, CoreDNS, flannel. | [2026-12-09](reports/k8s-cve/2026/2026-12-09.md) | [all](reports/k8s-cve/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | 15 PRs merged 12-08 incl. Completions ⇄ Messages LLM IR and OTLP export controls; no release, v1.8.1. | [2026-12-09](reports/agentgateway-updates/2026/2026-12-09.md) | [all](reports/agentgateway-updates/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | v1.1.0-alpha1 brings `kagent session upgrade` and MCP URL elicitations; Go 1.27.5 CVE fix `main`-only. | [2026-12-09](reports/kagent-updates/2026/2026-12-09.md) | [all](reports/kagent-updates/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | v0.8.1 out today with Cursor policy hooks and the gateway-OIDC repeat-tab fix; demo the tag. | [2026-12-09](reports/agentdesktop-updates/2026/2026-12-09.md) | [all](reports/agentdesktop-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | HEALTHY - all counters well below the 80% threshold (CPU 0%, memory 33%, disk 0%). | [2026-12-09](reports/fortigate-health/2026/2026-12-09.md) | [all](reports/fortigate-health/) |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | No new door today - only the unscored warm-up unlocked; doors 1 and 2 closed/published. | [2026-12-09](reports/advent-of-cve/2026/2026-12-09.md) | [all](reports/advent-of-cve/) |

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
| `advent-of-cve` | (unscheduled extra) | - | adventofcve.com doors via `aoc_list_doors` |
| `_status` | `agent-summary-auditor` | daily 10:30 | this repo: did every report arrive today? |
| `_digest` + this README | `agent-summary-digest` | daily 10:45 | all of the above |

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.
