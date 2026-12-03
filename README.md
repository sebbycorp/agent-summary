# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-03

**Bottom line:** 8 reports listed, 7 arrived, 2 need action - top item is upgrading fw-maniak-hq to FortiOS **7.4.13**, which clears four PSIRT advisories (three CVSS >= 9.0); `redteam-posture` is missing again.

### Action needed
- **fortiguard-cve** - fw-maniak-hq (FGT80F) runs **FortiOS v7.4.11 build 2878**, inside `>=7.4.0 <=7.4.12` for FG-IR-26-268 (**CVE-2026-126254**, 9.6), FG-IR-26-267 (**CVE-2026-126253**, 9.3), FG-IR-26-273 (**CVE-2026-126259**, 9.0) and FG-IR-26-269 (**CVE-2026-126255**, 7.4) - **all fixed in 7.4.13**, so plan that upgrade. Interim: virtual patch FG-VD-61445.0day. (FMWP db 26.082). [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - Argo CD **v3.5.3 -> v3.5.4**: **CVE-2026-77459** (CRITICAL, AppProject restrictions bypassed by PreDelete/PostDelete hooks) + **CVE-2026-55797** (HIGH, repo-server command injection via a crafted SSH repo SOCKS5 URL). [Details](reports/k8s-cve/latest.md)
- **k8s-cve** - Flannel **v0.27.2 -> v0.28.2** for **CVE-2026-32241** (HIGH cross-node RCE); containerd **2.2.7 -> 2.2.10** via Talos for **CVE-2026-95839** (HIGH crash); CoreDNS **v1.12.3 -> >= 1.14.7** clears 12 advisories (10 HIGH, incl. TSIG bypass **CVE-2026-33190**). [Details](reports/k8s-cve/latest.md)

### Worth knowing
- **agentgateway-updates** - No release since **v1.8.1**; ~26 PRs merged, security fixes `main`-only: MCP path strictness [#4611](https://github.com/agentgateway/agentgateway/pull/4611), access-log injection quoting #4614, post-quantum TLS to backends #4670. [Details](reports/agentgateway-updates/latest.md)
- **kagent-updates** - UI gained harness + MCP-server details pages (#3712), controller waits for PostgreSQL before migrating (#3805); watch [#3860](https://github.com/kagent-dev/kagent/pull/3860), which fixes `no worker has room for the actor` on Substrate. No kagent/substrate release; **doc2vec v2.18.0/v2.18.1** shipped. [Details](reports/kagent-updates/latest.md)
- **agentdesktop-updates** - The agentgateway blocker is gone: **#287** merged (`main` at `768204b`) adds sign-in on a token-enrolled device (`agentdesktop sign-in`, `POST /v1/login`), giving Copilot CLI / Claude Code / Pi / OpenCode a gateway credential. Still **v0.7.0**; pin one build per demo fleet (identity/session format break). [Details](reports/agentdesktop-updates/latest.md)
- **fortigate-health** - HEALTHY: every counter far below the 80% threshold (CPU 0%, memory 39%, 1,195 IPv4 sessions); disk not observable (`not_available`). [Details](reports/fortigate-health/latest.md)
- **advent-of-cve** - No new door today; only the unscored warm-up Door 00 is unlocked, Door 02 not yet available. [Details](reports/advent-of-cve/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | 4 advisories hit FortiOS 7.4.11, three critical; all fixed in 7.4.13 | [2026-12-03](reports/fortiguard-cve/2026/2026-12-03.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | 1 CRITICAL + several HIGH; Argo CD, Flannel, containerd, CoreDNS need bumps | [2026-12-03](reports/k8s-cve/2026/2026-12-03.md) | [all](reports/k8s-cve/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | No release since v1.8.1; hardening and PQ TLS merged on main only | [2026-12-03](reports/agentgateway-updates/2026/2026-12-03.md) | [all](reports/agentgateway-updates/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | UI details pages, Postgres wait fix, doc2vec 2.18.1; watch #3860 | [2026-12-03](reports/kagent-updates/2026/2026-12-03.md) | [all](reports/kagent-updates/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | #287 unblocks sign-in on token-enrolled devices; main-only, still v0.7.0 | [2026-12-03](reports/agentdesktop-updates/2026/2026-12-03.md) | [all](reports/agentdesktop-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | HEALTHY - counters far below the 80% alert threshold; nothing to flag | [2026-12-03](reports/fortigate-health/2026/2026-12-03.md) | [all](reports/fortigate-health/) |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | No new door today; Door 00 published 12-02, Door 02 not unlocked | [2026-12-03](reports/advent-of-cve/2026/2026-12-03.md) | [all](reports/advent-of-cve/) |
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
| `advent-of-cve` | unscheduled extra | no slot | adventofcve.com doors, solved by the agent |
| `_status` | `agent-summary-auditor` | daily 10:30 | this repo: did every report arrive today? |
| `_digest` + this README | `agent-summary-digest` | daily 10:45 | all of the above |

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.
