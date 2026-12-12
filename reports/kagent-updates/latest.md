# kagent-updates - 2026-12-12

**kagent cut two releases overnight — `v1.1.0-beta1` (the new demo baseline) and `v1.0.2` stable, which carries a Python request-header leak fix (real cross-caller token exposure). Three CRD additions landed (per-Harness CPU/memory, Harness capabilities, subagent result-to-parent); substrate shipped nothing, so its release-1.1 fixes stay unreleased. 14 PRs merged across 3 repos.**

Window: since 2026-12-11 (prev `latest.md`). Today 2026-12-12 (Toronto). Active: kagent, substrate, website.

## Releases

- **[kagent v1.1.0-beta1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-beta1)** — 12-11 20:32Z, prerelease, `main` @ [`17c07e5`](https://github.com/kagent-dev/kagent/commit/17c07e5286c4b48d64b480ca5e7804ff6ce7ca8f). [alpha1...beta1](https://github.com/kagent-dev/kagent/compare/v1.1.0-alpha1...v1.1.0-beta1) = everything from the last two digests: egress credential providers, typed egress refs, k8s v0.38.0-beta.0 + substrate rc.1, inline install values, `gpt-6.1-terra` default, the chat overhaul, OTLP log bridge, Go 1.27.5 (CVE-2026-97054).
- **[kagent v1.0.2](https://github.com/kagent-dev/kagent/releases/tag/v1.0.2)** — 12-11 22:06Z, **current latest stable**, `release/v1.0.x` @ [`f718be2`](https://github.com/kagent-dev/kagent/commit/f718be28e078327d30153460bdda8457232daa05). Just [four changes](https://github.com/kagent-dev/kagent/compare/v1.0.1...v1.0.2): the [Python header scrub](https://github.com/kagent-dev/kagent/pull/3989), [nginx 1.31.9 for the HTTP/2 CVEs](https://github.com/kagent-dev/kagent/pull/3732), BYO gRPC serving, UI-as-optional-client.
- **substrate: none in window** — prerelease [v1.1.0-rc.1](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.1) (12-10), stable [v1.0.1](https://github.com/kagent-dev/substrate/releases/tag/v1.0.1). tools [v0.3.2](https://github.com/kagent-dev/tools/releases/tag/v0.3.2).

## Highlights

- **Security, fixed and released: Python agents leaked request headers across callers.** The runtime wrote every inbound header, `Authorization` included, into ADK session state, which ADK persists in the agent's `sessions.db` and copies into snapshots and forks — so the next caller on a session could read the previous caller's headers. Headers now go under `temp:headers` (dropped before the event is stored); ones an older version stored are scrubbed and `VACUUM`ed out of the DB on first request ([#3988](https://github.com/kagent-dev/kagent/pull/3988) `main` → [#3989](https://github.com/kagent-dev/kagent/pull/3989) in **v1.0.2**; [#3990](https://github.com/kagent-dev/kagent/pull/3990) open for v0.10.x). **Upgrade Python agents and rotate long-lived tokens — existing snapshots are not rewritten.** Breaking: code reading `session.state["headers"]` must switch to `kagent.adk.types.HEADERS_STATE_KEY` (agentsts-adk callbacks to `agentsts.adk.HEADERS_KEY`); there is deliberately **no fallback read**, so the old literal silently yields nothing.
- **Three CRD additions in one day; re-apply CRDs on upgrade.** `Harness.spec.resources` = per-Harness `cpu`/`memory` over `runtimeDefaults`, so a heavy-toolchain harness no longer forces a cluster-wide resize; a change rolls a new revision while Sessions keep their pinned one ([#3625](https://github.com/kagent-dev/kagent/pull/3625)). `Harness.spec.securityContext.capabilities.add` is the rootless-Docker demo (`SETUID`/`SETGID`); a disallowed cap like `NET_ADMIN` leaves the Agent not `Compatible` and names it ([#3816](https://github.com/kagent-dev/kagent/pull/3816)). `isolation: Session` on a subagent binding = **result to parent**: the parent fans out to local specialists in parallel and combines results in a fresh Go ADK session ([#3880](https://github.com/kagent-dev/kagent/pull/3880)); existing bindings keep handoff.
- **Log shipping is now a switch.** `config.telemetry.bridgeLogs` / `config.runtimeDefaults.telemetry.bridgeLogs` mirror the controller, the Go/Codex/Claude-Code runtimes ([#3974](https://github.com/kagent-dev/kagent/pull/3974)) and Python ([#3981](https://github.com/kagent-dev/kagent/pull/3981)) into OTLP with severity and live trace/span IDs. Gotcha: **exclude those pods from your `filelog` receiver or every record arrives twice**; klog and CLI stdout stay unbridged.
- **Chart breaking-ish:** top-level `nodeSelector` and `tolerations` are deleted from the `kagent` chart — nothing read them; use the per-component value ([#3987](https://github.com/kagent-dev/kagent/pull/3987)).
- **Substrate moves ahead of its rc.1 tag, in git only.** `nodeSelector` on every workload ([#217](https://github.com/kagent-dev/substrate/pull/217) `main`, [#223](https://github.com/kagent-dev/substrate/pull/223) `release-1.1`), and [#220](https://github.com/kagent-dev/substrate/pull/220) brought upstream's **forwarded-actor DNS validation/sanitization** plus podcert PostgreSQL client flags — with a new behavior: a `postgresClients` entry naming `postgres`, `substrate_owner_user` or `substrate_readwrite_user` now **halts the controller at startup**.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged (UTC) |
|---|---|---|---|---|
| kagent | [#3625](https://github.com/kagent-dev/kagent/pull/3625) | feat(api): CPU/memory limits per Harness | pood1e | 12-11 22:47 |
| kagent | [#3989](https://github.com/kagent-dev/kagent/pull/3989) | [backport] fix(python): headers out of session state | shashankram | 12-11 21:53 |
| kagent | [#3988](https://github.com/kagent-dev/kagent/pull/3988) | fix(python): headers out of stored session state | shashankram | 12-11 21:14 |
| kagent | [#3987](https://github.com/kagent-dev/kagent/pull/3987) | chore(helm): nodeSelector test, drop unused values | iplay88keys | 12-11 20:36 |
| kagent | [#3981](https://github.com/kagent-dev/kagent/pull/3981) | feat(telemetry): OTLP export of Python logs | krisztianfekete | 12-11 19:31 |
| kagent | [#3932](https://github.com/kagent-dev/kagent/pull/3932) | feat(ui): plain replies, tool/approval cards, shortcuts | Charlesthebird | 12-11 19:26 |
| kagent | [#3980](https://github.com/kagent-dev/kagent/pull/3980) | feat(ui): configurable Quickstart command/links | alan-bentley-pgh | 12-11 19:19 |
| kagent | [#3880](https://github.com/kagent-dev/kagent/pull/3880) | feat(api): return subagent results to the parent | supreme-gg-gg | 12-11 16:42 |
| kagent | [#3816](https://github.com/kagent-dev/kagent/pull/3816) | feat(api): Linux capabilities on a Harness | rajatvig | 12-11 16:22 |
| kagent | [#3974](https://github.com/kagent-dev/kagent/pull/3974) | feat(telemetry): OTLP export of Go logs | krisztianfekete | 12-11 15:18 |
| substrate | [#223](https://github.com/kagent-dev/substrate/pull/223) | [release-1.1] cherry-pick #217 nodeSelector | iplay88keys | 12-11 20:28 |
| substrate | [#220](https://github.com/kagent-dev/substrate/pull/220) | Sync release-1.1: DNS + PostgreSQL client | EItanya | 12-11 17:00 |
| substrate | [#217](https://github.com/kagent-dev/substrate/pull/217) | charts: nodeSelector on every workload | iplay88keys | 12-11 16:59 |
| website | [#820](https://github.com/kagent-dev/website/pull/820) | Show the doc-test "Verified" badge | kristin-kronstain-brown | 12-11 13:24 |

[Full list: 14 PRs](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-12-11&type=pullrequests).

## Watch list (kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper)

1. **Pick the baseline today** — beta1 for demos, v1.0.2 on the 1.0 line; v1.0.2 is the only release with the Python header fix, so a 1.0.x install running Python agents is the exposed configuration. UI CVE bump [#3962](https://github.com/kagent-dev/kagent/pull/3962) is still open and blocked — keep rebuilding the UI image for scanned demos.
2. **Wait for substrate `rc.2` or build a SHA** — DNS sanitization, the reserved-postgres-login startup failure and full `nodeSelector` coverage are all post-rc.1 on `release-1.1`. That login rule is a **new upgrade failure mode**: a stale `substrate-podcert` `postgresClients` value that used to work now halts the controller.
3. **CRD/API queue:** [#3762](https://github.com/kagent-dev/kagent/pull/3762) (EgressPolicy → array of authentications), [#3631](https://github.com/kagent-dev/kagent/pull/3631) (WorkerPools in another namespace), [#3994](https://github.com/kagent-dev/kagent/pull/3994) (named repositories + working dir), [#3992](https://github.com/kagent-dev/kagent/pull/3992) (Codex reasoning effort).
4. **Open security/hardening:** [#3985](https://github.com/kagent-dev/kagent/pull/3985) (disable UI SA token automounting), [#3990](https://github.com/kagent-dev/kagent/pull/3990) (header fix for v0.10.x), substrate [#174](https://github.com/kagent-dev/substrate/pull/174) (`networkPolicies.enabled`).
5. **Open fixes to re-test:** [#3894](https://github.com/kagent-dev/kagent/pull/3894) (cancel remote A2A task on timeout), [#3953](https://github.com/kagent-dev/kagent/pull/3953) (hang on repeated idempotent A2A SendMessage), [#3764](https://github.com/kagent-dev/kagent/pull/3764) (tool-name clashes across MCP servers), [#3735](https://github.com/kagent-dev/kagent/pull/3735) (inbound tenant leak on remote A2A), [#3786](https://github.com/kagent-dev/kagent/pull/3786) (resume suspended actors).
6. **Open demo polish:** [#3975](https://github.com/kagent-dev/kagent/pull/3975) (`list_agents` descriptions), [#3646](https://github.com/kagent-dev/kagent/pull/3646) (auto chat titles), [#3803](https://github.com/kagent-dev/kagent/pull/3803) (Anthropic self-hosted sandboxes).
