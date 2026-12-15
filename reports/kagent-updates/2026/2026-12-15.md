# kagent-updates - 2026-12-15

**Substrate v1.1.0-rc.3 and kagent v1.1.0-beta2 landed, with service-DNS egress trust, CVE cleanup, UI/session hardening, and an EgressPolicy auth API change worth testing against kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper.**

Window: since 2026-12-12 (prev `latest.md`). Today 2026-12-15 (Toronto).

## Releases

- **kagent** — [v1.1.0-beta2](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-beta2) — 2026-12-14 — beta cut with per-Harness runtime CPU/memory limits, Python session-header scrubbing, and UI/nginx CVE fixes. ([release](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-beta2))
- **substrate** — [v1.1.0-rc.3](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.3) — 2026-12-14 — latest RC adds servicedns CA validation for `*.kagent.svc` egress, plus prior 1.1 features like separate `substrate-atelet`, router timeout knobs, and extra credential-provider support. ([release](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.3))
- **substrate** — [v1.1.0-rc.2](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.2) — 2026-12-14 — same 1.1 line published alongside rc.3; rc.3 is the one to track forward. ([release](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.2))

Current latest tags to track:
- **kagent stable:** [v1.0.2](https://github.com/kagent-dev/kagent/releases/tag/v1.0.2). ([release](https://github.com/kagent-dev/kagent/releases/tag/v1.0.2))
- **kagent prerelease:** [v1.1.0-beta2](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-beta2). ([release](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-beta2))
- **substrate stable:** [v1.0.1](https://github.com/kagent-dev/substrate/releases/tag/v1.0.1). ([release](https://github.com/kagent-dev/substrate/releases/tag/v1.0.1))
- **substrate prerelease:** [v1.1.0-rc.3](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.3). ([release](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.3))
- **tools stable:** [v0.3.2](https://github.com/kagent-dev/tools/releases/tag/v0.3.2). ([release](https://github.com/kagent-dev/tools/releases/tag/v0.3.2))
- **website stable:** [v1.0.1](https://github.com/kagent-dev/website/releases/tag/v1.0.1) for 1.x docs, plus [v0.10.7](https://github.com/kagent-dev/website/releases/tag/v0.10.7) for 0.x docs. ([v1.0.1](https://github.com/kagent-dev/website/releases/tag/v1.0.1), [v0.10.7](https://github.com/kagent-dev/website/releases/tag/v0.10.7))

## Highlights

- **New forward demo build:** [kagent v1.1.0-beta2](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-beta2) shipped with per-Harness runtime CPU/memory limits and backported hardening around Python session headers and UI CVEs, making it the new mainline demo candidate.
- **Substrate release train moved again:** [substrate v1.1.0-rc.3](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.3) is now the freshest Agent Substrate prerelease; for omni-viper, it supersedes rc.1/rc.2 when validating 1.1-era atelet split upgrades and egress behavior.
- **Important egress/TLS change for in-cluster calls:** [substrate PR #228](https://github.com/kagent-dev/substrate/pull/228) teaches the egress gateway to verify `*.kagent.svc` origins against the rotating servicedns CA instead of public roots, which matters if omni-viper demos call in-cluster HTTPS services from actors.
- **EgressPolicy API surface changed:** [kagent PR #3762](https://github.com/kagent-dev/kagent/pull/3762) extends `EgressPolicy` to support an `authentications[]` array and deprecates the single `authentication` field, so CRD/API compatibility and any Enterprise overlays should be retested.
- **Session security fix on stable branch:** [kagent PR #3990](https://github.com/kagent-dev/kagent/pull/3990) stops storing inbound request headers in Python session state on `release/v0.10.x`; the PR explicitly calls out rebuild requirements for BYO agents that depend on header passthrough. ([PR](https://github.com/kagent-dev/kagent/pull/3990))
- **Controller image CVE cleanup:** [kagent PR #4001](https://github.com/kagent-dev/kagent/pull/4001) bumps Istio libraries to cut scanner findings on the controller image; useful if alpha12 environments gate imports on vulnerability scans. ([PR](https://github.com/kagent-dev/kagent/pull/4001))
- **UI pod gets less ambient credential exposure:** [kagent PR #3985](https://github.com/kagent-dev/kagent/pull/3985) disables UI service-account token automounting, a low-risk hardening change that should not affect demos but is worth noting for auth assumptions. ([PR](https://github.com/kagent-dev/kagent/pull/3985))
- **A2A reliability improved:** [kagent PR #3953](https://github.com/kagent-dev/kagent/pull/3953) adds timeout/recovery logic to repeated idempotent `SendMessage` flows, relevant if demos exercise retries or flaky clients. ([PR](https://github.com/kagent-dev/kagent/pull/3953))
- **Docs/site now expose a Windows quick start path:** [website PR #823](https://github.com/kagent-dev/website/pull/823) switches the home hero to Quick Start and adds a PowerShell install command, which helps customer demos on Windows laptops. ([PR](https://github.com/kagent-dev/website/pull/823))

## Merged PRs by repo

| Repo | PR | Title | Author | Merged | Link |
|---|---:|---|---|---|---|
| kagent | #4001 | fix(deps): bump istio to clear controller CVEs | foxj77 | 2026-12-14 | [PR](https://github.com/kagent-dev/kagent/pull/4001) |
| kagent | #3990 | fix(python): keep request headers out of stored session state on release/v0.10.x | shashankram | 2026-12-14 | [PR](https://github.com/kagent-dev/kagent/pull/3990) |
| kagent | #3985 | fix(helm): disable UI service account token automounting | danvau7 | 2026-12-14 | [PR](https://github.com/kagent-dev/kagent/pull/3985) |
| kagent | #3969 | feat(ui): show a conversation's record only in the Conversation details dialog | toreysoloio | 2026-12-14 | [PR](https://github.com/kagent-dev/kagent/pull/3969) |
| kagent | #3953 | fix(a2a): prevent hangs on repeated idempotent A2A SendMessage requests | jcopi | 2026-12-14 | [PR](https://github.com/kagent-dev/kagent/pull/3953) |
| kagent | #3762 | feat(api): Extend EgressPolicy to include an array of []authentications | spirilis | 2026-12-14 | [PR](https://github.com/kagent-dev/kagent/pull/3762) |
| substrate | #228 | charts: verify *.kagent.svc egress origins against the servicedns CA | EItanya | 2026-12-14 | [PR](https://github.com/kagent-dev/substrate/pull/228) |
| substrate | #223 | [release-1.1] Cherry-pick #217: charts: add a nodeSelector value to e… | iplay88keys | 2026-12-11 | [PR](https://github.com/kagent-dev/substrate/pull/223) |
| website | #823 | feat(home): Quick Start hero button and a Windows install command | sebbycorp | 2026-12-15 | [PR](https://github.com/kagent-dev/website/pull/823) |
| website | +20 more | Mostly docs automation and dependency bumps | — | — | [search](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-12-12&type=pullrequests) |

## Watch list

- **Retest EgressPolicy CRDs and UI/API integrations** against [PR #3762](https://github.com/kagent-dev/kagent/pull/3762): `authentications[]` is new, single `authentication` is now deprecated, and UI support was explicitly not included yet.
- **For kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper, validate in-cluster HTTPS egress** with [substrate PR #228](https://github.com/kagent-dev/substrate/pull/228), especially if workloads call `*.kagent.svc` or rely on custom CA bundles.
- **Keep an eye on split atelet upgrade behavior** while moving toward [substrate v1.1.0-rc.3](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.3); the separate `substrate-atelet` flow remains a key skew-sensitive path.
- **Rebuild any BYO Python agents that rely on header forwarding** before expecting old behavior after [PR #3990](https://github.com/kagent-dev/kagent/pull/3990); the PR notes MCP header passthrough, LLM token passthrough, and STS exchange can break until rebuilt.
- **Prefer kagent beta2 over beta1 for forward demos** because [v1.1.0-beta2](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-beta2) rolls in the latest session-security and UI CVE fixes.
