# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-05

**Bottom line:** 7 of 8 reports arrived and 3 need action - top item is the CRITICAL Argo CD bypass CVE-2026-77459 on omni-viper (v3.5.3 -> 3.5.4); `redteam-posture` is missing again.

### Action needed
- **k8s-cve** - CRITICAL **CVE-2026-77459** (GHSA-fmxq-cgp8-87wp): Argo CD **v3.5.3** lets PreDelete/PostDelete hooks bypass AppProject destination-namespace restrictions; same bump fixes HIGH CVE-2026-55797 repo-server command injection. Fix: **3.5.4**. [Details](reports/k8s-cve/latest.md)
- **k8s-cve** - kube-flannel **v0.27.2 -> 0.28.2** (CVE-2026-32241 cross-node RCE) and CoreDNS **v1.12.3 -> 1.14.7** (10 HIGH auth-bypass CVEs); kube-proxy v1.34.11 vs control plane v1.36.4. [Details](reports/k8s-cve/latest.md)
- **fortiguard-cve** - FortiOS **v7.4.11 build 2878** on fw-maniak-hq is in `>=7.4.0|<=7.4.12` for CVE-2026-126254 (bgp, 9.6), CVE-2026-126253 (ospf, 9.3), CVE-2026-126259 (HA, 9.0), CVE-2026-126255 (sshd, 7.4): **upgrade to FortiOS 7.4.13**. [Details](reports/fortiguard-cve/latest.md)
- **fortiguard-cve** - FG-IR-26-182 / **CVE-2026-106175** (`newcli` DoS, revised 12-04) hits all FortiOS 7.4 ("migrate to a fixed release" only); if FortiGate-managed, FortiManager needs >= 7.4.12 (FG-IR-26-225). [Details](reports/fortiguard-cve/latest.md)
- **agentdesktop-updates** - **v0.8.0** ships the sign-in fix [#287], audit logging [#239], OTel metrics [#180]: move omni-viper to **v0.8.0 + chart 0.8.0 as one pair** (new `identity.json` unreadable by <=0.7.0). [Details](reports/agentdesktop-updates/latest.md)

### Worth knowing
- **kagent-updates** - substrate **v1.1.0-alpha2** (12-04) and kagent [#3888](https://github.com/kagent-dev/kagent/pull/3888) bumps onto it - test with a post-#3860 controller, not alpha1; microVM virtiofsd resume crash confirmed (#3881), substrate #192 still open, so stay in `ate-system`. [Details](reports/kagent-updates/latest.md)
- **kagent-updates** - 0.10.x CVE fix merged ([#3864](https://github.com/kagent-dev/kagent/pull/3864): 9 OpenSSL CVEs + GHSA-xh24-9qpg-8w28) but **v0.10.8 uncut** - rebuild from `f8c8874`. [Details](reports/kagent-updates/latest.md)
- **agentgateway-updates** - nothing since **v1.8.1**; `concurrencyLimit` [#3350](https://github.com/agentgateway/agentgateway/pull/3350), SPIFFE federation #3325, opt-in MLKEM1024 (#4677) are `main`-only. [Details](reports/agentgateway-updates/latest.md)
- **_status** - `redteam-posture` missing again (directory absent; also 12-04): check the 07:00 schedule's run history and repo write access, then re-run. [Details](reports/_status/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| redteam-posture | MISSING | - | - | - |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | No release since v1.8.1; concurrencyLimit, SPIFFE federation, MLKEM1024 in main. | [2026-12-05](reports/agentgateway-updates/2026/2026-12-05.md) | [all](reports/agentgateway-updates/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | substrate v1.1.0-alpha2 out, #3888 bumps onto it; v0.10.8 still uncut. | [2026-12-05](reports/kagent-updates/2026/2026-12-05.md) | [all](reports/kagent-updates/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | ACTION | v0.8.0 ships the sign-in fix and audit logging; upgrade to v0.8.0 + chart 0.8.0. | [2026-12-05](reports/agentdesktop-updates/2026/2026-12-05.md) | [all](reports/agentdesktop-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | HEALTHY - no counter over 80%; CPU 0%, mem 39%, 1,216 IPv4 sessions. | [2026-12-05](reports/fortigate-health/2026/2026-12-05.md) | [all](reports/fortigate-health/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | CRITICAL Argo CD CVE-2026-77459 plus HIGH flannel and CoreDNS items; fixes published. | [2026-12-05](reports/k8s-cve/2026/2026-12-05.md) | [all](reports/k8s-cve/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS 7.4.11 in four high/critical advisory ranges fixed by 7.4.13. | [2026-12-05](reports/fortiguard-cve/2026/2026-12-05.md) | [all](reports/fortiguard-cve/) |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | No new door; only unscored warm-up Door 00 unlocked. | [2026-12-05](reports/advent-of-cve/2026/2026-12-05.md) | [all](reports/advent-of-cve/) |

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
| `advent-of-cve` | not named in report | extra | adventofcve.com CVE puzzle doors |
| `_status` | `agent-summary-auditor` | daily 10:30 | this repo: did every report arrive today? |
| `_digest` + this README | `agent-summary-digest` | daily 10:45 | all of the above |

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.
