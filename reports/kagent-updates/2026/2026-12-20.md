# kagent-updates - 2026-12-20

**No new upstream changes landed after the 2026-12-19 report; the current field focus is still kagent 1.1.0 / Substrate 1.1.0 validation for controller TLS, cross-namespace WorkerPools, and token-exchange CA trust on omni-viper.**

Window: since 2026-12-16 (prev `latest.md`). Today 2026-12-20 (Toronto).

## Releases

- **kagent** — [v1.1.0](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0) — 2026-12-18 — stable 1.1.0 shipped runtime-to-controller TLS, cross-namespace WorkerPools, and telemetry endpoint attribution. [link](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0)
- **kagent** — [v1.1.0-rc1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1) — 2026-12-17 — prerelease line for the same 1.1 changes before GA. [link](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1)
- **substrate** — [v1.1.0](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0) — 2026-12-18 — stable 1.1.0 includes token-exchange CA trust plus ServiceDNS / P-384 backports relevant to secure controller traffic. [link](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0)
- **substrate** — [v1.1.0-rc.6](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.6) — 2026-12-17 — latest RC before GA with token-exchange CA trust. [link](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.6)
- **website** — [v1.1.0](https://github.com/kagent-dev/website/releases/tag/v1.1.0) — 2026-12-18 — docs snapshot for 1.1.0 with Enterprise page/lab updates and EgressPolicy / OTLP guidance. [link](https://github.com/kagent-dev/website/releases/tag/v1.1.0)

Current latest tags to track:
- **kagent stable:** [v1.1.0](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0); **prerelease:** [v1.1.0-rc1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1)
- **substrate stable:** [v1.1.0](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0); **prerelease:** [v1.1.0-rc.6](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.6)
- **website stable:** [v1.1.0](https://github.com/kagent-dev/website/releases/tag/v1.1.0); **prerelease:** [v1.1.0-beta2](https://github.com/kagent-dev/website/releases/tag/v1.1.0-beta2)
- **tools stable:** [v0.3.2](https://github.com/kagent-dev/tools/releases/tag/v0.3.2); no prerelease seen. [link](https://github.com/kagent-dev/tools/releases/tag/v0.3.2)

## Highlights

- **No new merged PRs or releases appeared after the prior report**: repo search for `org:kagent-dev pushed:>=2026-12-19 archived:false` returned no active repos in the new push window, and merged PR search still tops out at the same 39 PRs already covered. [repo search](https://github.com/search?q=org%3Akagent-dev+pushed%3A%3E%3D2026-12-19+archived%3Afalse&type=repositories) [PR search](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-12-16&type=pullrequests)
- **Controller TLS remains the biggest retest item for omni-viper**: [kagent PR #4036](https://github.com/kagent-dev/kagent/pull/4036) adds the new TLS listener on `8444`, keeps plaintext on `8083`, and relies on ServiceDNS trust plus `runtimeDefaults.controlPlaneUrl` opt-in.
- **Cross-namespace WorkerPools are still fresh and worth burn-in**: [kagent PR #3631](https://github.com/kagent-dev/kagent/pull/3631) lets Harnesses and SandboxTemplates point at WorkerPools in another namespace for shared platform-owned pools.
- **Watch-scope behavior changed immediately after that feature merged**: [kagent PR #4056](https://github.com/kagent-dev/kagent/pull/4056) removed the dedicated worker-pool namespace knob, so namespaced installs now need the WorkerPool namespace included in normal `watchNamespaces` / RBAC.
- **Private token-exchange CA trust is now in stable Substrate**: [substrate PR #237](https://github.com/kagent-dev/substrate/pull/237) adds support for trusting the `atenet-token-exchange-ca` bundle in agentgateway, directly relevant for enterprise/private IdP demos.
- **Docs now steer Enterprise users toward Agent Substrate workflows**: [website PR #858](https://github.com/kagent-dev/website/pull/858) swaps the kMCP lab for an Agent Substrate lab on the Enterprise page.
- **Alpha12-sensitive docs remain worth reviewing before demos**: [website PR #849](https://github.com/kagent-dev/website/pull/849) documents EgressPolicy `[]authentications`, and [website PR #854](https://github.com/kagent-dev/website/pull/854) documents `bridgeLogs` for OTLP self-log export.

## Merged PRs by repo

None in window.

## Watch list

- **Retest controller TLS on omni-viper** with [kagent PR #4036](https://github.com/kagent-dev/kagent/pull/4036): port `8444`, `.svc` naming, `runtimeDefaults.clusterDomain`, ServiceDNS trust, and session upgrade behavior are the sharpest new moving parts.
- **Retest shared WorkerPools in namespaced installs** with [kagent PR #3631](https://github.com/kagent-dev/kagent/pull/3631) and [PR #4056](https://github.com/kagent-dev/kagent/pull/4056): verify watch scope and RBAC cover the platform pool namespace.
- **Retest private token exchange / enterprise IdP flows** with [substrate PR #237](https://github.com/kagent-dev/substrate/pull/237), especially where auth endpoints use private PKI.
- **Retest EgressPolicy manifests versus alpha12 assumptions** using [website PR #849](https://github.com/kagent-dev/website/pull/849); the auth-array shape is still the most visible API-surface change for Enterprise alpha12 / Substrate 0.6 users.
