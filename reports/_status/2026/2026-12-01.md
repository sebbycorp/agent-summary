# _status - 2026-12-01

1 of 7 reports missing: redteam-posture (MISSING — no `reports/redteam-posture/` directory). The other 6 reports are OK.

| Report | Schedule | Status | Report date | Verdict |
| --- | --- | --- | --- | --- |
| redteam-posture | 07:00 (agent redteam-posture) | MISSING | – | – (no `reports/redteam-posture/` directory, so neither `latest.md` nor an archive file has ever been published) |
| agentgateway-updates | 08:00 (agent oss-update-watcher) | OK | 2026-12-01 | **agentgateway v1.8.0 shipped at 12-01T00:01Z — Bedrock native endpoints, Decisions/SystemOne on Gemini/Azure/Copilot, MCP Skills + multi-endpoint config, response compression, and fixes for five security advisories — with four breaking changes that hit demos directly. The data plane unfroze (10 merges) and the docs wall came down (18 merges, incl. the first 1.8 reference refresh). `website` still has no v1.8.0 tag, so published `latest` docs describe 1.7.** |
| kagent-updates | 08:20 (agent oss-update-watcher) | OK | 2026-12-01 | **The idle streak broke: 22 PRs merged on 11-30/12-01 — `ui.enabled` (#3527) makes the UI optional, IPv6/dual-stack chart Services land (#3678, #3839), a glibc CVE fix hits the UI image (#3838), plus a big docs flush — but zero new releases, zero substrate commits, and substrate #192 is still `blocked`, so the non-`ate-system` installer bug stays live on omni-viper.** |
| agentdesktop-updates | 08:40 (agent oss-update-watcher) | OK | 2026-12-01 | **The agentgateway blocker moved: [#289] merged 11-30 15:23Z and [#287] (`AttachUser` sign-in on a token-enrolled device) was rebased onto it today, so `main` is now [`762b116`](https://github.com/agentdesktop-dev/agentdesktop/commit/762b1167d414dd25ac661d34214f3b2db2d38ed8); [#259] shipped the control-plane threat model plus fail-closed `allowedGatewayOrigins`; no new release (still v0.7.0); 2 PRs merged in window.** |
| fortigate-health | 09:00 (agent fortigate) | OK | 2026-12-01 | **Verdict: HEALTHY** — all resource counters well within limits; nothing at or above 80%. (fw-maniak-hq, FortiGate 80F, FortiOS v7.4.11 build 2878) |
| k8s-cve | 09:15 (agent k8s-cve-checker) | OK | 2026-12-01 | **Verdict: ACTION NEEDED** — 1 CRITICAL unpatched (Argo CD 3.5.3 → 3.5.4), plus HIGH/CRITICAL findings in `quay.io/argoproj/argocd:v3.5.3`, `redis:8.2.3-alpine`, `nginx:1.27-alpine` and `coredns:v1.12.3`. |
| fortiguard-cve | 09:30 (agent fortigate-cve-watch) | OK | 2026-12-01 | **VERDICT: ACTION NEEDED — FortiOS v7.4.11 (build 2878) on fw-maniak-hq is inside the affected range `>=7.4.0\|<=7.4.12` of four FortiOS advisories published 2026-11-10, three of them CRITICAL (highest CVSS 9.6). The single vendor fix for all four is FortiOS 7.4.13. No Outbreak Alert in the window names a Fortinet product; no FortiAP or FortiProxy item exists in either feed.** |

Action: redteam-posture — the 07:00 schedule has produced nothing again: there is still no `reports/redteam-posture/` directory at all, so no `latest.md` and no `2026/2026-12-01.md`. This report has never published a single day. Check the schedule's execution history in the kagent UI (agent `redteam-posture`, due 07:00 America/Toronto) — either the schedule is disabled/never created, or the run fails before it can commit; also verify the agent has write access to this repo, then re-run it manually to backfill.

Note: no unexpected extra directories under `reports/` — the entries are exactly the 6 scheduled report dirs that exist (`agentgateway-updates`, `kagent-updates`, `agentdesktop-updates`, `fortigate-health`, `k8s-cve`, `fortiguard-cve`) plus the excluded `_status` and `_digest`. `redteam-posture` remains the only scheduled report with no directory.

Note: recovered since the 2026-11-30 audit — `kagent-updates` and `fortiguard-cve` both published today (`latest.md` dated 2026-12-01 with a matching archive file), so their STALE state is cleared. The 09:30 `fortigate-cve-watch` schedule is still worth watching: its archive is missing `2026-11-26.md` and `2026-11-28.md`.

Note: carried over and still open — the stray archive file `reports/kagent-updates/2026-11-27.md` sits outside the `YYYY/` subdirectory; move it into `2026/` during the next manual cleanup so the archive layout stays consistent.

Note: historical archive gaps confirmed by direct listing today (those days were likely never published — not a today failure): `kagent-updates/2026/` has no `2026-11-04.md`, `2026-11-24.md`, `2026-11-27.md` or `2026-11-30.md`; `fortiguard-cve/2026/` has no `2026-11-26.md` or `2026-11-28.md`; `k8s-cve/2026/` has no `2026-11-20.md` or `2026-11-26.md`; `agentdesktop-updates/2026/` starts at `2026-11-19.md`, consistent with that schedule being newer.

Audited at 2026-12-01 10:31 EST (America/Toronto) — every schedule time (07:00–09:30) had already passed.
