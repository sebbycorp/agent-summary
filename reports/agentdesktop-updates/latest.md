# agentdesktop-updates - 2026-11-28

**Quiet weekend: 0 merged PRs and no release — `main` unchanged at [`2b5a7e5`](https://github.com/agentdesktop-dev/agentdesktop/commit/2b5a7e5c899d4f96c4b3aabeae6797582cf7a842) (11-24), so omni-viper stays on v0.7.0. The only thing moving upstream is still reviewer time on the [#289] → [#287] pair that finally gives a token-enrolled device an LLM-gateway credential.**

Window: 2026-11-27 → 2026-11-28 (from `latest.md`, dated 2026-11-27). Repos: `agentdesktop`, `website`.

## Releases

| Repo | Tag | Published | Highlights | Link |
|---|---|---|---|---|
| agentdesktop | **v0.7.0** (latest stable, unchanged) | 2026-11-25 11:06Z | Gateway JWKS on its own listener, loopback-only controller authn/authz, enrollment tokens, fleet limits, OpenCode 2 plugin, arm64 PKG without Rosetta 2 | [v0.7.0][r070] |
| agentdesktop | v0.6.0 (previous) | 2026-11-06 | Superseded — its arm64 PKG is the broken Rosetta one | [v0.6.0][r060] |
| website | n/a | – | no releases; last pushed 2026-10-30 | – |

**Nothing published in window, and no pre-release or draft release exists** — [#297]'s `-rc` packaging has still produced no artifacts. Demo artifacts unchanged: `ghcr.io/agentdesktop-dev/agentdesktop-controller:v0.7.0`, chart `oci://ghcr.io/agentdesktop-dev/charts/agentdesktop-controller:0.7.0`, signed MSI + notarized PKG (amd64/arm64), static headless Linux binaries, Sigstore provenance via `gh attestation verify`.

## Highlights

- **Nothing to upgrade, nothing broken.** `is:merged merged:>=2026-11-27` → 0 in both repos; 0 PRs *created* since 11-26; `list_commits since=2026-11-27` empty for `agentdesktop` **and** `website`. A build of `main` today is the same code you already demo.
- **The agentgateway blocker is purely a review queue.** [#287] (AttachUser/DetachUser, @ibalat, 37 files) and [#289] (@yuval-k) both last touched 2026-11-27 10:57Z, nothing since. [#287]'s ask is explicit: *"could you take another look? … merge it, after #289 so I can rebase first"* ([comment](https://github.com/agentdesktop-dev/agentdesktop/pull/287#issuecomment-7216503776)); [#289] carries the mirror ask ([comment](https://github.com/agentdesktop-dev/agentdesktop/pull/289#issuecomment-7216503178)). **Until they merge, Copilot CLI / Claude Code / Pi / OpenCode via agentgateway only work on an OIDC (user-signed-in) enrolled device — keep demos on that path** (`GetLlmGatewayCredential` on a token-enrolled device returns `FAILED_PRECONDITION` "sign in to use the LLM gateway").
- **[#289] is rebase-clean, so it's ready to merge.** @peterj ran `@copilot resolve the merge conflicts`; Copilot merged `main` in `aee0775`, targeted tests passing (13 passed, 1 macOS-only skipped) ([comment](https://github.com/agentdesktop-dev/agentdesktop/pull/289#issuecomment-7168705487)). No code changes since — only an approval missing.
- **Known one-time churn when [#289] lands.** From the review thread: pre-#289 token devices have no stored token SHA-256, so `token_file_changed` treats the token as changed and re-enrolls them **once under a new device ID**; @yuval-k accepted it *"given that there was no release, I figured this is not a problem"* ([comment](https://github.com/agentdesktop-dev/agentdesktop/pull/289#issuecomment-7111214388)). Expect device-ID churn on token-enrolled VMs right after the merge — snapshot the fleet list before retesting. Helm still has no `enrollmentTokens` values, and we deploy by chart.
- **Dependency queue frozen since 11-25.** Dependabot batch [#304] (rust ×12), [#303] (frontend ×8), [#302] (glibc-dynamic), [#301]/[#300] (Actions) untouched; no new CVE work in window (last: [#294], cookie 0.18.3 / url 2.5.9 for RUSTSEC-2026-0594/-0592, merged 11-24).
- **"What's coming next" for demos:** [#257] (Muse Code discovery + managed gateway config) and [#196] (system daemon managing Pi for one configured user) both still open and unreviewed — they'd extend the gateway story past the current four tools.

## Merged PRs by repo

**None in window** — 0 results for `org:agentdesktop-dev is:pr is:merged merged:>=2026-11-27`; no commit has reached `main` since [`2b5a7e5`](https://github.com/agentdesktop-dev/agentdesktop/commit/2b5a7e5c899d4f96c4b3aabeae6797582cf7a842) (11-24 15:12Z, #293 macOS PKG arch).

## Watch list

- **[#287]** — the gateway-credential unblock: `POST /v1/login` (`agentdesktop sign-in`), `POST /v1/logout`, `GET /v1/enrollment` gains `user: signedOut | awaitingAuthentication | signedIn`, gateway credentials tagged per sign-in. Merge order #289 → #287. Test on omni-viper when it lands: token-enroll → `agentdesktop sign-in` → all four tools reach agentgateway.
- **[#289]** — revoked/removed-issuer token → `PERMISSION_DENIED` so devices keep identity and device ID ([`b5fb3818`](https://github.com/agentdesktop-dev/agentdesktop/commit/b5fb3818c6334aea959b74e31e7729642803ec97)), identity held until the token file changes ([`9c789f4e`](https://github.com/agentdesktop-dev/agentdesktop/commit/9c789f4ef2f721aa32140472ad81d44f25356d76)), `publicKeys` per-issuer rotation ([`61ae2e49`](https://github.com/agentdesktop-dev/agentdesktop/commit/61ae2e49977d76201fdb4c20a411db488f87cd03)), token issuer/ID in the device UI ([`74683465`](https://github.com/agentdesktop-dev/agentdesktop/commit/7468346550f1182513160181ac9535a08860dcee)).
- **[#299]** (draft, unchanged since 11-25) — highest-impact open item for gateway demos: Copilot CLI reports the newest complete cached build, npm-installed Claude Code gets a version, a relative `daemon.socket` is made absolute at startup (fixes "the tool asks me to sign in and nothing happens"), daemon refuses `telemetry` without `controller`. Windows/Linux Copilot cache paths untested.
- **[#280]** DB-backed daemon config + web YAML editor · **[#290] vs [#180]** competing Prometheus-vs-OTel metrics designs (don't build dashboards until one wins) · **[#297]** split macOS packaging + numeric MSI versions, gate for first `-rc` artifacts · **[#259]** `allowedGatewayOrigins` fail-closed, but free-form program URLs (`ANTHROPIC_BASE_URL`, Codex `base_url`) unchecked · **[#239]** admin audit logging.
- **No movement:** [#288] (shared browser sign-in across gateway credential requests — the "sign in once overnight, four tools work in the morning" enabler), [#285] (needs rebase onto v0.7.0), [#203], [#162].

<!-- links -->
[r070]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.7.0
[r060]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.6.0
[#287]: https://github.com/agentdesktop-dev/agentdesktop/pull/287
[#289]: https://github.com/agentdesktop-dev/agentdesktop/pull/289
[#299]: https://github.com/agentdesktop-dev/agentdesktop/pull/299
[#280]: https://github.com/agentdesktop-dev/agentdesktop/pull/280
[#297]: https://github.com/agentdesktop-dev/agentdesktop/pull/297
[#290]: https://github.com/agentdesktop-dev/agentdesktop/pull/290
[#180]: https://github.com/agentdesktop-dev/agentdesktop/pull/180
[#259]: https://github.com/agentdesktop-dev/agentdesktop/pull/259
[#239]: https://github.com/agentdesktop-dev/agentdesktop/pull/239
[#288]: https://github.com/agentdesktop-dev/agentdesktop/pull/288
[#285]: https://github.com/agentdesktop-dev/agentdesktop/pull/285
[#203]: https://github.com/agentdesktop-dev/agentdesktop/pull/203
[#162]: https://github.com/agentdesktop-dev/agentdesktop/pull/162
[#257]: https://github.com/agentdesktop-dev/agentdesktop/pull/257
[#196]: https://github.com/agentdesktop-dev/agentdesktop/pull/196
[#304]: https://github.com/agentdesktop-dev/agentdesktop/pull/304
[#303]: https://github.com/agentdesktop-dev/agentdesktop/pull/303
[#302]: https://github.com/agentdesktop-dev/agentdesktop/pull/302
[#301]: https://github.com/agentdesktop-dev/agentdesktop/pull/301
[#300]: https://github.com/agentdesktop-dev/agentdesktop/pull/300
