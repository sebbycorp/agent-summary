# agentdesktop-updates - 2026-11-30

**[#306] merged — the Helm chart finally takes `extraEnv`/`extraVolumes`/`extraVolumeMounts`, so injecting a private CA for agentgateway/OIDC traffic needs no patched chart; the Dependabot queue frozen since 11-25 was cleared (4 of 5) and `main` moved off `2b5a7e5` to [`3809bb4`](https://github.com/agentdesktop-dev/agentdesktop/commit/3809bb45b8c8cf00d2b1859ee2afe8c4c86fa243); two PRs opened today ([#307] notarized DMG, [#308] goose discovery); the [#289] → [#287] gateway-credential pair is three days idle.**

Window: 2026-11-29 → 2026-11-30 (from `latest.md`, dated 2026-11-29). Repos: `agentdesktop` (pushed 11-30), `website` (unchanged since 2026-10-30).

## Releases

| Repo | Tag | Published | Highlights | Link |
|---|---|---|---|---|
| agentdesktop | **v0.7.0** (latest stable, unchanged) | 2026-11-25 | Gateway JWKS on own listener, loopback-only controller authn/authz, enrollment tokens, fleet limits, OpenCode 2 plugin, arm64 PKG w/o Rosetta 2 | [v0.7.0][r070] |
| agentdesktop | v0.6.0 | 2026-11-06 | Superseded (broken Rosetta arm64 PKG) | [v0.6.0][r060] |
| website | n/a | – | no releases | – |

Nothing published in the window; still no pre-release or draft ([#297]'s `-rc` packaging has produced no artifacts). omni-viper stays on v0.7.0 — no upgrade warranted from that alone. Demo artifacts (controller image + chart 0.7.0, signed MSI, notarized PKG, Linux binaries, Sigstore provenance) unchanged from yesterday.

## Highlights

- **[#306] merged (11-30 12:46Z, @Darkflame72) — chart `extraEnv`/`extraVolumes`/`extraVolumeMounts`.** The one that matters for us: closes #305 and #270 and is the clean way to mount an internal CA bundle in the controller pod (`SSL_CERT_FILE` + a `hostPath` of the system CA bundle). **Chart-only on `main` — the shipped 0.7.0 chart still needs patching for a private issuer until you build from `main` or a post-v0.7.0 tag.** Also fixes the Kubernetes docs pointing at the wrong chart location.
- **`main` is no longer frozen** — five commits landed 11-30 between 08:20Z and 12:46Z, so a build of `main` today is ahead of v0.7.0 for the first time in five days.
- **The Dependabot backlog stuck since 11-25 merged in one pass** ([#300], [#301], [#302], [#303]) — CI/toolchain and base-image only (`rust-cache` 2.9.3, `install-action` 2.90.8, `chainguard/glibc-dynamic` `eaa0c37`, frontend `ui` group of 8 incl. Tauri CLI 2.12.6). Nothing to re-verify in a demo.
- **[#304] was *not* taken.** `notify` 8.2.2 → **9.0.0** is breaking (`Watcher::watched_paths`, `PathOp` non-exhaustive, `Config` no longer `Copy`) plus `notify-debouncer-full` 0.7→0.8 (needs Rust 1.91). Expect churn in the file-watch inventory refresh when it lands.
- **New: [#307] notarized DMG for macOS** (11-30 08:36Z, @peterj, not draft, +68/−13). Wraps the stapled PKG — not the bare `.app` — as `agentdesktop-macos-<arch>.dmg` (`Install Agent Desktop.pkg`), Developer-ID-signed, notarized, stapled, checksummed, so it performs the same system install (LaunchDaemon, `agentdesktop` group, `/etc/agentdesktop`). Staple-with-retry factored into `.github/scripts/staple-macos.sh`. A DMG is friendlier to hand a customer than a PKG on a share. `mergeable_state: blocked`.
- **New: [#308] goose discovery + managed config** (11-30 13:24Z, @Darkflame72, **draft**, +857/−26, 16 files). Discovers goose CLI and goose Desktop separately, one shared config; requires user mode. Desktop discovery still missing, Windows/Linux untested (mac only). Extends the managed-tool list past the current four — same space as [#257] (Muse Code) and [#196] (daemon managing Pi).
- **The agentgateway blocker hasn't moved.** [#287] (AttachUser/DetachUser, @ibalat) and [#289] (@yuval-k) last touched **11-27 10:57Z** — third idle day. **Copilot CLI / Claude Code / Pi / OpenCode through agentgateway still only work on an OIDC (user-signed-in) enrolled device; `GetLlmGatewayCredential` on a token-enrolled device returns `FAILED_PRECONDITION`.** Keep demos on the sign-in path. [#289] is `clean`, waiting on @ilackarms; [#287] is `blocked` and based on the now-stale `2b5a7e5`, so it needs a rebase onto `3809bb4`.
- **Review activity on [#239]** (admin audit logging, @yuval-k) — updated 11-30 13:02Z, newest commit still 11-25. Best unshipped enterprise story: append-only `admin_audit_events` (triggers reject UPDATE/DELETE), `action.attempted`/`completed`/`authorization.denied`, fail-closed 503 `audit_unavailable`, `audit.read`, `GET /api/v1/audit`, an Audit UI page.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
|---|---|---|---|---|
| agentdesktop | [#306](https://github.com/agentdesktop-dev/agentdesktop/pull/306) | feat(helm): support extra env vars, volumes and volume mounts | @Darkflame72 | 2026-11-30 |
| agentdesktop | [#303](https://github.com/agentdesktop-dev/agentdesktop/pull/303) | build(deps): bump the ui group in /frontend with 8 updates | @dependabot[bot] | 2026-11-30 |
| agentdesktop | [#302](https://github.com/agentdesktop-dev/agentdesktop/pull/302) | build(deps): bump chainguard/glibc-dynamic `3359c6b`→`eaa0c37` | @dependabot[bot] | 2026-11-30 |
| agentdesktop | [#301](https://github.com/agentdesktop-dev/agentdesktop/pull/301) | build(deps): bump taiki-e/install-action 2.90.3→2.90.8 | @dependabot[bot] | 2026-11-30 |
| agentdesktop | [#300](https://github.com/agentdesktop-dev/agentdesktop/pull/300) | build(deps): bump Swatinem/rust-cache 2.9.2→2.9.3 | @dependabot[bot] | 2026-11-30 |

`website`: **None in window** (no pushes since 2026-10-30).

## Watch list

- **[#306] follow-through** — build the chart from `main` (`3809bb4`) and test on omni-viper: `extraEnv.SSL_CERT_FILE` + CA `hostPath`, confirm the controller trusts a private issuer for gateway/OIDC traffic.
- **[#289]** — mergeable, awaiting review we could nudge. Revoked/removed-issuer token → `PERMISSION_DENIED` (device keeps identity/ID) until the token file's SHA-256 changes; per-issuer `publicKeys` rotation; token issuer/ID in the UI. **Known churn:** pre-#289 token devices re-enroll once under a new device ID — snapshot the fleet list first. Helm still has no `enrollmentTokens` values.
- **[#287]** — the gateway-credential unblock: `POST /v1/login` (`agentdesktop sign-in`), `POST /v1/logout`, `GET /v1/enrollment` gains `user: signedOut | awaitingAuthentication | signedIn`, credentials tagged per sign-in. Order #289 → #287; needs rebase. Test when it lands: token-enroll → sign-in → all four tools reach agentgateway.
- **[#307]** — if it merges before the next release, verify the DMG installs the LaunchDaemon + `/etc/agentdesktop` identically to the PKG and that `spctl` accepts it; use it for the macOS hand-out. **[#308]** — watch for Desktop discovery and Windows/Linux results; user-mode-only shares assumptions with [#196].
- **[#239]** — active today; the Audit page + `GET /api/v1/audit` is the best new enterprise demo once it lands. **[#304]** — run the file-watch inventory regression the moment `notify` 9 is taken.
- **[#299]** (draft, unchanged since 11-25) — highest-impact open item for gateway demos: newest complete cached Copilot build, version for npm-installed Claude Code, relative `daemon.socket` made absolute at startup (fixes "it asks me to sign in and nothing happens"), daemon refuses `telemetry` without `controller`. Windows/Linux Copilot paths untested.
- **No movement:** [#288] (shared browser sign-in across gateway credential requests), [#285] (needs rebase onto v0.7.0), [#280] (DB-backed daemon config + YAML editor), [#290] vs [#180] (Prometheus-vs-OTel — don't build dashboards until one wins), [#297] (split macOS packaging, numeric MSI versions), [#259] (`allowedGatewayOrigins` fail-closed but free-form program URLs like `ANTHROPIC_BASE_URL` unchecked), [#257], [#196], [#203] (updated 11-30 07:17Z), [#162].

<!-- links -->
[r070]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.7.0
[r060]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.6.0
[#308]: https://github.com/agentdesktop-dev/agentdesktop/pull/308
[#307]: https://github.com/agentdesktop-dev/agentdesktop/pull/307
[#306]: https://github.com/agentdesktop-dev/agentdesktop/pull/306
[#305]: https://github.com/agentdesktop-dev/agentdesktop/issues/305
[#304]: https://github.com/agentdesktop-dev/agentdesktop/pull/304
[#303]: https://github.com/agentdesktop-dev/agentdesktop/pull/303
[#302]: https://github.com/agentdesktop-dev/agentdesktop/pull/302
[#301]: https://github.com/agentdesktop-dev/agentdesktop/pull/301
[#300]: https://github.com/agentdesktop-dev/agentdesktop/pull/300
[#299]: https://github.com/agentdesktop-dev/agentdesktop/pull/299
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
