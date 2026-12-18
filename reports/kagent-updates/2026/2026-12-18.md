# kagent-updates - 2026-12-18

**kagent v1.1.0-rc1 and Substrate v1.1.0-rc.6 shipped; runtime-to-controller TLS, token-exchange CA trust, and cross-namespace WorkerPool/watch-scope changes are the main omni-viper retest items since 2026-12-16.**

Window: since 2026-12-16 (prev `latest.md`). Today 2026-12-18 (Toronto).

## Releases

- **kagent** — [v1.1.0-rc1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1) — 2026-12-17 — RC with EgressPolicy `[]authentications`, cross-namespace WorkerPools, runtime TLS listener, telemetry endpoint attribution, and ES384/P-384 crypto updates. [link](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1)
- **substrate** — [v1.1.0-rc.6](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.6) — 2026-12-17 — latest Substrate RC adds token-exchange CA trust and includes servicedns/P-384 backports in the current prerelease line. [link](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.6)
- **website** — [v1.0.2](https://github.com/kagent-dev/website/releases/tag/v1.0.2) — 2026-12-15 — stable docs snapshot with 1.0.2 references and current install/egress/UI guidance. [link](https://github.com/kagent-dev/website/releases/tag/v1.0.2)
- **website** — [v1.1.0-beta2](https://github.com/kagent-dev/website/releases/tag/v1.1.0-beta2) — 2026-12-15 — prerelease docs snapshot aligned to kagent beta2. [link](https://github.com/kagent-dev/website/releases/tag/v1.1.0-beta2)

Current latest tags to track:
- **kagent stable:** [v1.0.2](https://github.com/kagent-dev/kagent/releases/tag/v1.0.2); **prerelease:** [v1.1.0-rc1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1)
- **substrate stable:** [v1.0.1](https://github.com/kagent-dev/substrate/releases/tag/v1.0.1); **prerelease:** [v1.1.0-rc.6](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.6)
- **website stable:** [v1.0.2](https://github.com/kagent-dev/website/releases/tag/v1.0.2); **prerelease:** [v1.1.0-beta2](https://github.com/kagent-dev/website/releases/tag/v1.1.0-beta2)
- **tools stable:** [v0.3.2](https://github.com/kagent-dev/tools/releases/tag/v0.3.2); no current prerelease seen. [link](https://github.com/kagent-dev/tools/releases/tag/v0.3.2)

## Highlights

- **kagent RC1 is out:** [v1.1.0-rc1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1) bundles the recent API and runtime changes into the new top-line prerelease to track against Enterprise alpha12 compatibility.
- **Runtime traffic can now move to controller TLS:** [kagent PR #4036](https://github.com/kagent-dev/kagent/pull/4036) adds a second controller gRPC listener on `8444` and allows runtimes to opt into `https://<controller>.<ns>.svc:8444`. For omni-viper, this is the biggest operational change to validate because session upgrades, cluster-domain aliases, and Substrate ServiceDNS trust now matter.
- **Cross-namespace WorkerPools landed:** [kagent PR #3631](https://github.com/kagent-dev/kagent/pull/3631) lets `Harness` and `SandboxTemplate` reference a `WorkerPool` in another namespace, which is useful for platform-owned privileged pools shared across tenants.
- **Watch-scope behavior then simplified:** [kagent PR #4056](https://github.com/kagent-dev/kagent/pull/4056) removes the separate WorkerPool namespace knob; namespaced installs must now include the WorkerPool namespace in normal `watchNamespaces`/RBAC or refs fail as `WorkerPoolNotFound`.
- **Substrate now trusts private token-exchange CAs:** [substrate PR #237](https://github.com/kagent-dev/substrate/pull/237) mounts `atenet-token-exchange-ca` into agentgateway so token exchange endpoints with private certs stop failing `UnknownIssuer`. This is directly relevant to enterprise/private IdP demos.
- **Substrate RC6 is the new forward target:** [v1.1.0-rc.6](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.6) rolls up the token-exchange CA fix plus servicedns/P-384 backports that pair with current kagent runtime and TLS work.
- **Telemetry got endpoint attribution:** [kagent PR #4041](https://github.com/kagent-dev/kagent/pull/4041) records model endpoint address/port on GenAI spans and metrics, which helps demo private endpoint routing and prove where requests went.
- **Docs continue to flag alpha12-sensitive API/runtime areas:** [website PR #849](https://github.com/kagent-dev/website/pull/849) documents the EgressPolicy `[]authentications` shape, while [website PR #854](https://github.com/kagent-dev/website/pull/854) adds `bridgeLogs` OTLP self-log guidance.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged | Link |
|---|---:|---|---|---|---|
| kagent | #4036 | feat(controller): add a TLS listener for runtime traffic | EItanya | 2026-12-17 | [PR](https://github.com/kagent-dev/kagent/pull/4036) |
| substrate | #237 | charts: trust the atenet-token-exchange-ca bundle for token exchange endpoints | EItanya | 2026-12-17 | [PR](https://github.com/kagent-dev/substrate/pull/237) |
| substrate | #238 | [release-1.1] Cherry-pick #237: charts: trust the atenet-token-exchange-ca bundle for token exchange endpoints | EItanya | 2026-12-17 | [PR](https://github.com/kagent-dev/substrate/pull/238) |
| kagent | #4056 | refactor(substrate): watch WorkerPools in watchNamespaces only | EItanya | 2026-12-16 | [PR](https://github.com/kagent-dev/kagent/pull/4056) |
| kagent | #3631 | feat(substrate): reference WorkerPools in another namespace | hsteude | 2026-12-16 | [PR](https://github.com/kagent-dev/kagent/pull/3631) |
| kagent | #4041 | feat(telemetry): record the model endpoint on GenAI chat spans and metrics | esara | 2026-12-17 | [PR](https://github.com/kagent-dev/kagent/pull/4041) |
| kagent | #4023 | Use P384 JWT signing keys and certificate keys when possible. | Stevenjin8 | 2026-12-16 | [PR](https://github.com/kagent-dev/kagent/pull/4023) |
| website | #855 | docs: Add the breaking change and token advice to the 1.0.2 header fix note | kristin-kronstain-brown | 2026-12-16 | [PR](https://github.com/kagent-dev/website/pull/855) |
| website | #854 | docs: Document bridgeLogs for exporting kagent's own logs over OTLP | kristin-kronstain-brown | 2026-12-16 | [PR](https://github.com/kagent-dev/website/pull/854) |
| website | #849 | [Automated] Draft docs (kagent): feat(api): Extend EgressPolicy to include an array of []authentications | github-actions[bot] | 2026-12-16 | [PR](https://github.com/kagent-dev/website/pull/849) |
| website | +14 more | Additional merged PRs in window | — | — | [search](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-12-16&type=pullrequests) |

## Watch list

- **Retest runtime TLS on omni-viper** using [kagent PR #4036](https://github.com/kagent-dev/kagent/pull/4036): controller TLS port `8444`, `.svc` naming, `runtimeDefaults.clusterDomain`, and session-upgrade behavior are all new moving parts.
- **Retest private token exchange / enterprise IdP flows** with [substrate PR #237](https://github.com/kagent-dev/substrate/pull/237) and [PR #238](https://github.com/kagent-dev/substrate/pull/238), especially if auth endpoints use private PKI.
- **Retest cross-namespace worker placement** with [kagent PR #3631](https://github.com/kagent-dev/kagent/pull/3631) and [PR #4056](https://github.com/kagent-dev/kagent/pull/4056): namespaced installs now depend on standard watch/RBAC namespaces.
- **Retest EgressPolicy manifests** against the auth-array docs in [website PR #849](https://github.com/kagent-dev/website/pull/849); this still looks like the sharpest API-surface change versus Enterprise alpha12.
- **Check telemetry dashboards/parsers** for endpoint fields from [kagent PR #4041](https://github.com/kagent-dev/kagent/pull/4041) before demoing provider routing or private model endpoints.
