# agentgateway-updates - 2026-12-21

**Quiet upstream day: no new releases since the last report, and one merged agentgateway PR fixed Windows LLM test-fixture line endings after the prior API-translation work.**

## Releases

- `agentgateway` — None in window. Current latest stable: [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1). Current latest pre-release: [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1).
- `website` — None in window.
- `benchmarks` — None in window.
- `community` — None in window.

## Highlights

- No releases were published in the window, so demo baselines remain the current stable [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) and pre-release [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1).
- [agentgateway#5065](https://github.com/agentgateway/agentgateway/pull/5065) fixed the Windows test job by ensuring LLM test fixtures are checked out with LF line endings at their new path.
- The PR exists because the fixture line-ending rule still pointed at the old location after [agentgateway#5062](https://github.com/agentgateway/agentgateway/pull/5062), so this is follow-up hardening for the new LLM request-translation work already called out in the previous digest.
- One fixture that intentionally uses CRLF is now skipped by that rule in [agentgateway#5065](https://github.com/agentgateway/agentgateway/pull/5065), reducing false CI failures on Windows.
- For field demos, this is mostly a confidence/portability update rather than a user-visible feature: it lowers CI noise around the same LLM interoperability area that changed in the prior report.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged date |
| --- | --- | --- | --- | --- |
| agentgateway | [#5065](https://github.com/agentgateway/agentgateway/pull/5065) | build: check out llm test fixtures with LF line endings | ymesika | 2026-12-20 |

## Watch list

- Keep testing against pre-release [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1); there was no new release in this window, but it remains the active pre-release baseline.
- Re-run any Windows-based validation around the LLM fixture/test path after [agentgateway#5065](https://github.com/agentgateway/agentgateway/pull/5065), especially if demo pipelines exercise cross-platform CI.
- Continue watching the LLM API-translation area introduced in [agentgateway#5062](https://github.com/agentgateway/agentgateway/pull/5062); this follow-up suggests more test and polish changes may land before the next release.
