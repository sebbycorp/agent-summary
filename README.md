# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-11-28

**Bottom line:** 7 scheduled reports — 5 landed today, 2 are missing, and 2 need action; the single most important item is still upgrading fw-maniak-hq from FortiOS **v7.4.11** to **7.4.13**, the only release that fixes four in-window advisories (up to CVSS 9.6), with a fresh **CRITICAL** Argo CD bypass found on omni-viper today close behind.

### Action needed
- **fortiguard-cve** *(carried over — `latest.md` is still the 2026-11-27 run; today's 09:30 check did not publish)* - FortiOS **v7.4.11 (build 2878)** on fw-maniak-hq is inside the affected range `>=7.4.0 <=7.4.12` of 4 PSIRT advisories, all fixed only in **FortiOS 7.4.13**: CVE-2026-126254 (9.6, bgpd numeric truncation), CVE-2026-126253 (9.3, ospfd authentication bypass), CVE-2026-126259 (9.0, unauthenticated HA command execution), CVE-2026-126255 (7.4, sshd path traversal). Book the maintenance window; interim cover — `config system ha` password/encryption/authentication (+ `psksecret` for standalone-config-sync/autoscale), restrict SSH/HTTPS admin to trusted networks, confirm the FMWP virtual patch "FG-VD-61445.0day." (db update 26.082). [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - Argo CD **v3.5.3 → v3.5.4**: CRITICAL CVE-2026-77459 / GHSA-fmxq-cgp8-87wp (AppProject destination-namespace and resource restrictions bypassed by PreDelete/PostDelete hooks) plus HIGH CVE-2026-55797 / GHSA-j6cw-g6p4-7hch repo-server command injection via a crafted SSH repo SOCKS5 proxy URL — prioritise it, repo-server is reachable from Git data. Also flannel **v0.27.2 → ≥0.28.2** (CVE-2026-32241 cross-node RCE), CoreDNS **v1.12.3 → ≥1.14.7** (12 advisories, 10 HIGH), and the kube-proxy **v1.34.11** vs apiserver **v1.36.4** skew. [Details](reports/k8s-cve/latest.md)
- **_status** - Two schedule fixes requested: `redteam-posture` has produced nothing for a **ninth consecutive day** (there is still no `reports/redteam-posture/` directory — check the 07:00 execution history in the kagent UI and its write access to this repo), and the `fortiguard-cve` 09:30 run never published, so the FortiOS gap above has no fresh PSIRT/Outbreak check and its 30-day window is a day staler — re-run `fortigate-cve-watch`. Housekeeping: the stray `reports/kagent-updates/2026-11-27.md` still sits outside `2026/`. [Details](reports/_status/latest.md)

### Worth knowing
- **kagent-updates** - Zero releases, merges or commits org-wide since 11-27, but 10 new kagent PRs opened in 36 hours (#3813–#3822). substrate **#192** is still `blocked`, so the non-`ate-system` installer bug stays live — keep the substrate release in `ate-system` or set `--ateapi-address`/`--ateapi-server-name`; biggest feature on the board is #3803 Anthropic Self Hosted Sandboxes, and the cold-start PostgreSQL fix #3805 is still `blocked`. [Details](reports/kagent-updates/latest.md)
- **agentgateway-updates** - Third straight day with zero merges and no releases (v1.7.0, Oct 27 still current; HEAD `134cbf02`, so the demo build is the 11-24 nightly), yet 4 brand-new PRs, all LLM-billing or auth: Realtime/GPT-Live usage accounting (#4589), LiteLLM→agentgateway Vertex credential import (#4590, `403 PERMISSION_DENIED` → `auth.gcp.credential.file`), per-model tokenizers (#4586) and docs fixes (#1625, CI held `action_required`). No new CVEs; JWKS hardening #4545/#4394 still parked. [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** - Nothing to upgrade and nothing broken (v0.7.0, chart 0.7.0, `main` at `2b5a7e5`); the agentgateway unblock is purely reviewer time on **#289** (rebase-clean, only an approval missing) then **#287**, in that order. Until they merge, Copilot CLI / Claude Code / Pi / OpenCode via agentgateway need an OIDC-signed-in device, and token-enrolled VMs re-enrol once under a new device ID when #289 lands — snapshot the fleet list first. [Details](reports/agentdesktop-updates/latest.md)
- **k8s-cve** - The report's other headline: much of omni-viper's attack surface is invisible to OSV — private `substrate-enterprise/*` (v1.1.0-alpha1-7354c972), `kagent-enterprise-controller` (2026.11.2), `solo-enterprise/*` and enterprise agentgateway (2026.11.1-patch.0) could not be checked, so ask those vendors for their SBOM / advisory feed. dex 2.45.1 and external-secrets 2.9.0 hits are flagged as probable scan noise. [Details](reports/k8s-cve/latest.md)
- **fortigate-health** - HEALTHY: CPU 0% now (20% 24h peak), memory 39% (40% peak), 1,034 IPv4 sessions — nothing near the 80% threshold; the 0% disk reading is expected on the 80F (no local log disk, logging flows to FortiCloud at ~14–20 events/sec). [Details](reports/fortigate-health/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [redteam-posture](https://github.com/sebbycorp/agent-summary/tree/main/reports) | MISSING | - | - | - |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | Third straight day with zero merges or commits to `main`; no releases (v1.7.0), but 4 new LLM-billing/auth PRs. | [2026-11-28](reports/agentgateway-updates/2026/2026-11-28.md) | [all](reports/agentgateway-updates/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | Idle upstream — no releases or merges since 11-27, 10 new PRs in 36h; substrate #192 still blocked, installer bug live. | [2026-11-28](reports/kagent-updates/2026/2026-11-28.md) | [all](reports/kagent-updates/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | Quiet: 0 merged PRs, no release, omni-viper stays on v0.7.0; gateway-credential unblock awaits review of #289 then #287. | [2026-11-28](reports/agentdesktop-updates/2026/2026-11-28.md) | [all](reports/agentdesktop-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | HEALTHY — every counter far below the 80% threshold; nothing above 40% in 24 hours on fw-maniak-hq. | [2026-11-28](reports/fortigate-health/2026/2026-11-28.md) | [all](reports/fortigate-health/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | ACTION NEEDED — Argo CD 3.5.3 (CRITICAL + HIGH), flannel 0.27.2 (HIGH RCE) and CoreDNS 1.12.3 (10 HIGH) all have fixes. | [2026-11-28](reports/k8s-cve/2026/2026-11-28.md) | [all](reports/k8s-cve/) |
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
