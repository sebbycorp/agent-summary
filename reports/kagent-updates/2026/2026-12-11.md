# kagent-updates - 2026-12-11

**Substrate `v1.1.0-rc.1` shipped off the new `release-1.1` fork branch and kagent `main` immediately pinned to it (k8s libs → v0.38.0-beta.0); kagent added on-demand egress credentials, typed egress refs and inline install values, and replaced the retired `gpt-5-mini` default the day before its shutdown. 15 new PRs merged across 4 repos.**

Window: since 2026-12-10 (prev `latest.md`). Today 2026-12-11 (Toronto). Active: kagent, substrate, website, doc2vec (kmcp/tools/khook/mockllm quiet).

## Releases

- **[substrate v1.1.0-rc.1](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.1)** — 12-10 16:24Z, prerelease, first cut from `release-1.1`. Carries the private-CA egress bundle ([#203](https://github.com/kagent-dev/substrate/pull/203)), egress credential providers ([#152](https://github.com/kagent-dev/substrate/pull/152)), `kubectl-ate` install/upgrade/uninstall plus exported `pkg/kagent/install` steps, atelet `nodeSelector`, per-provider credential cache TTL, OTLP-off-when-no-endpoint, OpenShift SCC pod IDs. Images `ghcr.io/kagent-dev/substrate/<image>:v1.1.0-rc.1`; charts `substrate-crds`/`substrate`/`substrate-podcert`/`substrate-atelet` at `oci://ghcr.io/kagent-dev/substrate/helm` `1.1.0-rc.1`.
- **[doc2vec v2.22.0](https://github.com/kagent-dev/doc2vec/releases/tag/v2.22.0)** — 12-10 12:25Z, ships [`markdown_pages.final_url`](https://github.com/kagent-dev/doc2vec/pull/164).
- **kagent: none in window** — still [v1.1.0-alpha1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-alpha1) (12-07) / [v1.0.1](https://github.com/kagent-dev/kagent/releases/tag/v1.0.1); substrate latest stable [v1.0.1](https://github.com/kagent-dev/substrate/releases/tag/v1.0.1); tools [v0.3.2](https://github.com/kagent-dev/tools/releases/tag/v0.3.2).
- **v0.10.8 / v1.0.2 still uncut** — zero commits on `release/v1.0.x` in window, so the Go 1.27.5 `net/http` panic fix stays `main`-only; keep SHA builds ≥ [`cf13f1b`](https://github.com/kagent-dev/kagent/commit/cf13f1b7b135f74a0f74fdaa81f3c9f96136f0d1) for scanned demos.

## Highlights

- **A real RC baseline for Substrate.** rc.1 comes from `release-1.1`, not `main`: it pins agentgateway **v1.7.0** and uses upstream's `reject-websocket-upgrade` routes, while `main` sits on agentgateway nightly + `websocket-upgrade` ([#212](https://github.com/kagent-dev/substrate/pull/212), [#213](https://github.com/kagent-dev/substrate/pull/213)). Test alpha12/0.6-class installs against rc.1, not `main`, which still carries the `activation_uid` / `ExternalVolumeClass` renames.
- **kagent `main` = rc.1 + Kubernetes 1.38 libs** ([#3956](https://github.com/kagent-dev/kagent/pull/3956), [`d25e72a`](https://github.com/kagent-dev/kagent/commit/d25e72aca9d4bc425b0cd2d2f0e34e3ee6ef2502)) — client-go `v0.38.0-beta.0`, a temporary structured-merge-diff v6→v7 shim, a `controller-runtime` `replace` to [`be0153c`](https://github.com/kubernetes-sigs/controller-runtime/commit/be0153ca8953), envtest pinned to 1.37, CRDs regenerated (`Condition.message` now optional), `buf breaking` skips vendored `ateapi.proto`. Builds from `main` now differ from alpha1 — re-run CRD apply + controller health before demoing.
- **Egress credentials minted on demand** ([#3967](https://github.com/kagent-dev/kagent/pull/3967), [`f5926c8`](https://github.com/kagent-dev/kagent/commit/f5926c88536d623dcf3063a581d87322c3372a8b)) — new `credentialProvider` source on `EgressPolicy.authentication` and on the Git workspace of `Agent`/`SandboxTemplate`, compiled to `ate-secret://<provider>/<namespace>/<path>`; `k8s.io`/`kagent.dev` reserved and rejected at admission, namespace segment always taken from the resource. The GitHub-App-installation-token demo, no Secret in the loop.
- **CRD change: typed egress refs** ([#3965](https://github.com/kagent-dev/kagent/pull/3965) + UI fix [#3964](https://github.com/kagent-dev/kagent/pull/3964)) — `egressPolicyRefs` becomes `[]v1alpha3.EgressPolicyReference` with optional `group`/`kind`; other kinds grant nothing and report `InvalidKind` on `EgressPoliciesApplied`. Rollback caveat: a v1.0.x controller ignores `group`/`kind` and picks the same-named EgressPolicy — strip foreign-kind refs before downgrading.
- **`gpt-5-mini` retires today (12-11)** ([#3957](https://github.com/kagent-dev/kagent/pull/3957)) — default `providers.openAI.model` → `gpt-6.1-terra` (Responses-API-capable, which `apiFormat: responses` needs for Codex). **`--reuse-values` upgrades and every `v1.1.0-alpha1` install keep `gpt-5-mini`** — set it explicitly on omni-viper or the default ModelConfig points at a dead model. Azure OpenAI / SAP AI Core unchanged.
- **One-file installs** ([#3709](https://github.com/kagent-dev/kagent/pull/3709), [`02613eb`](https://github.com/kagent-dev/kagent/commit/02613ebeab1da6a5f854aa717f462ed7aef4cf70)) — `install.<kagent|substrate|podCertificate|atelet>.values` takes inline Helm values (override `valuesFiles`, not installer `--set`s); `config view` redacts them. Cleaner single-file demo/CI manifests.
- **Egress hardening on the 1.0 line** ([substrate #215](https://github.com/kagent-dev/substrate/pull/215), [#214](https://github.com/kagent-dev/substrate/pull/214)) — release-1.0 gained upstream's refusal of loopback/link-local/metadata addresses (**Envoy `manifests/ate-install/atenet-egress.yaml` only — the agentgateway chart path does not get it, on `main` either**), `--secret-cache-ttl` (10s), retryable 503 on slow resume of a parked request, Go 1.27.4. `main` also took actor-DNS validation/sanitization and concurrent worker-pod sync in atelet.
- **Private-CA now covers WebSocket egress** ([`167b8d6`](https://github.com/kagent-dev/substrate/commit/167b8d605aaddb325acf05b04b5c5df70d2aa6bb)) — the `websocket-upgrade` route had its own `backendTLS` and kept the image's public roots; it now reads `atenetEgress.upstreamCABundle` like the default route.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged (UTC) |
|---|---|---|---|---|
| kagent | [#3967](https://github.com/kagent-dev/kagent/pull/3967) | feat(egress): external credential providers | EItanya | 12-10 22:46 |
| kagent | [#3956](https://github.com/kagent-dev/kagent/pull/3956) | chore(deps): Substrate RC1 + k8s v0.38.0-beta.0 | codyhartsook | 12-10 21:42 |
| kagent | [#3965](https://github.com/kagent-dev/kagent/pull/3965) | feat(api): typed egress policy references | codyhartsook | 12-10 17:50 |
| kagent | [#3964](https://github.com/kagent-dev/kagent/pull/3964) | fix(ui): keep group/kind on egress refs | codyhartsook | 12-10 17:50 |
| kagent | [#3957](https://github.com/kagent-dev/kagent/pull/3957) | fix: gpt-5-mini → gpt-6.1-terra default | Priya-9 | 12-10 17:40 |
| kagent | [#3709](https://github.com/kagent-dev/kagent/pull/3709) | feat(cli): inline chart values in config | Stevenjin8 | 12-10 22:10 |
| kagent | [#3963](https://github.com/kagent-dev/kagent/pull/3963) | fix(ui): scope two Playwright checks | Charlesthebird | 12-10 17:50 |
| substrate | [#214](https://github.com/kagent-dev/substrate/pull/214) | Sync main with upstream through 350440ceb | EItanya | 12-10 16:03 |
| substrate | [#213](https://github.com/kagent-dev/substrate/pull/213) | Sync release-1.1: AgentGateway backports | EItanya | 12-10 16:01 |
| substrate | [#212](https://github.com/kagent-dev/substrate/pull/212) | Sync release-1.1 with upstream backports | EItanya | 12-10 13:43 |
| substrate | [#211](https://github.com/kagent-dev/substrate/pull/211) | Sync upstream main through dedfcd48d (merge) | EItanya | 12-10 14:29 |
| substrate | [#215](https://github.com/kagent-dev/substrate/pull/215) | Sync release-1.0 with upstream (7 picks) | EItanya | 12-10 16:39 |
| doc2vec | [#164](https://github.com/kagent-dev/doc2vec/pull/164) | feat(markdown-store): store redirect URL | rinormaloku | 12-10 12:16 |
| website | [#819](https://github.com/kagent-dev/website/pull/819) | Update docs for current 1.1.x features | Rachael-Graham | 12-10 22:13 |
| website | [#816](https://github.com/kagent-dev/website/pull/816) | Document session upgrades + UI updates | Rachael-Graham | 12-10 15:04 |

**+2 in window:** website [#818](https://github.com/kagent-dev/website/pull/818) (automated suspend-and-resume fix, 12-10 15:15), kagent [#3852](https://github.com/kagent-dev/kagent/pull/3852) (Quickstart wizard, reported yesterday). [Full list: 17 PRs](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-12-10&type=pullrequests).

## Watch list (kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper)

1. **Test substrate `v1.1.0-rc.1`, not `main`** — rc.1 is the release-1.1 line (agentgateway v1.7.0; `TestActorEgressWebSocket` expects the 403 reject route); `main` still has the `activation_uid` / `ExternalVolumeClass` / nightly-agentgateway churn. The `TestConcurrentActorIsolation` flake is *not* fixed in rc.1 (needs a later AgentGateway build).
2. **Model default trap** — after #3957, `--reuse-values` upgrades and leftover alpha1 installs still point OpenAI at retired `gpt-5-mini`; verify `providers.openAI.model` today.
3. **Open security item:** kagent [#3962](https://github.com/kagent-dev/kagent/pull/3962) (dompurify + build tooling + nginx base CVEs) still open — keep rebuilding the UI image for scanned demos. Also open: substrate [#174](https://github.com/kagent-dev/substrate/pull/174) (`networkPolicies.enabled`), kmcp [#149](https://github.com/kagent-dev/kmcp/pull/149) (python slim base).
4. **API/CRD queue:** kagent [#3762](https://github.com/kagent-dev/kagent/pull/3762) (EgressPolicy → array of authentications), [#3625](https://github.com/kagent-dev/kagent/pull/3625) (per-Harness CPU/memory), substrate [#217](https://github.com/kagent-dev/substrate/pull/217) (nodeSelector on every workload).
5. **Open fixes to re-test:** [#3970](https://github.com/kagent-dev/kagent/pull/3970) (settle a crashed turn without a client), [#3894](https://github.com/kagent-dev/kagent/pull/3894) (cancel remote A2A task on timeout), [#3764](https://github.com/kagent-dev/kagent/pull/3764) (tool-name clashes across MCP servers), [#3886](https://github.com/kagent-dev/kagent/pull/3886)/[#3501](https://github.com/kagent-dev/kagent/pull/3501) (nested MCP URL elicitations), [#3735](https://github.com/kagent-dev/kagent/pull/3735) (inbound tenant leak on remote A2A), [#3786](https://github.com/kagent-dev/kagent/pull/3786) (resume actors suspended by reachability checks).
6. **Unmerged demo polish:** [#3974](https://github.com/kagent-dev/kagent/pull/3974) (opt-in OTLP export of Go logs), [#3975](https://github.com/kagent-dev/kagent/pull/3975) (`list_agents` descriptions), [#3932](https://github.com/kagent-dev/kagent/pull/3932) (plain-text replies, tool/approval cards, shortcuts), [#3969](https://github.com/kagent-dev/kagent/pull/3969) (conversation-record dialog).
7. **Egress SSRF gap** — the loopback/link-local/metadata denylist is Envoy-manifest-only; the agentgateway egress path still lacks it.
