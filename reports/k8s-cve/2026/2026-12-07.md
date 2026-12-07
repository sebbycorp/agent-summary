# k8s-cve - 2026-12-07

**Verdict: ACTION NEEDED** — 2 CRITICAL findings (Argo CD v3.5.3, local-path-provisioner v0.0.31) plus a large cluster of HIGH CoreDNS advisories on the cluster's bundled v1.12.3.

- **Cluster:** omni-viper — Kubernetes **v1.36.4**, single control-plane node `talos-cyv-ekb`, OS **Talos v1.13.10**, kernel `6.18.48-talos`, runtime `containerd://2.2.7`
- **Checked:** 2026-12-07 (America/Toronto) by `k8s_cve_checker`, read-only
- **Source:** OSV.dev (`https://api.osv.dev/v1/query` + `/v1/vulns/<id>`). ~25 queries. Every row below comes from an OSV response in this session; nothing is inferred.

## Findings

| Component | Version | CVE / Advisory | Severity | Fixed version |
|---|---|---|---|---|
| Argo CD (`quay.io/argoproj/argocd`) | v3.5.3 | CVE-2026-145491, CVE-2026-77459 / GHSA-fmxq-cgp8-87wp, GO-2026-6784 — AppProject destination-namespace & resource restrictions bypassed by PreDelete/PostDelete hooks | **CRITICAL** | **3.5.4** |
| Argo CD (`quay.io/argoproj/argocd`) | v3.5.3 | CVE-2026-55797 / GHSA-j6cw-g6p4-7hch, GO-2026-6701 (+ CVE-2026-113708/9) — repo-server command injection via crafted SSH repo SOCKS5 proxy URL | **HIGH** | **3.5.4** |
| local-path-provisioner | v0.0.31 | GHSA-jr3w-9vfr-c746, GO-2026-4425 — path traversal via `parameters.pathPattern` | **CRITICAL** | **0.0.34** |
| local-path-provisioner | v0.0.31 | GHSA-7fxv-8wr2-mfc4, GO-2026-5218 — helper-pod template injection | **HIGH** | **0.0.36** |
| CoreDNS (`registry.k8s.io/coredns/coredns`) | v1.12.3 | CVE-2025-58063 / GHSA-93mf-426m-g6x9, GO-2025-3942 — DNS cache pinning via etcd lease ID confusion | HIGH | 1.12.4 |
| CoreDNS | v1.12.3 | CVE-2026-26017 / GHSA-c9v3-4pv7-87pr, GO-2026-4630 — ACL bypass | HIGH | 1.14.2 |
| CoreDNS | v1.12.3 | GHSA-h75p-j8xm-m278, GO-2026-4635 — loop-detection DoS | HIGH | 1.14.2 |
| CoreDNS | v1.12.3 | CVE-2026-32934 / GHSA-2wpx-qpw2-g5h5, GO-2026-4969 — DoQ worker pool does not bound stream backlog | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-32936 / GHSA-63cw-r7xf-jmwr, GO-2026-5164 — DoH GET oversized `dns=` CPU/memory amplification | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | GHSA-h8mm-c463-wjq3 — `transfer` stanza lexicographic compare (subzone ACL bypass) | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | GHSA-qhmp-q7xh-99rh — TSIG authentication bypass on DoT | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | GHSA-vp29-5652-4fw9 — TSIG authentication bypass on gRPC/QUIC | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-86003 / GHSA-9gm5-9rfh-m6vx, GO-2026-6506 — DoH/DoQ/gRPC bypass UPDATE rejection enforced on UDP/TCP | HIGH | 1.14.7 |
| CoreDNS | v1.12.3 | GHSA-mrg3-qvqr-jw29 — unauthenticated memory exhaustion in custom transports | HIGH | 1.14.7 |
| CoreDNS | v1.12.3 | CVE-2025-68151 / GHSA-527x-5wrf-22m2, GO-2026-4289 — gRPC/HTTPS/HTTP3 servers lack resource limits | MODERATE | 1.14.0 |
| CoreDNS | v1.12.3 | CVE-2026-62994 / GHSA-74w3-63xv-x9mv, GO-2026-6805 — `k8s_external` headless AXFR panics `transfer` plugin | LOW | 1.14.5 |
| Kubernetes (`k8s.io/kubernetes`) | v1.36.4 | CVE-2025-1767 / GHSA-3wgm-2gw2-vh5m, GO-2025-3521 — kube-controller-manager half-blind SSRF via in-tree Portworx StorageClass (`CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:N`) | MODERATE | none in OSV data |
| Kubernetes (`k8s.io/kubernetes`) | v1.36.4 | CVE-2024-7598 / GHSA-r56h-j38w-hrqq, GO-2025-3547 — kube-apiserver race condition (`CVSS:3.1/AV:A/AC:H/PR:N/UI:N/S:U/C:L/I:N/A:N`) | LOW | none in OSV data |

**No OSV hits returned** (queried at the deployed version): cert-manager v1.21.2, agentgateway v1.7.0 (OSS Go module and Chainguard ecosystem), containerd v2.2.7, opentelemetry-collector-contrib v0.163.2, cloudflared 2026.11.1, tailscale v1.102.4.

## Excluded as OSV matching artefacts (not real findings)

Both matched the deployed version only because OSV's matchable range carries `introduced: 0` with **no** `fixed` event, while the true affected set sits in a non-standard `custom_ranges` / free-text note. Verified by reading the raw advisory objects:

- **external-secrets v2.9.0** — GO-2026-5723 / CVE-2026-42875 / GHSA-wv26-88m5-6h59. Actual affected set is "before v2.4.0"; v2.9.0 is **not** affected.
- **dex v2.45.1** — GO-2024-2476. Actual affected set is "from v2.37.0 before v2.38.0"; v2.45.1 is **not** affected.

Informational only: an OSV Chainguard advisory for OSS `agentgateway` (CVE-2026-111943 / GO-2026-6809 / CGA-9h28-pm95-cv55, CGA-m9vc-m6qc-jfvh) is fixed in `1.6.0-r3`; this was returned by a probe at version 1.4.0, **not** the deployed version. The deployed `atenet-*` images pin `v1.7.0@sha256:60216aa…` (>1.6.0), so likely unaffected — but the image's apk release revision cannot be confirmed from the tag alone.

## Recommended actions

1. **Argo CD → v3.5.4+** (or the 3.5.x latest). Highest priority: the CRITICAL hook-bypass defeats AppProject namespace/resource restrictions, which is the main multi-tenancy control boundary; the repo-server SSH/SOCKS5 injection reaches a code-exec path. `argocd-server`, `argocd-repo-server`, `argocd-applicationset-controller`, `argocd-notifications-controller` all share this image.
2. **local-path-provisioner → v0.0.36+** — CRITICAL path traversal + helper-pod template injection; helper pods run with node access to host paths.
3. **CoreDNS → 1.14.7+** — 12 advisories. Relevance here is plugin/transport dependent: most require exposed DoH/DoQ/DoT/gRPC/TSIG/`etcd`/`transfer` paths, which a single-node cluster typically does not serve. Confirm which plugins are enabled in the `coredns` ConfigMap before treating all as reachable; the fix is still a straight version bump (`registry.k8s.io/coredns/coredns:v1.12.3` → ≥1.14.7).
4. **Kubernetes v1.36.4** — confirm against the upstream Kubernetes security-release page; OSV's `k8s.io/kubernetes` Go coverage is sparse (only 2 advisories returned for the whole product), so this is *not* evidence of a clean kube. CVE-2025-1767 requires the in-tree Portworx StorageClass — verify it is unused.
5. Also note hygiene, not CVE: `127.0.0.1:5000/fortigate-mcp:dev` is a mutable private tag, and `python:3.11/3.13-slim`, `registry:2` are unpinned/unpatched bases.

## Not checked (could not map to an OSV package)

Closed-source / no public module or distro mapping:

- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/*:2026.12.0` — `agentgateway-enterprise` (agentgateway-proxy, bedrock-proxy), `enterprise-agentgateway-controller`, `ext-auth-service`, `rate-limiter`, `waf-server`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/*:v1.1.0-alpha1-7354c972` — `ateapi`, `atecontroller`, `ate-idp-server`, `kubernetes-secrets`, `ateworker-gvisor`, `podcertcontroller`
- `us-docker.pkg.dev/solo-public/solo-enterprise/*` — `solo-enterprise-ui-frontend:0.5.18` / `:2026.11.2`, `solo-enterprise-ui-backend:0.5.18`, `solo-enterprise-autoauth:v0.2.2` / `v0.2.4`
- `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.11.2`
- `rustfs/rustfs:1.0.3@sha256:9ca9559…`, `ghcr.io/agentevals-dev/agentevals:0.15.1`, `127.0.0.1:5000/fortigate-mcp:dev`
- `ghcr.io/kagent-dev/kagent/tools:0.3.1` — queried `github.com/kagent-dev/kagent@0.3.1`, no hits, but the module path is unconfirmed, so treat as unverified rather than clean

Outside OSV coverage from this environment (purl/distro queries returned no data — the base-image and OS package layers are therefore unassessed):

- `public.ecr.aws/docker/library/redis:8.2.3-alpine`, `…/redis:8.6.8-alpine`, `nginx:1.27-alpine`, `registry:2`, `python:3.13-slim`, `python:3.11-slim`
- Talos v1.13.10 host OS, kernel `6.18.48-talos` (not in OSV Go ecosystems)

## Caveats

- Verified inventory came from the Kubernetes API tools only: `kubectl` is **not installed** in this sandbox, so early `kubectl`-based attempts returned empty output and were discarded rather than reported.
- Image digests were read from workload specs (`deployments`, `output=wide`); pods were listed for liveness but a pod listing is not a source of image versions.
- "No hits" from OSV means *no matching advisory found for that exact package/version string*, not "no vulnerabilities". It is weakest for `k8s.io/kubernetes` and for anything not built from a public Go module.
