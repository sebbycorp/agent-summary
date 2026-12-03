# agentdesktop-updates - 2026-12-03

**The agentgateway blocker is gone: [#287] merged 12-02 20:14Z — a user can now sign in on a *token-enrolled* device (`agentdesktop sign-in`, `POST /v1/login`, new `AttachUser`/`DetachUser` RPCs) and Copilot CLI / Claude Code / Pi / OpenCode get a gateway credential while the device keeps its identity. No release (still v0.7.0); 1 PR merged, `main` now at [`768204b`].**

Window: 2026-12-02 → 2026-12-03 (from `latest.md`, dated 2026-12-02, which already covered the 12-01 merges [#180]/[#239]/[#290]/[#297]/[#307]). Repos: `agentdesktop` (pushed 12-03), `website` (unchanged since 2026-10-30, no releases).

## Releases

| Repo | Tag | Published | Highlights | Link |
|---|---|---|---|---|
| agentdesktop | **v0.7.0** (latest stable, unchanged) | 2026-11-25 | Gateway JWKS on its own listener, loopback-only controller authn/authz, enrollment tokens, fleet limits, OpenCode 2 plugin, arm64 PKG | [v0.7.0](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.7.0) |
| agentdesktop | v0.6.0 | 2026-11-06 | Superseded (broken Rosetta arm64 PKG) | [v0.6.0](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.6.0) |
| website | n/a | – | no releases | – |

Nothing published in the window, and no pre-release or draft newer than v0.7.0 — `list_releases` still ends at v0.7.0. So **everything below is `main`-only**: an omni-viper box on the 0.7.0 chart cannot sign a user in on a token-enrolled device at all. Build `main` at `768204b` for that demo.

## Highlights

- **agentgateway is unblocked on token-enrolled devices — [#287]** (@ibalat, merge [`768204b`](https://github.com/agentdesktop-dev/agentdesktop/commit/768204ba9016ed9ab22060db279c70ff3d60bc3c)). Before this, a device enrolled from an enrollment token had no user, so `GetLlmGatewayCredential` returned `FAILED_PRECONDITION` ("sign in to use the LLM gateway") and every harness behind agentgateway failed. Now: `POST /v1/login` (CLI `agentdesktop sign-in`) runs the same OIDC browser or device-authorization flow as enrollment and returns the URL/user code; the daemon then calls `AttachUser(id_token)` over mTLS with the access token as Bearer; `GET /v1/enrollment` stays `enrolled` and adds `user: signedOut | awaitingAuthentication | signedIn`. Sign-out (`agentdesktop sign-out`, `POST /v1/logout`) calls the new `DetachUser` and **keeps the device enrolled** — it no longer re-enrols under a new key, which was the behaviour [#267] flagged.
- **Controller enforces who the gateway credential is for.** `gateway_credential_user` requires the bearer access token to match the stored signed-in user (`PERMISSION_DENIED` for another user's token, `UNAUTHENTICATED` when the IdP rejects it, `FAILED_PRECONDITION` when nobody is signed in). A browser sign-in's ID-token nonce must be the SHA-256 of the device certificate's SPKI, so a sign-in made for another key can't attach. `Connect`, `RenewDeviceCertificate` and `GetDeviceUsage` still take the certificate alone — **the device keeps reporting after the user's session ends**, so fleet visibility doesn't go dark on sign-out. Demo angle: `sign-in` → four harnesses reach the gateway → `sign-out` → device ID survives, credential refused.
- **API/config changes to watch.** `crates/proto/proto/fleet.proto` gains `AttachUser`/`DetachUser`; both are added to `fleet_limits` as `RpcClass::Device` (they count against device limits). `EnrollmentStatus` gains `user`, and its string values are now constants. **`controller.enrollmentTokenPath` can now be combined with `deviceAuthorization`** — the old config error was removed, and `deviceAuthorization` then selects how the user signs in afterwards (`schema/daemon-config.json` regenerated).
- **Breaking to downgrade: the OIDC session moved out of `identity.json`.** New `crates/agent/src/session.rs` (977 lines) + a separate `session.json` in the state dir; `identity.json` now stores device ID, certificate and *how it enrolled* (`userSignIn` | `enrollmentToken`), and legacy files are migrated on first load. Docs state plainly: "An earlier version cannot read the new `identity.json`; after a downgrade the device enrolls again" — **pin one build per demo fleet**. Gateway credential caching is tagged by device ID **+ sign-in ID**, so another user's sign-in never reuses a cached token. A rejected refresh token signs the user out (best-effort `DetachUser`) and keeps the device.
- **Shared devices now show the right human.** Controller UI labels a token-enrolled device's user "Signed-in user", not "Enrolled by" (`DeviceTable.tsx`, `DeviceView.tsx`), and `database.set_device_user` replaces whoever signed in last. Desktop app status page gains the User row with Sign in / Sign out. Expect one device record and the most recent user in demos — not a per-user device list (that's still [#285], draft).
- **Open queue churned, nothing else merged.** [#311] (@peterj, updated 12-03) stops a new browser tab per enrollment-retry timeout; [#280] (@peterj, updated 12-02) adds DB-backed daemon config editing with revision history and a YAML editor. Dependabot opened 9 PRs overnight 12-03 ([#312]–[#320]: rust 1.100 images, node/debian images, cosign-installer, install-action, `notify` 8→9 major, tauri 2.13, vite 8.4).

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
|---|---|---|---|---|
| agentdesktop | [#287](https://github.com/agentdesktop-dev/agentdesktop/pull/287) | feat(enrollment): sign a user in on a token-enrolled device (AttachUser) | @ibalat | 2026-12-02 |

`website`: **None in window** (no pushes since 2026-10-30, no releases). No other commits on `main` in the window — `list_commits` since 12-02 returns only [`768204b`](https://github.com/agentdesktop-dev/agentdesktop/commit/768204ba9016ed9ab22060db279c70ff3d60bc3c), so `768204b` is `main` HEAD.

## Watch list

- **Test [#287] on omni-viper first, end to end**: build ≥ `768204b` → token-enroll → `agentdesktop sign-in` → confirm Copilot CLI, Claude Code, Pi and OpenCode all get a credential through agentgateway → `sign-out` → device keeps its ID, credential refused → kill the refresh token at the IdP and confirm the device stays enrolled and still reports to the controller. Author ran Linux (headless, device auth) and macOS (user-mode, browser flow) end to end; nothing shipped in a release yet.
- **Protocol skew** — `AttachUser`/`DetachUser` are new in `fleet.proto`; an old agent against a new controller (or a downgrade) is the thing to watch, alongside the `identity.json`/`session.json` format break. Do not mix agent builds across a fleet.
- **Credential-cache tagging** — the 60 s proxy cache key now includes the sign-in ID; worth checking on a shared machine where two users sign in back to back.
- **Still open, unchanged:** [#311] enrollment browser retries, [#280] DB-backed daemon config, [#288] shared gateway sign-in across credential requests (pairs with [#287]), [#63] per-agent audits (compliance story with 12-01's [#239]), [#203] sandboxed launches, [#308] goose discovery (draft, mac-only), [#285] removing inactive devices (draft), [#196]/[#257] Pi-for-one-user and Muse Code.

<!-- links -->
[#320]: https://github.com/agentdesktop-dev/agentdesktop/pull/320
[#311]: https://github.com/agentdesktop-dev/agentdesktop/pull/311
[#308]: https://github.com/agentdesktop-dev/agentdesktop/pull/308
[#307]: https://github.com/agentdesktop-dev/agentdesktop/pull/307
[#297]: https://github.com/agentdesktop-dev/agentdesktop/pull/297
[#290]: https://github.com/agentdesktop-dev/agentdesktop/pull/290
[#289]: https://github.com/agentdesktop-dev/agentdesktop/pull/289
[#288]: https://github.com/agentdesktop-dev/agentdesktop/pull/288
[#287]: https://github.com/agentdesktop-dev/agentdesktop/pull/287
[#285]: https://github.com/agentdesktop-dev/agentdesktop/pull/285
[#280]: https://github.com/agentdesktop-dev/agentdesktop/pull/280
[#267]: https://github.com/agentdesktop-dev/agentdesktop/pull/267
[#257]: https://github.com/agentdesktop-dev/agentdesktop/pull/257
[#239]: https://github.com/agentdesktop-dev/agentdesktop/pull/239
[#203]: https://github.com/agentdesktop-dev/agentdesktop/pull/203
[#196]: https://github.com/agentdesktop-dev/agentdesktop/pull/196
[#180]: https://github.com/agentdesktop-dev/agentdesktop/pull/180
[#63]: https://github.com/agentdesktop-dev/agentdesktop/pull/63
