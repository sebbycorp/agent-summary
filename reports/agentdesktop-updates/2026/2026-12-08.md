# agentdesktop-updates - 2026-12-08

**Cursor [#323][p323] went *human*-reviewed — @yuval-k left 2 findings, both fixed in [`d071b0f`][c-d071] including a fail-open bug where a `preToolUse` hook could deny *every* Cursor tool call; 2 PRs opened today ([#326][p326] gateway OIDC tabs, [#328][p328] device filters). Zero merges, zero releases; `main` unmoved at `50e84d1` inside [v0.8.0][r080].**

Window 2026-12-07 → 12-08: `is:pr is:merged merged:>=2026-12-07` → **0**; `list_commits(since=2026-12-07)` → **0 on both `main` branches** (`agentdesktop` 202★/50 open issues; `website` idle since 10-30). All movement is on PR branches.

## Releases

**None in window.** `list_releases` still ends at [v0.8.0][r080] (2026-12-03 18:34Z — agentgateway sign-in on token-enrolled devices, admin audit logging, OTel fleet metrics, config limits, Helm env/volumes, notarized macOS DMG); no v0.9.0, no RC, no drafts. Prior stables v0.7.0 (11-25), v0.6.0 (11-06); `website` publishes none. v0.8.0 is still the only demo-able set (`agentdesktop-controller:v0.8.0`, chart `…/charts/agentdesktop-controller:0.8.0`).

## Highlights

- **The finding of the day — a hook that could block all Cursor tool use.** @yuval-k ([thread][t-exit2], 12-07 20:35Z): Cursor treats **exit 2** from a `preToolUse` hook as a **deny** and `clap` exits 2 on a usage error, so a binary that rejects the hook args (a rollback build lacking `hook cursor-pre-tool-use`, which also cannot delete the hooks file) denies **every Cursor tool call on that device**. Fixed in [`d071b0f`][c-d071]: POSIX hook commands end in `|| true`; Windows `powershell -EncodedCommand` maps non-0/1 exits to 1 ([reply][r-exit2]). Hooks now fail-open three ways — 2 s deadline, silent exit 0, no deny path.
- **[#323][p323] is land-ready.** @yuval-k: "2 small comments, overall lgtm" ([review][rev-yuval], 12-07 20:41Z, caveat: no Cursor to test) — follow-up to his 12-04 promise of a reviewer. Other finding: the inactive-policy message told Linux/Windows users to set `daemon.cursor.config`, but Cursor reads **no** system policy file off macOS ([thread][t-inact]).
- **All three Copilot findings from 12-07 stay resolved** ([review][rev-cop]): unmarked-but-byte-identical policy/hooks files not claimed ([high][t-claim]); telemetry `post_json` capped at 2 s ([med][t-to]); `ReconcilePlan::report_inactive` explains skipped policy in dry-run ([med][t-dry]). CI on `d071b0f` ([run][ci]) is green on Test/lint, Windows agent tests, Enrollment e2e, Container and Headless Linux static; only [Dependency advisories][ci-adv] is red — the known `pin-project-lite 0.2.17` **yanked** lock entry ([note][n-pin]), **not** a security regression.
- **Most agentgateway-relevant item: [#326][p326]** `prevent repeated tabs during gw oidc signin` (@peterj, 12-08 06:22Z, 3 files, +374/−9). Extends the [#311][p311] browser-prompt fix to the **LLM gateway OIDC flow** (`gateway_oidc.rs`, `oidc.rs`, `docs/device-identity.md`) and kills a gateway-specific loop: transient token-refresh failures were treated as a rejected refresh token. Interactive sign-in now fires only on explicit rejection (**HTTP 400/401/403**, new `is_oauth_refresh_rejected`); other errors fail without discarding stored tokens or opening a browser, and `LOGIN` keeps one `BrowserPrompt` per (state dir, issuer/client) — covered by `transient_refresh_failure_does_not_open_login_tabs…`. "Sign in once" vs a kiosk of dead Copilot CLI / Claude Code / Pi / OpenCode tabs.
- **[#328][p328]** device filters by status/platform/agent/tools (@ibalat, 12-08 11:54Z, 10 files, **+1155/−26**, closes [#327][i327]): multi-select with per-option counts, shared 90 s `isOnline` rule, alias-unified Tools plus Any/All, selection in the query string for linkable views. **No API/controller change** — client-side over `GET /api/v1/devices`, Storybook tests.
- **Nothing reached `main`** — no gateway credential-flow, Configuration-view or `website` changes, so the agentgateway demos stay accurate against **v0.8.0, not `main`**.

## Merged PRs by repo

**None in window** (`agentdesktop` 0 since 12-07; `website` 0, no commits since 10-30). Ref: [12 PRs merged 12-03][q-m], all inside v0.8.0. Opened in window instead — all open, all `mergeable_state: blocked`:

| Repo | PR # | Title | Author | Opened |
|---|---|---|---|---|
| agentdesktop | [#328][p328] | feat(controller): filter devices by status, platform, agent and tools | @ibalat | 12-08 |
| agentdesktop | [#326][p326] | prevent repeated tabs during gw oidc signin | @peterj | 12-08 |
| agentdesktop | [#323][p323] | feat(cursor): Cursor policy + telemetry hooks — new head `d071b0f`, human review | @ibalat | 12-03 |

## Watch list

- **[#323][p323] Cursor — test on a Mac when it merges:** plist at `/Library/Managed Preferences/com.todesktop.230313mzl4w4u92.plist`; an MDM-written hooks/policy file left alone and flagged as a conflict; `session.new`/`tool.use` reaching the controller; kill the daemon socket → `cursor-agent -p` still returns in ~2 s; **new:** roll back to a binary lacking `hook cursor-pre-tool-use` and confirm tool calls still run (`|| true`); dry-run on Linux/Windows must say there is no system policy file there. No gateway toggle in Configuration, `user_email` deferred, Windows GPO / Cursor Nightly out of scope — **don't demo Cursor through agentgateway off this PR.**
- **[#326][p326] + [#288][p288]** (open, @jmcshane, idle since 12-01, `dirty` → rebase): reproduce a transient IDP outage mid-refresh (no tab opens, token survives, later requests recover), then shared gateway sign-in (one tab, reopen backoff 1 h → 2 h wall-clock, "Try again" in place). Top agentgateway pair for kiosks on omni-viper.
- **Also queue for omni-viper:** [#299][p299] offline telemetry / relative socket paths, [#108][p108] Windows secret storage, DB-backed daemon config [#280][p280] and draft fleet-config API [#244][p244]; `notify` 9.0.0 in [#309][p309] changed watch/debounce semantics, so re-verifying discovery of the four harnesses is still this week's top task. **No RC staged** — if [#323][p323] lands it should define the next minor.

<!-- links -->
[c-d071]: https://github.com/agentdesktop-dev/agentdesktop/commit/d071b0ff0f6b1ff7243355d9b9155dd80c4d994e
[r080]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.0
[ci]: https://github.com/agentdesktop-dev/agentdesktop/actions/runs/48003614398
[ci-adv]: https://github.com/agentdesktop-dev/agentdesktop/actions/runs/48003614398/job/147264406518
[t-exit2]: https://github.com/agentdesktop-dev/agentdesktop/pull/323#discussion_r4831659144
[r-exit2]: https://github.com/agentdesktop-dev/agentdesktop/pull/323#discussion_r4836882144
[t-inact]: https://github.com/agentdesktop-dev/agentdesktop/pull/323#discussion_r4831533220
[t-claim]: https://github.com/agentdesktop-dev/agentdesktop/pull/323#discussion_r4825516758
[t-to]: https://github.com/agentdesktop-dev/agentdesktop/pull/323#discussion_r4825516858
[t-dry]: https://github.com/agentdesktop-dev/agentdesktop/pull/323#discussion_r4825516916
[rev-yuval]: https://github.com/agentdesktop-dev/agentdesktop/pull/323#pullrequestreview-6229024471
[rev-cop]: https://github.com/agentdesktop-dev/agentdesktop/pull/323#pullrequestreview-6221480807
[n-pin]: https://github.com/agentdesktop-dev/agentdesktop/pull/323#issuecomment-7380724836
[q-m]: https://github.com/agentdesktop-dev/agentdesktop/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-03
[p328]: https://github.com/agentdesktop-dev/agentdesktop/pull/328
[i327]: https://github.com/agentdesktop-dev/agentdesktop/issues/327
[p326]: https://github.com/agentdesktop-dev/agentdesktop/pull/326
[p323]: https://github.com/agentdesktop-dev/agentdesktop/pull/323
[p311]: https://github.com/agentdesktop-dev/agentdesktop/pull/311
[p309]: https://github.com/agentdesktop-dev/agentdesktop/pull/309
[p299]: https://github.com/agentdesktop-dev/agentdesktop/pull/299
[p288]: https://github.com/agentdesktop-dev/agentdesktop/pull/288
[p280]: https://github.com/agentdesktop-dev/agentdesktop/pull/280
[p244]: https://github.com/agentdesktop-dev/agentdesktop/pull/244
[p108]: https://github.com/agentdesktop-dev/agentdesktop/pull/108
