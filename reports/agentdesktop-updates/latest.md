# agentdesktop-updates - 2026-11-29

**One outside contribution landed in the queue — [#306] adds `extraEnv`/`extraVolumes` to the Helm chart for injecting custom CA certs — while nothing merged and nothing shipped: `main` is still [`2b5a7e5`](https://github.com/agentdesktop-dev/agentdesktop/commit/2b5a7e5c899d4f96c4b3aabeae6797582cf7a842) (11-24), omni-viper stays on v0.7.0, and the [#289] → [#287] gateway-credential pair has now been idle two days.**

Window: 2026-11-28 → 2026-11-29 (from `latest.md`, dated 2026-11-28). Repos: `agentdesktop`, `website`.

## Releases

| Repo | Tag | Published | Highlights | Link |
|---|---|---|---|---|
| agentdesktop | **v0.7.0** (latest stable, unchanged) | 2026-11-25 11:06Z | Gateway JWKS on its own listener, loopback-only controller authn/authz, enrollment tokens, fleet limits, OpenCode 2 plugin, arm64 PKG without Rosetta 2 | [v0.7.0][r070] |
| agentdesktop | v0.6.0 (previous) | 2026-11-06 | Superseded — its arm64 PKG is the broken Rosetta one | [v0.6.0][r060] |
| website | n/a | – | no releases; last pushed 2026-10-30 | – |

**Nothing published in window, and still no pre-release or draft release** — [#297]'s `-rc` packaging has produced no artifacts. Demo artifacts unchanged: `ghcr.io/agentdesktop-dev/agentdesktop-controller:v0.7.0`, chart `oci://ghcr.io/agentdesktop-dev/charts/agentdesktop-controller:0.7.0`, signed MSI + notarized PKG (amd64/arm64), static headless Linux binaries, Sigstore provenance via `gh attestation verify`.

## Highlights

- **New: [#306] — Helm `extraEnv` / `extraVolumes` / `extraVolumeMounts`** (opened 11-28 17:33Z, @Darkflame72, first-time contributor, no labels, unassigned). It also fixes the Kubernetes docs pointing at the wrong chart location, and closes #305 and #270. **Demo relevance: this is the clean way to mount an internal CA bundle into the controller pod (`SSL_CERT_FILE` + a `hostPath` of the system CA bundle)** — today that needs a patched chart. Worth +1ing and testing on omni-viper before we demo agentgateway over TLS with a private issuer.
- **Nothing merged, nothing to upgrade.** `is:merged merged:>=2026-11-28` → 0 results; `list_commits since=2026-11-28` empty for `agentdesktop` **and** `website`. A build of `main` today is the same code you already demo (HEAD = #293 macOS PKG arch, 11-24 15:12Z).
- **The agentgateway blocker is still only a review queue.** [#287] (AttachUser/DetachUser, @ibalat) and [#289] (@yuval-k) both last touched **2026-11-27 10:57Z** — zero activity in this window. Until they merge, **Copilot CLI / Claude Code / Pi / OpenCode through agentgateway only work on an OIDC (user-signed-in) enrolled device**; `GetLlmGatewayCredential` on a token-enrolled device returns `FAILED_PRECONDITION`. Keep demos on the sign-in path.
- **One new issue, one new PR — both the same topic.** #305 (opened 11-28 14:43Z, @Darkflame72) asked for env/volume support in the chart; [#306] answered it three hours later. Chart-side gaps are now the visible community pain point, not the agent.
- **Dependabot queue frozen since 11-25** ([#304], [#303], [#302], [#301], [#300] all untouched), and no new CVE work — last security fix is still [#294] (cookie 0.18.3 / url 2.5.9 for RUSTSEC-2026-0594/-0592, merged 11-24).
- **"What's coming next" for demos:** [#257] (Muse Code discovery + managed gateway config) and [#196] (system daemon managing Pi for one configured user) remain open and unreviewed — they'd extend the gateway story past the current four tools.

## Merged PRs by repo

**None in window** — 0 results for `org:agentdesktop-dev is:pr is:merged merged:>=2026-11-28`; no commit has reached `main` since [`2b5a7e5`](https://github.com/agentdesktop-dev/agentdesktop/commit/2b5a7e5c899d4f96c4b3aabeae6797582cf7a842) (11-24 15:12Z, #293 macOS PKG arch).

## Watch list

- **[#306]** (new, open) — test on omni-viper once merged: render the chart with `extraEnv.SSL_CERT_FILE` + a CA `hostPath`, confirm the controller trusts a private issuer for gateway/OIDC traffic.
- **[#287]** — the gateway-credential unblock: `POST /v1/login` (`agentdesktop sign-in`), `POST /v1/logout`, `GET /v1/enrollment` gains `user: signedOut | awaitingAuthentication | signedIn`, cached credentials tagged per sign-in. Merge order #289 → #287. Test when it lands: token-enroll → `agentdesktop sign-in` → all four tools reach agentgateway.
- **[#289]** — revoked/removed-issuer token → `PERMISSION_DENIED` (device keeps identity and device ID), identity held until the token file's SHA-256 changes, per-issuer `publicKeys` rotation, token issuer/ID in the device UI. **Known churn:** pre-#289 token devices get re-enrolled once under a new device ID — snapshot the fleet list before retesting. Helm still has no `enrollmentTokens` values.
- **[#299]** (draft, unchanged since 11-25) — highest-impact open item for gateway demos: Copilot CLI reports the newest complete cached build, npm-installed Claude Code gets a version, a relative `daemon.socket` is made absolute at startup (fixes "the tool asks me to sign in and nothing happens"), daemon refuses `telemetry` without `controller`. Windows/Linux Copilot cache paths untested.
- **[#304]** — the sneaky one in the dep batch: `notify` 8.2.2 → **9.0.0** (breaking; `Watcher::watched_paths`, `PathOp` non-exhaustive, `Config` no longer `Copy`) plus `notify-debouncer-full` 0.7 → 0.8 (needs Rust 1.91). Expect churn in the file-watch inventory refresh when this is finally taken.
- **[#280]** DB-backed daemon config + web YAML editor · **[#290] vs [#180]** competing Prometheus-vs-OTel metrics designs (don't build dashboards until one wins) · **[#297]** split macOS packaging + numeric MSI versions, gate for first `-rc` artifacts · **[#259]** `allowedGatewayOrigins` fail-closed, but free-form program URLs (`ANTHROPIC_BASE_URL`, Codex `base_url`) unchecked · **[#239]** admin audit logging.
- **No movement:** [#288] (shared browser sign-in across gateway credential requests — the "sign in once overnight, four tools work in the morning" enabler), [#285] (needs rebase onto v0.7.0), [#203], [#162].

<!-- links -->
[r070]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.7.0
[r060]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.6.0
[#306]: https://github.com/agentdesktop-dev/agentdesktop/pull/306
[#305]: https://github.com/agentdesktop-dev/agentdesktop/issues/305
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
[#294]: https://github.com/agentdesktop-dev/agentdesktop/pull/294
