# agentdesktop-updates - 2026-12-10

**No new tag - but `main` gained the three things that matter for demos since yesterday: database-backed fleet configuration editing with revision history + rollback ([#280][p280]), a batch of gateway-client fixes (npm Claude Code version, stale Copilot CLI version, relative socket path breaking credential helpers) ([#299][p299]), and Devices-page filters ([#328][p328]). 11 PRs merged in one evening (12-09 17:40Z-23:02Z), 10 of them after yesterday's report; still on v0.8.1.**

Window 2026-12-09 → now: `is:pr is:merged merged:>=2026-12-09` → **11** (all `agentdesktop`); `list_commits(since=2026-12-09T14:00Z)` on `main` → same 11; `website` → **0 commits** (idle since 10-30, head `df09a23`).

## Releases

- **None in window.** Latest stable remains [v0.8.1][r081] (published 2026-12-09 07:59Z, covered yesterday: Cursor policy/telemetry hooks #323 + gateway-OIDC repeat-tab fix #326). Latest pre-release: **none** - the [release list][rlist] has no prereleases or drafts. Prior stables: [v0.8.0][r080] (12-03), [v0.7.0][r070] (11-25), [v0.6.0][r060] (11-06), [v0.5.0][r050] (10-23). `website` publishes none.
- **Consequence:** everything below is untagged `main`. The [v0.8.1...main diff][cmp] now contains [#280][p280] + [#299][p299] + [#328][p328] + 8 dependency bumps, so the next tag (v0.8.2 or v0.9.0) will carry DB-backed config - demo against a `main` build or wait for the tag, not against v0.8.1.

## Highlights

- **Fleet configuration is now editable in the browser, with history and rollback - the best new demo beat.** [#280][p280] (@peterj, merged 12-09 17:40Z, [commit `890c1ba`][c-280]) adds opt-in database storage: one-time seed import into an empty revision table, validated saves, optimistic-concurrency conflict detection (409 + "Reload latest" / "Keep my draft"), append-only revision history with author + note, restore-to-draft from any revision, and a post-save rollout panel (applied / failed / rejected / not reported, polled up to 5 min). New web YAML editor plus a Builder tab that round-trips into the YAML without destroying unmanaged keys, comments, `llmGateway.authentication` or `githubOAuth`.
- **…and it is genuinely opt-in, so today's file-based demos are unaffected.** Chart defaults to `daemonConfigMode: file`; in file mode the UI stays read-only (`PUT` → 405 `read_only_source`, history endpoints → 404) and `daemonConfig` keeps its old meaning. New Helm values: `daemonConfigMode`, `daemonConfigSeedSecret`, `daemonConfigSeedKey` (+ new `values.schema.json`).
- **Controller config got stricter - check your YAML before upgrading.** `daemonConfig.path` and `daemonConfig.database` are now mutually exclusive, `revision` is only legal with `path`, and a `daemonConfig` block with neither is rejected (`"daemonConfig must contain either path or database"`). An unparseable latest revision no longer stops the controller: it starts with an empty store, keeps devices on cached config, and surfaces `reload_error` in the UI until a valid revision is saved.
- **New API + RBAC surface to wire into any automation:** `PUT /api/v1/daemon-config`, `GET /api/v1/daemon-config/revisions`, `GET /api/v1/daemon-config/revisions/{revision}`; new permission operations `daemon-config.update` and `daemon-config.list` (admin-read covers `list`, **not** `update`); saves are audited as `daemon-config.update` and roll back if the audit row fails. DB mode needs Postgres/SQLite (new migration `0008_daemon_config_revisions.sql`); replicas share revisions via a 3 s poller.
- **Gateway clients: three fixes that directly hit the Copilot CLI / Claude Code / Pi / OpenCode story.** [#299][p299] (@ilackarms, merged 12-09 23:02Z, [commit `ee6361a`][c-299]): (a) an npm-installed **Claude Code** reported no version at all - discovery now reads the `@anthropic-ai/claude-code` manifest, and only trusts the native `versions/<v>` layout when the launcher isn't under `node_modules` (nvm/nodenv otherwise polluted it); (b) **Copilot CLI** reported its launcher's stale version - now the higher of the newest complete cached build and the manifest, matching the launcher's own rule, filtered to `universal` + this device's `<os>-<arch>` (musl-aware); (c) a **relative `daemon.socket` wrote a broken socket path into every managed tool's credential-helper command**, because each tool runs its helper from its own cwd - now made absolute at startup.
- **⚠ Behaviour change to know before an isolated-daemon demo:** a daemon whose own config file sets `telemetry` without `controller` now **refuses to load that file** (previously it installed the hooks and silently answered 424, losing every event). Controller-pushed documents are unaffected - so the breakage is limited to hand-written local/sandbox configs.
- **Supply chain in the same window:** [#299][p299] bumped `serde_json` 1.0.154 → 1.0.157, closing **RUSTSEC-2026-0649 / -0650 / -0659**, moved off the yanked `serde` 1.0.229 → 1.0.230, and fixed the dependency check that had been failing on `main` (and therefore on every open PR). `deny.toml` now allows `BSL-1.0` (Boost, not BUSL-1.1) for `xxhash-rust`, pulled in by `notify` 9 from [#309][p309]. [#333][p333] took rustls 0.23.46 → 0.23.48 (post-quantum key exchange preferred, P-384 for classical KX) and rcgen 0.14.11 (default ECDSA P-384).
- **Fleet UI: [#328][p328]** (@ibalat, merged 12-09 21:36Z, [commit `c5bb1c7`][c-328], closes [#327][i327]) - multi-select Status / Platform / Agent / Tools / Configuration filters on the Devices page, OR within a filter, AND across, Any/All tools, per-option counts ("290 of 352"), selection in the URL for deep links. Purely client-side over the existing `GET /api/v1/devices` - the perfect "find one of 352 devices" close.

## Merged PRs by repo

| Repo | PR # | Title | Author | Merged |
|---|---|---|---|---|
| agentdesktop | [#280][p280] | add database-backed daemon configuration editing | @peterj | 2026-12-09 |
| agentdesktop | [#299][p299] | fix(daemon): client version discovery, relative socket path, telemetry without a controller | @ilackarms | 2026-12-09 |
| agentdesktop | [#328][p328] | feat(controller): filter devices by status, platform, agent and tools | @ibalat | 2026-12-09 |
| agentdesktop | [#333][p333] | build(deps): bump the rust group with 6 updates (rustls, rcgen, sha2, windows-sys) | @dependabot[bot] | 2026-12-09 |
| agentdesktop | [#337][p337] | build(deps): bump the ui group in /frontend with 10 updates (storybook 11) | @dependabot[bot] | 2026-12-09 |
| agentdesktop | [#334][p334] | build(deps): bump chainguard/glibc-dynamic `92f18a7` → `4f076ea` | @dependabot[bot] | 2026-12-09 |
| agentdesktop | [#335][p335] | build(deps): bump library/node 26.13.1 → 26.14.0-bookworm | @dependabot[bot] | 2026-12-09 |
| agentdesktop | [#336][p336] | build(deps): bump library/node in /examples/enrollment | @dependabot[bot] | 2026-12-09 |
| agentdesktop | [#331][p331] | build(deps): bump softprops/action-gh-release 3.0.4 → 3.0.5 | @dependabot[bot] | 2026-12-09 |
| agentdesktop | [#332][p332] | build(deps): bump actions/setup-node 7.1.0 → 7.2.0 | @dependabot[bot] | 2026-12-09 |
| agentdesktop | [#330][p330] | build(deps): bump taiki-e/install-action 2.90.11 → 2.90.16 | @dependabot[bot] | 2026-12-09 |

`website`: **None in window** (no commits since [2026-10-30][c-ws]).

## Watch list

- **Test database mode on omni-viper.** Set `daemonConfigMode: database` (empty `daemonConfig` = start unconfigured, or supply a one-time seed) and exercise: save → rollout counters, simultaneous saves from two admins (one 409, both audited), restore an old revision, invalid YAML → 422 with the draft preserved, and the "1 enrolled daemon is older than this controller" warning. Rolling **file → database does not auto-import the file** - pass its contents as the seed or re-save via the API.
- **Verify the gateway trio before the next customer kiosk:** [#299][p299] (Copilot CLI cache version vs. `COPILOT_*` env-var cache locations, which the daemon cannot see; multi-user devices report the newest build; a daemon under emulation falls back to the manifest; no `/usr/bin/ldd` → assumed glibc) and open [#288][p288] (@jmcshane, one shared browser sign-in across gateway credential requests, [updated 12-08][u-288]).
- **Regression check the #299 behaviour change:** any device or lab config that sets `telemetry.events` with no `controller` now fails to load - re-check sandbox/laptop demos that ran the daemon standalone.
- **[#340][p340]** (@yuval-k, open, `build(controller)`: only require a built UI for release builds, updated 12-09 21:53Z) - affects how you build `main` for demos; watch for CI changes after #280 added a Postgres service to the check job.
- **Also queued (open, [14 total][q-open]):** [#285][p285] prune inactive devices (draft), [#308][p308] goose support (draft), [#244][p244] fleet-config API design (draft - #280 implements part of it; mode switching tracked in issue [#279][i279]), [#63][p63] per-agent access audits, [#203][p203] sandboxed launches, [#162][p162] per-device PAC, [#257][p257] Muse Code, [#196][p196] Pi for one configured user, [#108][p108] Windows secret storage. No RC staged; the next tag is likely driven by #280's follow-ups.

<!-- links -->
[r081]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1
[rlist]: https://github.com/agentdesktop-dev/agentdesktop/releases
[cmp]: https://github.com/agentdesktop-dev/agentdesktop/compare/v0.8.1...main
[r080]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.0
[r070]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.7.0
[r060]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.6.0
[r050]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.5.0
[p280]: https://github.com/agentdesktop-dev/agentdesktop/pull/280
[c-280]: https://github.com/agentdesktop-dev/agentdesktop/commit/890c1ba69307667ac3356dc71af9f05ea59d7b31
[p299]: https://github.com/agentdesktop-dev/agentdesktop/pull/299
[c-299]: https://github.com/agentdesktop-dev/agentdesktop/commit/ee6361a5a97489414fed79177b4d5f7e853d140e
[p328]: https://github.com/agentdesktop-dev/agentdesktop/pull/328
[c-328]: https://github.com/agentdesktop-dev/agentdesktop/commit/c5bb1c7445014376a07e0f95e7413891660294d3
[i327]: https://github.com/agentdesktop-dev/agentdesktop/issues/327
[p333]: https://github.com/agentdesktop-dev/agentdesktop/pull/333
[p337]: https://github.com/agentdesktop-dev/agentdesktop/pull/337
[p334]: https://github.com/agentdesktop-dev/agentdesktop/pull/334
[p335]: https://github.com/agentdesktop-dev/agentdesktop/pull/335
[p336]: https://github.com/agentdesktop-dev/agentdesktop/pull/336
[p331]: https://github.com/agentdesktop-dev/agentdesktop/pull/331
[p332]: https://github.com/agentdesktop-dev/agentdesktop/pull/332
[p330]: https://github.com/agentdesktop-dev/agentdesktop/pull/330
[p309]: https://github.com/agentdesktop-dev/agentdesktop/pull/309
[p340]: https://github.com/agentdesktop-dev/agentdesktop/pull/340
[p288]: https://github.com/agentdesktop-dev/agentdesktop/pull/288
[u-288]: https://github.com/agentdesktop-dev/agentdesktop/pull/288#issueevent
[p285]: https://github.com/agentdesktop-dev/agentdesktop/pull/285
[p308]: https://github.com/agentdesktop-dev/agentdesktop/pull/308
[p244]: https://github.com/agentdesktop-dev/agentdesktop/pull/244
[i279]: https://github.com/agentdesktop-dev/agentdesktop/issues/279
[p63]: https://github.com/agentdesktop-dev/agentdesktop/pull/63
[p203]: https://github.com/agentdesktop-dev/agentdesktop/pull/203
[p162]: https://github.com/agentdesktop-dev/agentdesktop/pull/162
[p257]: https://github.com/agentdesktop-dev/agentdesktop/pull/257
[p196]: https://github.com/agentdesktop-dev/agentdesktop/pull/196
[p108]: https://github.com/agentdesktop-dev/agentdesktop/pull/108
[q-open]: https://github.com/agentdesktop-dev/agentdesktop/pulls?q=is%3Apr+is%3Aopen
[c-ws]: https://github.com/agentdesktop-dev/website/commit/df09a2304e0264ed406fe349e5f1bc0a9ac00626
