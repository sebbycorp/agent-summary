# kagent-updates - 2026-12-16

**Substrate v1.1.0-rc.4 shipped with new P-384/ES384 crypto defaults and agentgateway upgrade coverage; kagent landed A2A dedupe plus streamed-artifact persistence changes, with EgressPolicy/API and egress/TLS changes still worth retesting on kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper.**

Window: since 2026-12-15 (prev `latest.md`). Today 2026-12-16 (Toronto).

## Releases

- **substrate** — [v1.1.0-rc.4](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.4) — 2026-12-15 — new RC cut after P-384/ES384 crypto work and agentgateway upgrade-e2e coverage updates. ([release](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.4))
- **website** — [v1.0.2](https://github.com/kagent-dev/website/releases/tag/v1.0.2) — 2026-12-15 — docs release for kagent 1.0.2. ([release](https://github.com/kagent-dev/website/releases/tag/v1.0.2))
- **website** — [v1.1.0-beta2](https://github.com/kagent-dev/website/releases/tag/v1.1.0-beta2) — 2026-12-15 — docs release for kagent 1.1.0-beta2. ([release](https://github.com/kagent-dev/website/releases/tag/v1.1.0-beta2))

Current latest tags to track:
- **kagent stable:** [v1.0.2](https://github.com/kagent-dev/kagent/releases/tag/v1.0.2); **prerelease:** [v1.1.0-beta2](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-beta2).
- **substrate stable:** [v1.0.1](https://github.com/kagent-dev/substrate/releases/tag/v1.0.1); **prerelease:** [v1.1.0-rc.4](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.4).
- **website stable:** [v1.0.2](https://github.com/kagent-dev/website/releases/tag/v1.0.2); **prerelease:** [v1.1.0-beta2](https://github.com/kagent-dev/website/releases/tag/v1.1.0-beta2).
- **tools stable:** [v0.3.2](https://github.com/kagent-dev/tools/releases/tag/v0.3.2); no current prerelease seen in latest page. ([release](https://github.com/kagent-dev/tools/releases/tag/v0.3.2))

## Highlights

- **New Substrate RC to test forward:** [substrate v1.1.0-rc.4](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.4) is now the freshest Agent Substrate prerelease, superseding rc.3 for pre-GA validation.
- **Crypto posture changed in Substrate 1.1 line:** [PR #226](https://github.com/kagent-dev/substrate/pull/226), [PR #227](https://github.com/kagent-dev/substrate/pull/227), and [PR #229](https://github.com/kagent-dev/substrate/pull/229) move signing/cert defaults toward ES384/P-384, including JWT signing keys, root cert defaults, PodCertificateRequests, and MITM leaf certs. That is worth compatibility testing anywhere alpha12 / Substrate 0.6 integrations assume P-256-era trust material.
- **Upgrade testing pivoted to agentgateway:** [PR #234](https://github.com/kagent-dev/substrate/pull/234) changes `upgrade-e2e` to use `agentgateway`, explicitly because Envoy-only failures blocked release cutting after the P-384 worker-cert changes. That matters directly for omni-viper upgrade confidence.
- **A2A request dedupe is stricter now:** [kagent PR #4020](https://github.com/kagent-dev/kagent/pull/4020) rejects task-opening A2A sends that reuse a `messageId` with different content, while still allowing identical retries to return the original task. Important if demos or clients retry with unstable payloads.
- **Task-store persistence got a new feature flag:** [kagent PR #3934](https://github.com/kagent-dev/kagent/pull/3934) adds `config.sessions.incrementalArtifactSaves`, letting streamed artifact chunks persist as events instead of rewriting the full task. It is off by default, but rollout/rollback behavior is explicitly version-sensitive.
- **Enterprise-relevant token-exchange guidance landed in docs/blog:** [website PR #844](https://github.com/kagent-dev/website/pull/844) adds a post covering RFC 8693 token exchange, token passthrough, and Solo Enterprise on-behalf-of flows, useful demo material for customers asking about auth propagation.
- **Docs/releases caught up with current app versions:** [website release v1.0.2](https://github.com/kagent-dev/website/releases/tag/v1.0.2) and [v1.1.0-beta2](https://github.com/kagent-dev/website/releases/tag/v1.1.0-beta2) mean public docs now align with the current stable and beta kagent lines.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged | Link |
|---|---:|---|---|---|---|
| substrate | #234 | ci: run upgrade-e2e on agentgateway | EItanya | 2026-12-15 | [PR](https://github.com/kagent-dev/substrate/pull/234) |
| substrate | #235 | [release-1.1] Cherry-pick #234: ci: run upgrade-e2e on agentgateway | EItanya | 2026-12-15 | [PR](https://github.com/kagent-dev/substrate/pull/235) |
| kagent | #3934 | perf(taskstore): save streamed artifact chunks as events only | EItanya | 2026-12-15 | [PR](https://github.com/kagent-dev/kagent/pull/3934) |
| kagent | #4020 | fix(a2a): Reject task-opening A2A sends that reuse a messageId with different content | jcopi | 2026-12-15 | [PR](https://github.com/kagent-dev/kagent/pull/4020) |
| substrate | #226 | Support ES384 JWT signing keys. | Stevenjin8 | 2026-12-15 | [PR](https://github.com/kagent-dev/substrate/pull/226) |
| substrate | #227 | Use P-384 Whever Possible | Stevenjin8 | 2026-12-15 | [PR](https://github.com/kagent-dev/substrate/pull/227) |
| substrate | #229 | Use P384 MITM leaf certs. | Stevenjin8 | 2026-12-15 | [PR](https://github.com/kagent-dev/substrate/pull/229) |
| substrate | #231 | [release-1.1] Cherry-pick #226: Support ES384 JWT signing keys | Stevenjin8 | 2026-12-15 | [PR](https://github.com/kagent-dev/substrate/pull/231) |
| substrate | #232 | [release-1.1] Cherry-pick #227: Use P-384 whenever possible | Stevenjin8 | 2026-12-15 | [PR](https://github.com/kagent-dev/substrate/pull/232) |
| substrate | #233 | [release-1.1] Cherry-pick #229: Use P384 MITM leaf certs | Stevenjin8 | 2026-12-15 | [PR](https://github.com/kagent-dev/substrate/pull/233) |
| website | #844 | blog: add "Agent Substrate Adds Token Exchange: How to Do On Behalf Of" | christian-posta | 2026-12-15 | [PR](https://github.com/kagent-dev/website/pull/844) |
| website | #840 | docs: add Codex, Grok Build, and Pi to the plugin for AI assistants | sebbycorp | 2026-12-16 | [PR](https://github.com/kagent-dev/website/pull/840) |
| website | +8 more | Mostly docs automation and dependency bumps | — | — | [search](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-12-15&type=pullrequests) |

## Watch list

- **Retest EgressPolicy CRDs and clients** against [kagent PR #3762](https://github.com/kagent-dev/kagent/pull/3762): `authentications[]` is new and single `authentication` is deprecated; this still looks like the most direct API-surface risk for Enterprise alpha12.
- **Retest in-cluster HTTPS egress** with the servicedns CA behavior from [substrate PR #228](https://github.com/kagent-dev/substrate/pull/228) together with the new P-384/ES384 crypto work in [PR #226](https://github.com/kagent-dev/substrate/pull/226), [PR #227](https://github.com/kagent-dev/substrate/pull/227), and [PR #229](https://github.com/kagent-dev/substrate/pull/229).
- **Validate upgrade paths on omni-viper with agentgateway specifically,** because [PR #234](https://github.com/kagent-dev/substrate/pull/234) changed CI to stop exercising Envoy in `upgrade-e2e` for this lane.
- **Be cautious enabling `config.sessions.incrementalArtifactSaves`** from [kagent PR #3934](https://github.com/kagent-dev/kagent/pull/3934): it is off by default and the PR notes explicit rollout-before-enable and disable-before-rollback sequencing.
- **Check A2A client retry behavior** against [kagent PR #4020](https://github.com/kagent-dev/kagent/pull/4020) if any demo harness reuses `messageId` while mutating payload content.
