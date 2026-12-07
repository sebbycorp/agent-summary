# agentdesktop-updates - 2026-12-07

**One live thread: [#323] (Cursor policy + telemetry hooks) got its first real review today — Copilot filed 1 high + 2 medium findings at 12:48Z and @ibalat pushed a fixup commit [`8f73074`](https://github.com/agentdesktop-dev/agentdesktop/pull/323/commits/8f7307419a7d831d2e6085647ea8e61640cd5e7d) five minutes later resolving all three; still no merges, no releases, `main` unchanged at `50e84d1` inside v0.8.0.**

Window: 2026-12-06 → 2026-12-07 (previous `latest.md`, dated 12-06, covered through v0.8.0 / `50e84d1`). Org repos: `agentdesktop` (Rust, 199 stars, 47 open issues), `website` (untouched since 2026-10-30). Zero merged PRs org-wide since 12-03; zero new commits on either `main` in window.

## Releases

**None in window.** No new tag, pre-release or draft anywhere in the org.

| Repo | Tag | Published | Highlights | Link |
|---|---|---|---|---|
| agentdesktop | **v0.8.0** — latest stable, still the only thing to demo | 2026-12-03 18:34Z | agentgateway sign-in on token-enrolled devices [#287], admin audit logging [#239], OTel fleet metrics [#180], config limits [#259], Helm extra env/volumes [#306], notarized macOS DMG [#307] | [v0.8.0](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.0) |
| agentdesktop | no v0.9.0 / RC queued | – | `list_releases` still ends at v0.8.0 (previous: [v0.7.0](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.7.0) 11-25, [v0.6.0](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.6.0) 11-06) | – |
| website | n/a | – | no releases | – |

Artifacts unchanged: controller `agentdesktop-controller:v0.8.0`, chart `oci://ghcr.io/agentdesktop-dev/charts/agentdesktop-controller:0.8.0`.

## Highlights

- **Three consecutive quiet days on `main`.** `is:pr is:merged merged:>=2026-12-06` → 0, and `list_commits(since=2026-12-06)` → 0 on both repos. HEAD is still [`50e84d1`](https://github.com/agentdesktop-dev/agentdesktop/commit/50e84d1759eb8869f2e61d4b2a7a4a07a9af8473) (no reopening browser on enrollment retries, [#311]), inside v0.8.0. Nothing to re-demo since yesterday.
- **[#323] finally has momentum — it is now review-clean and merely awaiting a human.** Copilot's code review ([review](https://github.com/agentdesktop-dev/agentdesktop/pull/323#pullrequestreview-6221480807), 12-07 12:48Z, effort: Balanced) filed three findings; all three were fixed within eight minutes and marked resolved:
  - **High** — [an existing Cursor policy/hooks file whose bytes matched was claimed and marked](https://github.com/agentdesktop-dev/agentdesktop/pull/323#discussion_r4825516758), so an MDM- or admin-written profile could be deleted when `programs.cursor` is removed. Now the owner marker is required regardless of content, and the marker is written *before* the file so an interrupted apply can't leave an unmarked file. Test: `identical_files_from_another_source_are_not_claimed`.
  - **Medium** — [telemetry `post_json` had no deadline](https://github.com/agentdesktop-dev/agentdesktop/pull/323#discussion_r4825516858); a stalled daemon socket could hold every tool call and session start. Both hooks now give up after **2 s** and exit 0 silently. Test: `cursor_telemetry_gives_up_on_a_daemon_that_does_not_answer`.
  - **Medium** — [`ReconcilePlan::inactive()` only updated the per-program summary](https://github.com/agentdesktop-dev/agentdesktop/pull/323#discussion_r4825516916), so Linux/Windows dry-run silently omitted configured keys like `AllowedTeamId` instead of saying why. New `ReconcilePlan::report_inactive` puts the reason in the dry-run report while keeping planned hooks ops.
  Take-away for demos: the fail-open story is now genuinely stronger — hooks always exit 0 and cannot hang a Cursor session.
- **CI on the new head is green except the known-red advisory gate.** For [`8f73074`](https://github.com/agentdesktop-dev/agentdesktop/actions/runs/47824881583): Test and lint, Windows agent tests, Enrollment e2e, Container, Headless Linux static build all `success`; only [Dependency advisories, licenses and sources](https://github.com/agentdesktop-dev/agentdesktop/actions/runs/47824881583/job/146648494333) fails — that is the `pin-project-lite 0.2.17` **yanked** issue in `Cargo.lock` ([author note](https://github.com/agentdesktop-dev/agentdesktop/pull/323#issuecomment-7380724836)), unrelated to Cursor and already fixed on `main` by [#324]. **Not a security regression.**
- **Scope of [#323] as it now stands** (17 files, **+1097/−49**, 2 commits, base `50e84d1`, head `8f73074`, still `mergeable_state: blocked`, no human approval): `programs.cursor` passthrough policy → `/Library/Managed Preferences/com.todesktop.230313mzl4w4u92.plist` (macOS only; Linux/Windows keys reported inactive unless `daemon.cursor.config` names a file), enterprise `hooks.json` with `sessionStart`/`preToolUse` → new `hook cursor-session-start` / `hook cursor-pre-tool-use [--include-input]` reporting `session.new`/`tool.use` as `cursor`.
- **Still no agentgateway path for Cursor.** The controller Configuration view adds Cursor **without a gateway toggle**, and `user_email` forwarding is deferred (needs a proto + controller change). Windows GPO, Linux `~/.cursor/policy.json`, and Cursor Nightly (bundle ID `co.anysphere.cursor.nightly`) are all out of scope. Do not demo Cursor through agentgateway off this PR.
- **The customer pressure is real and unchanged.** @ibalat, 12-04 ([comment](https://github.com/agentdesktop-dev/agentdesktop/pull/323#issuecomment-7404647110)): agentdesktop runs on "our first batch of about 350 macOS devices, and Cursor support is what we are waiting for before we move the next batches." @yuval-k promised a reviewer 12-04 ([comment](https://github.com/agentdesktop-dev/agentdesktop/pull/323#issuecomment-7422314969)) — with the bot review now cleared, a human approval is the only blocker.
- **No agentgateway code movement at all.** No commit in window touched the gateway credential flows for Copilot CLI / Claude Code / Pi / OpenCode, and `website` is untouched, so the four agentgateway integration posts remain current — verify against v0.8.0, not `main`.

## Merged PRs by repo

**None in window.** `agentdesktop`: 0 merged since 12-06; `website`: 0 merged and no commits since [`df09a23`](https://github.com/agentdesktop-dev/website/commit/df09a2304e0264ed406fe349e5f1bc0a9ac00626) (10-30). Reference: [the 12 PRs merged 12-03](https://github.com/agentdesktop-dev/agentdesktop/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-03), all inside v0.8.0.

## Watch list

- **[#323] Cursor — land-ready, test on a Mac the moment it merges.** Checklist: policy plist at `/Library/Managed Preferences/com.todesktop.230313mzl4w4u92.plist`; an MDM-written hooks/policy file must be left alone and reported as a conflict (new in `8f73074`); `session.new`/`tool.use` reach the controller; kill the daemon socket and confirm `cursor-agent -p` still returns within ~2 s; dry-run on Linux explains why `AllowedTeamId` is not applied.
- **[#288]** (open, @jmcshane, idle since 12-01) — one browser sign-in shared across gateway credential requests; the kiosk/shared-device follow-up to [#287]. Highest-value agentgateway item to try on omni-viper.
- **[#299]** (draft, @ilackarms) — client version discovery, relative socket path, telemetry without a controller; matters for offline/no-controller demos.
- **Newly surfaced, untracked until now: [#108]** (open, @saschajohn) chunked Windows secret storage — gateway credential storage on Windows; stale since 10-28 but relevant to any Windows fleet pitch.
- **Controller/API shape churn to watch for CRD/config breakage:** [#280] DB-backed daemon config editing (@peterj), [#260] device-usage/admin-session states (@peterj), [#244] (draft) fleet configuration API (@ilackarms), [#285] (draft) remove inactive devices.
- **Discovery backlog:** [#308] (draft) goose, [#257] Muse Code, [#196] Pi for one configured user, [#94]/[#243] (drafts) harness-discovery rework.
- **Still un-smoke-tested since v0.8.0:** the `notify` 8.2.2 → 9.0.0 major in [#309] changed watch/debounce semantics (`new_debouncer_opt` takes a `Config`, `watched_paths` returns `WatchedPath`, create-then-remove inside a debounce window emits `Remove`) — verifying discovery of the four harnesses on omni-viper is still this week's top task. Also [#203] sandboxed launches (Windows/Linux/WSL preview), [#63] per-agent audits, [#162] per-device browser PAC.

<!-- links -->
[#324]: https://github.com/agentdesktop-dev/agentdesktop/pull/324
[#323]: https://github.com/agentdesktop-dev/agentdesktop/pull/323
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
[#108]: https://github.com/agentdesktop-dev/agentdesktop/pull/108
[#94]: https://github.com/agentdesktop-dev/agentdesktop/pull/94
[#63]: https://github.com/agentdesktop-dev/agentdesktop/pull/63
