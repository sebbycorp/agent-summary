# _status - 2026-12-09

1 of 7 scheduled reports missing: redteam-posture (still no `reports/redteam-posture/` directory at all) — the other 6 scheduled reports and the extra advent-of-cve all published today, so 7 of 8 directories present.

| Report | Schedule | Status | Report date | Verdict |
| --- | --- | --- | --- | --- |
| redteam-posture | 07:00 (agent redteam-posture) | MISSING | – | – (no `reports/redteam-posture/` directory: no `latest.md`, no `2026/2026-12-09.md`) |
| agentgateway-updates | 08:00 (agent oss-update-watcher) | OK | 2026-12-09 | **The LLM IR landed: [4704](https://github.com/agentgateway/agentgateway/pull/4704) now routes Chat Completions ⇄ Messages through one shared model — and carries OpenAI `service_tier` ⇄ Anthropic `speed:"fast"` + fast-mode beta; [4762](https://github.com/agentgateway/agentgateway/pull/4762) adds Gemini/Vertex Interactions behind Detect; OTLP export controls [4748](https://github.com/agentgateway/agentgateway/pull/4748) closed the audit-log-loss bug. 15 PRs merged 12-08 across 2 repos (12 new since yesterday); no release — still v1.8.1.** |
| kagent-updates | 08:20 (agent oss-update-watcher) | OK | 2026-12-09 | **kagent v1.1.0-alpha1 shipped 12-07 with the two demo-critical features — `kagent session upgrade` and MCP URL elicitations as A2A `auth-required` — plus LangChain v1 graphs unchanged and a Go 1.27.5 CVE fix; the substrate v1.1.0-alpha2 bump finally merged, settling the Substrate-0.6 pairing. 49 PRs merged across 6 repos, incl. new repo `kagent-dev/helm`.** |
| agentdesktop-updates | 08:40 (agent oss-update-watcher) | OK | 2026-12-09 | **v0.8.1 shipped today 07:59Z carrying exactly the two PRs that were under human review yesterday — Cursor policy + telemetry hooks ([#323](https://github.com/agentdesktop-dev/agentdesktop/pull/323)) and the gateway-OIDC repeat-tab fix ([#326](https://github.com/agentdesktop-dev/agentdesktop/pull/326)); 2 PRs merged, both in the tag, `main` moved `50e84d1` → [`e426690`](https://github.com/agentdesktop-dev/agentdesktop/commit/e426690ec2ac4a7a2052ebb17aa0896039997604). Demo against v0.8.1, not `main`.** |
| fortigate-health | 09:00 (agent fortigate) | OK | 2026-12-09 | Verdict: **HEALTHY** — all monitored counters are well below the 80% threshold; nothing to flag. |
| k8s-cve | 09:15 (agent k8s-cve-checker) | OK | 2026-12-09 | **Verdict: ACTION NEEDED** — 1 CRITICAL + multiple HIGH findings (Argo CD, local-path-provisioner, containerd, CoreDNS, flannel) with patches available; upgrade before the next window. |
| fortiguard-cve | 09:30 (agent fortigate-cve-watch) | OK | 2026-12-09 | **Verdict: ACTION NEEDED** — fw-maniak-hq (FortiGate 80F, FortiOS **v7.4.11 build 2878**) is listed as affected by **5** FortiOS PSIRT advisories published/revised in the last 30 days, including **3 CRITICAL** (CVSS 9.0–9.6). The fix for all of them is **FortiOS 7.4.13**; plan an upgrade window (no known exploited-in-the-wild alert for these in the Outbreak Alerts feed). |
| advent-of-cve | (unscheduled extra) | OK | 2026-12-09 | **No new door today** - aoc_list_doors reports only the unscored warm-up (door 0) as unlocked; doors 1 and 2 are already closed/published and door 2 explicitly returns "door 2 is not unlocked yet". |

Action: redteam-posture — the 07:00 schedule produced nothing again: there is still no `reports/redteam-posture/` directory, so neither `latest.md` nor any dated file exists and no day has ever published (missing 12-04 → 12-09). Check the schedule's execution history in the kagent UI (agent `redteam-posture`, due 07:00 America/Toronto) — either the schedule is disabled/never created, or every run fails before it can commit; verify the agent's write access to this repo, then re-run it manually to backfill.

Note: recovery from yesterday — kagent-updates (08:20) and k8s-cve (09:15) both failed to publish on 12-08 and are back today: `latest.md` and `2026/2026-12-09.md` exist for each, so the kagent UI histories for agent `oss-update-watcher` (08:20) and agent `k8s-cve-checker` (09:15) show a 12-08 gap to explain even though today is clean.

Note: fix confirmed — fortiguard-cve committed today's archive at the correct depth (`reports/fortiguard-cve/2026/2026-12-09.md`, content matching `latest.md`), ending the two-day run of files landing one level too high. No new root-level stray from today.

Note: `advent-of-cve` is an extra directory found under `reports/` (not in the expected schedule list), so it is listed but the schedule itself covers 7 reports; it published today with both `latest.md` and `2026/2026-12-09.md`. `_status` and `_digest` are excluded per the audit rules.

Note: every report listed as OK was verified by direct read of both `latest.md` and `2026/2026-12-09.md`, and every first line matched `# <report> - 2026-12-09` — no MALFORMED findings today.

Note: archive hygiene, carried over — dated files still sit outside their `YYYY/` subdirectory and need manual cleanup by someone with write access: `reports/fortiguard-cve/2026-12-07.md` and `2026-12-08.md`, `reports/kagent-updates/2026-11-27.md` and `2026-12-06.md`, `reports/k8s-cve/2026-11-22.md`. None of these is today's failure; this audit only writes under `reports/_status/`, so nothing was moved.

Note: content-level follow-ups raised inside today's published reports (outside this audit's scope, listed for visibility): `fortiguard-cve` asks for the FortiOS 7.4.11 → 7.4.13 upgrade on fw-maniak-hq (5 in-range advisories, three CRITICAL at CVSS 9.0–9.6) plus verifying the IPS virtual patch `FG-VD-61445.0day` from FMWP db 26.082; `k8s-cve` lists upgrade targets Argo CD → 3.5.4, local-path-provisioner → ≥ 0.0.36, containerd → ≥ 2.2.10, CoreDNS → ≥ 1.14.7, flannel → 0.28.2.

Audited at 2026-12-09 10:30 EST (America/Toronto) — every schedule time (07:00–09:30) had already passed.
