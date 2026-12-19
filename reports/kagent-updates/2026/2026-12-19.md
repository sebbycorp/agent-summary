# kagent-updates - 2026-12-19

**kagent 1.1.0 and Substrate 1.1.0 shipped; the main omni-viper retest items are controller TLS on 8444, cross-namespace WorkerPool/watch-scope behavior, and Substrate token-exchange CA trust, with 39 merged PRs across kagent, substrate, and website since 2026-12-16.**

Window: since 2026-12-16 (prev `latest.md`). Today 2026-12-19 (Toronto).

## Releases

- **kagent** — [v1.1.0](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0) — 2026-12-18 — stable 1.1.0 ships runtime-to-controller TLS, cross-namespace WorkerPools, telemetry endpoint attribution, and EgressPolicy `[]authentications`. [link](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0)
- **kagent** — [v1.1.0-rc1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1) — 2026-12-17 — prerelease line that introduced the same 1.1 changes before GA. [link](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1)
- **substrate** — [v1.1.0](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0) — 2026-12-18 — stable 1.1.0 includes token-exchange CA trust plus ServiceDNS / P-384 backports relevant to secure controller traffic. [link](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0)
- **substrate** — [v1.1.0-rc.6](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.6) — 2026-12-17 — latest RC before GA with token-exchange CA trust. [link](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.6)
- **website** — [v1.1.0](https://github.com/kagent-dev/website/releases/tag/v1.1.0) — 2026-12-18 — docs snapshot for 1.1.0 with Enterprise page/lab updates and EgressPolicy / OTLP guidance. [link](https://github.com/kagent-dev/website/releases/tag/v1.1.0)

Current latest tags to track:
- **kagent stable:** [v1.1.0](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0); **prerelease:** [v1.1.0-rc1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1)
- **substrate stable:** [v1.1.0](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0); **prerelease:** [v1.1.0-rc.6](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.6)
- **website stable:** [v1.1.0](https://github.com/kagent-dev/website/releases/tag/v1.1.0); **prerelease:** [v1.1.0-beta2](https://github.com/kagent-dev/website/releases/tag/v1.1.0-beta2)
- **tools stable:** [v0.3.2](https://github.com/kagent-dev/tools/releases/tag/v0.3.2); no current prerelease seen. [link](https://github.com/kagent-dev/tools/releases/tag/v0.3.2)

## Highlights

- **kagent 1.1.0 is now GA:** [v1.1.0](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0) promotes the RC line to stable, so this is the main compatibility target for Enterprise alpha12 / Substrate 0.6 validation.
- **Runtime traffic can move to controller TLS:** [kagent PR #4036](https://github.com/kagent-dev/kagent/pull/4036) adds a controller TLS gRPC listener on `8444`; runtimes can opt in via `config.runtimeDefaults.controlPlaneUrl=https://<controller>.<ns>.svc:8444`. For omni-viper this is the biggest operational retest because ServiceDNS trust, cluster-domain aliases, and session upgrades all matter.
- **Cross-namespace WorkerPools are in:** [kagent PR #3631](https://github.com/kagent-dev/kagent/pull/3631) lets `Harness` and `SandboxTemplate` reference a `WorkerPool` in another namespace, enabling platform-owned privileged pools shared across tenant namespaces.
- **But WorkerPool watch scope was simplified immediately after:** [kagent PR #4056](https://github.com/kagent-dev/kagent/pull/4056) removes the dedicated worker-pool namespace knob; namespaced installs must include the WorkerPool namespace in `watchNamespaces` and matching RBAC or refs fail as `WorkerPoolNotFound`.
- **Substrate now trusts private token-exchange CAs:** [substrate PR #237](https://github.com/kagent-dev/substrate/pull/237) mounts `atenet-token-exchange-ca` into agentgateway so private-cert token endpoints stop failing `UnknownIssuer`. That is directly relevant for enterprise/private IdP demos.
- **Substrate 1.1.0 is now the stable floor to watch:** [v1.1.0](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0) rolls up the token-exchange CA fix and the ServiceDNS/P-384 work that pairs with kagent’s new TLS path.
- **Telemetry now records model endpoint address/port:** [kagent PR #4041](https://github.com/kagent-dev/kagent/pull/4041) adds endpoint attribution on GenAI spans and metrics, useful for demoing private routing and proving which model endpoint was actually used.
- **Docs shifted the Enterprise lab toward Substrate:** [website PR #858](https://github.com/kagent-dev/website/pull/858) swaps the kMCP lab for an Agent Substrate lab on the Enterprise page, a signpost for what to prioritize in field flows.
- **Docs keep flagging alpha12-sensitive changes:** [website PR #849](https://github.com/kagent-dev/website/pull/849) documents the EgressPolicy `[]authentications` shape, while [website PR #854](https://github.com/kagent-dev/website/pull/854) adds `bridgeLogs` OTLP self-log guidance.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged | Link |
|---|---:|---|---|---|---|
| kagent | #4036 | feat(controller): add a TLS listener for runtime traffic | EItanya | 2026-12-17 | [PR](https://github.com/kagent-dev/kagent/pull/4036) |
| substrate | #237 | charts: trust the atenet-token-exchange-ca bundle for token exchange endpoints | EItanya | 2026-12-17 | [PR](https://github.com/kagent-dev/substrate/pull/237) |
| substrate | #238 | [release-1.1] Cherry-pick #237: charts: trust the atenet-token-exchange-ca bundle for token exchange endpoints | EItanya | 2026-12-17 | [PR](https://github.com/kagent-dev/substrate/pull/238) |
| kagent | #3631 | feat(substrate): reference WorkerPools in another namespace | hsteude | 2026-12-16 | [PR](https://github.com/kagent-dev/kagent/pull/3631) |
| kagent | #4056 | refactor(substrate): watch WorkerPools in watchNamespaces only | EItanya | 2026-12-16 | [PR](https://github.com/kagent-dev/kagent/pull/4056) |
| kagent | #4041 | feat(telemetry): record the model endpoint on GenAI chat spans and metrics | esara | 2026-12-17 | [PR](https://github.com/kagent-dev/kagent/pull/4041) |
| website | #858 | Swap the kmcp lab for the Agent Substrate lab on the Enterprise page | TriciaMurtha | 2026-12-18 | [PR](https://github.com/kagent-dev/website/pull/858) |
| kagent | #4071 | chore(deps): bump Substrate to v1.1.0 | EItanya | 2026-12-18 | [PR](https://github.com/kagent-dev/kagent/pull/4071) |
| kagent | #4040 | feat(ui): show the running version in the sidebar and a Settings About tab | alan-bentley-pgh | 2026-12-18 | [PR](https://github.com/kagent-dev/kagent/pull/4040) |
| kagent | #4023 | Use P384 JWT signing keys and certificate keys when possible. | Stevenjin8 | 2026-12-16 | [PR](https://github.com/kagent-dev/kagent/pull/4023) |
| website | #860 | docs: wait for PostgreSQL to accept connections on the Helm install page | kristin-kronstain-brown | 2026-12-18 | [PR](https://github.com/kagent-dev/website/pull/860) |
| website | #859 | Docs for v1.1.0 | github-actions[bot] | 2026-12-18 | [PR](https://github.com/kagent-dev/website/pull/859) |
| website | #857 | Bump the observability stack charts and move Loki and Tempo to the community repo | kristin-kronstain-brown | 2026-12-18 | [PR](https://github.com/kagent-dev/website/pull/857) |
| website | #855 | docs: Add the breaking change and token advice to the 1.0.2 header fix note | kristin-kronstain-brown | 2026-12-16 | [PR](https://github.com/kagent-dev/website/pull/855) |
| website | #854 | docs: Document bridgeLogs for exporting kagent's own logs over OTLP | kristin-kronstain-brown | 2026-12-16 | [PR](https://github.com/kagent-dev/website/pull/854) |
| website | #849 | [Automated] Draft docs (kagent): feat(api): Extend EgressPolicy to include an array of []authentications | github-actions[bot] | 2026-12-16 | [PR](https://github.com/kagent-dev/website/pull/849) |
| kagent | +11 more | Additional merged PRs in window | — | — | [search](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-12-16&type=pullrequests) |
| website | +12 more | Additional merged PRs in window | — | — | [search](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-12-16&type=pullrequests) |

## Watch list

- **Retest controller TLS on omni-viper** using [kagent PR #4036](https://github.com/kagent-dev/kagent/pull/4036): port `8444`, `.svc` naming, `runtimeDefaults.clusterDomain`, ServiceDNS trust, and session upgrades are all new moving parts.
- **Retest private token exchange / enterprise IdP flows** with [substrate PR #237](https://github.com/kagent-dev/substrate/pull/237) and [PR #238](https://github.com/kagent-dev/substrate/pull/238), especially where auth endpoints use private PKI.
- **Retest cross-namespace worker placement** with [kagent PR #3631](https://github.com/kagent-dev/kagent/pull/3631) and [PR #4056](https://github.com/kagent-dev/kagent/pull/4056): namespaced installs now depend on standard watch/RBAC namespaces rather than a separate WorkerPool watcher setting.
- **Retest EgressPolicy manifests** against the auth-array docs in [website PR #849](https://github.com/kagent-dev/website/pull/849); this still looks like the sharpest API-surface change versus Enterprise alpha12.
- **Check dashboards/parsers for new endpoint fields** from [kagent PR #4041](https://github.com/kagent-dev/kagent/pull/4041) before demoing provider routing or private model endpoints.
