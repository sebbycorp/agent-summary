# k8s-cve - 2026-12-09

**Verdict: ACTION NEEDED** — 1 CRITICAL + multiple HIGH findings (Argo CD, local-path-provisioner, containerd, CoreDNS, flannel) with patches available; upgrade before the next window.

- Cluster: `omni-viper` — Kubernetes **v1.36.4**, single control-plane node `talos-cyv-ekb`, **Talos v1.13.10**, kernel `6.18.48-talos`, **containerd 2.2.7**
- Namespaces inventoried: `kagent`, `ate-system`, `agentgateway-system`, `argocd`, `external-secrets`, `cert-manager`, `kube-system` (plus incidental namespaces seen in the same pod sweep)
- Data source: https://api.osv.dev/v1/query (reachable, 26 requests issued — 24 distinct package/version queries; 2 were re-parses of identical responses)
- Every CVE/advisory ID below was copied from an OSV response in this session. No fixed version is shown where OSV gave none.

## Findings

| Component | Version | CVE / advisory | Severity | Fixed version |
|---|---|---|---|---|
| Argo CD (`quay.io/argoproj/argocd:v3.5.3`) | 3.5.3 | CVE-2026-145491, CVE-2026-77459 / GHSA-fmxq-cgp8-87wp, GO-2026-6784 (AppProject destination-namespace & resource restriction bypass) | **CRITICAL** | 3.5.4 (also 3.3.15 / 3.4.10 / 3.6.0-rc2) |
| Argo CD (`argocd:v3.5.3` — repo-server) | 3.5.3 | CVE-2026-55797 (+CVE-2026-113708, CVE-2026-113709) / GHSA-j6cw-g6p4-7hch, GO-2026-6701 (repo-server command injection via crafted SSH repo SOCKS5 proxy URL) | HIGH | 3.5.4 (also 3.3.15 / 3.4.10) |
| local-path-provisioner (`rancher/local-path-provisioner:v0.0.31`) | 0.0.31 | CVE-2025-62878 / GHSA-jr3w-9vfr-c746, GO-2026-4425 (path traversal via `parameters.pathPattern`) | **CRITICAL** | 0.0.34 |
| local-path-provisioner | 0.0.31 | CVE-2026-44543 / GHSA-7fxv-8wr2-mfc4, GO-2026-5218 (helper-pod template injection) | HIGH | 0.0.36 |
| containerd (`containerd://2.2.7`, Talos) | 2.2.7 | CVE-2026-95839 / GHSA-vwhp-8p66-mq4f, GO-2026-7007 (daemon crash via malformed digest in subject-annotated image) | HIGH | 2.2.10 |
| containerd | 2.2.7 | CVE-2026-53495 / GHSA-7jxh-36q5-gcqv, GO-2026-6444 (CRI ExecSync goroutine leak → node DoS) | MODERATE | 2.2.8 |
| containerd | 2.2.7 | CVE-2026-53493 / GHSA-pg57-6jwg-q645, GO-2026-6597 (image-pull DoS via crafted OCI index graph) | MODERATE | 2.2.9 |
| containerd | 2.2.7 | CVE-2026-95838 / GHSA-rp3h-j77f-q9p4*, GO-2026-6796 (unpack DoS via repeated opaque whiteouts) | MODERATE | 2.2.8 |
| CoreDNS (`registry.k8s.io/coredns/coredns:v1.12.3`) | 1.12.3 | CVE-2025-58063 / GHSA-93mf-426m-g6x9, GO-2025-3942 (DNS cache pinning via etcd lease ID confusion) | HIGH | **1.12.4** (lowest available patch) |
| CoreDNS | 1.12.3 | CVE-2026-26017, CVE-2026-26018 / GHSA-c9v3-4pv7-87pr, GHSA-h75p-j8xm-m278, GO-2026-4630, GO-2026-4635 (ACL bypass; loop-detection DoS) | HIGH | 1.14.2 |
| CoreDNS | 1.12.3 | CVE-2026-32934, CVE-2026-32936, CVE-2026-33190, CVE-2026-33489, CVE-2026-35579 / GHSA-2wpx-qpw2-g5h5, GHSA-63cw-r7xf-jmwr, GHSA-qhmp-q7xh-99rh, GHSA-h8mm-c463-wjq3, GHSA-vp29-5652-4fw9 (+GO-2026-4969/-5164/-5583/-5417/-5667) (DoQ backlog DoS; DoH param amplification; TSIG auth bypass on DoT/DoH/DoH3/DoQ/gRPC and on gRPC/QUIC; transfer-stanza lexicographic compare subzone ACL bypass) | HIGH (all) | 1.14.3 |
| CoreDNS | 1.12.3 | CVE-2026-82399, CVE-2026-86003 / GHSA-mrg3-qvqr-jw29, GHSA-9gm5-9rfh-m6vx, GO-2026-6506, GO-2026-6507 (unauth memory exhaustion in custom transports; DoH/DoQ/gRPC bypass UPDATE rejection) | HIGH | 1.14.7 |
| CoreDNS | 1.12.3 | CVE-2025-68151 / GHSA-527x-5wrf-22m2, GO-2026-4289 (gRPC/HTTPS/HTTP3 servers lack resource limits → DoS) | MODERATE | 1.14.0 |
| CoreDNS | 1.12.3 | CVE-2026-62994 / GHSA-74w3-63xv-x9mv, GO-2026-6805 (`k8s_external` headless AXFR panics `transfer` plugin) | LOW | 1.14.5 |
| flannel (`ghcr.io/siderolabs/flannel:v0.27.2`) | 0.27.2 | CVE-2026-32241 / GHSA-vchx-5pr6-ffx2, GO-2026-4894 (cross-node RCE via extension backend BackendData) | HIGH | 0.28.2 |
| Kubernetes (node/control plane, `k8s.io/kubernetes`) | 1.36.4 | CVE-2025-1767 / GO-2025-3521 (GitRepo volume inadvertent local repository access) | not stated in OSV | none given (OSV range `introduced: 0`, no `fixed`) |
| Kubernetes | 1.36.4 | CVE-2024-7598 / GO-2025-3547 (kube-apiserver race condition) | not stated in OSV | none given (OSV range `introduced: 1.3.0`, no `fixed`) |
| kube-proxy (`registry.k8s.io/kube-proxy:v1.34.11`) | 1.34.11 | same two records as above (queried as `k8s.io/kubernetes@1.34.11`; `k8s.io/kube-proxy` module itself returned 0) | not stated in OSV | none given |
| Talos (`github.com/siderolabs/talos`) | 1.13.10 | CVE-2026-77564 / GHSA-7cxh-94cf-mfp6 (support bundle does not redact registry credentials) | LOW | 1.14.0-alpha.0.0.20260513110206-76080416beee |
| External Secrets (`ghcr.io/external-secrets/external-secrets:v2.9.0`) | 2.9.0 | CVE-2026-42875 / GO-2026-5723 (namespace isolation bypass in CAProvider ConfigMap resolution for SecretStore) | not stated in OSV | **2.4.0 per OSV — below the installed 2.9.0: record looks mis-modelled, verify upstream before acting** |
| Dex (`ghcr.io/dexidp/dex:v2.45.1`) | 2.45.1 | CVE-2024-23656 / GO-2024-2476 (discards TLS config; serves TLS 1.0/1.1 + weak ciphers) | not stated in OSV | 2.38.0 — **stale record**: OSV range is `introduced 2.37.0 → fixed 2.38.0`, so 2.45.1 is out of range; treat as not applicable |

\* advisory id GHSA-rp3h-j77f-q9p4 as returned verbatim by OSV for CVE-2026-95838.

## Verified clean (0 OSV records for the queried version)

| Component | Version | Ecosystem / package queried |
|---|---|---|
| cert-manager controller / cainjector / webhook | v1.21.2 | Go, `github.com/cert-manager/cert-manager` |
| agentgateway OSS (`cr.agentgateway.dev/agentgateway:v1.7.0`, atenet-router / atenet-egress) | 1.7.0 | Go, `github.com/agentgateway/agentgateway` |
| kagent tools (`ghcr.io/kagent-dev/kagent/tools:0.3.1`) | 0.3.1 | Go, `github.com/kagent-dev/kagent` |
| OpenTelemetry Collector contrib (agentgateway-system ×2, ate-system) | 0.163.2 / 0.161.0 | Go, `.../opentelemetry-collector-contrib` |
| OpenTelemetry Collector core | 0.163.2 | Go, `go.opentelemetry.io/collector` |
| Tailscale (`ghcr.io/tailscale/tailscale:v1.102.4`) | 1.102.4 | Go, `tailscale.com` |
| rustfs (`rustfs/rustfs:1.0.3`) | 1.0.3 | crates.io, `rustfs` |

## Not checked (could not map to an OSV package, or budget-prioritised out)

**Closed-source Solo.io / enterprise images — no public Go module to query:**
- `enterprise-agentgateway/agentgateway-enterprise:2026.12.0` (agentgateway-proxy, bedrock-proxy)
- `enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0`
- `enterprise-agentgateway/ext-auth-service:2026.12.0`, `rate-limiter:2026.12.0`, `waf-server:2026.12.0`
- `enterprise-agentgateway/redis:8.6.8-alpine` (Redis **server**; the OSV `redis` package I probed is the Python client — unrelated)
- `solo-enterprise/solo-enterprise-ui-frontend:0.5.18`, `solo-enterprise-ui-backend:0.5.18`, `solo-enterprise-ui-frontend:2026.11.2`
- `solo-enterprise/solo-enterprise-autoauth:v0.2.2`, `:v0.2.4`
- `kagent-enterprise/kagent-enterprise-controller:2026.11.2`
- Substrate/ate `v1.1.0-alpha1-7354c972`: `ateapi`, `atecontroller`, `ate-idp-server`, `atelet`, `kubernetes-secrets` (k8s-credential-provider), `podcertcontroller`
- `substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972` — image and the bundled gVisor sandbox runtime both unchecked

**Base images / datastores — need a distro- or product-specific scanner, not the Go/PyPI module databases:**
- `python:3.13-slim` (advent-of-cve-mcp, typesafe-jev-mcp), `python:3.11-slim` (agent-desk)
- `nginx:1.27-alpine` (kagent-ui-tls), `registry:2` (unpinned tag), `public.ecr.aws/docker/library/redis:8.2.3-alpine` (argocd-redis)
- `clickhouse/clickhouse-server:26.3.62.3-alpine`, `clickhouse/clickhouse-server:26.8.36-alpine`
- `pgvector/pgvector:pg16`

**Other workload images left out to stay inside the query budget:**
- `cloudflare/cloudflared:2026.11.1` (cloudflared-kagent)
- `ghcr.io/agentevals-dev/agentevals:0.15.1` (kagent-agentevals)
- `127.0.0.1:5000/fortigate-mcp:dev` (locally built, untagged/untraceable)

**Also out of scope:** Talos OS package/BRS CVEs beyond the `talos` Go module, and the `6.18.48-talos` kernel (no OSV OS-kernel coverage from this endpoint).

## Recommended actions (highest first)

1. **Argo CD → v3.5.4** (CRITICAL AppProject restriction bypass + HIGH repo-server command injection, both pre-existing in the deployed v3.5.3).
2. **local-path-provisioner → ≥ v0.0.36** (CRITICAL path traversal, HIGH helper-pod template injection).
3. **containerd → ≥ 2.2.10 via a Talos patch release** (HIGH daemon-crash CVE-2026-95839 plus three MODERATE DoS fixes at 2.2.8/2.2.9/2.2.10).
4. **CoreDNS → ≥ 1.14.7** (12 advisories at 1.12.3; 9 HIGH). Minimum stopgap if a jump to 1.14.x is not possible: 1.12.4 clears only CVE-2025-58063.
5. **flannel → v0.28.2** (HIGH cross-node RCE CVE-2026-32241).
6. Confirm the Kubernetes `k8s.io/kubernetes` GO records (CVE-2025-1767, CVE-2024-7598) against the upstream Kubernetes security-disclosure pages: OSV publishes them with no `fixed` version while still flagging 1.36.4, so the record may be over-broad.
7. Re-validate the **external-secrets v2.9.0** hit (OSV says fixed in 2.4.0, which is older than what is running — likely a data-quality artefact, not a real regression).
8. Note the **version skew**: `kube-proxy` image is `v1.34.11` while the control plane/kubelet is `v1.36.4`; align it during the next maintenance pass.
9. Schedule an image-based scanner (or `grype`-class tooling) for the ~20 images above that cannot be resolved to an OSV package — most of the cluster's actual attack surface (Solo enterprise, Substrate/ate, nginx, python, clickhouse, postgres/pgvector) is currently unmeasured here.
