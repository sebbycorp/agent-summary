# agentgateway-updates - 2026-12-23

**Claude Opus 5.6 landed in `agentgateway`; no releases shipped, and 8 PRs merged across `agentgateway` and `website` in the window.**

## Releases

- `agentgateway` — None in window. Current latest stable: [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) (2026-12-01). Current latest pre-release: [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1) (2026-12-19), covering broad LLM/API work including Detect-based Gemini/Vertex interactions support.
- `website` — None in window.
- `community` — None in window.
- `benchmarks` — None in window.

## Highlights

- Core product work resumed after the last report with [agentgateway#5082](https://github.com/agentgateway/agentgateway/pull/5082), adding Claude Opus 5.6 support and fixes for schema-enforcement failures; that matters for demos using newly released Anthropic models or structured-output flows.
- The `agentgateway` repo still has no new tagged release since [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1), so field demos remain on the same release baseline while mainline model support keeps moving.
- [website#1835](https://github.com/agentgateway/website/pull/1835) documented the new `agentgateway_downstream_connections_active` metric, useful for validating connection pressure during load or multi-client demos.
- [website#1843](https://github.com/agentgateway/website/pull/1843) documented stricter MCP behavior requiring single-valued routing and session headers, worth regression-testing for MCP clients and proxies that may duplicate headers.
- [website#1855](https://github.com/agentgateway/website/pull/1855) documented JWT behavior that skips JWKS keys not marked for signing, which can affect identity-provider interoperability and troubleshooting in secured demos.
- The rest of the website activity was documentation and doc-site maintenance: [website#1825](https://github.com/agentgateway/website/pull/1825), [#1856](https://github.com/agentgateway/website/pull/1856), [#1857](https://github.com/agentgateway/website/pull/1857), and [#1858](https://github.com/agentgateway/website/pull/1858).

## Merged PRs by repo

| Repo | PR | Title | Author | Merged date |
| --- | --- | --- | --- | --- |
| agentgateway | [#5082](https://github.com/agentgateway/agentgateway/pull/5082) | llm: add Claude Opus 5.6 and handle schema enforcement failures | howardjohn | 2026-12-22 |
| website | [#1835](https://github.com/agentgateway/website/pull/1835) | [Automated] Draft docs (agentgateway): metrics: add agentgateway_downstream_connections_active guage | github-actions[bot] | 2026-12-22 |
| website | [#1843](https://github.com/agentgateway/website/pull/1843) | [Automated] Draft docs (agentgateway): mcp: require single-valued MCP routing and session headers | github-actions[bot] | 2026-12-22 |
| website | [#1855](https://github.com/agentgateway/website/pull/1855) | [Automated] Draft docs (agentgateway): jwt: skip JWKS keys not marked for signing | github-actions[bot] | 2026-12-22 |
| website | [#1825](https://github.com/agentgateway/website/pull/1825) | [Automated] Docs fixes: virtual-models | github-actions[bot] | 2026-12-22 |
| website | [#1858](https://github.com/agentgateway/website/pull/1858) | Fix broken links from report #1832 | kristin-kronstain-brown | 2026-12-22 |
| website | [#1856](https://github.com/agentgateway/website/pull/1856) | Use the group snippet for model and backend kinds | artberger | 2026-12-22 |
| website | [#1857](https://github.com/agentgateway/website/pull/1857) | Fix doc tests that failed in a nightly run | github-actions[bot] | 2026-12-22 |

## Watch list

- No new release has been cut after [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1), so test upcoming demos against `main` changes like [agentgateway#5082](https://github.com/agentgateway/agentgateway/pull/5082) if Claude Opus 5.6 support matters.
- Validate structured-output and schema-enforced Anthropic demos after [agentgateway#5082](https://github.com/agentgateway/agentgateway/pull/5082), since it explicitly addresses schema enforcement failures.
- Re-test MCP clients behind proxies or gateways for duplicate header handling after the docs in [website#1843](https://github.com/agentgateway/website/pull/1843) clarified single-valued routing/session header requirements.
- Re-check IdP/JWKS setups that publish mixed-use keys after [website#1855](https://github.com/agentgateway/website/pull/1855), because only signing-designated keys should now be considered.
