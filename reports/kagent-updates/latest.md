# kagent-updates - 2026-12-05

**substrate v1.1.0-alpha2 published 12-04 21:34Z and kagent #3888 already bumps onto it — test that pair on omni-viper. MCP URL elicitations landed for the Go ADK (#3500); the 0.10.x CVE fix finally merged (#3864) but v0.10.8 is still uncut; Go trace shape pinned (#3876). 11 PRs merged, kagent + website only; substrate, tools, kmcp, doc2vec commit-flat.**

Window: since 2026-12-04 (previous `latest.md`). Today: 2026-12-05 (America/Toronto). Moved: kagent, website, substrate (release only). Flat: substrate commits, tools, kmcp, doc2vec, khook, byo-ext, mockllm.

## Releases

- **NEW** [substrate v1.1.0-alpha2](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-alpha2) — 12-04 21:34Z, `prerelease: true`. Deltas over [v1.1.0-alpha1](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-alpha1): [#193](https://github.com/kagent-dev/substrate/pull/193), [#48](https://github.com/kagent-dev/substrate/pull/48) (`podLabels` on chart pods incl. `ate-idp-server`, [`598c317`](https://github.com/kagent-dev/substrate/commit/598c317e22462f4e5271f7ce0bfc84409e0581ca)). Ships the 4 charts (`substrate`, `-crds`, `-podcert`, `-atelet`) + `kubectl-ate`. Stable unchanged: [v1.0.1](https://github.com/kagent-dev/substrate/releases/tag/v1.0.1).
- **No new kagent release.** Stable [v1.0.1](https://github.com/kagent-dev/kagent/releases/tag/v1.0.1) (11-12), newest tag [v0.10.7](https://github.com/kagent-dev/kagent/releases/tag/v0.10.7) (11-23). `release/v0.10.x` HEAD moved to [`f8c8874`](https://github.com/kagent-dev/kagent/commit/f8c8874ae82761835dd67ba3eb943fe2e0536bd7) (the CVE fix, 12-04) → **v0.10.8 still not cut**; `release/v1.0.x` unchanged (12-01) → **v1.0.2 not cut**.
- Unchanged: [tools v0.3.2](https://github.com/kagent-dev/tools/releases/tag/v0.3.2), [kmcp v0.4.0](https://github.com/kagent-dev/kmcp), [doc2vec v2.18.1](https://github.com/kagent-dev/doc2vec/releases/tag/v2.18.1).

## Highlights

- **MCP URL elicitations reach the human — Go ADK only** ([#3500](https://github.com/kagent-dev/kagent/pull/3500), `enhancement`): new `url_elicitation_request`/`url_elicitation_response` HITL types. A URL elicitation mid-tool-call parks the task at `input-required`; `accept` retries the call and replays the MCP 2026-07-28 `requestState`. Text part always carries the URL, so old clients still show the link; form mode declined. Claude/Codex, UI and subagent forwarding still open.
- **0.10.x CVE fix merged, tag pending** ([#3864](https://github.com/kagent-dev/kagent/pull/3864), `bug` → `release/v0.10.x`; `blocked` yesterday, now in): 9 OpenSSL CVEs (via the `wolfi-base:latest` rebuild → `4.0.4-r0`) + **GHSA-xh24-9qpg-8w28** in `go-openapi/swag/jsonutils` (unbounded recursion → stack exhaustion), fixed at v0.29.2. Author's Trivy run: `ui` 57 findings → **0**, `app` 46 → 4, `skills-init` 44 → **0**. Nothing ships until **v0.10.8** is cut.
- **Telemetry shape pinned** ([#3876](https://github.com/kagent-dev/kagent/pull/3876)): the Go runtime now defaults `ADK_TELEMETRY_SCHEMA_VERSION_OPT_IN=otel_semconv_1_44` (operator value wins). Closes yesterday's drift risk from the adk-go v2.6.0→v2.9.0 bump — traces can't shift silently, so Jaeger shots taken after #3868 stay valid.
- **Python adapter fixes** ([#3721](https://github.com/kagent-dev/kagent/pull/3721) `bug` fixes #3720; [#3843](https://github.com/kagent-dev/kagent/pull/3843) `bug` fixes #3295): LangGraph's dedup hash now covers tool-call id/name/args + `tool_call_id` — previously every empty-content tool-call AIMessage hashed alike, dropping 2nd+ tool rounds and orphaning `function_response`s. Malformed `ask_user` args now return a validation message so the model self-corrects instead of killing the A2A turn.
- **microVM virtiofsd resume crash is real** ([#3881](https://github.com/kagent-dev/kagent/pull/3881)): the #3860 canceled-send case can crash the actor with `while starting virtiofsd: ... did not appear within 10s` (agent-substrate/substrate#4352); the test now skips it. Budget for it on omni-viper's microVM pool.
- **CI: e2e sharded, ~half the wall-clock** ([#3883](https://github.com/kagent-dev/kagent/pull/3883), [#3871](https://github.com/kagent-dev/kagent/pull/3871)): 26 tests now `t.Parallel()`, 13 moved to `TestExclusive…` on their own Kind cluster; new required checks `test-e2e-exclusive (gvisor|microvm)`.
- **New customer post: Claude Code on Agent Substrate** ([website #569](https://github.com/kagent-dev/website/pull/569), 8 figures): Anthropic `Secret` + `ModelConfig`, default-deny egress with credential injection, `Harness`/`AgentTemplate`/`Agent`, suspend/resume across turns, GitHub `RemoteMCPServer` behind a per-call approval gate — on the built-in `claude-harness` image (no adapter, no build). Pins Substrate `0.3.0-alpha3` / kagent `1.0.0-alpha7` as tested. Yesterday's field guide is now listed on `/blog` ([#793](https://github.com/kagent-dev/website/pull/793)).
- **UI deps** ([#3834](https://github.com/kagent-dev/kagent/pull/3834)): monaco-editor 0.57→**0.58** (breaking — editor Markdown no longer loads remote images unless `markdownImages.allowedOrigins` is set), antd 6.7.2, vite 8.4.0.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged (UTC) |
|---|---|---|---|---|
| kagent | [#3500](https://github.com/kagent-dev/kagent/pull/3500) | feat(harness): relay MCP URL elicitations as input-required | QuentinBisson | 12-04 18:33 |
| kagent | [#3721](https://github.com/kagent-dev/kagent/pull/3721) | fix(langgraph): publish every tool call and tool result | BahaaMattar | 12-04 18:39 |
| kagent | [#3864](https://github.com/kagent-dev/kagent/pull/3864) | fix(deps): fix v0.10.7 image CVEs (→ release/v0.10.x) | foxj77 | 12-04 15:47 |
| kagent | [#3876](https://github.com/kagent-dev/kagent/pull/3876) | feat(adk): pin the Go ADK telemetry schema | krisztianfekete | 12-04 15:25 |
| kagent | [#3843](https://github.com/kagent-dev/kagent/pull/3843) | fix(adk): recover from malformed Python ask_user args | erauner12 | 12-04 16:24 |
| kagent | [#3883](https://github.com/kagent-dev/kagent/pull/3883) | ci(e2e): run exclusive tests on their own cluster | EItanya | 12-04 20:46 |
| kagent | [#3881](https://github.com/kagent-dev/kagent/pull/3881) | test(e2e): skip canceled send test on restore crash | shashankram | 12-04 17:54 |
| kagent | [#3871](https://github.com/kagent-dev/kagent/pull/3871) | ci/e2e: speed up push signing key rotation test | shashankram | 12-04 17:18 |
| kagent | [#3834](https://github.com/kagent-dev/kagent/pull/3834) | chore(deps): bump npm-minor-patch group (12 UI pkgs) | dependabot[bot] | 12-04 15:53 |
| website | [#569](https://github.com/kagent-dev/website/pull/569) | docs(blog): Running Claude Code on Agent Substrate | hguerrero | 12-04 22:53 |
| website | [#793](https://github.com/kagent-dev/website/pull/793) | Blog: list Agent Substrate troubleshooting guide | sebbycorp | 12-04 15:03 |

All 11 merged in the window are listed. [Full search](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-12-04&type=pullrequests).

## Watch list (kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper)

1. **Test substrate v1.1.0-alpha2 with [#3888](https://github.com/kagent-dev/kagent/pull/3888)** (open, 12-04 22:35Z) — the bump PR is up. Pair alpha2 images/charts with a post-#3860 controller, not alpha1; re-check #3860's leased-suspension path (`config.runtimeDefaults.idleTimeout`, not chart-rendered) and watch `kagent.session.resume.abandoned`.
2. **microVM virtiofsd resume crash** (agent-substrate/substrate#4352, upstream of [#3881](https://github.com/kagent-dev/kagent/pull/3881)) — confirm your Substrate build carries the fix before a live suspend/resume demo, else actors land `CRASHED`.
3. **URL elicitations are Go-only.** Demo on a Go ADK agent; track [#3501](https://github.com/kagent-dev/kagent/pull/3501) (Claude/Codex), [#3889](https://github.com/kagent-dev/kagent/pull/3889) (UI), [#3886](https://github.com/kagent-dev/kagent/pull/3886) (subagents), [#3884](https://github.com/kagent-dev/kagent/pull/3884) (`auth-required`).
4. **v0.10.8 uncut** with the fix on `release/v0.10.x` ([`f8c8874`](https://github.com/kagent-dev/kagent/commit/f8c8874ae82761835dd67ba3eb943fe2e0536bd7)) — for scanned/air-gapped 0.10.x demos, rebuild from that commit or push for the tag. Ditto **v1.0.2** off `release/v1.0.x`.
5. **Session lifecycle to rehearse:** [#3887](https://github.com/kagent-dev/kagent/pull/3887) (Session → newer Agent revision) would fix the "my edit didn't reach the running session" wart; with #3860's no-idle-timer-until-recreated, pre-upgrade sessions differ from new ones. No graceful drain until [#3891](https://github.com/kagent-dev/kagent/pull/3891) (`drain in-flight turns on SIGTERM`) — don't scale workers mid-turn.
6. **API/CRD in flight:** [#3762](https://github.com/kagent-dev/kagent/pull/3762) EgressPolicy `authentications[]` (deprecates `authentication`, CEL-enforced, no UI; idle since 12-03); substrate [#101](https://github.com/kagent-dev/substrate/pull/101) extra CAs for egress upstream TLS.
7. **Blocker, re-checked today:** substrate [#192](https://github.com/kagent-dev/substrate/pull/192) (`pass chart-resolved api address to atelet`) **open, untouched since 11-22** — Substrate outside `ate-system` leaves atelet on `api.ate-system.svc`, so workers never register. Stay in `ate-system` or set `--ateapi-address`/`--ateapi-server-name`. Substrate `main` is commit-flat since 12-01.
8. **UI in review:** [#3879](https://github.com/kagent-dev/kagent/pull/3879) list/details consistency, [#3893](https://github.com/kagent-dev/kagent/pull/3893) Referenced-by tab, [#3852](https://github.com/kagent-dev/kagent/pull/3852) Quickstart wizard, [#3737](https://github.com/kagent-dev/kagent/pull/3737) agent structure.
