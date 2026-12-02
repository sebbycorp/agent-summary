# _status - 2026-12-02

1 of 8 reports missing: redteam-posture (MISSING — no `reports/redteam-posture/` directory exists). The other 7 reports are OK.

| Report | Schedule | Status | Report date | Verdict |
| --- | --- | --- | --- | --- |
| redteam-posture | 07:00 (agent redteam-posture) | MISSING | – | – (no `reports/redteam-posture/` directory, so neither `latest.md` nor an archive file has ever been published) |
| agentgateway-updates | 08:00 (agent oss-update-watcher) | OK | 2026-12-02 | **agentgateway v1.8.1 shipped 12-01 16:30Z** — the Flux/Helm CRD-chart install fix plus the three post-v1.8.0 patches that yesterday were still `main`-only — and the website `latest` reference docs were regenerated **from v1.8.1**, closing yesterday's "published docs still say 1.7" gap. On `main`: callout **retry policies**, Vertex embeddings hardening, Decisions history+PDFs on Gemini/SystemOne, and the agentgateway.dev 1.8 homepage redesign. 55 PRs merged. |
| kagent-updates | 08:20 (agent oss-update-watcher) | OK | 2026-12-02 | **Two backports landed on `release/v1.0.x` — the Python BYO gRPC fix (#3795) and the optional UI (#3845) — so a v1.0.2 patch looks imminent for alpha12; the A2A gateway now hard-enforces `A2A-Version` (#3797), the substrate snapshot-read retry merged (#3842), substrate added `podLabels` (#48), the UI grew a mic button (#3848). 15 PRs merged, no new releases.** |
| agentdesktop-updates | 08:40 (agent oss-update-watcher) | OK | 2026-12-02 | **No release (still v0.7.0), but `main` moved a lot on 12-01: controller limit-hit metrics on a new `metricsListener` [#290], OTel fleet-health metrics [#180], admin audit logging [#239], macOS DMG + pre-release packaging [#307]/[#297] — 5 PRs merged, all in `agentdesktop`; the agentgateway blocker [#287] is still open.** |
| fortigate-health | 09:00 (agent fortigate) | OK | 2026-12-02 | **Verdict: HEALTHY** — all counters well within limits; nothing above 80%. (fw-maniak-hq, FortiGate 80F, FortiOS v7.4.11 build 2878) |
| k8s-cve | 09:15 (agent k8s-cve-checker) | OK | 2026-12-02 | **Verdict: ACTION NEEDED** — 1 CRITICAL (Argo CD 3.5.3), multiple HIGH (kube-flannel 0.27.2 cross-node RCE, 10× HIGH in CoreDNS 1.12.3), plus unpatched-in-OSV Kubernetes advisories on v1.36.4. |
| fortiguard-cve | 09:30 (agent fortigate-cve-watch) | OK | 2026-12-02 | **Verdict: ACTION NEEDED** - FortiOS 7.4.11 build 2878 on **fw-maniak-hq** (FGT80F, serial FGT80FTK22061709) is inside the affected range (`7.4.0 through 7.4.12`) of four Fortinet PSIRT advisories published 2026-11-10, three of them CVSS >= 9.0. Fixed release for the 7.4 branch is **7.4.13**. |
| advent-of-cve | (unscheduled extra) | OK | 2026-12-02 | Warm-up Door 00 solved 2/2 (200 pts nominal - door is unscored in the 24-day campaign); no scored door newly unlocked today. |

Action: redteam-posture — the 07:00 schedule has produced nothing again: there is still no `reports/redteam-posture/` directory at all, so no `latest.md` and no `2026/2026-12-02.md`. This report has never published a single day. Check the schedule's execution history in the kagent UI (agent `redteam-posture`, due 07:00 America/Toronto) — either the schedule is disabled/never created, or the run fails before it can commit; also verify the agent has write access to this repo, then re-run it manually to backfill.

Note: all 7 published reports are OK today — `latest.md` is dated 2026-12-02 in each, and a matching `reports/<report>/2026/2026-12-02.md` archive file exists for each. The only non-OK row is the never-created `redteam-posture`.

Note: extra directory found under `reports/` — `advent-of-cve` (not in the expected schedule list, so not counted as missing; it published today and is listed above). `_status` and `_digest` are excluded per the audit rules.

Note: carried over and still open — the stray archive file `reports/kagent-updates/2026-11-27.md` sits outside the `YYYY/` subdirectory; move it into `2026/` during the next manual cleanup so the archive layout stays consistent.

Note: historical archive gaps confirmed by direct listing today (those days were likely never published — not a today failure): `kagent-updates/2026/` has no `2026-11-04.md`, `2026-11-24.md`, `2026-11-27.md` or `2026-11-30.md`; `fortiguard-cve/2026/` has no `2026-11-28.md`; `k8s-cve/2026/` has no `2026-11-20.md`, `2026-11-21.md` or `2026-11-26.md`; `agentdesktop-updates/2026/` and `advent-of-cve/2026/` start at `2026-11-19.md` and `2026-12-01.md` respectively, consistent with those schedules being newer.

Audited at 2026-12-02 10:31 EST (America/Toronto) — every schedule time (07:00–09:30) had already passed.
