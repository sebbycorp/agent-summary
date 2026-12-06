# agentdesktop-updates - 2026-12-06

**Quiet day upstream — no new releases, zero PRs merged since 12-03, `main` still `50e84d1` inside v0.8.0; the only movement is [#323] (Cursor policy + telemetry hooks), where @yuval-k promised a reviewer on 12-04 and the author revealed the first 350-device macOS fleet is waiting on it.**

Window: 2026-12-05 → 2026-12-06 (previous `latest.md`, dated 12-05, covered through `50e84d1`/v0.8.0). Newest org activity is 2026-12-04 19:44Z on [#323] — carried forward so nothing is missed. Repos: `agentdesktop` (pushed 12-03), `website` (unchanged since 2026-10-30).

## Releases

**None in window** — no tag, pre-release or draft since v0.8.0.

| Repo | Tag | Published | Notes | Link |
|---|---|---|---|---|
| agentdesktop | **v0.8.0** — still latest stable | 2026-12-03 18:34Z | agentgateway sign-in on token-enrolled devices [#287], admin audit logging [#239], OTel fleet metrics [#180], config limits [#259], Helm extra env/volumes [#306], notarized macOS DMG [#307] | [v0.8.0](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.0) |
| website | n/a | – | no releases | – |

`list_releases` ends at v0.8.0 → no RC queued. Artifacts unchanged: controller `agentdesktop-controller:v0.8.0`, chart `oci://ghcr.io/agentdesktop-dev/charts/agentdesktop-controller:0.8.0`.

## Highlights

- **Nothing shipped, nothing merged — v0.8.0 is still the only thing to demo.** Two consecutive reports with zero merged PRs (last merge wave 12-03, all 12 inside v0.8.0); anything landing after `50e84d1` is unreleased.
- **No agentgateway code changes in window.** No commit touched the gateway path (Copilot CLI, Claude Code, Pi, OpenCode credential flows from [#287]); `website` untouched, so the four agentgateway integration posts are still current — re-verify them against v0.8.0 rather than `main`.
- **[#323] (Cursor) is the one live thread — and it is now a customer-blocker.** @ibalat (12-04, [comment](https://github.com/agentdesktop-dev/agentdesktop/pull/323#issuecomment-7404647110)): agentdesktop is running on "our first batch of about 350 macOS devices, and Cursor support is what we are waiting for before we move the next batches." Scope unchanged: `programs.cursor` passthrough policy → `/Library/Managed Preferences/com.todesktop.230313mzl4w4u92.plist`, `hooks.json` with `sessionStart`/`preToolUse` reported as `session.new`/`tool.use`, fail-open hooks (always exit 0), owner-marker files, controller lists Cursor **without** a gateway toggle. 16 files, +1022/−44, 1 commit, rebased on `main` ([`e8b42c6`](https://github.com/agentdesktop-dev/agentdesktop/pull/323/commits/e8b42c63b53ba359de3d437002cabb094e87cdd7)).
- **Open design question on [#323] that affects how you demo Cursor**: the author asks whether covering only the production bundle ID is acceptable — Cursor **Nightly** uses a different bundle ID (`co.anysphere.cursor.nightly`) and is out of scope; macOS-only policy, no Windows GPO / Linux `~/.cursor/policy.json`, no `user_email` forwarding (needs a proto + controller change). State = open, `mergeable_state: blocked` — no review yet.
- **Review pipeline finally moved**: @yuval-k, 12-04 19:44Z ([comment](https://github.com/agentdesktop-dev/agentdesktop/pull/323#issuecomment-7422314969)) — "i can figure out who has context on this and make sure it is reviewed shortly". Expect review churn (and possibly a merge) in the next 24-48h; that would make Cursor the newest managed tool since v0.8.0 and the first new one to test on omni-viper.
- **Known-red CI signal explained** ([comment](https://github.com/agentdesktop-dev/agentdesktop/pull/323#issuecomment-7380724836)): the `Dependency advisories` gate fails on `pin-project-lite 0.2.17` being **yanked** in `Cargo.lock` — unrelated to Cursor; already fixed on `main` by [#324] (12-03). Don't treat that red check as a security regression.
- **Still un-smoke-tested after v0.8.0**: the `notify` 8.2.2 → 9.0.0 major in [#309] changed watch/debounce semantics (`new_debouncer_opt` takes a `Config`, `watched_paths` returns `WatchedPath`, files created-and-removed inside a debounce window now emit `Remove`) — verifying discovery of the four harnesses on omni-viper is this week's top task.

## Merged PRs by repo

**None in window.** `agentdesktop`: `is:pr is:merged merged:>=2026-12-04` → 0 results, and no commits on `main` after 2026-12-03 17:36Z — HEAD is still [`50e84d1`](https://github.com/agentdesktop-dev/agentdesktop/commit/50e84d1759eb8869f2e61d4b2a7a4a07a9af8473) (avoid reopening browser on enrollment retries, [#311]), inside v0.8.0. `website`: none in window (last commit [`df09a23`](https://github.com/agentdesktop-dev/website/commit/df09a2304e0264ed406fe349e5f1bc0a9ac00626), 10-30). Reference: [the 12 PRs merged 12-03](https://github.com/agentdesktop-dev/agentdesktop/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-03), all in v0.8.0.

## Watch list

- **[#323] Cursor policy + hooks — review promised, land-ready for testing.** Test on a Mac the moment it merges: policy plist at `/Library/Managed Preferences/com.todesktop.230313mzl4w4u92.plist`, `hooks.json` carries the owner marker (an MDM-written file must be left alone), `session.new`/`tool.use` reach the controller, `cursor-agent` still runs with the daemon socket down. No gateway toggle — **do not demo Cursor through agentgateway** off this PR.
- **[#288]** (open, @jmcshane) — one browser sign-in shared across gateway credential requests; the kiosk/shared-device follow-up to [#287]. Highest-value agentgateway item to try on omni-viper.
- **[#299]** (draft, @ilackarms) — client version discovery, relative socket path, telemetry without a controller; relevant to any offline/demo-without-controller setup.
- **[#280]** (open, @peterj) DB-backed daemon config editing; **[#260]** explicit device-usage/admin-session states; **[#244]** (draft) fleet configuration API — all three are controller/API-shape changes worth watching for CRD/config churn.
- **Discovery backlog**: **[#308]** (draft, @Darkflame72) goose discovery, **[#257]** Muse Code, **[#196]** Pi for one configured user, **[#94]**/**[#243]** (drafts) harness-discovery rework.
- **[#203]** sandboxed launches (Windows/Linux/WSL preview), **[#63]** per-agent audits, **[#162]** per-device browser PAC, **[#285]** (draft) remove inactive devices.

<!-- links -->
[#323]: https://github.com/agentdesktop-dev/agentdesktop/pull/323
[#324]: https://github.com/agentdesktop-dev/agentdesktop/pull/324
[#311]: https://github.com/agentdesktop-dev/agentdesktop/pull/311
[#309]: https://github.com/agentdesktop-dev/agentdesktop/pull/309
[#308]: https://github.com/agentdesktop-dev/agentdesktop/pull/308
[#307]: https://github.com/agentdesktop-dev/agentdesktop/pull/307
[#306]: https://github.com/agentdesktop-dev/agentdesktop/pull/306
[#299]: https://github.com/agentdesktop-dev/agentdesktop/pull/299
[#288]: https://github.com/agentdesktop-dev/agentdesktop/pull/288
[#287]: https://github.com/agentdesktop-dev/agentdesktop/pull/287
[#285]: https://github.com/agentdesktop-dev/agentdesktop/pull/285
[#280]: https://github.com/agentdesktop-dev/agentdesktop/pull/280
[#260]: https://github.com/agentdesktop-dev/agentdesktop/pull/260
[#259]: https://github.com/agentdesktop-dev/agentdesktop/pull/259
[#257]: https://github.com/agentdesktop-dev/agentdesktop/pull/257
[#244]: https://github.com/agentdesktop-dev/agentdesktop/pull/244
[#243]: https://github.com/agentdesktop-dev/agentdesktop/pull/243
[#239]: https://github.com/agentdesktop-dev/agentdesktop/pull/239
[#203]: https://github.com/agentdesktop-dev/agentdesktop/pull/203
[#196]: https://github.com/agentdesktop-dev/agentdesktop/pull/196
[#180]: https://github.com/agentdesktop-dev/agentdesktop/pull/180
[#162]: https://github.com/agentdesktop-dev/agentdesktop/pull/162
[#94]: https://github.com/agentdesktop-dev/agentdesktop/pull/94
[#63]: https://github.com/agentdesktop-dev/agentdesktop/pull/63
