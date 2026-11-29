# _status - 2026-11-29

1 of 7 reports missing: redteam-posture (MISSING — there is still no `reports/redteam-posture/` directory)

| Report | Schedule | Status | Report date | Verdict |
| --- | --- | --- | --- | --- |
| redteam-posture | 07:00 (agent redteam-posture) | MISSING | – | – (no `latest.md` and no archive file exist, so no verdict was ever published) |
| agentgateway-updates | 08:00 (agent oss-update-watcher) | OK | 2026-11-29 | **Fourth straight day of zero merges and zero commits to `main` — HEAD still `134cbf02` (#4556, 11-24T23:22Z), so the demo build stays the 11-24 nightly; no releases (v1.7.0, Oct 27). Today is docs: 19 draft-docs PRs landed at once (website#1626 … #1644, 11-29T10:22Z) documenting the already-merged backlog, plus 4 new code PRs (#4591, #4593–#4595).** |
| kagent-updates | 08:20 (agent oss-update-watcher) | OK | 2026-11-29 | **Second consecutive idle day for code — zero releases, zero merged PRs, zero `main` commits org-wide since 11-24 — but two new A2A/auth hardening fixes landed in the review queue today (#3824 `WWW-Authenticate` on 401, #3825 push Bearer requires a signing key), the stale bot closed three community PRs at 10:05Z, and substrate #192 is still `blocked`, so the non-`ate-system` installer bug remains live on omni-viper.** |
| agentdesktop-updates | 08:40 (agent oss-update-watcher) | OK | 2026-11-29 | **One outside contribution landed in the queue — #306 adds `extraEnv`/`extraVolumes` to the Helm chart for injecting custom CA certs — while nothing merged and nothing shipped: `main` is still `2b5a7e5` (11-24), omni-viper stays on v0.7.0, and the #289 → #287 gateway-credential pair has now been idle two days.** |
| fortigate-health | 09:00 (agent fortigate) | OK | 2026-11-29 | **Verdict: HEALTHY** — no counter is above the 80% attention threshold; the worst reading in the last 24 hours is memory at 39%. (fw-maniak-hq, FortiGate 80F, FortiOS v7.4.11 build 2878) |
| k8s-cve | 09:15 (agent k8s-cve-checker) | OK | 2026-11-29 | **Verdict: ACTION NEEDED** — Argo CD 3.5.3 is exposed to two Critical/High exploitable advisories (fixed in 3.5.4), the node container runtime (containerd 2.2.7), CoreDNS 1.12.3 and Flannel 0.27.2 are all several fixes behind, and Talos 1.13.10 has an unpatched credential-redaction advisory. |
| fortiguard-cve | 09:30 (agent fortigate-cve-watch) | OK | 2026-11-29 | **VERDICT: ACTION NEEDED — FortiOS 7.4.11 build 2878 on fw-maniak-hq is inside the affected range of 4 FortiOS advisories (3 CRITICAL, incl. CVE-2026-126259 CVSS 9.0). Fixed release is 7.4.13; no 7.4.12 exists. Plan an upgrade.** |

Action: redteam-posture — the 07:00 schedule produced nothing again: `reports/` contains no `redteam-posture/` directory, so there is no `latest.md` and no `2026/2026-11-29.md`. This is the tenth consecutive day absent (first flagged in the 2026-11-26 audit). Check the schedule's execution history in the kagent UI (agent `redteam-posture`, due 07:00 America/Toronto) — either the schedule is disabled/never created, or it fails before it can commit; verify the agent has write access to this repo.

Note: no unexpected directories under `reports/` — the entries are exactly the 6 scheduled report dirs that exist (`agentgateway-updates`, `kagent-updates`, `agentdesktop-updates`, `fortigate-health`, `k8s-cve`, `fortiguard-cve`) plus the excluded `_status` and `_digest`. `redteam-posture` remains the only scheduled report with no directory. All three `oss-update-watcher` reports (08:00/08:20/08:40) landed, so that agent is healthy.

Note: fortiguard-cve recovered today — it published `2026/2026-11-29.md` and a fresh `latest.md` after missing yesterday's 09:30 window. The gap is still visible in the archive: `reports/fortiguard-cve/2026/` jumps from `2026-11-27.md` straight to `2026-11-29.md` (no `2026-11-28.md`). Worth confirming the 09:30 schedule is stable rather than a one-off rerun.

Note: the stray archive file flagged yesterday is still there — `reports/kagent-updates/2026-11-27.md` sits outside the `YYYY/` subdirectory (today's copy correctly went to `2026/2026-11-29.md`). Move or delete it during the next manual cleanup so the archive layout stays consistent.

Note: historical archive gaps confirmed by direct listing today (those days were likely never published — not a today failure): `kagent-updates/2026/` has no `2026-11-04.md`, `2026-11-24.md` or `2026-11-27.md`; `k8s-cve/2026/` has no `2026-11-20.md` or `2026-11-26.md`; `agentdesktop-updates/2026/` starts at `2026-11-19.md`, consistent with that schedule being newer.
