# agentdesktop-updates - 2026-12-12

**Quiet on `main` again - 0 merged PRs, 0 commits, still v0.8.1 - but the Goose adapter ([#308][p308]) came alive overnight with four commits (Windows config dir, reconcile count, regenerated schema): the first new agentgateway client surface since #299.**

Window since the 12-11 report (`is:pr is:merged merged:>=2026-12-11`, `list_commits(since=2026-12-11T00:00Z)`): **0 merged PRs and 0 commits to `main` in either repo**, no new tag or prerelease. The only movement is pushes on [#308][p308] (updated 2026-12-12 00:52:57Z).

## Releases

- **None in window.** Latest stable remains [v0.8.1][r081] (published 2026-12-09 07:59:15Z); the [release list][rlist] shows **no prereleases and no drafts**, so nothing is staged for v0.8.2 / v0.9.0.
- Prior stables: [v0.8.0][r080] (12-03), [v0.7.0][r070] (11-25), [v0.6.0][r060] (11-06), [v0.5.0][r050] (10-23). `website` publishes none and has had no commits since [2026-10-30][c-ws].
- **Demo consequence:** unchanged - `main` head is still [ee6361a][c-299] (#299). Build from `main`, not v0.8.1, to show [#280][p280] (database-backed fleet config), [#299][p299] (gateway client versions + socket path), [#328][p328] (Devices-page filters).

## Highlights

- **Goose joins the managed-tool roster (PR, not merged).** [#308][p308] (@Darkflame72, 16 files, **+966/−26**, 7 commits) adds `crates/agent/src/provider/goose/{mod,discovery,reconcile}.rs`: CLI version via `goose --version`, and Goose **Desktop** inventoried separately as `goose-desktop` (macOS `/Applications/Goose.app`, Windows `AppData/Local/Programs/Goose`, Linux `/opt/Goose`), version read from the Electron `app.asar` - discovered but **never managed**, since Desktop shares the CLI's config file. Demo angle: a second Block-family CLI in the same gateway story as Copilot CLI / Claude Code / Pi / OpenCode.
- **agentgateway-relevant: Goose rides the credential helper, no stored token.** Writes Goose's OpenAI-compatible custom provider to `custom_providers/custom_agentdesktop.json` (`base_url = <gateway>/v1`); with `llmGateway.authentication` set it uses Goose's native **command-auth hook** - `agentdesktop --socket <sock> credential --client-id goose`, `refresh_interval: 60`, `timeout_seconds: 30` - so no token lands in Goose's config. Both files `0600` and redacted from dry-run diffs. For a controller-JWT gateway, add `goose` to `llmGateway.authentication.allowedClientIds` (new `examples/standalone/README.md` section).
- **New config surface = schema change worth testing.** Adds `daemon.goose.config` (local-only; rejected in a controller-pushed document and in system mode) and `programs.goose { useLlmGateway, model, dynamicModels, managedConfig }` plus `GooseConfig`/`GooseStartupConfig` in `schema/daemon-config.json|md`. `managedConfig` uses Goose's native UPPERCASE keys (`GOOSE_MODE`, …) merged into `config.yaml`; generated gateway values (`active_provider`, `GOOSE_PROVIDER`, `GOOSE_MODEL`) win on overlap. Validation: **"Goose requires model when llmGateway is configured"**; sandbox + Goose is a hard error.
- **`dynamicModels` defaults to `false`** - only the configured model is exposed unless you opt in. Decide before a kiosk demo so the model picker isn't unexpectedly short.
- **Shared plumbing to regression-test:** `JsonFormat::Yaml` added to `provider/json_merge.rs` (new read *and* write path via `serialize()`), `MANAGED_PROGRAMS` grows 9 → 10, goose threaded through `apply_program_choice`, `programs_use_llm_gateway`, `configured_programs`. System mode reports goose **inactive with a `--user` reason** and leaves the user's `config.yaml` untouched (new test).
- **Overnight commits on #308** (12-12 00:27-00:45Z): merge of `main`, `fix(goose): use Windows config directory`, `fix(reconcile): include cursor in managed program count`, `fix(schema): regenerate Goose config schema`. Still **`mergeable_state: blocked`, 0 review comments** - near-ready but unreviewed.
- **No breaking changes on `main`.** The only fresh behaviour change is still [#299][p299]'s: an isolated daemon whose own config sets `telemetry` without `controller` now refuses to load that file (controller-pushed documents unaffected).

## Merged PRs by repo

**None in window.** No pull request was merged into `agentdesktop` or `website` on or after 2026-12-11, and no commit reached `main` (last: [ee6361a][c-299], 2026-12-09 23:02:15Z, #299). `website`: none; no commits since [2026-10-30][c-ws] (agentgateway integration blog series).

## Watch list

- **[#308][p308] Goose - stand this up on omni-viper.** If it lands, add to the demo matrix: `programs.goose: {useLlmGateway: true, model: …}` under `--user`; verify `custom_providers/custom_agentdesktop.json`, `GOOSE_PROVIDER=custom_agentdesktop`, and that removing the program restores the user's prior `GOOSE_PROVIDER`/`GOOSE_MODEL` (the PR's own restore test). Gaps to call out: **no MCP/skill discovery, no telemetry, no sandbox** for Goose (provider README matrix).
- **Goose config-dir edge cases:** honours `GOOSE_PATH_ROOT`, macOS `Library/Application Support/Block/goose`, Windows `%APPDATA%/Block/goose/config` (the fresh 12-12 fix), Linux `$XDG_CONFIG_HOME/goose` - a relocated profile is invisible to the daemon; `custom_providers` always resolves relative to the config dir even when `daemon.goose.config` is overridden.
- **[#342][p342] OIDC refresh loop** - open, still `mergeable_state: blocked`, last touched 12-10 17:29Z. Recovery becomes one silent refresh per stable stream (`STABLE_STREAM` 60 s), then re-enrollment; author ran `cargo test -p agentdesktop-agent --lib` (512 passed) on macOS but skipped Docker provider tests. Same PR flags a macOS-only lint break: `crates/agentdesktop/src/main.rs:707` deprecated `TrayIconBuilder::icon_as_template` (CI lints Ubuntu only).
- **`brace-expansion` bump still homeless** - [#341][p341] closed unmerged 12-10 while a draft; CVE-2026-102276/-102277/-102278 remain flagged on `main` (dev-only Storybook docgen path; shipped artifacts unaffected, but it surfaces in customer security reviews).
- **Database-backed config still untagged** - re-run [#280][p280]: `daemonConfigMode: database`, save → rollout counters, two concurrent admin saves (one 409 + "Reload latest"), restore a revision, invalid YAML → 422 with draft kept; file → database does **not** auto-import, pass a seed.
- **[#299][p299] gateway-trio limits:** env-var cache locations (`COPILOT_*`, `XDG_CACHE_HOME`) invisible to the daemon; multi-user devices report the newest build *any* user has; emulated daemon falls back to the manifest; Linux without `/usr/bin/ldd` assumed glibc. Windows/Linux cache paths and the musl branch untested by the author.
- **Queued, untouched in window:** [#288][p288] (shared browser sign-in across gateway credential requests), [#340][p340], [#285][p285], [#244][p244], [#260][p260], [#63][p63], [#203][p203], [#162][p162], [#257][p257] Muse Code, [#196][p196] Pi for one user, [#108][p108]. Full list: [open PRs][q-open].

<!-- links -->
[r081]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1
[rlist]: https://github.com/agentdesktop-dev/agentdesktop/releases
[r080]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.0
[r070]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.7.0
[r060]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.6.0
[r050]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.5.0
[p308]: https://github.com/agentdesktop-dev/agentdesktop/pull/308
[p342]: https://github.com/agentdesktop-dev/agentdesktop/pull/342
[p341]: https://github.com/agentdesktop-dev/agentdesktop/pull/341
[p280]: https://github.com/agentdesktop-dev/agentdesktop/pull/280
[p328]: https://github.com/agentdesktop-dev/agentdesktop/pull/328
[p288]: https://github.com/agentdesktop-dev/agentdesktop/pull/288
[p340]: https://github.com/agentdesktop-dev/agentdesktop/pull/340
[p285]: https://github.com/agentdesktop-dev/agentdesktop/pull/285
[p244]: https://github.com/agentdesktop-dev/agentdesktop/pull/244
[p260]: https://github.com/agentdesktop-dev/agentdesktop/pull/260
[p63]: https://github.com/agentdesktop-dev/agentdesktop/pull/63
[p203]: https://github.com/agentdesktop-dev/agentdesktop/pull/203
[p162]: https://github.com/agentdesktop-dev/agentdesktop/pull/162
[p257]: https://github.com/agentdesktop-dev/agentdesktop/pull/257
[p196]: https://github.com/agentdesktop-dev/agentdesktop/pull/196
[p108]: https://github.com/agentdesktop-dev/agentdesktop/pull/108
[q-open]: https://github.com/agentdesktop-dev/agentdesktop/pulls?q=is%3Apr+is%3Aopen
[c-299]: https://github.com/agentdesktop-dev/agentdesktop/commit/ee6361a5a97489414fed79177b4d5f7e853d140e
[c-ws]: https://github.com/agentdesktop-dev/website/commit/df09a2304e0264ed406fe349e5f1bc0a9ac00626
