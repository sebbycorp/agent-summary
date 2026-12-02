# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-02

**Bottom line:** 8 reports expected, 7 arrived, 2 need action - top item is upgrading fw-maniak-hq to FortiOS **7.4.13**, which clears four PSIRT advisories, three CVSS >= 9.0.

### Action needed
- **fortiguard-cve** - FortiOS **v7.4.11 build 2878** on fw-maniak-hq (FGT80F) sits inside `7.4.0 through 7.4.12` for FG-IR-26-268 (**CVE-2026-126254**, 9.6), FG-IR-26-267 (**CVE-2026-126253**, 9.3), FG-IR-26-273 (**CVE-2026-126259**, 9.0) and FG-IR-26-269 (**CVE-2026-126255**, 7.4) - all fixed in **7.4.13**. [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - Argo CD **v3.5.3 -> v3.5.4**: **CVE-2026-77459** (CRITICAL, AppProject restrictions bypassed by PreDelete/PostDelete hooks) + **CVE-2026-55797** (HIGH, repo-server command injection via a crafted SSH repo SOCKS5 URL). [Details](reports/k8s-cve/latest.md)
- **k8s-cve** - CoreDNS **v1.12.3 -> >= 1.14.7** clears 12 advisories (10 HIGH, incl. TSIG bypass CVE-2026-33190); kube-flannel **v0.27.2 -> >= v0.28.2** for **CVE-2026-32241** (HIGH cross-node RCE). [Details](reports/k8s-cve/latest.md)
- **k8s-cve** - Also: Talos **v1.13.10 -> 1.14.x** (LOW, CVE-2026-77564) and kube-proxy v1.34.11 vs control-plane v1.36.4 skew; Dex v2.45.1 / External Secrets v2.9.0 hits lack a fixed version (likely false positives). [Details](reports/k8s-cve/latest.md)

### Worth knowing
- **agentgateway-updates** - **v1.8.1** shipped 12-01 16:30Z: take it over v1.8.0 under Flux/Helm (CRD chart compacted to JSON, [#4617](https://github.com/agentgateway/agentgateway/pull/4617)); `latest` docs regenerated from it; callout **retry policies** on `main` ([#4544](https://github.com/agentgateway/agentgateway/pull/4544)). [Details](reports/agentgateway-updates/latest.md)
- **kagent-updates** - **v1.0.2** looks imminent for alpha12: #3795 (Python BYO gRPC) and #3845 (optional UI) backported to `release/v1.0.x`; pairing unchanged (alpha12 + substrate **v1.0.1**). The A2A gateway now enforces `A2A-Version` ([#3797](https://github.com/kagent-dev/kagent/pull/3797)). [Details](reports/kagent-updates/latest.md)
- **agentdesktop-updates** - No release (still **v0.7.0**); `main` gained limit-hit metrics [#290], OTel fleet-health metrics [#180], admin audit logging [#239] and macOS DMG packaging [#307]; the agentgateway blocker [#287] is still open. [Details](reports/agentdesktop-updates/latest.md)
- **fortigate-health** - HEALTHY: nothing above 80% (CPU 0%, memory 39%, 774 IPv4 sessions); disk unmeasured (`log_disk_status: not_available`). [Details](reports/fortigate-health/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS 7.4.11 in range of 4 advisories, 3 CVSS >= 9.0; fixed in 7.4.13 | [2026-12-02](reports/fortiguard-cve/2026/2026-12-02.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | CRITICAL in Argo CD 3.5.3; HIGH cross-node RCE in kube-flannel; 10 HIGH in CoreDNS | [2026-12-02](reports/k8s-cve/2026/2026-12-02.md) | [all](reports/k8s-cve/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | v1.8.1 shipped with the Flux/Helm CRD fix; docs regenerated; 55 PRs | [2026-12-02](reports/agentgateway-updates/2026/2026-12-02.md) | [all](reports/agentgateway-updates/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | 1.0.x backports make v1.0.2 imminent; A2A-Version enforced; 15 PRs, no release | [2026-12-02](reports/kagent-updates/2026/2026-12-02.md) | [all](reports/kagent-updates/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | Still v0.7.0; metrics, OTel fleet health, audit logging, DMG are main-only | [2026-12-02](reports/agentdesktop-updates/2026/2026-12-02.md) | [all](reports/agentdesktop-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | HEALTHY - all counters within limits, none above 80%; disk not reportable | [2026-12-02](reports/fortigate-health/2026/2026-12-02.md) | [all](reports/fortigate-health/) |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | Warm-up Door 00 solved 2/2 (200 pts, unscored); no new door unlocked | [2026-12-02](reports/advent-of-cve/2026/2026-12-02.md) | [all](reports/advent-of-cve/) |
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
