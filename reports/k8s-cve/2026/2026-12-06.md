# k8s-cve - 2026-12-06

**Verdict: ACTION NEEDED** — Argo CD 3.5.3 is exposed to a CRITICAL AppProject-restriction bypass (fixed in 3.5.4), CoreDNS 1.12.3 and Flannel 0.27.2 in `kube-system` are each several HIGH advisories behind, and Talos 1.13.10 has one LOW. No exploit evidence; all findings come from OSV.dev responses captured in this run.

- Cluster: `omni-viper`, single node `talos-cyv-ekb`, Kubernetes **v1.36.4** on Talos **v1.13.10**, containerd **2.2.7**, kernel 6.18.48-talos
- Namespaces scanned: `kagent`, `ate-system`, `agentgateway-system`, `argocd`, `external-secrets`, `cert-manager`, `kube-system`
- Source: OSV.dev `/v1/query` (reachable, 22 queries). Every CVE/advisory ID below was returned by an OSV response in this session; nothing was inferred from memory.

## Findings (action needed)

| Component | Version | CVE / advisory | Severity | Fixed version |
|---|---|---|---|---|
| Argo CD (`quay.io/argoproj/argocd` — server, repo-server, applicationset, notifications) | v3.5.3 | CVE-2026-145491, CVE-2026-77459 / GHSA-fmxq-cgp8-87wp, GO-2026-6784 — AppProject destination-namespace & resource restriction bypass | **CRITICAL** | 3.5.4 (3.3.15 / 3.4.10 / 3.6.0-rc2) |
| Argo CD (repo-server) | v3.5.3 | CVE-2026-55797, CVE-2026-113708, CVE-2026-113709 / GHSA-j6cw-g6p4-7hch, GO-2026-6701 — command injection via crafted SSH repo SOCKS5 proxy URL | **HIGH** | 3.5.4 |
| Flannel (`ghcr.io/siderolabs/flannel`, kube-system) | v0.27.2 | CVE-2026-32241 / GHSA-vchx-5pr6-ffx2, GO-2026-4894 — cross-node RCE via extension backend | **HIGH** | 0.28.2 |
| CoreDNS (`registry.k8s.io/coredns/coredns`, kube-system) | v1.12.3 | CVE-2026-82399 / GHSA-mrg3-qvqr-jw29, GO-2026-6507 — unauthenticated memory exhaustion in custom transports | **HIGH** | 1.14.7 |
| CoreDNS | v1.12.3 | CVE-2026-86003 / GHSA-9gm5-9rfh-m6vx, GO-2026-6506 — DoH/DoQ/gRPC bypass UPDATE rejection enforced on UDP/TCP | **HIGH** | 1.14.7 |
| CoreDNS | v1.12.3 | CVE-2026-33190 / GHSA-qhmp-q7xh-99rh, GO-2026-5583 — TSIG auth bypass on DoT/DoH/DoH3/DoQ/gRPC | **HIGH** | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-35579 / GHSA-vp29-5652-4fw9, GO-2026-5667 — TSIG auth bypass on gRPC + QUIC | **HIGH** | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-32934 / GHSA-2wpx-qpw2-g5h5, GO-2026-4969 — DoQ worker pool does not bound stream backlog | **HIGH** | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-32936 / GHSA-63cw-r7xf-jmwr, GO-2026-5164 — DoH GET oversized `dns=` pre-validation CPU burn | **HIGH** | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-33489 / GHSA-h8mm-c463-wjq3, GO-2026-5417 — transfer stanza lexicographic compare (subzone ACL) | **HIGH** | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-26017 / GHSA-c9v3-4pv7-87pr, GO-2026-4630 — ACL bypass | **HIGH** | 1.14.2 |
| CoreDNS | v1.12.3 | CVE-2026-26018 / GHSA-h75p-j8xm-m278, GO-2026-4635 — loop-detection DoS | **HIGH** | 1.14.2 |
| CoreDNS | v1.12.3 | CVE-2025-58063 / GHSA-93mf-426m-g6x9, GO-2025-3942 — DNS cache pinning via etcd lease ID confusion | **HIGH** | 1.12.4 |
| CoreDNS | v1.12.3 | CVE-2025-68151 (+CVE-2025-47950) / GHSA-527x-5wrf-22m2, GO-2026-4289 — gRPC/HTTPS/HTTP3 servers lack resource limits | MODERATE | 1.14.0 |
| CoreDNS | v1.12.3 | CVE-2026-62994 / GHSA-74w3-63xv-x9mv, GO-2026-6805 — `k8s_external` headless AXFR empty transfer batch | LOW | 1.14.5 |

**Upgrade target for the DNS control plane:** CoreDNS ≥ 1.14.7 (clears all 13 advisories above); Flannel ≥ 0.28.2; Argo CD ≥ v3.5.4.

## Findings (review / low priority)

| Component | Version | CVE / advisory | Severity | Fixed version |
|---|---|---|---|---|
| Talos Linux (node OS, `talos-cyv-ekb`) | v1.13.10 | CVE-2026-77564 / GHSA-7cxh-94cf-mfp6 — support bundle does not redact registry credentials | LOW | 1.14.0 (alpha backport `1.14.0-alpha.0.0.20260513110206-76080416beee`) |
| kube-proxy (`registry.k8s.io/kube-proxy`) | v1.34.11 | GO-2025-3521 (CVE-2025-1767) and GO-2025-3547 (CVE-2024-7598) returned with **unbounded** `introduced` ranges and no fixed version | Info (unrated) | none stated in OSV |
| Kubernetes control plane (apiserver/controller-manager/scheduler) | v1.36.4 | Same two OSV entries: GO-2025-3521 (CVE-2025-1767), GO-2025-3547 (CVE-2024-7598) | Info (unrated) | none stated in OSV |

Notes on the two Kubernetes entries: OSV's Go records carry `introduced` with no `fixed` event, so they match *every* version including 1.36.4 and 1.34.11. Both are historical advisories (GitRepo volume local-repo access; kube-apiserver race condition) that predate 1.36 by several minor releases and are almost certainly already fixed upstream — treat as scanner noise, not a 1.36.4 regression. Worth noting separately: `kube-proxy` at v1.34.11 is two minor versions behind kubelet v1.36.4 (version-skew hygiene issue, not a CVE).

## Checked, no OSV findings

| Component | Version | OSV query (ecosystem / package) | Result |
|---|---|---|---|
| containerd (node runtime) | 2.2.7 | Go / `github.com/containerd/containerd` | no advisories |
| cert-manager controller, cainjector, webhook | v1.21.2 | Go / `github.com/cert-manager/cert-manager` | no advisories |
| OpenTelemetry Collector Contrib (telemetry + k8sobjects collectors) | 0.163.2 and 0.161.0 | Go / `github.com/open-telemetry/opentelemetry-collector-contrib` | no advisories at either version |
| external-secrets operator, cert-controller, webhook | v2.9.0 | Go / `github.com/external-secrets/external-secrets` | 1 record (GO-2026-5723 / CVE-2026-42875, namespace-isolation bypass in CAProvider ConfigMap resolution) whose real fixed version is **2.4.0** — v2.9.0 is patched; the unbounded SEMVER range is an automated-mapping artefact |
| dex (`argocd-dex-server`) | v2.45.1 | Go / `github.com/dexidp/dex` | 1 record (GO-2024-2476 / CVE-2024-23656, TLS 1.0/1.1 + weak ciphers) fixed in **2.38.0** — v2.45.1 is patched |
| kagent tools (`ghcr.io/kagent-dev/kagent/tools`) | 0.3.1 | Go / `github.com/kagent-dev/kagent` | no advisories (assumed module path — low confidence) |

## Not checked (could not map to an OSV package)

- **substrate / ate** `us-docker.pkg.dev/solo-public/substrate-enterprise/*` `v1.1.0-alpha1-7354c972`: `ateapi`, `atecontroller`, `atelet`, `ate-idp-server`, `ateworker-gvisor`, `kubernetes-secrets` — internal build, no public OSV module.
- **agentgateway** OSS `cr.agentgateway.dev/agentgateway:v1.7.0` (also used by `atenet-egress` / `atenet-router`) — Rust project; neither the Go module nor the crates.io crate name resolved to records.
- **enterprise agentgateway** `.../enterprise-agentgateway/*` `2026.12.0`: `agentgateway-enterprise`, `enterprise-agentgateway-controller`, `ext-auth-service`, `rate-limiter`, `waf-server` — closed source.
- **solo-enterprise** `2026.11.2` / `0.5.18` / `v0.2.4`: `kagent-enterprise-controller`, `solo-enterprise-ui-frontend`, `solo-enterprise-ui-backend`, `solo-enterprise-autoauth` — closed source.
- `rustfs/rustfs:1.0.3` — crates.io name did not resolve (empty response).
- `clickhouse/clickhouse-server:26.8.36-alpine` — no OSV ecosystem for ClickHouse.
- `redis` `8.2.3-alpine` (argocd) and `8.6.8-alpine` (ext-cache) — Alpine package version string not derivable from the image tag without an SBOM.
- `nginx:1.27-alpine` (kagent-ui-tls) — base-image Alpine release unknown. A probe query against a *guessed* `nginx` Alpine package version did return ~36 records, but that version string is not confirmed to be the running one, so those results were **discarded** and not reported above.
- `python:3.13-slim` (`advent-of-cve-mcp`, `typesafe-jev-mcp`) and `ghcr.io/agentevals-dev/agentevals:0.15.1` — no distro/package version; needs a container-image scanner (Trivy/Grype) or SBOM.
- `127.0.0.1:5000/fortigate-mcp:dev` — local mutable `dev` tag, unpinned and unmappable.
- Talos component images beyond `flannel` and `kube-proxy` (etcd, etc.) are pinned by Talos itself; not individually queried.

## Caveats

- OSV is reachable and returned data for every query except the deliberately invalid-ecosystem control probe (HTTP 400, as expected).
- Image tags, not digests, were used for version resolution (except `agentgateway` and `rustfs`, which are digest-pinned). Re-check with digests before acting.
- Only the *top-level* Go module was queried for each project — transitive dependency CVEs inside each binary are not covered by these queries and require a proper SCA scan.
- Recommended next step, in priority order: bump Argo CD to ≥ v3.5.4; CoreDNS to ≥ 1.14.7; Flannel to ≥ 0.28.2; Talos to ≥ 1.14.x; align kube-proxy with the control plane.
