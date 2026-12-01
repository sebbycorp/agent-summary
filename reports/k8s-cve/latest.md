# k8s-cve - 2026-12-01

**Verdict: ACTION NEEDED** — 1 CRITICAL unpatched (Argo CD 3.5.3 → 3.5.4), plus HIGH/CRITICAL findings in `quay.io/argoproj/argocd:v3.5.3`, `redis:8.2.3-alpine`, `nginx:1.27-alpine` and `coredns:v1.12.3`.

- **Cluster:** `omni-viper` — single control-plane node `talos-cyv-ekb`, Kubernetes **v1.36.4**, Talos **v1.13.10**, containerd **2.2.7**, kernel 6.18.48-talos (amd64).
- **Scanner:** read-only inventory (nodes + deployment/daemonset/statefulset image specs) → OSV.dev API (`/v1/query`) via `wget`. 22 OSV queries used of a 25 budget.
- **Namespaces inventoried:** `kagent`, `ate-system`, `agentgateway-system`, `argocd`, `external-secrets`, `cert-manager`, `kube-system`.
- **Confidence note:** OSV Go entries frequently carry a broad `introduced: 0` range with no `fixed` event, so old advisories are returned even for current versions. Rows where the advisory's own enumerated range clearly does **not** cover the deployed version are marked *likely not applicable* and are excluded from the verdict.

## Findings

| Component | Version | CVE / advisory | Severity | Fixed version |
|---|---|---|---|---|
| Argo CD (`quay.io/argoproj/argocd`, argocd namespace) | v3.5.3 | CVE-2026-77459 · GHSA-fmxq-cgp8-87wp · GO-2026-6784 — AppProject namespace/resource restrictions bypassed by PreDelete/PostDelete hooks | **CRITICAL** (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H) | **v3.5.4** (also 3.4.10 / 3.3.15 / 3.6.0-rc2) |
| Argo CD repo-server (same image) | v3.5.3 | CVE-2026-55797 · GHSA-j6cw-g6p4-7hch · GO-2026-6701 — command injection via crafted SSH repo SOCKS5 proxy URL | **HIGH** (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H) | **v3.5.4** |
| Redis (`public.ecr.aws/docker/library/redis:8.2.3-alpine`, argocd-redis) | 8.2.3 | CVE-2026-23631 — Lua use-after-free → RCE | High | 8.2.6 |
| Redis (argocd-redis) | 8.2.3 | CVE-2026-23479 — use-after-free in unblock-client flow | High | 8.2.6 |
| Redis (argocd-redis) | 8.2.3 | CVE-2026-25243 — `RESTORE` invalid memory access → RCE | High | 8.2.6 |
| Redis (argocd-redis) | 8.2.3 | CVE-2026-25588 (RedisTimeSeries) / CVE-2026-25589 (RedisBloom) — `RESTORE` invalid memory access | High | 8.2.6 (8.4.3 / 8.6.3 lines) |
| NGINX (`nginx:1.27-alpine`, kagent-ui-tls TLS terminator) | 1.27 | 8 Critical: CVE-2026-123007, CVE-2026-123633 (HTTP/2), CVE-2026-121810 (HTTP/3), CVE-2026-15176 (http_core), CVE-2026-42533 (map+regex), CVE-2026-42945 (rewrite), CVE-2026-123634 (resolver), CVE-2026-113425 (mail proxy) — `BIT-nginx-2026-*` | **CRITICAL** (×8; + 9 High, 10 Medium in the same 27-advisory response) | 1.30.7 / 1.31.9 line (Highs: 1.28.3 / 1.29.7) |
| CoreDNS (`registry.k8s.io/coredns/coredns`, kube-system) | v1.12.3 | CVE-2025-58063 · GHSA-93mf-426m-g6x9 · GO-2025-3942 — DNS cache pinning via etcd lease-ID confusion | HIGH | **v1.12.4** (nearest patch) |
| CoreDNS | v1.12.3 | CVE-2026-26017 (ACL bypass) + CVE-2026-26018 (loop-detection DoS) | HIGH | 1.14.2 |
| CoreDNS | v1.12.3 | CVE-2026-33190, CVE-2026-35579, CVE-2026-33489, CVE-2026-32934, CVE-2026-32936 (TSIG bypass / DoH-DoQ amplification) | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-82399, CVE-2026-86003 — unauthenticated memory exhaustion / UPDATE-rejection bypass on custom transports | HIGH | 1.14.7 |
| CoreDNS | v1.12.3 | CVE-2025-68151 · GHSA-527x-5wrf-22m2 — gRPC/HTTPS/HTTP3 servers lack resource limits (DoS) | MODERATE | 1.14.0 |
| Kubernetes API server / kubelet (`v1.36.4`) | 1.36.4 | CVE-2025-1767 · GO-2025-3521 · GHSA-3wgm-2gw2-vh5m — GitRepo volume inadvertent local repository access | not given by OSV | none listed (OSV range `introduced: 0`) |
| Kubernetes kube-apiserver (`v1.36.4`) | 1.36.4 | CVE-2024-7598 · GO-2025-3547 · GHSA-r56h-j38w-hrqq — kube-apiserver race condition | not given by OSV | none listed (OSV range `introduced: 1.3.0`) |
| kube-proxy (`registry.k8s.io/kube-proxy`) | **v1.34.11** | same two advisories as above (GO-2025-3521, GO-2025-3547) | not given by OSV | none listed |
| Talos Linux (node OS) | v1.13.10 | CVE-2026-77564 · GHSA-7cxh-94cf-mfp6 — `talosctl support` bundle does not redact private-registry credentials | LOW (CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:L/I:N/A:N) | Talos 1.14 branch (OSV fixed: `1.14.0-alpha.0.0.20260513110206-76080416beee`) |
| Flannel (`ghcr.io/siderolabs/flannel`) | v0.27.2 | CVE-2026-32241 · GHSA-vchx-5pr6-ffx2 · GO-2026-4894 — RCE via Extension-backend `backend-data` injection | HIGH (**conditional**: experimental Extension backend only) | 0.28.2 |
| External Secrets Operator (`ghcr.io/external-secrets/external-secrets`) | v2.9.0 | CVE-2026-42875 · GO-2026-5723 · GHSA-wv26-88m5-6h59 — namespace-isolation bypass in CAProvider ConfigMap resolution — *likely not applicable*: advisory's own range is `before v2.4.0`; 2.9.0 matched only via the `introduced: 0` catch-all | not given by OSV | 2.4.0 (per advisory) |
| Dex (`ghcr.io/dexidp/dex`, argocd-dex-server) | v2.45.1 | CVE-2024-23656 · GO-2024-2476 — deprecated TLS 1.0/1.1 + weak ciphers — *likely not applicable*: range is `>=2.37.0 <2.38.0` | not given by OSV | 2.38.0 |
| cert-manager (controller / cainjector / webhook) | v1.21.2 | OSV query for `github.com/cert-manager/cert-manager@1.21.2` returned `{}` — no known advisories | — | — |

### Also returned for Argo CD, but with catch-all ranges only (verify against vendor before acting)

These came back from the legacy module path `github.com/argoproj/argo-cd@3.5.3`; the enumerated fix ranges stop before the 3.5 line, so 3.5.3 is probably matched only by the `introduced: 0` fallback range:

- **CVE-2026-42880 / CVE-2026-43824** (GO-2026-5099) — ServerSideDiff Kubernetes Secret extraction — enumerated fixes 3.2.11 / 3.3.9.
- **CVE-2026-45738** (GO-2026-5418) — stored XSS in application link annotations (developer→admin escalation) — enumerated fixes 3.2.12 / 3.3.10 / 3.4.2.
- **CVE-2026-45737** (GO-2026-5618) — enumerated fixes 3.2.12 / 3.3.10 / 3.4.2.

## Recommended actions (priority order)

1. **Bump Argo CD `quay.io/argoproj/argocd:v3.5.3 → v3.5.4`** — closes the CRITICAL AppProject hook bypass (CVE-2026-77459) and the repo-server command injection (CVE-2026-55797). Until then: restrict Git write access on Applications backed by restrictive AppProjects, limit who can delete Applications, and avoid proxies on SSH repositories / credential templates.
2. **Bump `redis:8.2.3-alpine → 8.2.6-alpine`** for `argocd-redis` (5 High RCE/UAF advisories; all fixed in 8.2.6). The Solo-mirrored `redis:8.6.8-alpine` in `agentgateway-system` came back clean from OSV.
3. **Replace `nginx:1.27-alpine`** in `kagent-ui-tls` — the 1.27 branch is out of technical support and OSV returns 8 Critical + 9 High advisories; move to a current supported tag (1.30.x / 1.31.x). Exposure depends on enabled modules (mail, http_v2/v3, dav, mp4, rewrite, map); the TLS-terminator role makes the HTTP/2 + HTTP/3 + resolver + map/rewrite items the relevant ones.
4. **Upgrade CoreDNS `v1.12.3 → 1.14.7`** (or at minimum 1.12.4 for CVE-2025-58063). Most of the HIGH cluster (TSIG bypass, DoH/DoQ/gRPC amplification) only applies if DoH/DoH3/DoQ/gRPC listeners are exposed — confirm the Corefile only serves cluster UDP/TCP DNS, which lowers these to informational.
5. **Align `kube-proxy` v1.34.11 with the v1.36.4 control plane** — 2-version skew is also an operational/compat risk, not just a CVE one.
6. **Talos v1.13.10 → 1.14.x** when convenient (LOW: support-bundle credential redaction). Treat already-collected `support.zip` bundles from this cluster as potentially containing private-registry credentials if they were shared.
7. Flannel CVE-2026-32241 is only exploitable with the experimental Extension backend; confirm the CNI uses the default backend, then it is informational (still upgrade to 0.28.2 at the next maintenance window).

## Not checked (image could not be mapped to an OSV package)

| Image | Why not checked |
|---|---|
| `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.11.2` | proprietary Solo/Kagent-enterprise build; no public Go module tag matching `2026.11.2` |
| `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.11.2` and `:0.5.18` | proprietary; no OSV package mapping |
| `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-backend:0.5.18` | proprietary; no OSV package mapping |
| `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2` / `v0.2.4` | proprietary; no OSV package mapping |
| `substrate-enterprise/ateapi`, `atecontroller`, `ate-idp-server`, `atelet`, `kubernetes-secrets`, `ateworker-gvisor` @ `v1.1.0-alpha1-7354c972` | ATE/substrate build tags are not upstream module versions; no OSV coverage |
| `enterprise-agentgateway/agentgateway-enterprise`, `enterprise-agentgateway-controller`, `ext-auth-service`, `rate-limiter`, `waf-server` @ `2026.11.1-patch.0` | proprietary enterprise builds; no OSV package mapping |
| `cr.agentgateway.dev/agentgateway:v1.7.0` (atenet-router, atenet-egress) | crates.io `agentgateway@1.7.0` returned no data; the two GitHub-ecosystem queries returned HTTP 400 — **no OSV coverage obtained**, not a clean result |
| `rustfs/rustfs:1.0.3` | crates.io `rustfs@1.0.3` returned no data (no OSV coverage) — unverified, not verified-clean |
| `clickhouse/clickhouse-server:26.8.36-alpine` | OSV query attempted under the Go ecosystem (wrong ecosystem for this C++ project) → no data; no distro/C++ mapping attempted (budget) |
| `ghcr.io/agentevals-dev/agentevals:0.15.1` | Python project; module/ecosystem identity not confirmed |
| `python:3.13-slim` (typesafe-jev-mcp) | base image — OS-level CVEs need a Debian ecosystem scan, out of scope for these queries |
| `docker.io/otel/opentelemetry-collector-contrib:0.161.0` (kagent namespace) | only `0.163.2` was queried (clean for both `go.opentelemetry.io/collector` and the contrib module); `0.161.0` itself not queried |
| `ghcr.io/kagent-dev/kagent/tools:0.3.1` | Go query for `github.com/kagent-dev/kagent@0.3.1` returned `{}` — no coverage rather than a clean bill |
| `127.0.0.1:5000/fortigate-mcp:dev` | internal build, mutable `dev` tag, no version to look up |
| containerd `2.2.7`, kernel `6.18.48-talos` | not queried (OSV query budget) |

## Method / provenance

- Every CVE and severity above comes from an OSV.dev `/v1/query` response fetched in this session (22 queries). Empty responses (`{}` / no `vulns` key) are reported as *no data returned*, not as *clean*, for images that are not confidently mapped to a package.
- Severity values were taken verbatim from OSV/GHSA `severity` fields; the OSV Go-language database publishes no severity for `k8s.io/kubernetes`, `external-secrets` and `dex` entries, so those are marked "not given by OSV" rather than guessed.
- Fixed versions are the `fixed` events in OSV `affected[].ranges` (or the patch list in the GHSA text where OSV lists multiple release lines).
- Inventory source: `kubectl`-equivalent read-only listing of node info plus `deployment`, `daemonset` and `statefulset` image specs in the 7 named namespaces. No secrets read, no cluster mutations performed.
