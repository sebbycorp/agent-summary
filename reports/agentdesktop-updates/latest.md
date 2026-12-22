# agentdesktop-updates - 2026-12-22

`agentdesktop` merged one meaningful controller change and no new releases shipped: enrollment-token claims are now persisted on devices, which matters for future policy targeting and for retesting agentgateway-related enrollment flows.

## Releases

- None in window.
- Latest stable for `agentdesktop` remains [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1), published 2026-12-09; highlights include Cursor policy/telemetry hooks and a gateway OIDC sign-in tab fix: [release](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1).
- No prerelease tag was visible for `agentdesktop`: [releases](https://github.com/agentdesktop-dev/agentdesktop/releases).
- `website` has no releases in view: [repo](https://github.com/agentdesktop-dev/website).

## Highlights

- `agentdesktop` was the only repo pushed in the window; `website` had no visible commits or release activity: [repo search](https://github.com/search?q=org%3Aagentdesktop-dev+pushed%3A%3E%3D2026-12-15&type=repositories).
- Merged PR [#355](https://github.com/agentdesktop-dev/agentdesktop/pull/355) stores all verified enrollment-token claims with the enrolled device, including operator-added claims like `department`, and returns them in device list/detail APIs.
- That same change adds DB migration `0010` for `enrollment_token_claims_json`, so downstream demos should verify upgraded controllers preserve enrollment behavior across schema changes: [PR #355](https://github.com/agentdesktop-dev/agentdesktop/pull/355).
- Claims are fixed at enrollment time and only change if a device reenrolls with another token, which is important for future policy assignment and for testing deterministic gateway access decisions tied to enrollment metadata: [PR #355](https://github.com/agentdesktop-dev/agentdesktop/pull/355).
- Nothing in this window changed Copilot CLI, Claude Code, Pi, or OpenCode integrations directly, but the new device claim plumbing is adjacent to controller-side identity and may affect future agentgateway targeting work: [commit](https://github.com/agentdesktop-dev/agentdesktop/commit/4583e3dd54beb71fa26d2771478f0b8e5abb4b78).
- No release cut followed the merge yet, so this functionality is upstream-on-main rather than in a new packaged version; demo environments pinned to [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1) will not include it yet.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged date |
|---|---|---|---|---|
| agentdesktop | [#355](https://github.com/agentdesktop-dev/agentdesktop/pull/355) | feat(controller): keep enrollment token claims with the device | ibalat | 2026-12-21 |

## Watch list

- No new release was published after [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1), so watch for the next cut to see when enrollment-token claims become consumable in packaged demos: [releases](https://github.com/agentdesktop-dev/agentdesktop/releases).
- Because PR [#355](https://github.com/agentdesktop-dev/agentdesktop/pull/355) adds controller/device API fields and a schema migration, test enrollment, device detail views, and any future agentgateway policy selection against upgraded controllers before demoing on omni-viper.
- `website` showed no commits in the window, so there is nothing new to validate in docs or public messaging for Copilot CLI, Claude Code, Pi, or OpenCode onboarding: [repo](https://github.com/agentdesktop-dev/website).
