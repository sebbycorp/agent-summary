# agentdesktop-updates - 2026-12-05

**agentdesktop v0.8.0 shipped 12-03 18:34Z — the agentgateway sign-in fix [#287] is finally in a release, with admin audit logging and OTel fleet metrics; 12 PRs merged (2 human, 10 dependabot); open PR [#323] adds Cursor policy + telemetry hooks.**

Window: 2026-12-03 → 2026-12-05 (previous `latest.md`, dated 12-03, covered through `768204b`/[#287]). Repos: `agentdesktop` (pushed 12-03), `website` (unchanged since 2026-10-30).

## Releases

| Repo | Tag | Published | Highlights | Link |
|---|---|---|---|---|
| agentdesktop | **v0.8.0** — new latest stable | 2026-12-03 | Sign-in on token-enrolled devices [#287], admin audit logging [#239], OTel fleet metrics [#180], limit-hit metrics [#290], config limits [#259], Helm extra env/volumes [#306], notarized macOS DMG [#307] | [v0.8.0](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.0) |
| agentdesktop | v0.7.0 (prior) | 2026-11-25 | Superseded — cannot sign a user in on a token-enrolled device | [v0.7.0](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.7.0) |
| website | n/a | – | no releases | – |

No pre-release or draft exists — `list_releases` ends at v0.8.0. Changelog: [`v0.7.0...v0.8.0`](https://github.com/agentdesktop-dev/agentdesktop/compare/v0.7.0...v0.8.0). Artifacts: controller image `agentdesktop-controller:v0.8.0`, chart `oci://ghcr.io/agentdesktop-dev/charts/agentdesktop-controller:0.8.0`, amd64/arm64 binaries for Linux/macOS/Windows, static headless Linux binaries (RHEL 8), signed MSIs, notarized macOS PKG + DMG.

## Highlights

- **The agentgateway demo no longer needs a `main` build.** Everything the 12-03 report flagged — `agentdesktop sign-in` / `POST /v1/login`, new `AttachUser`/`DetachUser` RPCs, `sign-out` keeping the device enrolled — is released in v0.8.0 via [#287].
- **Compliance story is now releasable**: admin audit logging [#239], fleet metrics on the OpenTelemetry SDK [#180] and limit-hit counters on a metrics listener [#290] shipped in the same tag as the gateway fix. Pair with open [#63] for "who used which agent, and who changed what".
- **Hardening shipped**: control-plane threat model with enforced local configuration limits [#259] and enrollment-token follow-ups [#289] — out-of-range local config now fails closed.
- **Ops**: the Helm controller takes extra env vars, volumes and mounts [#306] (first contribution by @Darkflame72) — mount an agentgateway CA or OTLP collector config without a custom image. macOS gains a notarized DMG [#307] and pre-release MSI versioning [#297].
- **Enrollment UX fix [#311]** (@peterj, merge [`50e84d1`](https://github.com/agentdesktop-dev/agentdesktop/commit/50e84d1759eb8869f2e61d4b2a7a4a07a9af8473)): user-mode enrollment retries after a sign-in timeout no longer open a new browser tab each time; the landing page keeps serving the latest authorization URL. Browser still opens after early failures, launcher errors, or a sign-in following logout (author verified 3 attempts → 1 tab). Kills the tab pile-up in live demos.
- **Dependency churn that touches the agent.** [#309] pulled 16 Rust updates including **`notify` 8.2.2 → 9.0.0 (major)**, `notify-debouncer-full` 0.7 → 0.8, `hyper` 1.13.0, `tauri` 2.13.0, `sqlx` 0.9.1. Upstream notify 9 is genuinely breaking (`new_debouncer_opt` takes a `Config`, `watched_paths` returns `WatchedPath`, `FileIdCache::add_single_path` required, MSRV 1.91) and the agent's file-watch/discovery moved with it — smoke-test discovery of Claude Code, Copilot CLI, Pi, OpenCode on 0.8.0. [#314]: vite 8.4.0, tauri 2.13.0.
- **New: Cursor becomes a managed, visible tool — [#323]** (@ibalat, opened 12-03, open, 4 review comments). `programs.cursor` passes Cursor's own policy names (`AllowedTeamId`, `UpdateMode`, …) through like `programs.claudeDesktop`; on macOS written to `/Library/Managed Preferences/com.todesktop.230313mzl4w4u92.plist`. With `telemetry.events` the daemon writes Cursor's enterprise `hooks.json` (`sessionStart`, `preToolUse`), reported by new `agentdesktop hook cursor-session-start` / `hook cursor-pre-tool-use [--include-input]` as `session.new` / `tool.use` for `cursor`. Hooks are **fail-open** (always exit 0, never veto a tool call); files carry an owner marker so an MDM-written file is left alone; user-mode daemons report it inactive; the controller lists Cursor **without** a gateway toggle. Out of scope: `user_email` forwarding, Windows GPO, Linux `~/.cursor/policy.json`.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
|---|---|---|---|---|
| agentdesktop | [#311] | avoid reopening browser on enrollment retries | @peterj | 2026-12-03 |
| agentdesktop | [#324] | update `pin-project-lite` ([`2f785c1`](https://github.com/agentdesktop-dev/agentdesktop/commit/2f785c10b45972600eabebe7e629242808c01943)) | @yuval-k | 2026-12-03 |
| agentdesktop | [#309] | rust group, 16 updates (notify 8→9, hyper 1.13, tauri 2.13) | @dependabot[bot] | 2026-12-03 |
| agentdesktop | [#314] | ui group in /frontend, 13 updates (vite 8.4) | @dependabot[bot] | 2026-12-03 |
| agentdesktop | [#313] | sigstore/cosign-installer 4.1.3 → 4.1.4 | @dependabot[bot] | 2026-12-03 |

+7 more dependabot bumps — [#312], [#315], [#316], [#317], [#318], [#319], [#320]. [All 12 merged in window](https://github.com/agentdesktop-dev/agentdesktop/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-03); all are in v0.8.0. `website`: **None in window**. No commits outside a PR and none after 2026-12-03 17:36Z, so `main` HEAD is [`50e84d1`](https://github.com/agentdesktop-dev/agentdesktop/commit/50e84d1759eb8869f2e61d4b2a7a4a07a9af8473), inside v0.8.0.

## Watch list

- **Move omni-viper to v0.8.0 + chart 0.8.0 as one pair.** Run the gateway flow: token-enroll → `agentdesktop sign-in` → Copilot CLI, Claude Code, Pi, OpenCode each get a credential through agentgateway → `sign-out` → device keeps its ID, credential refused. Keep **one build per fleet**: the `identity.json`/`session.json` split from [#287] is unreadable by ≤0.7.0, so a mixed or downgraded device re-enrols.
- **Smoke-test agent discovery after [#309]** — notify 8→9 changes watch/debounce semantics; confirm the four harnesses' installs and config edits are still detected and reported.
- **Test [#323] (Cursor) on a Mac before merge**: policy lands in the Managed Preferences plist, `hooks.json` carries the owner marker, `session.new`/`tool.use` reach the controller, hook exits 0 with the daemon socket down. No gateway toggle for Cursor yet — don't demo Cursor through agentgateway off this PR.
- **[#288]** (open, @jmcshane) shares one browser sign-in across gateway credential requests — the follow-up to [#287] for kiosk/shared devices.
- **Still open, unchanged**: [#280] DB-backed daemon config, [#63] per-agent audits, [#203] sandboxed launches, [#308] goose discovery (draft), [#285] remove inactive devices (draft), [#196] Pi for one user, [#257] Muse Code, [#162] per-device browser PAC.

<!-- links -->
[#323]: https://github.com/agentdesktop-dev/agentdesktop/pull/323
[#324]: https://github.com/agentdesktop-dev/agentdesktop/pull/324
[#320]: https://github.com/agentdesktop-dev/agentdesktop/pull/320
[#319]: https://github.com/agentdesktop-dev/agentdesktop/pull/319
[#318]: https://github.com/agentdesktop-dev/agentdesktop/pull/318
[#317]: https://github.com/agentdesktop-dev/agentdesktop/pull/317
[#316]: https://github.com/agentdesktop-dev/agentdesktop/pull/316
[#315]: https://github.com/agentdesktop-dev/agentdesktop/pull/315
[#314]: https://github.com/agentdesktop-dev/agentdesktop/pull/314
[#313]: https://github.com/agentdesktop-dev/agentdesktop/pull/313
[#312]: https://github.com/agentdesktop-dev/agentdesktop/pull/312
[#311]: https://github.com/agentdesktop-dev/agentdesktop/pull/311
[#309]: https://github.com/agentdesktop-dev/agentdesktop/pull/309
[#308]: https://github.com/agentdesktop-dev/agentdesktop/pull/308
[#307]: https://github.com/agentdesktop-dev/agentdesktop/pull/307
[#306]: https://github.com/agentdesktop-dev/agentdesktop/pull/306
[#297]: https://github.com/agentdesktop-dev/agentdesktop/pull/297
[#290]: https://github.com/agentdesktop-dev/agentdesktop/pull/290
[#289]: https://github.com/agentdesktop-dev/agentdesktop/pull/289
[#288]: https://github.com/agentdesktop-dev/agentdesktop/pull/288
[#287]: https://github.com/agentdesktop-dev/agentdesktop/pull/287
[#285]: https://github.com/agentdesktop-dev/agentdesktop/pull/285
[#280]: https://github.com/agentdesktop-dev/agentdesktop/pull/280
[#259]: https://github.com/agentdesktop-dev/agentdesktop/pull/259
[#257]: https://github.com/agentdesktop-dev/agentdesktop/pull/257
[#239]: https://github.com/agentdesktop-dev/agentdesktop/pull/239
[#203]: https://github.com/agentdesktop-dev/agentdesktop/pull/203
[#196]: https://github.com/agentdesktop-dev/agentdesktop/pull/196
[#180]: https://github.com/agentdesktop-dev/agentdesktop/pull/180
[#162]: https://github.com/agentdesktop-dev/agentdesktop/pull/162
[#63]: https://github.com/agentdesktop-dev/agentdesktop/pull/63
