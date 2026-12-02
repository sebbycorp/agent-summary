# kagent-updates - 2026-12-02

**Two backports landed on `release/v1.0.x` — the Python BYO gRPC fix (#3795) and the optional UI (#3845) — so a v1.0.2 patch looks imminent for alpha12; the A2A gateway now hard-enforces `A2A-Version` (#3797), the substrate snapshot-read retry merged (#3842), substrate added `podLabels` (#48), the UI grew a mic button (#3848). 15 PRs merged, no new releases.**

Window: since 2026-12-01 (`latest.md`). Today: 2026-12-02 (America/Toronto). Only kagent, website and substrate moved; kmcp / tools / khook / doc2vec / mockllm: nothing.

## Releases

**None in window.** Unchanged: [kagent v1.0.1](https://github.com/kagent-dev/kagent/releases/tag/v1.0.1) (11-12, latest stable; newest tag v0.10.7 11-23), [substrate v1.1.0-alpha1](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-alpha1) (11-23) over stable [substrate v1.0.1](https://github.com/kagent-dev/substrate/releases/tag/v1.0.1) (11-08), [kmcp v0.4.0](https://github.com/kagent-dev/kmcp/releases/tag/v0.4.0). tools / doc2vec / khook / byo-ext / mockllm: none.

## Highlights

- **1.0.x is moving again — plan for v1.0.2.** Both merged into `release/v1.0.x` (base `c86529b`) minutes apart by `EItanya` — [#3795](https://github.com/kagent-dev/kagent/pull/3795) backports #3729 — the previously **non-functional OpenAI / CrewAI / LangGraph BYO adapters on Substrate** (42 files +362/-796, no breaking v1.0 changes), making BYO-on-Substrate demos viable on 1.0.x; and [#3845](https://github.com/kagent-dev/kagent/pull/3845) brings `ui.enabled` to 1.0.x (16 files +148/-6, default render unchanged; chart now refuses `oauth2-proxy.enabled=true` with `ui.enabled=false`).
- **A2A version negotiation is now strict** ([#3797](https://github.com/kagent-dev/kagent/pull/3797), `bug`, `main`): the push-config list override is gone (a2a-go v2.7.0 keeps `nextPageToken`) and **both bindings now reject unsupported versions — a missing/empty `A2A-Version` counts as 0.3 and is rejected by the 1.0 gateway.** Re-test curl/grpcurl A2A clients that omit the header.
- **Actor suspend flake fixed on `main`** ([#3842](https://github.com/kagent-dev/kagent/pull/3842), `bug`): one `Unavailable` from the `GetActor` poll after `SuspendActor` no longer aborts the durable-snapshot wait (250 ms retries, suspend RPC once). Complements #3653/#3654, relates to #3312.
- **Substrate's first merge in weeks** ([substrate #48](https://github.com/kagent-dev/substrate/pull/48), [`598c317`](https://github.com/kagent-dev/substrate/commit/598c317e22462f4e5271f7ce0bfc84409e0581ca)): `podLabels` (empty by default) on long-running pod templates in `substrate`, `substrate-podcert`, `substrate-atelet` — knob for tagging OTLP export by tenant. `app` overrides rejected. **`main`-only, not in alpha1.**
- **UI: voice dictation** ([#3848](https://github.com/kagent-dev/kagent/pull/3848), `enhancement`, [commit `22f0493`](https://github.com/kagent-dev/kagent/commit/22f04933ec5a7c42a4c86f1f7519e8d167981852)) — mic button beside Send, Web Speech API only (no Firefox), transcript editable before send. `main`-only.
- **Docs:** HTTP/JSON-RPC `curl` examples for the A2A guide ([website #742](https://github.com/kagent-dev/website/pull/742)); BYO-harness-in-the-UI documented at `latest`/`main` ([#723](https://github.com/kagent-dev/website/pull/723)). Site tooling: `docs-theme-extras` 0.6.1 ([#782](https://github.com/kagent-dev/website/pull/782)), Worker runtimes out of Dep groups ([#776](https://github.com/kagent-dev/website/pull/776)).
- **Supply chain:** the 11-30 "pin GitHub Actions" batch is merging — [website #774](https://github.com/kagent-dev/website/pull/774) merged (tools #119, kmcp #146, khook #21, doc2vec #151 open).

## Merged PRs by repo

| Repo | PR | Title | Author | Merged (UTC) |
|---|---|---|---|---|
| kagent | [#3795](https://github.com/kagent-dev/kagent/pull/3795) | [backport] OpenAI/CrewAI/LangGraph BYO agents over gRPC -> 1.0.x | supreme-gg-gg | 12-01 16:45 |
| kagent | [#3845](https://github.com/kagent-dev/kagent/pull/3845) | [backport] UI as optional client of the 1.x platform -> 1.0.x | fiunchinho | 12-01 16:51 |
| kagent | [#3797](https://github.com/kagent-dev/kagent/pull/3797) | a2a: enforce A2A-Version on all gateway RPCs | supreme-gg-gg | 12-01 16:45 |
| kagent | [#3842](https://github.com/kagent-dev/kagent/pull/3842) | substrate: retry unavailable reads while waiting for snapshots | lilong555 | 12-01 15:37 |
| kagent | [#3848](https://github.com/kagent-dev/kagent/pull/3848) | ui: voice input (mic) in the chat box | toreysoloio | 12-01 22:26 |
| substrate | [#48](https://github.com/kagent-dev/substrate/pull/48) | helm: add `podLabels` for the charts' pods | QuentinBisson | 12-01 16:11 |
| website | [#742](https://github.com/kagent-dev/website/pull/742) | docs: HTTP/JSON-RPC examples for a2a-agents | boxcee-interview | 12-01 15:55 |
| website | [#723](https://github.com/kagent-dev/website/pull/723) | docs: BYO harness path in the UI | boxcee-interview | 12-01 15:54 |
| website | [#782](https://github.com/kagent-dev/website/pull/782) | Bump docs-theme-extras to v0.6.1 (+ Defer fix) | kristin-kronstain-brown | 12-01 21:54 |
| website | [#781](https://github.com/kagent-dev/website/pull/781) | Resolve Playwright versions from latest docs line | Rachael-Graham | 12-01 21:17 |
| website | [#776](https://github.com/kagent-dev/website/pull/776) | Separate Worker runtime dependency updates | Rachael-Graham | 12-01 16:20 |

+4 more, deps/pinning ([kagent #3774](https://github.com/kagent-dev/kagent/pull/3774), [website #774](https://github.com/kagent-dev/website/pull/774), [#773](https://github.com/kagent-dev/website/pull/773), [#772](https://github.com/kagent-dev/website/pull/772)) — [full search](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-12-01&type=pullrequests).

## Watch list (kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper)

- **Pairing unchanged:** alpha12 with substrate **v1.0.1** — not v1.1.0-alpha1, which only `main` pins. No chart re-pull today.
- **Watch for the v1.0.2 tag:** `release/v1.0.x` past v1.0.1 is now #3845 + #3795; cherry-pick #3795 if a BYO demo needs it before the tag.
- **Blocker, re-checked today:** substrate [#192](https://github.com/kagent-dev/substrate/pull/192) — `open`, `blocked`, +20/-3 over 3 files, head `d7177b9`, untouched since 11-22. Installing substrate outside `ate-system` leaves atelet on `api.ate-system.svc`, **workers never register**; stay in `ate-system` or set `--ateapi-address`/`--ateapi-server-name`.
- **Opened in window — test when they land:** [kagent #3850](https://github.com/kagent-dev/kagent/pull/3850) customer-path upgrade/rollback scenario (new `upgradetest` pkg; Substrate does **not** support a control plane newer than its workers), [#3847](https://github.com/kagent-dev/kagent/pull/3847) one cluster-wide list, not one RPC per namespace (win on omni-viper), [#3844](https://github.com/kagent-dev/kagent/pull/3844) RemoteMCPServers listable before discovery, [#3852](https://github.com/kagent-dev/kagent/pull/3852) Quickstart wizard, [#3843](https://github.com/kagent-dev/kagent/pull/3843) malformed `ask_user` args, [#3841](https://github.com/kagent-dev/kagent/pull/3841) SSO restart on expiry, [#3849](https://github.com/kagent-dev/kagent/pull/3849) hide Gemini `thoughtSignature` (0.10.x).
- **CRD/API:** [#3762](https://github.com/kagent-dev/kagent/pull/3762) EgressPolicy `authentications[]` (deprecates `authentication`, CEL-enforced, +918/-236, touched 12-02 00:15Z, still `blocked`, **no UI**) -> re-apply the CRD before multi-auth egress demos.
- **doc2vec / RAG:** [#152](https://github.com/kagent-dev/doc2vec/pull/152) adds Qdrant **aliases** (`alias`, `alias_min_ratio` default 0.5) — readers keep a stable name, the alias moves atomically post-sync, short moves refused.
- **Website:** [website #775](https://github.com/kagent-dev/website/pull/775) new **Build Guides** section (guide: observing/evaluating agent workloads), [#778](https://github.com/kagent-dev/website/pull/778) 0.x conref -> `0.10.7` (substrate `0.0.9`), [#783](https://github.com/kagent-dev/website/pull/783) mock UI screenshot refresh (diff = UI changed).
- `kagent` `main` HEAD is now [`22f0493`](https://github.com/kagent-dev/kagent/commit/22f04933ec5a7c42a4c86f1f7519e8d167981852) (12-01 21:58Z), up from `0f7602c`. **Nothing above is in a released image — no re-pull today.**
