# kagent-updates - 2026-12-04

**kagent #3860 merged 12-04 01:00Z — idle-actor suspension + interrupted-resume recovery, the fix for `no worker has room for the actor` on Substrate; #3345 adds `spec.workspace.repositories` (Git checkout into `/data/workspace`) to Agent and SandboxTemplate. 10 PRs merged (kagent + website); no new releases; substrate, tools, kmcp, doc2vec flat.**

Window: since 2026-12-03 (previous `latest.md`). Today: 2026-12-04 (America/Toronto). Moved: kagent, website. Flat: substrate, tools, kmcp, doc2vec, khook, byo-ext, mockllm.

## Releases

- **No new releases in window.** Unchanged: [kagent v1.0.1](https://github.com/kagent-dev/kagent/releases/tag/v1.0.1) (11-12 stable; newest tag [v0.10.7](https://github.com/kagent-dev/kagent/releases/tag/v0.10.7) 11-23), [substrate v1.1.0-alpha1](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-alpha1) over [v1.0.1](https://github.com/kagent-dev/substrate/releases/tag/v1.0.1), [tools v0.3.2](https://github.com/kagent-dev/tools/releases/tag/v0.3.2), [kmcp v0.4.0](https://github.com/kagent-dev/kmcp).
- [doc2vec v2.18.1](https://github.com/kagent-dev/doc2vec/releases/tag/v2.18.1) / [v2.18.0](https://github.com/kagent-dev/doc2vec/releases/tag/v2.18.0) (12-03) remain the org's newest publishes — reported yesterday, no follow-on.
- `release/v1.0.x` HEAD [`ef9b671`](https://github.com/kagent-dev/kagent/commit/ef9b671e1c2e4dc636954caf3bd8da25785c25db) (12-01) → **v1.0.2 not cut**; `release/v0.10.x` HEAD [`16e5363`](https://github.com/kagent-dev/kagent/commit/16e53630c1062e82c372b70a41e646bbf0f8d9c4) (11-23) → **v0.10.8 not cut**; `main` HEAD [`4cb8e88`](https://github.com/kagent-dev/kagent/commit/4cb8e888f250f8fa82d41e320b5392bf031b7ae8) (12-04 00:28Z).

## Highlights

- **Capacity-leak fix merged — test this first** ([#3860](https://github.com/kagent-dev/kagent/pull/3860), [`4cb8e88`](https://github.com/kagent-dev/kagent/commit/4cb8e888f250f8fa82d41e320b5392bf031b7ae8)): a cancelled/failed send left an Actor `RESUMING`/`RUNNING` with no turn, filling workers until **`no worker has room for the actor`**. Adds resume recovery (60 s/attempt, 2 min budget, ≤8 concurrent, metric `kagent.session.resume.abandoned`), `config.runtimeDefaults.idleTimeout` (default `300s`, delivered as `KAGENT_IDLE_TIMEOUT`, **not chart-rendered**), runtime `ReportIdle`, one leased suspension flow (**Postgres migration `000005`**), and config parsers that ignore unknown fields so **old BYO / pinned-`workload.image` images keep working**.
- **New API surface: Git workspace sources** ([#3345](https://github.com/kagent-dev/kagent/pull/3345), `enhancement`, [`be6a141`](https://github.com/kagent-dev/kagent/commit/be6a141009c203a7b43929367531de4e97d35bd8)): `spec.workspace.repositories` (≤1 repo) on **Agent and SandboxTemplate**; checkout lands at `/data/workspace` during golden preparation, credentials injected by Substrate and never stored in the tree; resumes and checkpoint forks keep edits without re-fetching; Go ADK, Codex, Claude, managed Sandbox. Pin a SHA (refs resolve once). Wart: the worker can wait out the 4-min readiness probe after Git exits early.
- **Telemetry shape changed** ([#3868](https://github.com/kagent-dev/kagent/pull/3868), adk-go v2.6.0 → v2.9.0): `execute_tool` spans carry `gen_ai.tool.call.arguments`/`gen_ai.tool.call.result` instead of `gcp.vertex.agent.tool_call_args`/`tool_response`; content attrs are structured values not JSON strings; new `invoke_workflow` span. Re-shoot Jaeger demos; follow-up open: [#3876](https://github.com/kagent-dev/kagent/pull/3876).
- **UI branding unblocked** ([#3725](https://github.com/kagent-dev/kagent/pull/3725), `bug`): `KAGENT_UI_EXTENSION_*` was cut at the first newline, so multi-line CSS / markdown / inline SVG set with `helm --set-file` lost every line but the first.
- **Build/CI** ([#3862](https://github.com/kagent-dev/kagent/pull/3862)): Yarn 4.9.0 committed with `yarnPath`; no Corepack / `repo.yarnpkg.com` fetches in `ui-tests` or the UI image build.
- **Customer-ready docs**: field guide *Troubleshoot Agent Substrate with kagent* ([website #788](https://github.com/kagent-dev/website/pull/788), 16 real captures from OSS 1.0.1 on kind/K8s 1.37 — `WorkerPoolNotFound`, `Compatible=False`, `ActorTemplateRetrying`, egress-as-DNS-error, `atenet-egress` log); OpenAI defaults + Responses-API requirement for Codex ([#791](https://github.com/kagent-dev/website/pull/791)); sandbox guest image and WorkerPool conditions ([#792](https://github.com/kagent-dev/website/pull/792)); RSS/git dates off ([#789](https://github.com/kagent-dev/website/pull/789)); shared conrefs ([#790](https://github.com/kagent-dev/website/pull/790)).
- **0.10.x CVE pressure** ([#3864](https://github.com/kagent-dev/kagent/pull/3864), `bug`, `blocked`): v0.10.7 images carry 9 OpenSSL CVEs (cleared by a Wolfi rebuild) + **GHSA-xh24-9qpg-8w28** in `go-openapi/swag/jsonutils` v0.25.4 (unbounded recursion → stack exhaustion), fixed at v0.29.2; asks for **v0.10.8**, now also backed by [#3874](https://github.com/kagent-dev/kagent/pull/3874)/[#3875](https://github.com/kagent-dev/kagent/pull/3875).

## Merged PRs by repo

| Repo | PR | Title | Author | Merged (UTC) |
|---|---|---|---|---|
| kagent | [#3860](https://github.com/kagent-dev/kagent/pull/3860) | actor/session: suspend idle runtimes, recover interrupted resumes | shashankram | 12-04 01:00 |
| kagent | [#3345](https://github.com/kagent-dev/kagent/pull/3345) | feat: Git workspace sources for agents and sandboxes | EItanya | 12-03 19:14 |
| kagent | [#3868](https://github.com/kagent-dev/kagent/pull/3868) | chore(deps): bump google.golang.org/adk/v2 to v2.9.0 | krisztianfekete | 12-03 20:35 |
| kagent | [#3725](https://github.com/kagent-dev/kagent/pull/3725) | fix(ui): keep every line of `KAGENT_UI_EXTENSION_*` | moezdil | 12-03 21:06 |
| kagent | [#3862](https://github.com/kagent-dev/kagent/pull/3862) | ci: commit Yarn and cache ui-tests packages | cjlg-soloio | 12-03 18:03 |
| website | [#788](https://github.com/kagent-dev/website/pull/788) | Blog: Troubleshoot Agent Substrate with kagent OSS | sebbycorp | 12-04 00:02 |
| website | [#792](https://github.com/kagent-dev/website/pull/792) | Sandbox guest image, WorkerPool conditions | Rachael-Graham | 12-03 20:58 |
| website | [#791](https://github.com/kagent-dev/website/pull/791) | Document OpenAI API defaults | Rachael-Graham | 12-03 21:08 |
| website | [#790](https://github.com/kagent-dev/website/pull/790) | Shared page conrefs (main + latest) | Rachael-Graham | 12-03 16:06 |
| website | [#789](https://github.com/kagent-dev/website/pull/789) | Turn off RSS feeds and git page dates | kristin-kronstain-brown | 12-03 17:21 |

Plus 3 doc2vec PRs counted yesterday ([#152](https://github.com/kagent-dev/doc2vec/pull/152), [#153](https://github.com/kagent-dev/doc2vec/pull/153), [#151](https://github.com/kagent-dev/doc2vec/pull/151)) — [full search](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-12-03&type=pullrequests) (13).

## Watch list (kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper)

1. **#3860 — upgrade, then break it.** Applies migration `000005`. Cancel sends mid-restore and after readiness: the Actor must suspend and the worker free; watch `kagent.session.resume.abandoned`. Set `config.runtimeDefaults.idleTimeout` yourself (not chart-rendered); pre-upgrade sessions get **no idle timer until recreated**; rollback mid-suspension strands the claim; recovery/suspension opt out of Substrate's 30 s call timeout — check your Substrate build tolerates longer `ResumeActor`/`SuspendActor` deadlines.
2. **#3345 — re-apply CRDs before demoing.** BYO Git repo + credentials into the Substrate worker; pin a SHA; expect the 4-min readiness wait when Git exits early.
3. **Telemetry drift:** post-#3868 spans differ from alpha12's — don't mix old/new screenshots; track [#3876](https://github.com/kagent-dev/kagent/pull/3876).
4. **v0.10.8 still uncut** ([#3864](https://github.com/kagent-dev/kagent/pull/3864) `blocked`) — push for the patch if you need scanned/air-gapped 0.10.x images.
5. **Blocker, re-checked today:** substrate [#192](https://github.com/kagent-dev/substrate/pull/192) — `open`/`blocked`, +20/-3, head `d7177b9`, **untouched since 11-22**; Substrate outside `ate-system` leaves atelet on `api.ate-system.svc` → **workers never register**. Stay in `ate-system` or set `--ateapi-address`/`--ateapi-server-name`.
6. **CRD in flight:** [#3762](https://github.com/kagent-dev/kagent/pull/3762) EgressPolicy `authentications[]` (deprecates `authentication`, CEL-enforced, no UI) — `open`/`dirty`, updated 12-03 20:04Z.
7. **Substrate frozen:** no commits since before 12-03 (base `fd66419`) — nothing to re-pull; only open movement is [#122](https://github.com/kagent-dev/substrate/pull/122) (metadata on component serviceaccounts).
8. **UI in review:** [#3852](https://github.com/kagent-dev/kagent/pull/3852) Quickstart wizard, [#3737](https://github.com/kagent-dev/kagent/pull/3737) agent structure on details page, [#3500](https://github.com/kagent-dev/kagent/pull/3500)/[#3501](https://github.com/kagent-dev/kagent/pull/3501) MCP URL elicitations, [#3677](https://github.com/kagent-dev/kagent/pull/3677) subagents in their own Session; docs [#793](https://github.com/kagent-dev/website/pull/793), [#753](https://github.com/kagent-dev/website/pull/753).
