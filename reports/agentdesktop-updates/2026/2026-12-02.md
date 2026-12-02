# agentdesktop-updates - 2026-12-02

**No release (still v0.7.0), but `main` moved a lot on 12-01: controller limit-hit metrics on a new `metricsListener` [#290], OTel fleet-health metrics [#180], admin audit logging [#239], macOS DMG + pre-release packaging [#307]/[#297] — 5 PRs merged, all in `agentdesktop`; the agentgateway blocker [#287] is still open.**

Window: 2026-12-01 → 2026-12-02 (from `latest.md`, dated 2026-12-01, which already covered the 11-30 merges [#289]/[#259]/[#306]). Repos: `agentdesktop` (pushed 12-02), `website` (unchanged since 2026-10-30). `main` HEAD = [`2383a5a`](https://github.com/agentdesktop-dev/agentdesktop/commit/2383a5ad811d407b747e39f454cda84529e97ac6); nothing landed 12-02.

## Releases

| Repo | Tag | Published | Highlights | Link |
|---|---|---|---|---|
| agentdesktop | **v0.7.0** (latest stable, unchanged) | 2026-11-25 | Gateway JWKS on its own listener, loopback-only controller authn/authz, enrollment tokens, fleet limits, OpenCode 2 plugin, arm64 PKG | [v0.7.0](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.7.0) |
| agentdesktop | v0.6.0 | 2026-11-06 | Superseded (broken Rosetta arm64 PKG) | [v0.6.0](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.6.0) |
| website | n/a | – | no releases | – |

Nothing published in the window; no pre-release or draft newer than v0.7.0. Demo consequence: everything below is `main`-only — an omni-viper box on the 0.7.0 chart has no `/metrics`, no Audit page, no DMG. Cut a build from `main` at `2383a5a` if a demo needs them.

## Highlights

- **[#290] merged 12-01 15:06Z (@ilackarms) — the controller exports Prometheus metrics.** New optional `metricsListener` (`listen` + `limits`) serves `GET /metrics`; `agentdesktop_limit_hits_total` is labelled by listener (`fleet`, `admin`, **`gateway`**, `metrics`), limit and outcome, and `agentdesktop_connections` compares to each listener's `maxConnections`. Before this, a limit from #237 left only a throttled log line. Helm gains `metricsListener.enabled` (port, `<release>-metrics` Service, NetworkPolicy). Without it, all recording is a no-op. Demo angle: scrape it live to prove the gateway listener isn't throttled.
- **[#180] merged 12-01 21:39Z (@devmittal02) — fleet health is scrape-able, closes #183** on [#290]'s `Telemetry`: `agentdesktop_devices` (by OS, agent version, config state, last-seen), `agentdesktop_config_revision`, `agentdesktop_inventory_items`, device streams/messages, telemetry events. Device/revision/inventory come from a 30 s DB snapshot; an OTLP endpoint in the standard `OTEL_*` env turns on push with no new config field. A test asserts hostnames, users, device IDs and MCP/tool names never appear. Caveats: `metricsListen` was dropped in the rebase onto #290, and the author did not test an end-to-end scrape or OTLP push.
- **[#239] merged 12-01 19:52Z (@yuval-k) — admin audit logging (item A5).** New controller `audit` module with Postgres/SQLite migrations; `management` records actions, denials and unchecked mutations, `Auth` middleware logs events with the client's network address, and the UI gains an `AuditView`. Config schema adds trusted-proxy / `X-Forwarded-For` settings — mis-set behind a load balancer and audit rows name the proxy. Yesterday's best unshipped enterprise story is on `main`.
- **[#307] merged 12-01 17:02Z / [#297] 17:56Z (@peterj) — packaging.** Releases will ship a notarized **DMG** (`agentdesktop-macos-<arch>.dmg`, holding `Install Agent Desktop.pkg`) beside the PKG; it wraps the PKG, not the bare `.app`, so it still performs the system install (LaunchDaemon, `agentdesktop` group, `/etc/agentdesktop`). [#297] adds `--build-only`/`--bundle-only` macOS modes (sign the `.app` before the PKG) and makes WiX use the numeric version when the app version has a pre-release suffix — so `-rc1` MSIs can now be produced. Artefacts appear only from the *next* release; clears the gap flagged against [#297] yesterday.
- **agentgateway: still gated on [#287].** Updated 12-02 06:37Z by @ibalat (head `1eadd90`, +3032/−684 over 37 files), based on `main` at `762b116`, `mergeable_state: dirty`. It is what makes Copilot CLI / Claude Code / Pi / OpenCode through agentgateway work on a **token-enrolled** device: `AttachUser(id_token)`/`DetachUser` protos, `POST /v1/login` (`agentdesktop sign-in`), `POST /v1/logout`, `GET /v1/enrollment` gaining `user: signedOut | awaitingAuthentication | signedIn`, gateway credentials tagged per sign-in, and a rejected refresh token signing the user out while the device stays enrolled. Linux + macOS end-to-end runs reported; rebased onto [#289]'s `PERMISSION_DENIED` semantics. **Demo rule unchanged: enroll via the OIDC sign-in path, not a token file.**
- **No gateway-plumbing changes in the window** — the only gateway-adjacent work is [#290]'s `gateway` label. Open queue churned 12-01→12-02: new [#311] (don't reopen the browser on enrollment retries), [#280] DB-backed daemon config, [#288] shared browser sign-in across gateway credential requests, drafts [#285] and [#308].

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
|---|---|---|---|---|
| agentdesktop | [#180](https://github.com/agentdesktop-dev/agentdesktop/pull/180) | feat(controller): fleet metrics with the OpenTelemetry SDK (closes #183) | @devmittal02 | 2026-12-01 |
| agentdesktop | [#239](https://github.com/agentdesktop-dev/agentdesktop/pull/239) | Implement admin audit logging (item A5) | @yuval-k | 2026-12-01 |
| agentdesktop | [#290](https://github.com/agentdesktop-dev/agentdesktop/pull/290) | feat(controller): count limit hits and serve them on a metrics listener | @ilackarms | 2026-12-01 |
| agentdesktop | [#297](https://github.com/agentdesktop-dev/agentdesktop/pull/297) | support split macOS packaging and pre-release MSI versions | @peterj | 2026-12-01 |
| agentdesktop | [#307](https://github.com/agentdesktop-dev/agentdesktop/pull/307) | feat(macos): publish a notarized DMG wrapping the release PKG | @peterj | 2026-12-01 |

All five merged 2026-12-01 between 15:06Z and 21:39Z; merge commits include [`7a145e8`](https://github.com/agentdesktop-dev/agentdesktop/commit/7a145e8c8cb59dfbcff5734a0933a9c4adb834a0) ([#290]) and [`2383a5a`](https://github.com/agentdesktop-dev/agentdesktop/commit/2383a5ad811d407b747e39f454cda84529e97ac6) ([#180], now `main` HEAD).

`website`: **None in window** (no pushes since 2026-10-30, no releases).

## Watch list

- **[#287]** — test the instant it merges: token-enroll → `agentdesktop sign-in` → confirm Copilot CLI, Claude Code, Pi and OpenCode all reach agentgateway → `sign-out` → device keeps its ID but the credential is refused. Also check the app's status page and the controller's "Signed-in user" vs "Enrolled by" labelling.
- **Metrics rollout on omni-viper** — build ≥ `2383a5a`, set `metricsListener`, scrape `/metrics`, then set an OTLP endpoint in the env and verify push. Both [#290] and [#180] are `main`-only; the 0.7.0 chart has neither.
- **[#239] audit** — set the new trusted-proxy / `X-Forwarded-For` config before trusting recorded addresses; per-agent (harness-level) audits are still only in **[#63]**. Together they are the compliance story.
- **Packaging** — [#307]/[#297] affect the *next* release only; keep PKG for MDM today, and verify the DMG really runs the system install before demoing it to an MDM audience.
- **Still open:** [#280] DB-backed daemon config, [#288] shared gateway sign-in across credential requests (pairs with [#287]), [#285] removing inactive devices (draft), [#311] enrollment browser retries (new 12-02), [#308] goose discovery (draft, mac-only), [#203] sandboxed launches, [#196]/[#257] Pi-for-one-user and Muse Code.

<!-- links -->
[#311]: https://github.com/agentdesktop-dev/agentdesktop/pull/311
[#307]: https://github.com/agentdesktop-dev/agentdesktop/pull/307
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
[#63]: https://github.com/agentdesktop-dev/agentdesktop/pull/63
