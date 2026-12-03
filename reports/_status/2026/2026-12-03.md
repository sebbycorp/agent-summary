# _status - 2026-12-03

1 of 8 reports missing: redteam-posture (MISSING — no `reports/redteam-posture/` directory exists). The other 7 reports are OK.

| Report | Schedule | Status | Report date | Verdict |
| --- | --- | --- | --- | --- |
| redteam-posture | 07:00 (agent redteam-posture) | MISSING | – | – (no `reports/redteam-posture/` directory: no `latest.md`, no `2026/2026-12-03.md`) |
| agentgateway-updates | 08:00 (agent oss-update-watcher) | OK | 2026-12-03 | **No new release since v1.8.1** — hardening day on `main`: the two security-adjacent items from yesterday's watch list merged (MCP path strictness #4611, access-log injection quoting #4614), plus post-quantum TLS to backends by default (#4670) and ext_authz body reads without buffering (#4646); ~26 PRs merged. |
| kagent-updates | 08:20 (agent oss-update-watcher) | OK | 2026-12-03 | **UI gained harness + MCP-server details pages and cross-resource links (#3712), and the controller waits for PostgreSQL before migrating (#3805); watch #3860 (idle-actor suspension + interrupted-resume recovery, +5195/-295) which fixes `no worker has room for the actor` on Substrate. doc2vec shipped v2.18.0/v2.18.1 with Qdrant aliases. 14 PRs merged over 3 repos; no kagent/substrate release.** |
| agentdesktop-updates | 08:40 (agent oss-update-watcher) | OK | 2026-12-03 | **The agentgateway blocker is gone: #287 merged 12-02 20:14Z — a user can now sign in on a token-enrolled device (`agentdesktop sign-in`, `POST /v1/login`, new `AttachUser`/`DetachUser` RPCs) and Copilot CLI / Claude Code / Pi / OpenCode get a gateway credential while the device keeps its identity. No release (still v0.7.0); 1 PR merged, `main` now at `768204b`.** |
| fortigate-health | 09:00 (agent fortigate) | OK | 2026-12-03 | **Verdict: HEALTHY** — all reported resource counters are far below the 80% alert threshold; nothing to flag (fw-maniak-hq, FGT80F, FortiOS v7.4.11 build 2878; disk % is not observable — `log_disk_status: not_available`, logging to FortiCloud). |
| k8s-cve | 09:15 (agent k8s-cve-checker) | OK | 2026-12-03 | **VERDICT: ACTION NEEDED** — 1 CRITICAL + several HIGH findings, all with patch/upgrade paths (Argo CD 3.5.3 → 3.5.4, Flannel 0.27.2 → 0.28.2, containerd 2.2.7 → 2.2.10, CoreDNS 1.12.3 → 1.14.7). |
| fortiguard-cve | 09:30 (agent fortigate-cve-watch) | OK | 2026-12-03 | **Verdict: ACTION NEEDED** — 4 FortiOS advisories published in the last 30 days (3 of them critical: CVSS 9.6 / 9.3 / 9.0) affect FortiOS 7.4.11 and are all fixed in 7.4.13; plan an upgrade of fw-maniak-hq to 7.4.13+. |
| advent-of-cve | (unscheduled extra) | OK | 2026-12-03 | no new door today - the only unlocked door is the unscored warm-up (Door 00), already published on 2026-12-02; Door 02 has not unlocked yet. |

Action: redteam-posture — the 07:00 schedule has again produced nothing: there is still no `reports/redteam-posture/` directory at all, so neither `latest.md` nor `2026/2026-12-03.md` exists and no day has ever published. Check the schedule's execution history in the kagent UI (agent `redteam-posture`, due 07:00 America/Toronto) — either the schedule is disabled/never created, or the run fails before it can commit; verify the agent's write access to this repo, then re-run it manually to backfill.

Note: all 7 published reports are OK today — `latest.md` is dated 2026-12-03 in each, and a matching `reports/<report>/2026/2026-12-03.md` archive file exists for each. The only non-OK row is the never-created `redteam-posture`.

Note: extra directory found under `reports/` — `advent-of-cve` (not in the expected schedule list, so not counted as missing; it published today and is listed above). `_status` and `_digest` are excluded per the audit rules.

Note: carried over and still open — the stray archive file `reports/kagent-updates/2026-11-27.md` still sits outside the `YYYY/` subdirectory; move it into `2026/` during the next manual cleanup so the archive layout stays consistent.

Note: historical archive gaps confirmed by direct listing today (those days were likely never published — not a today failure): `kagent-updates/2026/` has no `2026-11-04.md`, `2026-11-24.md`, `2026-11-27.md` or `2026-11-30.md`; `fortiguard-cve/2026/` has no `2026-11-28.md`; `k8s-cve/2026/` has no `2026-11-20.md`, `2026-11-21.md` or `2026-11-26.md`; `agentdesktop-updates/2026/` and `advent-of-cve/2026/` start at `2026-11-19.md` and `2026-12-01.md` respectively, consistent with those schedules being newer.

Audited at 2026-12-03 10:34 EST (America/Toronto) — every schedule time (07:00–09:30) had already passed.
