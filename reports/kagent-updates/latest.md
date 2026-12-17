# kagent-updates - 2026-12-17

**Substrate v1.1.0-rc.4 shipped; kagent merged cross-namespace WorkerPool support plus watch-scope simplification, and docs added EgressPolicy/auth plus OTLP bridgeLogs guidance that should be retested against kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper.**

Window: since 2026-12-16 (prev `latest.md`). Today 2026-12-17 (Toronto).

## Releases

- **substrate** — [v1.1.0-rc.4](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.4) — 2026-12-15 — latest Substrate RC; release notes include CA-bundle upstream TLS trust and servicedns CA backport context. [link](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.4)
- **website** — [v1.0.2](https://github.com/kagent-dev/website/releases/tag/v1.0.2) — 2026-12-15 — stable docs snapshot with 1.0.2 references and EgressPolicy/UI docs updates. [link](https://github.com/kagent-dev/website/releases/tag/v1.0.2)
- **website** — [v1.1.0-beta2](https://github.com/kagent-dev/website/releases/tag/v1.1.0-beta2) — 2026-12-15 — beta docs snapshot aligned to kagent beta2 references. [link](https://github.com/kagent-dev/website/releases/tag/v1.1.0-beta2)

Current latest tags to track:
- **kagent stable:** [v1.0.2](https://github.com/kagent-dev/kagent/releases/tag/v1.0.2); **prerelease:** [v1.1.0-beta2](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-beta2)
- **substrate stable:** [v1.0.1](https://github.com/kagent-dev/substrate/releases/tag/v1.0.1); **prerelease:** [v1.1.0-rc.4](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.4)
- **website stable:** [v1.0.2](https://github.com/kagent-dev/website/releases/tag/v1.0.2); **prerelease:** [v1.1.0-beta2](https://github.com/kagent-dev/website/releases/tag/v1.1.0-beta2)
- **tools stable:** [v0.3.2](https://github.com/kagent-dev/tools/releases/tag/v0.3.2); no current prerelease seen. [link](https://github.com/kagent-dev/tools/releases/tag/v0.3.2)

## Highlights

- **Cross-namespace WorkerPools landed in kagent:** [PR #3631](https://github.com/kagent-dev/kagent/pull/3631) lets `Harness` and `SandboxTemplate` reference a `WorkerPool` in another namespace. For omni-viper this matters because privileged workers can stay in a platform namespace while tenant agents and secrets remain isolated.
- **Then the watch model was simplified:** [PR #4056](https://github.com/kagent-dev/kagent/pull/4056) removes the extra `substrate.workerPoolNamespaces` knob and makes WorkerPools follow normal `watchNamespaces`. Good for config simplicity, but namespaced installs now need the WorkerPool namespace included in watched/RBAC namespaces or refs resolve as `WorkerPoolNotFound`.
- **Telemetry got endpoint attribution:** [PR #4041](https://github.com/kagent-dev/kagent/pull/4041) records model endpoint address/port on GenAI chat spans and metrics. Useful for enterprise demos where customers want proof of which endpoint, region, or private base URL handled traffic.
- **Docs now explicitly cover the EgressPolicy auth-array break:** [website PR #849](https://github.com/kagent-dev/website/pull/849) documents `[]authentications`, reinforcing the earlier API change that remains a compatibility checkpoint for alpha12-era manifests.
- **Docs added OTLP self-log export guidance:** [website PR #854](https://github.com/kagent-dev/website/pull/854) documents `bridgeLogs` for exporting kagent's own logs over OTLP, relevant if demo clusters need richer troubleshooting signals.
- **Docs also added token advice around the 1.0.2 header fix:** [website PR #855](https://github.com/kagent-dev/website/pull/855) calls out breaking-change/token guidance, which is useful when positioning auth flows with Enterprise.
- **Substrate RC remains the forward test target:** [v1.1.0-rc.4](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.4) is still the freshest prerelease line to validate against upcoming 1.1 behavior.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged | Link |
|---|---:|---|---|---|---|
| kagent | #4056 | refactor(substrate): watch WorkerPools in watchNamespaces only | EItanya | 2026-12-16 | [PR](https://github.com/kagent-dev/kagent/pull/4056) |
| kagent | #3631 | feat(substrate): reference WorkerPools in another namespace | hsteude | 2026-12-16 | [PR](https://github.com/kagent-dev/kagent/pull/3631) |
| website | #855 | docs: Add the breaking change and token advice to the 1.0.2 header fix note | kristin-kronstain-brown | 2026-12-16 | [PR](https://github.com/kagent-dev/website/pull/855) |
| website | #854 | docs: Document bridgeLogs for exporting kagent's own logs over OTLP | kristin-kronstain-brown | 2026-12-16 | [PR](https://github.com/kagent-dev/website/pull/854) |
| website | #849 | [Automated] Draft docs (kagent): feat(api): Extend EgressPolicy to include an array of []authentications | github-actions[bot] | 2026-12-16 | [PR](https://github.com/kagent-dev/website/pull/849) |
| website | #845 | 1.1.0-betas doc gaps | Rachael-Graham | 2026-12-16 | [PR](https://github.com/kagent-dev/website/pull/845) |
| website | #851 | [Automated] Draft docs (kagent): Place chart workloads on nodes, and update the landing hero | github-actions[bot] | 2026-12-16 | [PR](https://github.com/kagent-dev/website/pull/851) |
| website | #856 | Fix squashed intro paragraphs on two docs pages | artberger | 2026-12-16 | [PR](https://github.com/kagent-dev/website/pull/856) |
| website | +1 more | Additional merged docs PRs in window | — | — | [search](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-12-16&type=pullrequests) |

## Watch list

- **Retest cross-namespace worker placement** with [kagent PR #3631](https://github.com/kagent-dev/kagent/pull/3631) and [PR #4056](https://github.com/kagent-dev/kagent/pull/4056): omni-viper namespaced installs now depend on `watchNamespaces`/RBAC rather than a separate WorkerPool-only namespace list.
- **Retest EgressPolicy manifests** against the auth-array docs in [website PR #849](https://github.com/kagent-dev/website/pull/849); this still looks like the sharpest API-surface change for alpha12 compatibility.
- **Retest OTLP log export setups** using the `bridgeLogs` guidance in [website PR #854](https://github.com/kagent-dev/website/pull/854), especially if demos rely on centralized troubleshooting.
- **Validate token/auth walkthroughs** against the guidance update in [website PR #855](https://github.com/kagent-dev/website/pull/855) and the token-exchange blog already added in [website PR #844](https://github.com/kagent-dev/website/pull/844).
- **Check telemetry dashboards/parsers** for new endpoint fields from [kagent PR #4041](https://github.com/kagent-dev/kagent/pull/4041) before demoing provider routing or private model endpoints.
