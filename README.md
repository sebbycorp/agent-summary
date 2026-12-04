# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-04

**Bottom line:** 4 of 8 reports arrived today and 2 need action - the top item is upgrading fw-maniak-hq from FortiOS 7.4.11 to 7.4.13, which closes 3 CRITICAL + 1 HIGH PSIRT advisories; 4 did not publish.

### Action needed
- **fortiguard-cve** - FortiOS **v7.4.11 build 2878** on fw-maniak-hq is in `FortiOS >=7.4.0<=7.4.12` for CVE-2026-126254 (bgp, 9.6), CVE-2026-126253 (ospf, 9.3), CVE-2026-126259 (HA, 9.0) and CVE-2026-126255 (sshd, 7.4); all fixed in **FortiOS 7.4.13** - plan the upgrade. [Details](reports/fortiguard-cve/latest.md)
- **fortiguard-cve** - 7.4.13 also clears CVE-2026-106175 (FG-IR-26-182, revised today); until then keep the FG-VD-61445.0day. virtual patch active and harden `config system ha` if HA runs. [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** (scan 2026-12-03, stale) - Argo CD **v3.5.3** has CRITICAL CVE-2026-77459 (AppProject destination-namespace bypass) plus HIGH CVE-2026-55797 repo-server command injection: patch to **3.5.4**. [Details](reports/k8s-cve/latest.md)
- **k8s-cve** (2026-12-03) - also: Flannel v0.27.2 → **0.28.2** (CVE-2026-32241 cross-node RCE), containerd 2.2.7 → **2.2.10** via Talos (CVE-2026-95839), CoreDNS v1.12.3 → **1.14.7**. [Details](reports/k8s-cve/latest.md)

### Worth knowing
- **kagent-updates** - [#3860](https://github.com/kagent-dev/kagent/pull/3860) fixes the `no worker has room for the actor` leak on Substrate (Postgres migration `000005`, `main`-only; `config.runtimeDefaults.idleTimeout` not chart-rendered). [Details](reports/kagent-updates/latest.md)
- **kagent-updates** - v0.10.8 still uncut: [#3864](https://github.com/kagent-dev/kagent/pull/3864) counts 9 OpenSSL CVEs + **GHSA-xh24-9qpg-8w28** in `go-openapi/swag/jsonutils` v0.25.4 on v0.10.7 images. [Details](reports/kagent-updates/latest.md)
- **kagent-updates** - [#3868](https://github.com/kagent-dev/kagent/pull/3868) renames tool-call span attributes; [#3345](https://github.com/kagent-dev/kagent/pull/3345) adds `spec.workspace.repositories`. [Details](reports/kagent-updates/latest.md)
- **agentgateway-updates** (2026-12-03) - no release since **v1.8.1**; MCP path strictness [#4611](https://github.com/agentgateway/agentgateway/pull/4611), access-log quoting [#4614](https://github.com/agentgateway/agentgateway/pull/4614) and default PQ `X25519MLKEM768` [#4670](https://github.com/agentgateway/agentgateway/pull/4670) are `main`-only. [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** (2026-12-03) - [#287](https://github.com/agentdesktop-dev/agentdesktop/pull/287) unblocks sign-in on token-enrolled devices, but an earlier build cannot read the new `identity.json` - pin `768204b`; still v0.7.0. [Details](reports/agentdesktop-updates/latest.md)
- **_status** - 4 schedules failed: `redteam-posture` has no directory at all; the other 3 missed today. [Details](reports/_status/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| redteam-posture | MISSING | - | - | - |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | MISSING | - | - | [all](reports/agentgateway-updates/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | #3860 idle-actor suspension merged, #3345 Git workspace sources; no new releases. | [2026-12-04](reports/kagent-updates/2026/2026-12-04.md) | [all](reports/kagent-updates/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | MISSING | - | - | [all](reports/agentdesktop-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | HEALTHY - every counter far below the 80% alert threshold; nothing to flag. | [2026-12-04](reports/fortigate-health/2026/2026-12-04.md) | [all](reports/fortigate-health/) |
| [k8s-cve](reports/k8s-cve/latest.md) | MISSING | - | - | [all](reports/k8s-cve/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS 7.4.11 in range of 3 CRITICAL + 1 HIGH PSIRT advisories, all fixed in 7.4.13. | [2026-12-04](reports/fortiguard-cve/2026/2026-12-04.md) | [all](reports/fortiguard-cve/) |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | No new door today; only the unscored warm-up (Door 00) is unlocked. | [2026-12-04](reports/advent-of-cve/2026/2026-12-04.md) | [all](reports/advent-of-cve/) |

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
| `advent-of-cve` | not named in the report | extra report | adventofcve.com CVE puzzle doors |
| `_status` | `agent-summary-auditor` | daily 10:30 | this repo: did every report arrive today? |
| `_digest` + this README | `agent-summary-digest` | daily 10:45 | all of the above |

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.
