# kagent-updates - 2026-12-01

**The idle streak broke: 22 PRs merged on 11-30/12-01 — `ui.enabled` (#3527) makes the UI optional, IPv6/dual-stack chart Services land (#3678, #3839), a glibc CVE fix hits the UI image (#3838), plus a big docs flush — but zero new releases, zero substrate commits, and substrate #192 is still `blocked`, so the non-`ate-system` installer bug stays live on omni-viper.**

Window: since 2026-11-29 (`latest.md`). Today: 2026-12-01 (America/Toronto). PR links in the table below.

## Releases

**None in window** — nothing published since 11-23. Unchanged: [kagent v1.0.1](https://github.com/kagent-dev/kagent/releases/tag/v1.0.1) (11-12, latest stable), [kagent v0.10.7](https://github.com/kagent-dev/kagent/releases/tag/v0.10.7) (11-23, newest tag, `workflow_dispatch`-only), [substrate v1.1.0-alpha1](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-alpha1) (11-23) with [substrate v1.0.1](https://github.com/kagent-dev/substrate/releases/tag/v1.0.1) (11-08) still the stable pairing, [kmcp v0.4.0](https://github.com/kagent-dev/kmcp/releases/tag/v0.4.0). tools / doc2vec / khook / byo-ext / mockllm / community: none.

**Everything merged below is `main`-only — nothing to re-pull for alpha12.**

## Highlights

- **The UI is now optional** (#3527, merged 11-30 18:44Z, 16 files +148/−6): new `ui.enabled` (default `true`, default render byte-identical); `false` skips the UI Deployment, Service, SA, both ConfigMaps, PDB, HTTPRoute and OpenShift Route. Gaps left open: `kagent dashboard` still port-forwards to `service/kagent-ui`, the controller still injects `KAGENT_UI_URL`, `oauth2-proxy` still defaults `UPSTREAM_URL` to `http://kagent-ui:8080`. Good for headless demos. **[#3845](https://github.com/kagent-dev/kagent/pull/3845) (opened today by `fiunchinho`, base `release/v1.0.x`, `blocked`) backports this to 1.0.x — watch it for alpha12.**
- **IPv6/dual-stack Services configurable at last** (#3678, #3839): `ipFamilyPolicy` + ordered `ipFamilies` under `ui.service`/`controller.service` and, separately, `controller.metrics.service`. Empty defaults omit both fields; 420 Helm tests/37 suites; default render unchanged. Fixes a v6 workload behind a v4-only chart Service.
- **Security — UI image CVEs patched on `main` only** (#3838): Chainguard nginx `d660885b…`→`d239032a…` (glibc 2.44-r23→r31) fixes **CVE-2026-115819** (Med) and **CVE-2026-100290** (Low) plus two unrated GHSAs. Three glibc CVEs (124024/121758/126765) still have no upstream fix, and **v1.0.1/alpha12 images remain unpatched** until the next tag.
- **Python deps moved hard** (#3836, #3772, #3773): `openai-agents` 0.24→**0.26.0**, `grpcio` 1.85.1→1.85.4 (fixes a GIL deadlock that freezes the process closing a channel), `authlib`→1.9.10, `httpx`→0.29.0, `langgraph`→1.2.24, and **google-adk ≥2.15.1** now allowed — which reverts streamed `RemoteA2aAgent` output persistence and stops `McpInstructionProvider` auto-filling prompt args from `session.state` (pass `arguments=` explicitly).
- **ModelProviderConfig split documented** (website #728) — read before an 0.x→1.x demo: `spec.discoveryAuth.secretRef` (discovery, OpenAI-compatible only) vs `spec.modelConfigTemplate.auth.secretRef` (invocation); cached inventories dropped from `status`, non-refresh lookup → NotFound. The upgrade guide's `yq` conversion now emits **both**; the old one left generated ModelConfigs with no invocation credential.
- **Demo-visible behaviour pinned** (website #768, #767): chat renders PNG/JPEG/GIF/WebP returned by successful MCP tools (e.g. Grafana `get_panel_image`); large A2A `ListTasks` pages now end before 12 MiB, so a page can return fewer than `pageSize` — follow `nextPageToken`. Egress-policy semantics fixed too: grants update live actors without restart, revocations stay revoked across resume, Secret-backed creds cache ≤5 min, deleting the Secret invalidates the policy, wildcard origins never carry credentials.
- **Push-key rotation + docs re-pin** (website #770, #750, #771, #746): `previousSecretName`/`previousSigningPrivateKeyFile` and `signingKeyActivationDelay` (300s default, 86400s max), 20 retries at 5–60s backoff, retiring the "restart all replicas on one key" warning; `latest` conref → `1.0.1` with fresh runtime digests (`golang-adk d3b1151d…`, `claude-harness 111d28bc…`, `codex-harness 6885f229…`; `agent-substrate` `1.0.0`, `max-kube` `1.35`); mock UI screenshots refreshed — a diff means the UI changed.
- **Supply-chain sweep across the org:** `jcchavezs` opened five identical "pin GitHub Action versions" PRs on 11-30: [website #774](https://github.com/kagent-dev/website/pull/774), [tools #119](https://github.com/kagent-dev/tools/pull/119), [kmcp #146](https://github.com/kagent-dev/kmcp/pull/146), [khook #21](https://github.com/kagent-dev/khook/pull/21), [doc2vec #151](https://github.com/kagent-dev/doc2vec/pull/151).

## Merged PRs by repo

| Repo | PR | Title | Author | Merged (UTC) |
|---|---|---|---|---|
| kagent | [#3527](https://github.com/kagent-dev/kagent/pull/3527) | UI as optional client of the 1.x platform | asivanadi0 | 11-30 |
| kagent | [#3678](https://github.com/kagent-dev/kagent/pull/3678) | helm: Service IP-family settings | kquinsland01 | 11-30 |
| kagent | [#3839](https://github.com/kagent-dev/kagent/pull/3839) | helm: metrics Service IP-family settings | kquinsland01 | 11-30 |
| kagent | [#3838](https://github.com/kagent-dev/kagent/pull/3838) | ui: nginx digest for glibc CVEs | Charlesthebird | 11-30 |
| kagent | [#3836](https://github.com/kagent-dev/kagent/pull/3836) | deps: python-minor-patch ×6 | dependabot | 11-30 |
| kagent | [#3772](https://github.com/kagent-dev/kagent/pull/3772) | deps: google-adk ≥2.15.1 | dependabot | 11-30 |
| kagent | [#3773](https://github.com/kagent-dev/kagent/pull/3773) | deps: google-adk[db] ≥2.15.1 | dependabot | 11-30 |
| kagent | [#3840](https://github.com/kagent-dev/kagent/pull/3840) | deps: google-auth 2.63.1 | dependabot | 11-30 |
| kagent | [#3774](https://github.com/kagent-dev/kagent/pull/3774) | deps: anthropic ≥2.14.0 | dependabot | 12-01 |
| website | [#728](https://github.com/kagent-dev/website/pull/728) | ModelProviderConfig discovery contract | gh-actions | 11-30 |
| website | [#768](https://github.com/kagent-dev/website/pull/768) | MCP tool images + ListTasks paging | gh-actions | 11-30 |
| website | [#767](https://github.com/kagent-dev/website/pull/767) | egress-policies credential semantics | gh-actions | 11-30 |
| website | [#771](https://github.com/kagent-dev/website/pull/771) | Reference docs at v1.0.1 | gh-actions | 11-30 |
| website | [#746](https://github.com/kagent-dev/website/pull/746) | UI screenshot refresh (mock) | gh-actions | 11-30 |
| website | [#749](https://github.com/kagent-dev/website/pull/749) | Example Agent + skills editor | gh-actions | 11-30 |

+7 more, all website (docs [#770](https://github.com/kagent-dev/website/pull/770), [#750](https://github.com/kagent-dev/website/pull/750), [#748](https://github.com/kagent-dev/website/pull/748), [#733](https://github.com/kagent-dev/website/pull/733), [#747](https://github.com/kagent-dev/website/pull/747); deps [#756](https://github.com/kagent-dev/website/pull/756), [#755](https://github.com/kagent-dev/website/pull/755)) — [full search](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-11-29&type=pullrequests). **substrate, kmcp, tools, doc2vec, khook, community: zero merged PRs, zero commits.**

## Watch list (kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper)

- **Pairing unchanged:** alpha12 with substrate v1.0.1 — not v1.1.0-alpha1, which only `main` pins.
- **Blocker:** substrate [#192](https://github.com/kagent-dev/substrate/pull/192), re-checked today — `open`, `blocked`, +20/−3 over 3 files, head `d7177b9`/base `fd66419`, untouched since 11-22. Installing substrate outside `ate-system` leaves atelet on `api.ate-system.svc` and **workers never register**; stay in `ate-system` or set `--ateapi-address`/`--ateapi-server-name`.
- **New, actor lifecycle:** kagent [#3842](https://github.com/kagent-dev/kagent/pull/3842) (`bug`, +29/−8, `blocked`) — one `Unavailable` from a `GetActor` poll after `SuspendActor` aborts the snapshot wait and leaves idle-session quiescence unsettled; retries at 250 ms. Complements #3653/#3654, relates to #3312.
- **Also opened last 48h:** [#3844](https://github.com/kagent-dev/kagent/pull/3844) expose RemoteMCPServers before discovery, [#3843](https://github.com/kagent-dev/kagent/pull/3843) malformed Python `ask_user` args, [#3841](https://github.com/kagent-dev/kagent/pull/3841) restart SSO on session expiry, [#3815](https://github.com/kagent-dev/kagent/pull/3815) scheduled-run identity to runtime.
- **CRD/API to test when they land:** [#3762](https://github.com/kagent-dev/kagent/pull/3762) EgressPolicy `authentications[]` (deprecates `authentication`, CEL-enforced, updated 11-30 23:51Z) → **re-apply the CRD before multi-auth demos**; [#3677](https://github.com/kagent-dev/kagent/pull/3677) subagents in own Session, [#3675](https://github.com/kagent-dev/kagent/pull/3675) replies attributed to the authoring agent, [#3564](https://github.com/kagent-dev/kagent/pull/3564) duplicate RemoteMCPServer headers (`stale`).
- **Regressed:** [#3825](https://github.com/kagent-dev/kagent/pull/3825) (push Bearer requires a signing key) **closed unmerged 11-29 20:52Z** — the silent-unauthenticated-callback hole is open again. [#3824](https://github.com/kagent-dev/kagent/pull/3824) (`WWW-Authenticate` on 401 for A2A + `/mcp`), [#3805](https://github.com/kagent-dev/kagent/pull/3805) (wait for PostgreSQL) and [#3801](https://github.com/kagent-dev/kagent/pull/3801) all still open.
- **Carry-or-cherry-pick:** stale-cohort fixes [#3656](https://github.com/kagent-dev/kagent/pull/3656), [#3652](https://github.com/kagent-dev/kagent/pull/3652), [#3654](https://github.com/kagent-dev/kagent/pull/3654) all touched 12-01 10:07Z — rebase before the next sweep.
- `kagent` `main` HEAD is now [`0f7602c`](https://github.com/kagent-dev/kagent/commit/0f7602cb7cfc582bd43d8f3b93905344477997c6) (12-01 12:18Z), up from `68b2d19`. **Nothing above is in a released image — no CRD churn, no re-pull today.**
