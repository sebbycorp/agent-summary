# kagent-updates - 2026-12-03

**UI gained harness + MCP-server details pages and cross-resource links (#3712), and the controller waits for PostgreSQL before migrating (#3805); watch #3860 (idle-actor suspension + interrupted-resume recovery, +5195/-295), which fixes `no worker has room for the actor` on Substrate. doc2vec shipped v2.18.0/v2.18.1 with Qdrant aliases. 14 PRs merged over 3 repos; no kagent/substrate release.**

Window: since 2026-12-02 (`latest.md`). Today: 2026-12-03 (America/Toronto). kagent, website and doc2vec moved; substrate / kmcp / tools / khook / byo-ext / mockllm: no commits, no merged PRs.

## Releases

- **[doc2vec v2.18.1](https://github.com/kagent-dev/doc2vec/releases/tag/v2.18.1)** — 12-03 09:20Z: jsdom 27.4 (parse5 8.1.1, SNYK-JS-PARSE5-22742152), chalk 5.6.2, express 5.3.0, Qdrant client 1.20, `npm audit` clean. [v2.18.0](https://github.com/kagent-dev/doc2vec/releases/tag/v2.18.0) (09:01) adds Qdrant aliases — pull 2.18.1 for RAG demos.
- **No new kagent / substrate release.** Unchanged: [kagent v1.0.1](https://github.com/kagent-dev/kagent/releases/tag/v1.0.1) (11-12 stable; newest tag [v0.10.7](https://github.com/kagent-dev/kagent/releases/tag/v0.10.7) 11-23), [substrate v1.1.0-alpha1](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-alpha1) (11-23) over [v1.0.1](https://github.com/kagent-dev/substrate/releases/tag/v1.0.1) (11-08), [kmcp v0.4.0](https://github.com/kagent-dev/kmcp/releases/tag/v0.4.0). `release/v1.0.x` has no commit after 12-01 → **v1.0.2 not cut**.

## Highlights

- **UI object model** ([kagent #3712](https://github.com/kagent-dev/kagent/pull/3712), `enhancement`, [`88755e4`](https://github.com/kagent-dev/kagent/commit/88755e480e920ed15005f6a2abed533a8f5a3ee9)): new **harness and MCP-server details pages** (server page = Tools + Referenced-by, one search), harness/template/model/tool references clickable everywhere incl. the sidebar, list rows open on click (Cmd/Ctrl = new tab), tools grouped by server. Best demo surface added this week; `main`-only.
- **Fresh-install reliability** ([#3805](https://github.com/kagent-dev/kagent/pull/3805), `bug`, [`a34958f`](https://github.com/kagent-dev/kagent/commit/a34958f3825ab53b94a962c4e24a9b6a17a39e8a)): the controller retries transient Postgres failures up to 2 min before applying/verifying migrations, and the Helm **startup probe default goes to ~10 min** — recovered a 60 s DB outage with zero restarts. Relevant if alpha12 CrashLoops on a cold cluster.
- **Perf** ([#3847](https://github.com/kagent-dev/kagent/pull/3847), `bug`): the `*AcrossNamespaces` hooks sent one List RPC per namespace (hundreds on the Agents + Harnesses tabs). Now one cluster-wide read filtered client-side under one cache key; per-namespace `refused` warnings dropped. Direct win on omni-viper.
- **Capacity-leak fix under review — test this** ([#3860](https://github.com/kagent-dev/kagent/pull/3860), open, 94 files **+5195/-295**): a cancelled/failed send left an Actor `RESUMING`/`RUNNING` with no turn, filling workers until sessions failed with **`no worker has room for the actor`**. Adds resume recovery (60 s/attempt, 2 min budget, ≤8 concurrent), `config.runtimeDefaults.idleTimeout` (default `300s`, delivered as `KAGENT_IDLE_TIMEOUT`, not chart-rendered), runtime `ReportIdle`, one leased suspension flow (migration `000005`), and parsers that ignore unknown config fields so **old BYO / pinned-`workload.image` images keep working**.
- **0.10.x CVE pressure** ([#3864](https://github.com/kagent-dev/kagent/pull/3864), open/`blocked`, +48/-47): v0.10.7 images carry 9 OpenSSL CVEs (cleared by a Wolfi rebuild) + **GHSA-xh24-9qpg-8w28** in `go-openapi/swag/jsonutils` v0.25.4 (unbounded recursion → stack exhaustion), fixed at v0.29.2. Author asks maintainers to cut **v0.10.8** — matters for scanned/air-gapped demo images.
- **doc2vec Qdrant aliases** ([#152](https://github.com/kagent-dev/doc2vec/pull/152)): `alias` + `alias_min_ratio` (0.5); the alias moves atomically after a successful sync, refused (source fails) if the collection is empty or under the ratio — kills the stale-docs failure mode on version bumps.
- **Docs/naming:** chats/sessions are now **"conversations"**, route `/agents/:id/conversation` ([website #784](https://github.com/kagent-dev/website/pull/784)), old `/chat` links redirected ([kagent #3858](https://github.com/kagent-dev/kagent/pull/3858)); "create from an existing agent/template/harness" documented ([#785](https://github.com/kagent-dev/website/pull/785)); 0.x conrefs pinned to kagent `0.10.7` / substrate `0.0.9` ([#778](https://github.com/kagent-dev/website/pull/778)); Grafana + agentevals observability blog ([#786](https://github.com/kagent-dev/website/pull/786)). The screenshot bot produced a diff ([#783](https://github.com/kagent-dev/website/pull/783)) → the UI really changed.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged (UTC) |
|---|---|---|---|---|
| kagent | [#3712](https://github.com/kagent-dev/kagent/pull/3712) | feat(ui): harness + MCP server details pages, resource links | alan-bentley-pgh | 12-02 19:08 |
| kagent | [#3805](https://github.com/kagent-dev/kagent/pull/3805) | fix(controller): wait for PostgreSQL before migrations | supreme-gg-gg | 12-02 22:23 |
| kagent | [#3847](https://github.com/kagent-dev/kagent/pull/3847) | fix(ui): list every namespace in one request | cjlg-soloio | 12-02 16:27 |
| kagent | [#3858](https://github.com/kagent-dev/kagent/pull/3858) | fix(ui): redirect old /chat links to /conversation | Charlesthebird | 12-02 20:09 |
| doc2vec | [#152](https://github.com/kagent-dev/doc2vec/pull/152) | feat(qdrant): move a stable alias after each sync | jmunozro | 12-03 08:50 |
| doc2vec | [#153](https://github.com/kagent-dev/doc2vec/pull/153) | chore(deps): jsdom/chalk/express/Qdrant, audit clean | djannot | 12-03 09:15 |
| doc2vec | [#151](https://github.com/kagent-dev/doc2vec/pull/151) | chore(security): pinned versions of actions | jcchavezs | 12-03 09:15 |
| website | [#784](https://github.com/kagent-dev/website/pull/784) | Rename the UI chat page to the conversation view | kristin-kronstain-brown | 12-02 18:36 |
| website | [#785](https://github.com/kagent-dev/website/pull/785) | docs(ui): create agent/template/harness from an existing one | kristin-kronstain-brown | 12-02 18:37 |
| website | [#786](https://github.com/kagent-dev/website/pull/786) | Blog: agentic observability (Grafana + agentevals) | AdminTurnedDevOps | 12-02 17:07 |
| website | [#778](https://github.com/kagent-dev/website/pull/778) | kagent 0.x reference docs at v0.10.7 (conrefs changed) | github-actions[bot] | 12-02 18:38 |
| website | [#783](https://github.com/kagent-dev/website/pull/783) | [Automated] refresh mock-backed UI screenshots | github-actions[bot] | 12-02 18:40 |

+2 more website deps ([#779](https://github.com/kagent-dev/website/pull/779), [#777](https://github.com/kagent-dev/website/pull/777)) — [full search](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-12-02&type=pullrequests) (14 total).

## Watch list (kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper)

1. **[#3860](https://github.com/kagent-dev/kagent/pull/3860)** — highest value/risk in the org. On merge: cancel sends mid-restore, confirm the Actor suspends and the worker frees, watch `kagent.session.resume.abandoned`; `idleTimeout` isn't chart-rendered and pre-upgrade sessions get no idle timer.
2. **[#3864](https://github.com/kagent-dev/kagent/pull/3864)**: ask whether **v0.10.8** gets cut — affects air-gapped 0.10.x images.
3. **Blocker, re-checked today:** substrate [#192](https://github.com/kagent-dev/substrate/pull/192) — `open`/`blocked`, +20/-3 over 3 files, head `d7177b9`, **untouched since 11-22**. Substrate installed outside `ate-system` leaves atelet on `api.ate-system.svc` → **workers never register**; stay in `ate-system` or set `--ateapi-address`/`--ateapi-server-name`.
4. **CRD/API:** [#3762](https://github.com/kagent-dev/kagent/pull/3762) EgressPolicy `authentications[]` (deprecates `authentication`, CEL-enforced, no UI) touched 12-03 03:16Z — re-apply the CRD before multi-auth egress demos.
5. **Upgrade/rollback:** [#3850](https://github.com/kagent-dev/kagent/pull/3850) (`testing`, `blocked`, 71 files) — one customer-path scenario in importable `go/core/test/upgradetest`; rollback keeps the new worker image because **Substrate does not support a control plane newer than its workers**. Check before demoing an alpha12 downgrade.
6. **UI to re-shoot:** [#3852](https://github.com/kagent-dev/kagent/pull/3852) Quickstart wizard/empty states, [#3737](https://github.com/kagent-dev/kagent/pull/3737) agent structure on the details page, [#3725](https://github.com/kagent-dev/kagent/pull/3725) multiline `KAGENT_UI_EXTENSION_*`.
7. **Substrate/kmcp opens touched today:** [#122](https://github.com/kagent-dev/substrate/pull/122) metadata on component serviceaccounts, [#71](https://github.com/kagent-dev/substrate/pull/71) helm-e2e runs every lane, [#39](https://github.com/kagent-dev/substrate/pull/39) atelet `HostToContainer` on `/var/lib/kubelet/plugins`; kmcp [#148](https://github.com/kagent-dev/kmcp/pull/148) `--metrics-secure=false` when `secureServing` is false.
8. **Docs in flight:** [website #788](https://github.com/kagent-dev/website/pull/788) Troubleshoot Agent Substrate with kagent OSS, [#787](https://github.com/kagent-dev/website/pull/787) sandbox guest image, [#569](https://github.com/kagent-dev/website/pull/569) Claude Code on Agent Substrate.
9. `kagent` `main` HEAD [`a34958f`](https://github.com/kagent-dev/kagent/commit/a34958f3825ab53b94a962c4e24a9b6a17a39e8a) (12-02 21:57Z); substrate `main` unchanged. **Nothing above is in a released image except doc2vec 2.18.x — no kagent/substrate re-pull today.**
