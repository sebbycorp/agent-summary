# kagent-updates - 2026-12-14

**No new upstream changes landed after yesterday’s quiet day: no kagent-dev releases or merged PRs since 2026-12-12, so kagent Enterprise alpha12 / Agent Substrate 0.6 testing on omni-viper should stay pinned to the current kagent and substrate tags.**

Window: since 2026-12-12 (prev `latest.md`). Today 2026-12-14 (Toronto).

## Releases

None in window.

Current latest tags to track:
- **kagent stable:** [v1.0.2](https://github.com/kagent-dev/kagent/releases/tag/v1.0.2) — published 2026-12-11; includes backports for nginx HTTP/2 CVEs and Python session/header handling. ([release](https://github.com/kagent-dev/kagent/releases/tag/v1.0.2))
- **kagent prerelease:** [v1.1.0-beta1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-beta1) — published 2026-12-11; latest forward-looking demo build with UI quickstart, egress policy API work, OTLP logs, and newer Substrate/Kubernetes libs. ([release](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-beta1))
- **substrate stable:** [v1.0.1](https://github.com/kagent-dev/substrate/releases/tag/v1.0.1) — current stable line. ([release](https://github.com/kagent-dev/substrate/releases/tag/v1.0.1))
- **substrate prerelease:** [v1.1.0-rc.1](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.1) — published 2026-12-10; adds separate `substrate-atelet` chart, router timeout knobs, egress credential-provider flexibility, and CA bundle trust for upstream TLS. ([release](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.1))
- **tools stable:** [v0.3.2](https://github.com/kagent-dev/tools/releases/tag/v0.3.2). ([release](https://github.com/kagent-dev/tools/releases/tag/v0.3.2))
- **website stable:** [v0.10.7](https://github.com/kagent-dev/website/releases/tag/v0.10.7); current 1.x docs tag is [v1.0.1](https://github.com/kagent-dev/website/releases/tag/v1.0.1). ([v0.10.7](https://github.com/kagent-dev/website/releases/tag/v0.10.7), [v1.0.1](https://github.com/kagent-dev/website/releases/tag/v1.0.1))

## Highlights

- **Quiet upstream window:** GitHub search found **0 merged PRs** in `kagent-dev` with `merged:>=2026-12-12` ([search](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-12-12&type=pullrequests)).
- **No repos were pushed in-window** from the org-level repository search, so there are no fallback commit summaries to call out today.
- **No new releases** were published in-window across the main demo repos checked: [kagent releases](https://github.com/kagent-dev/kagent/releases), [substrate releases](https://github.com/kagent-dev/substrate/releases), [tools releases](https://github.com/kagent-dev/tools/releases), and [website releases](https://github.com/kagent-dev/website/releases).
- **kagent Enterprise alpha12 demo baseline remains unchanged:** keep using **kagent [v1.1.0-beta1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-beta1)** for forward demos and **[v1.0.2](https://github.com/kagent-dev/kagent/releases/tag/v1.0.2)** for the stable line.
- **Agent Substrate 0.6 on omni-viper:** there is still no newer substrate cut than **[v1.1.0-rc.1](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.1)**, so any validation around atelet split-upgrade flow, router timeout defaults, and alternate egress credential providers is still based on that RC.
- **Watch kagent/substrate skew expectations:** kagent `v1.1.0-beta1` explicitly upgraded its bundled Substrate/Kubernetes libraries, while substrate’s latest published prerelease is still `v1.1.0-rc.1`; nothing newer landed to simplify upgrade planning today.
- **Docs/tooling stay steady:** latest docs tags remain [website v1.0.1](https://github.com/kagent-dev/website/releases/tag/v1.0.1) and [website v0.10.7](https://github.com/kagent-dev/website/releases/tag/v0.10.7), with [tools v0.3.2](https://github.com/kagent-dev/tools/releases/tag/v0.3.2) unchanged.

## Merged PRs by repo

None in window.

## Watch list

- **Keep validating stable demos on kagent `v1.0.2`** because it is still the newest stable release with the Python header/session-state fix and nginx CVE backports: [v1.0.2](https://github.com/kagent-dev/kagent/releases/tag/v1.0.2).
- **Keep `v1.1.0-beta1` as the forward demo build** until a newer prerelease lands: [v1.1.0-beta1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-beta1).
- **For Agent Substrate 0.6 / omni-viper testing, keep an eye on the `substrate-atelet` split-upgrade path** introduced in [v1.1.0-rc.1](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.1), since no newer release has replaced that guidance yet.
- **Retest any custom egress/TLS setups against substrate `v1.1.0-rc.1`** because that RC is still the latest published build carrying extra credential-provider support and CA bundle trust options: [v1.1.0-rc.1](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.1).
