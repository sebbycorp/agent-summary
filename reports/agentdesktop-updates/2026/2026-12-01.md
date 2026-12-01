# agentdesktop-updates - 2026-12-01

**The agentgateway blocker moved: [#289] merged 11-30 15:23Z and [#287] (`AttachUser` sign-in on a token-enrolled device) was rebased onto it today, so `main` is now [`762b116`](https://github.com/agentdesktop-dev/agentdesktop/commit/762b1167d414dd25ac661d34214f3b2db2d38ed8); [#259] shipped the control-plane threat model plus fail-closed `allowedGatewayOrigins`; no new release (still v0.7.0); 2 PRs merged in window.**

Window: 2026-11-30 → 2026-12-01 (from `latest.md`, dated 2026-11-30 — yesterday's report already covered the 11-30 morning merges). Repos: `agentdesktop` (pushed 11-30), `website` (unchanged since 2026-10-30).

## Releases

| Repo | Tag | Published | Highlights | Link |
|---|---|---|---|---|
| agentdesktop | **v0.7.0** (latest stable, unchanged) | 2026-11-25 | Gateway JWKS on own listener, loopback-only controller authn/authz, enrollment tokens, fleet limits, OpenCode 2 plugin, arm64 PKG | [v0.7.0][r070] |
| agentdesktop | v0.6.0 | 2026-11-06 | Superseded (broken Rosetta arm64 PKG) | [v0.6.0][r060] |
| website | n/a | – | no releases | – |

Nothing published in the window; no pre-release or draft newer than v0.7.0. **Demo consequence: [#259] and [#289] are `main`-only — an omni-viper box on v0.7.0 has neither the token fixes nor the new config-rejection status; for a customer build needing them, cut from `main` at `762b116`.**

## Highlights

- **[#289] merged (11-30 15:23Z, @yuval-k) — token enrollment is no longer all-or-nothing.** A revoked or removed-issuer token now returns `PERMISSION_DENIED` instead of `UNAUTHENTICATED`, so the agent **keeps its device identity** and retries with backoff; un-revoking brings devices back under the same IDs rather than re-enrolling the fleet. The agent stores only a SHA-256 of the token used; the app gains a `tokenNotAccepted` status. Adds per-issuer **`publicKeys`** rotation (`kid`-matched) and surfaces `enrollment_token_issuer`/`enrollment_token_id` in the API, device page and search, so an operator can see which devices a revocation cuts off. **Retires yesterday's "re-enrolls under a new device ID" caveat.** Helm still has no `enrollmentTokens` values.
- **[#259] merged (11-30 14:49Z, @yuval-k) — `daemon.controllerLimits.allowedGatewayOrigins` + `docs/threat-model.md`.** A local-only, MDM-delivered allow-list the controller cannot set. Pushed `llmGateway.url`, `llmGateway.proxyUrl` and OIDC `issuer` origins outside it are **not applied or saved** (last accepted config stays), the device reports the new `CONFIG_STATE_REJECTED` (controller shows a **Rejected** badge under "Config failures"), and a saved `remote-config.yaml` outside the list is kept on disk but **not applied at startup** — the daemon uses local config and removes the tool settings it wrote (**fail closed**). Demo line: "a compromised admin can't silently point your fleet's Claude Code / Copilot traffic at their own gateway." **Known gap, per the PR: free-form URLs like Claude Code `env.ANTHROPIC_BASE_URL` or a Codex `base_url` are not checked.** Rollout order: controller → daemons → MDM list; a daemon predating `controllerLimits` **fails to start** if its local file contains the key.
- **[#287] un-stuck.** Updated today 08:59Z by @ibalat (head `71c74f6`), base now `762b116` — rebased onto `main` *including* [#289] and [#259], so yesterday's stale-base problem is gone. Still `mergeable_state: blocked`; +2539/−557 over 36 files. This is the one that makes **Copilot CLI / Claude Code / Pi / OpenCode through agentgateway work on a token-enrolled device**: `AttachUser(id_token)`/`DetachUser` protos, `POST /v1/login` (`agentdesktop sign-in`), `POST /v1/logout`, `GET /v1/enrollment` gains `user: signedOut | awaitingAuthentication | signedIn`, cached gateway credentials tagged per sign-in. Author reports Linux and macOS end-to-end runs. **Until it merges, the demo rule stands: enroll via the OIDC sign-in path, not a token file.**
- **Open queue churned overnight** (updated 11-30→12-01): [#280] DB-backed daemon config, [#180] OTel fleet metrics, [#285] remove inactive devices (draft), [#308] goose discovery, [#288] shared browser sign-in across gateway credential requests, [#290] limit-hit metrics listener, [#239] admin audit logging, [#63] per-agent access audits.
- **[#306] remains chart-only on `main`** ([`3809bb4`](https://github.com/agentdesktop-dev/agentdesktop/commit/3809bb45b8c8cf00d2b1859ee2afe8c4c86fa243)) — the shipped 0.7.0 chart still needs patching for a private CA until you build from `main`.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
|---|---|---|---|---|
| agentdesktop | [#289](https://github.com/agentdesktop-dev/agentdesktop/pull/289) | Enrollment token follow-ups to #267 — keep identity on revocation, `publicKeys` rotation, token issuer/ID in UI | @yuval-k | 2026-11-30 |
| agentdesktop | [#259](https://github.com/agentdesktop-dev/agentdesktop/pull/259) | Add control-plane threat model and enforce local configuration limits (`allowedGatewayOrigins`, `CONFIG_STATE_REJECTED`) | @yuval-k | 2026-11-30 |

+5 more merged earlier on 11-30 and covered yesterday: [#306](https://github.com/agentdesktop-dev/agentdesktop/pull/306) (Helm extra env/volumes) plus Dependabot [#300](https://github.com/agentdesktop-dev/agentdesktop/pull/300)–[#303](https://github.com/agentdesktop-dev/agentdesktop/pull/303) — [all merged](https://github.com/agentdesktop-dev/agentdesktop/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-11-30).

`website`: **None in window** (no pushes since 2026-10-30, no releases).

## Watch list

- **[#287]** — test on omni-viper the moment it lands: token-enroll → `agentdesktop sign-in` → confirm Copilot CLI, Claude Code, Pi and OpenCode all reach agentgateway → `sign-out` → device stays enrolled but the credential is refused. Still needs review; it now sits on top of [#289].
- **[#259] rollout** — exercise a rejected push: expect the Rejected badge, last-good config retained, tool settings removed on a poisoned restart. Upgrade the daemon to a build ≥ `762b116` **before** pushing `allowedGatewayOrigins` via MDM. Gaps tracked in [#258] (configurable fail-open) and [#291] (type-level enforcement); the `ANTHROPIC_BASE_URL`/Codex `base_url` hole is open — don't claim full coverage in a security conversation.
- **[#289] regression check** — snapshot the fleet list, revoke a token, confirm the device keeps its ID and shows `tokenNotAccepted`, then add a second key with `kid` and verify rotation. No Helm values yet, so drive tokens from static controller config.
- **Observability still split:** [#290] (Prometheus metrics listener) vs [#180] (OTel) — neither merged; don't build dashboards until one wins. **[#239]** admin audit logging (Audit page + `GET /api/v1/audit`) remains the best unshipped enterprise demo. **[#308]** goose discovery: draft, mac-only, Desktop discovery missing. **[#297]** still no packaging artifacts.

<!-- links -->
[r070]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.7.0
[r060]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.6.0
[#308]: https://github.com/agentdesktop-dev/agentdesktop/pull/308
[#306]: https://github.com/agentdesktop-dev/agentdesktop/pull/306
[#303]: https://github.com/agentdesktop-dev/agentdesktop/pull/303
[#300]: https://github.com/agentdesktop-dev/agentdesktop/pull/300
[#297]: https://github.com/agentdesktop-dev/agentdesktop/pull/297
[#291]: https://github.com/agentdesktop-dev/agentdesktop/pull/291
[#290]: https://github.com/agentdesktop-dev/agentdesktop/pull/290
[#289]: https://github.com/agentdesktop-dev/agentdesktop/pull/289
[#288]: https://github.com/agentdesktop-dev/agentdesktop/pull/288
[#287]: https://github.com/agentdesktop-dev/agentdesktop/pull/287
[#285]: https://github.com/agentdesktop-dev/agentdesktop/pull/285
[#280]: https://github.com/agentdesktop-dev/agentdesktop/pull/280
[#259]: https://github.com/agentdesktop-dev/agentdesktop/pull/259
[#258]: https://github.com/agentdesktop-dev/agentdesktop/pull/258
[#239]: https://github.com/agentdesktop-dev/agentdesktop/pull/239
[#180]: https://github.com/agentdesktop-dev/agentdesktop/pull/180
[#63]: https://github.com/agentdesktop-dev/agentdesktop/pull/63
