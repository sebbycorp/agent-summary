# agentdesktop-updates - 2026-12-09

**v0.8.1 shipped today 07:59Z carrying exactly the two PRs that were under human review yesterday — Cursor policy + telemetry hooks ([#323][p323]) and the gateway-OIDC repeat-tab fix ([#326][p326]); 2 PRs merged, both in the tag, `main` moved `50e84d1` → [`e426690`][c-e42]. Demo against v0.8.1, not `main`.**

Window 2026-12-08 13:40Z → now: `is:pr is:merged merged:>=2026-12-08` → **2** (both `agentdesktop`); `list_commits(since=…)` on `main` → **2**; `website` → **0 commits** (idle since 10-30).

## Releases

- **[agentdesktop v0.8.1][r081]** — published **2026-12-09 07:59Z** (stable, not prerelease). Body lists exactly two changes: [#323][p323] (Cursor policy + telemetry hooks, @ibalat) and [#326][p326] (prevent repeated tabs during gw OIDC signin, @peterj); [full changelog `v0.8.0...v0.8.1`][cmp]. Artifacts per the release body: controller image `ghcr.io/agentdesktop-dev/agentdesktop-controller:v0.8.1`, Helm `oci://ghcr.io/agentdesktop-dev/charts/agentdesktop-controller:0.8.1`, amd64/arm64 binaries for Linux/macOS/Windows, **statically-linked headless Linux** binaries (RHEL 8 ok), signed Windows MSIs, notarized macOS PKGs + DMGs, and Sigstore keyless provenance on Linux (`gh attestation verify <FILE> --repo agentdesktop-dev/agentdesktop`).
- No v0.9.0, no RC, no drafts; **no prereleases at all** in [the release list][rlist]. Prior stables: [v0.8.0][r080] (12-03 18:34Z), [v0.7.0][r070] (11-25), [v0.6.0][r060] (11-06), v0.5.0 (10-23). `website` publishes none.

## Highlights

- **Gateway sign-in no longer spams tabs — the fix is now in a tag.** [#326][p326] (@peterj, merged 12-08 20:14Z, [commit `e426690`][c-e42]) extends the [#311][p311] browser-prompt logic to the **separate LLM-gateway OIDC credential flow** and kills a gateway-specific cause: transient token-refresh failures were treated as a rejected refresh token. Interactive sign-in now fires **only** on explicit rejection (HTTP 400/401/403); network/timeout/server/response errors fail the request **without discarding stored tokens or opening a browser**. For a kiosk of Copilot CLI / Claude Code / Pi / OpenCode behind agentgateway that's the difference between "sign in once" and a wall of dead login tabs after an IDP blip.
- **Cursor is now a managed, reporting agent — first real Cursor story to demo.** [#323][p323] (@ibalat, merged 12-08 20:11:44Z, [commit `d3208c6`][c-d32]) adds `programs.cursor` (system mode only): Cursor's own policy keys (`AllowedTeamId`, `UpdateMode`, …) passed through like `programs.claudeDesktop`, written on macOS to `/Library/Managed Preferences/com.todesktop.230313mzl4w4u92.plist`; with `telemetry.events` the daemon writes Cursor's enterprise `hooks.json` with `sessionStart`/`preToolUse`, reported as `session.new` / `tool.use` via new `hook cursor-session-start` and `hook cursor-pre-tool-use [--include-input]`. Owner-marked files (an MDM-written file is a conflict, left alone); a user-mode daemon reports Cursor **inactive**, and the controller configuration view lists Cursor **without the gateway toggle**.
- **Fail-open is the safety story to say out loud in demos.** Per the merged description: the hooks "print nothing and always exit 0, so they never decide whether a tool runs" (verified on Cursor 3.32 / `cursor-agent` 2026.12.02), and the author's own test shows `cursor-agent -p` still runs **when the daemon socket is unreachable** — the 12-07 exit-code-2 deny-everything bug found by @yuval-k did not ship.
- **Platform gaps to be honest about:** Cursor reads **no** system policy file on Linux/Windows, so there those keys are reported inactive unless `daemon.cursor.config` names a file. Still not in this first slice: forwarding the hook's `user_email` (needs proto + controller change), Windows Group Policy, Linux `~/.cursor/policy.json`, and any "restart Cursor" prompt.
- **Nothing landed in `website`** and no CRD/API surface changed — the only new controller-facing behaviour is OIDC refresh handling plus the Cursor hook/plist writes, so existing gateway and fleet demos stay valid with a version bump. v0.8.1 is a patch on v0.8.0: upgrade is image + chart tag swap (headless Linux binaries and Sigstore provenance also available for RHEL 8 demos).

## Merged PRs by repo

| Repo | PR # | Title | Author | Merged |
|---|---|---|---|---|
| agentdesktop | [#323][p323] | feat(cursor): manage Cursor policy and report telemetry through hooks | @ibalat | 2026-12-08 |
| agentdesktop | [#326][p326] | prevent repeated tabs during gw oidc signin | @peterj | 2026-12-08 |

`website`: **None in window.** Opened in window: **none** (both PRs above opened 12-03/12-08). [Open-PR query][q-open] shows **16 open**, incl. drafts #308 (goose), #285 (prune inactive devices), #244 (fleet-config API design).

## Watch list

- **Upgrade omni-viper to `agentdesktop-controller:v0.8.1` + chart `0.8.1` and re-run the gateway demos** — this is the first tag with sane OIDC behaviour.
- **[#326][p326] + [#288][p288]** (open, @jmcshane, CI `pending` on head `191d67e`): reproduce a transient IDP outage mid-refresh (no tab opens, token survives, later requests recover), then the shared gateway sign-in — one tab across agents, reopen backoff, "Try again" in place. Top pair for kiosks.
- **[#323][p323] post-merge verification on a real Mac** (author's caveats): real `/Library/Managed Preferences/…` paths were **not** tested (no admin on his device), Windows untested. Check plist contents, MDM-written file flagged as conflict, `session.new`/`tool.use` arriving, and dry-run wording on Linux/Windows.
- **[#328][p328]** device filters by status/platform/agent/tools (@ibalat, 10 files +1155/−26, closes [#327][i327]): still `blocked`, 0 review threads, author pinged @yuval-k [12-09 13:23Z][c-328]. Client-side over `GET /api/v1/devices` — great for a "find one of 352 devices" beat once it lands; test selection-in-URL deep links and the shared 90 s `isOnline` rule.
- **Also queued:** [#299][p299] (draft, updated 12-09 00:24Z, CI pending) offline telemetry + relative socket paths, [#108][p108] Windows secret storage, DB-backed daemon config [#280][p280], sandboxed launches [#203][p203], Muse Code [#257][p257], Pi-for-one-user [#196][p196]. No RC staged — expect the next minor to be driven by Cursor follow-ups (`user_email`, Windows GPO) or #328.

<!-- links -->
[r081]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1
[rlist]: https://github.com/agentdesktop-dev/agentdesktop/releases
[cmp]: https://github.com/agentdesktop-dev/agentdesktop/compare/v0.8.0...v0.8.1
[r080]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.0
[r070]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.7.0
[r060]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.6.0
[c-e42]: https://github.com/agentdesktop-dev/agentdesktop/commit/e426690ec2ac4a7a2052ebb17aa0896039997604
[c-d32]: https://github.com/agentdesktop-dev/agentdesktop/commit/d3208c6d465e6ef887d45ca24c61b7044308ff09
[p323]: https://github.com/agentdesktop-dev/agentdesktop/pull/323
[p326]: https://github.com/agentdesktop-dev/agentdesktop/pull/326
[p328]: https://github.com/agentdesktop-dev/agentdesktop/pull/328
[c-328]: https://github.com/agentdesktop-dev/agentdesktop/pull/328#issuecomment-7552439045
[i327]: https://github.com/agentdesktop-dev/agentdesktop/issues/327
[p311]: https://github.com/agentdesktop-dev/agentdesktop/pull/311
[p288]: https://github.com/agentdesktop-dev/agentdesktop/pull/288
[p299]: https://github.com/agentdesktop-dev/agentdesktop/pull/299
[p280]: https://github.com/agentdesktop-dev/agentdesktop/pull/280
[p203]: https://github.com/agentdesktop-dev/agentdesktop/pull/203
[p257]: https://github.com/agentdesktop-dev/agentdesktop/pull/257
[p196]: https://github.com/agentdesktop-dev/agentdesktop/pull/196
[p108]: https://github.com/agentdesktop-dev/agentdesktop/pull/108
[q-open]: https://github.com/agentdesktop-dev/agentdesktop/pulls?q=is%3Apr+is%3Aopen
