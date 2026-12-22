# kagent-updates - 2026-12-22

**No new kagent release shipped after yesterday’s report, but 12 upstream PRs merged across kagent, substrate, and website; the highest-value changes for kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper are telemetry semconv/A2A renames, a Substrate chart fix for non-default install names, and continued validation of runtime TLS plus cross-namespace WorkerPools from v1.1.0.**

## Releases

- **kagent** — [v1.0.3](https://github.com/kagent-dev/kagent/releases/tag/v1.0.3) — 2026-12-21 — v1.0.x backport release with dependency/security fix `x/net` plus Python import fix for `kagent.core` without FastAPI. [notes](https://github.com/kagent-dev/kagent/releases/tag/v1.0.3)

Current latest tags to track:
- **kagent stable:** [v1.1.0](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0)
- **kagent prerelease:** [v1.1.0-rc1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1)

## Highlights

- **Telemetry contract changed on `main` in [kagent PR #4086](https://github.com/kagent-dev/kagent/pull/4086):** request spans now emit `a2a.method.name` instead of `a2a.method`, and GenAI metrics pick up newer upstream semconv shapes. For demos on omni-viper, any OTEL Collector transforms, dashboards, or alert queries that key on `a2a.method` need coverage before pulling newer mainline bits.
- **Substrate fixed non-default install naming in [substrate PR #192](https://github.com/kagent-dev/substrate/pull/192):** atelet now gets the chart-resolved API address/server name instead of falling back to `api.ate-system.svc`. This matters if omni-viper runs Substrate under a custom Helm release name or namespace.
- **No new `kagent` stable/prerelease after yesterday:** the current mainline demo baseline is still [kagent v1.1.0](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0), whose release notes still carry the key platform changes for runtime TLS, WorkerPool scoping, and the Substrate 1.1.0 bump.
- **Runtime TLS remains the main controller behavior to regression-test** from [PR #4036](https://github.com/kagent-dev/kagent/pull/4036), called out in the [v1.1.0 release](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0): verify listener port `8444`, service DNS/SANs, trust roots, and upgrade behavior on omni-viper.
- **Cross-namespace WorkerPools are still a sharp edge for alpha12/Substrate 0.6 compatibility** via [PR #3631](https://github.com/kagent-dev/kagent/pull/3631) and follow-up [PR #4056](https://github.com/kagent-dev/kagent/pull/4056), both referenced in the [v1.1.0](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0) line; test namespaced watch scopes and RBAC assumptions carefully.
- **Backport release [v1.0.3](https://github.com/kagent-dev/kagent/releases/tag/v1.0.3) landed in-window,** so field teams supporting older 1.0.x environments have a fresh patch target even though the main demo story remains on 1.1.0.
- The rest of the in-window `kagent` merges were dependency updates ([#4094](https://github.com/kagent-dev/kagent/pull/4094), [#4093](https://github.com/kagent-dev/kagent/pull/4093), [#4090](https://github.com/kagent-dev/kagent/pull/4090), [#4089](https://github.com/kagent-dev/kagent/pull/4089), [#4087](https://github.com/kagent-dev/kagent/pull/4087), [#4073](https://github.com/kagent-dev/kagent/pull/4073)) plus malformed tool-call argument backports ([#4075](https://github.com/kagent-dev/kagent/pull/4075), [#4074](https://github.com/kagent-dev/kagent/pull/4074)); useful for hygiene, but not a major demo-story change.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| substrate | [#192](https://github.com/kagent-dev/substrate/pull/192) | pass chart-resolved api address to atelet | PetrMc | 2026-12-21 |
| kagent | [#4086](https://github.com/kagent-dev/kagent/pull/4086) | feat(telemetry): move the GenAI conventions pin to v0.1.0 and adopt the A2A conventions | dhaifley | 2026-12-21 |
| website | [#839](https://github.com/kagent-dev/website/pull/839) | blog: Putting guardrails on your agents with kagent 1.1 | sebbycorp | 2026-12-21 |
| substrate | [#246](https://github.com/kagent-dev/substrate/pull/246) | Mark fork changes to upstream files | jjamroga | 2026-12-21 |
| kagent | [#4075](https://github.com/kagent-dev/kagent/pull/4075) | [backport] fix(adk): reject malformed tool call arguments from OpenAI chat completions | EItanya | 2026-12-21 |
| kagent | [#4074](https://github.com/kagent-dev/kagent/pull/4074) | [backport] fix(adk): reject malformed tool call arguments from OpenAI chat completions | EItanya | 2026-12-21 |
| kagent | [#4090](https://github.com/kagent-dev/kagent/pull/4090) | chore(deps): bump the python-minor-patch group across 1 directory with 5 updates | dependabot[bot] | 2026-12-21 |
| kagent | [#4089](https://github.com/kagent-dev/kagent/pull/4089) | chore(deps): bump the npm-minor-patch group in /ui with 8 updates | dependabot[bot] | 2026-12-21 |
| kagent | [#4087](https://github.com/kagent-dev/kagent/pull/4087) | chore(deps): bump softprops/action-gh-release from 3.0.5 to 3.0.6 in the actions group | dependabot[bot] | 2026-12-21 |
| kagent | [#4093](https://github.com/kagent-dev/kagent/pull/4093) | chore(deps): update anthropic[vertex] requirement from >=2.20.0 to >=2.22.0 in /python | dependabot[bot] | 2026-12-21 |
| kagent | [#4094](https://github.com/kagent-dev/kagent/pull/4094) | chore(deps): update langsmith[otel] requirement from >=0.16.12 to >=0.18.0 in /python | dependabot[bot] | 2026-12-21 |
| kagent | [#4073](https://github.com/kagent-dev/kagent/pull/4073) | chore(deps): bump the go-minor-patch group across 1 directory with 33 updates | dependabot[bot] | 2026-12-21 |

## Watch list

- **Telemetry compatibility:** if omni-viper dashboards or collectors still read `a2a.method`, adapt them for `a2a.method.name` before consuming code past [kagent PR #4086](https://github.com/kagent-dev/kagent/pull/4086).
- **Runtime TLS regression matrix:** keep testing the [v1.1.0](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0) runtime-TLS path from [PR #4036](https://github.com/kagent-dev/kagent/pull/4036) on upgrades and custom trust setups.
- **WorkerPool namespace behavior:** continue validating [PR #3631](https://github.com/kagent-dev/kagent/pull/3631) plus [PR #4056](https://github.com/kagent-dev/kagent/pull/4056) for cross-namespace/shared pools on alpha12 / Substrate 0.6 footprints.
- **Custom-named Substrate installs:** verify the atelet address fix from [substrate PR #192](https://github.com/kagent-dev/substrate/pull/192) whenever Substrate is installed outside the default release/namespace assumptions.
