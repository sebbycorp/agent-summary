# kagent-updates - 2026-12-09

**kagent v1.1.0-alpha1 shipped 12-07 with the two demo-critical features — `kagent session upgrade` and MCP URL elicitations as A2A `auth-required` — plus LangChain v1 graphs unchanged and a Go 1.27.5 CVE fix; the substrate v1.1.0-alpha2 bump finally merged, settling the Substrate-0.6 pairing. 49 PRs merged across 6 repos, incl. new repo `kagent-dev/helm`.**

Window: since 2026-12-07 (prev `latest.md`). Today 2026-12-09 (Toronto). No kagent `main` commits after 12-08 23:28Z; zero on `release/v0.10.x`/`release/v1.0.x`.

## Releases

- **kagent [v1.1.0-alpha1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-alpha1)** — prerelease 12-07 18:11Z, first 1.1-line tag (`v1.0.0-rc3...v1.1.0-alpha1`); notes also cover [Git workspace sources](https://github.com/kagent-dev/kagent/pull/3345), [`A2A-Version` enforced on gateway RPCs](https://github.com/kagent-dev/kagent/pull/3797), [idle-actor suspend/recovery](https://github.com/kagent-dev/kagent/pull/3860).
- Unchanged: substrate [v1.1.0-alpha2](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-alpha2) / stable [v1.0.1](https://github.com/kagent-dev/substrate/releases/tag/v1.0.1); kagent stable [v1.0.1](https://github.com/kagent-dev/kagent/releases/tag/v1.0.1), newest 0.10.x [v0.10.7](https://github.com/kagent-dev/kagent/releases/tag/v0.10.7); [tools v0.3.2](https://github.com/kagent-dev/tools/releases/tag/v0.3.2).
- **v0.10.8 / v1.0.2 still uncut** — no commits on either release branch since 12-06, so the OpenSSL/GHSA-xh24-9qpg-8w28 fixes stay unreleased ([`f8c8874`](https://github.com/kagent-dev/kagent/commit/f8c8874ae82761835dd67ba3eb943fe2e0536bd7)). Keep the SHA-rebuild for scanned demos.

## Highlights

- **Substrate 0.6 pairing official in-tree** ([#3888](https://github.com/kagent-dev/kagent/pull/3888)) — `unstable` last report, now in alpha1: no go.mod patch needed to run substrate alpha2 with a kagent alpha1 controller.
- **Sessions upgrade to a newer Agent revision** ([#3887](https://github.com/kagent-dev/kagent/pull/3887), 12-08 21:55Z, 80 files) — new `UpgradeSession` RPC + `kagent session upgrade`: suspends the Actor, repoints at the target ActorTemplate, applies target egress policy, rolls back with `FAILED_PRECONDITION` on failure; refused mid-turn or while awaiting approval. Caveats: one harness type per upgrade; Claude Code now `--system-prompt-snapshot off`; Codex re-injects changed instructions.
- **MCP URL elicitations → `auth-required`, with UI card** ([#3884](https://github.com/kagent-dev/kagent/pull/3884)) — the answer to last report's closed #3889: the pause carries `url_elicitation_request`, the MCP bridge shows `input_required` with URL-mode input, chat offers "I've finished"/"Decline"/"Cancel" (https, or http loopback only); a plain reply now declines instead of stranding the call. `a2a-go` pinned to an unreleased commit until 2.10.0.
- **CVE fix on `main`: Go 1.27.5** ([#3937](https://github.com/kagent-dev/kagent/pull/3937), 12-08 23:30Z) — CVE-2026-97054/GO-2026-6859: HTTP/1 `MaxBytesReader`/`MaxBytesHandler` panic, reachable per govulncheck. Post-dates alpha1 and absent from v1.0.x/v0.10.x — rebuild at [`cf13f1b`](https://github.com/kagent-dev/kagent/commit/cf13f1b7b135f74a0f74fdaa81f3c9f96136f0d1).
- **Sub-agent HITL fixed** ([#3655](https://github.com/kagent-dev/kagent/pull/3655)) — a second `request_confirmation` in one remote-A2A run was dropped by the vendored Go ADK, so the model re-invoked the sub-agent and orphaned the task; now a named failure.
- **Two demo wins:** LangChain v1 `create_agent` graphs run unchanged ([#3885](https://github.com/kagent-dev/kagent/pull/3885)); in-flight turns drain on SIGTERM ([#3891](https://github.com/kagent-dev/kagent/pull/3891)) — matters under Substrate suspend/restore.
- **Usage math fixed twice** ([#3734](https://github.com/kagent-dev/kagent/pull/3734) cached+reasoning tokens, [#3927](https://github.com/kagent-dev/kagent/pull/3927) non-negative counts); UI gains message queueing ([#3897](https://github.com/kagent-dev/kagent/pull/3897)) and an agent Overview tree ([#3737](https://github.com/kagent-dev/kagent/pull/3737)).
- **Contributing policy** ([#3935](https://github.com/kagent-dev/kagent/pull/3935)) — from **2027-01-01** PRs need an issue labeled `ready_for_pr`; stale PRs closed 2027-01-08. CVE fixes/backports exempt.
- **Also new:** [helm #1](https://github.com/kagent-dev/helm/pull/1), first merge in new repo `kagent-dev/helm`; [mockllm #16](https://github.com/kagent-dev/mockllm/pull/16) makes mock OpenAI/Anthropic servers faithful enough for OTel GenAI — good for offline trace demos.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged (UTC) |
|---|---|---|---|---|
| kagent | [#3888](https://github.com/kagent-dev/kagent/pull/3888) | chore(deps): upgrade Substrate to v1.1.0-alpha2 | codyhartsook | 12-07 13:39 |
| kagent | [#3887](https://github.com/kagent-dev/kagent/pull/3887) | feat(session): upgrade a Session to a newer Agent revision | EItanya | 12-08 21:55 |
| kagent | [#3884](https://github.com/kagent-dev/kagent/pull/3884) | feat(harness): pause MCP URL elicitations as `auth-required` | supreme-gg-gg | 12-07 13:39 |
| kagent | [#3937](https://github.com/kagent-dev/kagent/pull/3937) | chore(go): bump Go 1.27.5, fixes CVE-2026-97054 | EItanya | 12-08 23:30 |
| kagent | [#3655](https://github.com/kagent-dev/kagent/pull/3655) | fix(adk): sub-agent's second approval, not a new run | arun-elr | 12-08 23:42 |
| kagent | [#3885](https://github.com/kagent-dev/kagent/pull/3885) | feat(langgraph): LangChain v1 create_agent graphs unchanged | jicowan | 12-07 13:56 |
| kagent | [#3891](https://github.com/kagent-dev/kagent/pull/3891) | runtime/adk: drain in-flight turns on SIGTERM | shashankram | 12-07 18:39 |
| kagent | [#3897](https://github.com/kagent-dev/kagent/pull/3897) | feat(ui): queue messages during agent responses | RameshwariS | 12-08 22:45 |
| kagent | [#3737](https://github.com/kagent-dev/kagent/pull/3737) | feat(ui): agent structure on details page | alan-bentley-pgh | 12-08 21:47 |
| kagent | [#3733](https://github.com/kagent-dev/kagent/pull/3733) | Support `kagent dashboard` in Linux | Stevenjin8 | 12-08 17:02 |
| kagent | [#3927](https://github.com/kagent-dev/kagent/pull/3927) | fix(adk): keep OpenAI token usage non-negative | krisztianfekete | 12-08 14:02 |
| kagent | [#3734](https://github.com/kagent-dev/kagent/pull/3734) | fix(adk): cached + reasoning tokens (OpenAI) | pcbeingused33 | 12-07 16:05 |
| kagent | [#3389](https://github.com/kagent-dev/kagent/pull/3389) | fix(adk): Parameters as Anthropic tool input schema | QuentinBisson | 12-07 18:14 |
| kagent | [#3806](https://github.com/kagent-dev/kagent/pull/3806) | feat(cli): PowerShell install script (Windows) | sebbycorp | 12-07 16:59 |
| kagent | [#3935](https://github.com/kagent-dev/kagent/pull/3935) | docs: require ready_for_pr issue before PR review | EItanya | 12-08 22:23 |
| substrate | [#122](https://github.com/kagent-dev/substrate/pull/122) | feat(helm): metadata on component serviceaccounts | alexnovak | 12-07 18:21 |
| mockllm | [#16](https://github.com/kagent-dev/mockllm/pull/16) | feat: match OpenAI/Anthropic APIs for OTel GenAI | krisztianfekete | 12-08 22:44 |
| doc2vec | [#158](https://github.com/kagent-dev/doc2vec/pull/158) | feat(sync): HTTP-first crawl, batched writes, Qdrant indexes | djannot | 12-08 08:15 |
| website | [#812](https://github.com/kagent-dev/website/pull/812) | Document controller API retry behavior | Rachael-Graham | 12-08 21:44 |
| helm | [#1](https://github.com/kagent-dev/helm/pull/1) | fix(action): DeleteWithResult for client-go v0.38 | codyhartsook | 12-07 18:48 |

**+29 more** (dependabot/CI/auto-docs; notable: go-minor-patch ×40 [#3919](https://github.com/kagent-dev/kagent/pull/3919), google-genai→3.7.0 [#3907](https://github.com/kagent-dev/kagent/pull/3907), mockllm [#15](https://github.com/kagent-dev/mockllm/pull/15), doc2vec [#160](https://github.com/kagent-dev/doc2vec/pull/160), website docs [#801](https://github.com/kagent-dev/website/pull/801)/[#800](https://github.com/kagent-dev/website/pull/800)) — [full merged search](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-12-07&type=pullrequests)

## Watch list (kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper)

1. **Baseline choice:** alpha1 already has #3887/#3884/#3885/#3891/#3927/#3734/#3389 + substrate alpha2; SHA rebuilds should be ≥ [`cf13f1b`](https://github.com/kagent-dev/kagent/commit/cf13f1b7b135f74a0f74fdaa81f3c9f96136f0d1) (Go 1.27.5) for the `net/http` panic.
2. **Test `kagent session upgrade` early** — verify rollback (rejected template → `FAILED_PRECONDITION`, snapshot restored), the one-harness-type rule, and #3860 leased suspensions / `config.runtimeDefaults.idleTimeout`.
3. **A2A clients must send `A2A-Version`** ([#3797](https://github.com/kagent-dev/kagent/pull/3797)) — re-test curl scripts, custom SDK callers, MCP clients. URL elicitations are now demoable E2E ([#801](https://github.com/kagent-dev/website/pull/801) docs).
4. **Open, worth carrying:** [#3917](https://github.com/kagent-dev/kagent/pull/3917) (ate-api startup retry — CrashLoopBackOff; active 12-09), [#3653](https://github.com/kagent-dev/kagent/pull/3653) (Substrate timeouts), [#3784](https://github.com/kagent-dev/kagent/pull/3784)/[#3647](https://github.com/kagent-dev/kagent/pull/3647) (cancellation), [#3018](https://github.com/kagent-dev/kagent/pull/3018) (credential passthrough).
5. **API/CRD changes to test, not adopt:** [#3762](https://github.com/kagent-dev/kagent/pull/3762) (`EgressPolicy.authentications`), [#3880](https://github.com/kagent-dev/kagent/pull/3880) (sub-agent results to parent), [#3940](https://github.com/kagent-dev/kagent/pull/3940) (A2A handler exposed), [#3920](https://github.com/kagent-dev/kagent/pull/3920)/[#3921](https://github.com/kagent-dev/kagent/pull/3921)/[#3922](https://github.com/kagent-dev/kagent/pull/3922) (blockers, access requests), [#3852](https://github.com/kagent-dev/kagent/pull/3852) (Quickstart wizard).
6. **Substrate namespace blocker persists:** substrate [#192](https://github.com/kagent-dev/substrate/pull/192) open since 11-22 — install in `ate-system` or set `--ateapi-address`/`--ateapi-server-name`. Substrate's only window commit is Helm metadata ([`a93c72a`](https://github.com/kagent-dev/substrate/commit/a93c72af157ec6e610f32e4f1375e00824b72ac4)); alpha2 stays compatible with kagent `main`.
7. **Python agents:** uncut CVE tags; google-genai 3.7.0 + google-adk 2.16.0 task-store retention/scoping changes — re-test A2A delegation/resume.
