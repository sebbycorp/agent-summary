# k8s-cve - 2026-11-28

**Verdict: ACTION NEEDED — Argo CD 3.5.3 (CRITICAL + HIGH), flannel 0.27.2 (HIGH RCE) and CoreDNS 1.12.3 (10 HIGH) all have published fixes; no critical fix exists for the platform's private Solo/substrate images, which could not be checked.**

- Cluster: `omni-viper` (single control-plane node `talos-cyv-ekb`)
- Kubernetes server: **v1.36.4** — Talos Linux **v1.13.10**, kernel 6.18.48-talos, containerd **2.2.7**
- Namespaces inventoried: `kagent`, `ate-system`, `agentgateway-system`, `argocd`, `external-secrets`, `cert-manager`, `kube-system`
- Source of truth: OSV.dev `/v1/query` (25 queries used, 24 returned data; the one by-id lookup for GHSA-wv26-88m5-6h59 failed with wget exit 1 and was not retried). Every CVE below comes from an OSV response collected today; nothing was inferred from memory.
- Read-only check: no cluster mutation, no Secret data read.

## Findings (action needed)

| Component | Version | CVE / Advisory | Severity | Fixed version |
|---|---|---|---|---|
| Argo CD (`quay.io/argoproj/argocd` — application-controller, repo-server, server, applicationset-controller, notifications-controller) | v3.5.3 | CVE-2026-77459 / GHSA-fmxq-cgp8-87wp / GO-2026-6784 — AppProject destination-namespace & resource restrictions bypassed by PreDelete/PostDelete hooks | **CRITICAL** | 3.5.4 (also 3.3.15, 3.4.10, 3.6.0-rc2) |
| Argo CD (repo-server) | v3.5.3 | CVE-2026-55797 / GHSA-j6cw-g6p4-7hch / GO-2026-6701 — repo-server command injection via crafted SSH repo SOCKS5 proxy URL | **HIGH** | 3.5.4 (also 3.3.15, 3.4.10, 3.6.0-rc2) |
| flannel (`ghcr.io/siderolabs/flannel`, kube-system DaemonSet) | v0.27.2 | CVE-2026-32241 / GHSA-vchx-5pr6-ffx2 / GO-2026-4894 — cross-node RCE via extension-backend BackendData injection | **HIGH** | 0.28.2 |
| CoreDNS (`registry.k8s.io/coredns/coredns`, kube-system) | v1.12.3 | CVE-2025-58063 / GHSA-93mf-426m-g6x9 / GO-2025-3942 — DNS cache pinning via etcd lease-ID confusion | HIGH | 1.12.4 |
| CoreDNS | v1.12.3 | CVE-2026-26017 / GHSA-c9v3-4pv7-87pr / GO-2026-4630 — ACL bypass | HIGH | 1.14.2 |
| CoreDNS | v1.12.3 | CVE-2026-26018 / GHSA-h75p-j8xm-m278 / GO-2026-4635 — loop-detection DoS | HIGH | 1.14.2 |
| CoreDNS | v1.12.3 | CVE-2025-68151 / GHSA-527x-5wrf-22m2 / GO-2026-4289 — gRPC/HTTPS/HTTP3 servers lack resource limits (DoS) | MODERATE | 1.14.0 |
| CoreDNS | v1.12.3 | CVE-2026-32934 / GHSA-2wpx-qpw2-g5h5 / GO-2026-4969 — DoQ worker pool does not bound stream backlog | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-32936 / GHSA-63cw-r7xf-jmwr / GO-2026-5164 — DoH GET oversized `dns=` param CPU/memory amplification | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-33489 / GHSA-h8mm-c463-wjq3 / GO-2026-5417 — `transfer` stanza lexicographic compare (subzone ACL bypass) | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-33190 / GHSA-qhmp-q7xh-99rh / GO-2026-5583 — TSIG auth bypass on DoT/DoH/DoH3/DoQ/gRPC | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-35579 / GHSA-vp29-5652-4fw9 / GO-2026-5667 — TSIG auth bypass on gRPC and QUIC | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-82399 / GHSA-mrg3-qvqr-jw29 / GO-2026-6507 — unauthenticated memory exhaustion in custom transports | HIGH | 1.14.7 |
| CoreDNS | v1.12.3 | CVE-2026-86003 / GHSA-9gm5-9rfh-m6vx / GO-2026-6506 — DoH/DoQ/gRPC bypass UPDATE rejection enforced on UDP/TCP | HIGH | 1.14.7 |
| CoreDNS | v1.12.3 | CVE-2026-62994 / GHSA-74w3-63xv-x9mv / GO-2026-6805 — `k8s_external` headless AXFR panic (`transfer` plugin) | LOW | 1.14.5 |

**CoreDNS note:** all 12 advisories are closed by moving to **≥ 1.14.7**. Most of the HIGH items are on the DoQ/DoH/DoT/gRPC/TSIG/AXFR paths that a cluster-local `kube-dns` service does not normally expose, so practical risk is lower than the CVSS labels suggest — but it is a one-line image bump in a Talos CNI/CoreDNS manifest, so patch it.

**Argo CD note:** both advisories come from the same OSV response for Go module `github.com/argoproj/argo-cd/v3 @ 3.5.3`; upgrade the shared `argocd` image to v3.5.4 (single bump covers all five Argo workloads). The repo-server command-injection is the one to prioritise — repo-server is reachable from Git data.

## Review / low priority

| Component | Version | CVE / Advisory | Severity | Fixed version |
|---|---|---|---|---|
| Talos Linux (node OS) | v1.13.10 | CVE-2026-77564 / GHSA-7cxh-94cf-mfp6 — support bundle does not redact registry credentials | LOW | 1.14.0 (OSV lists dev commit `1.14.0-alpha.0.0.20260513110206-76080416beee`) |
| Kubernetes — control plane images (kube-apiserver / controller-manager / scheduler) | v1.36.4 | GO-2025-3521 / CVE-2025-1767 / GHSA-3wgm-2gw2-vh5m — GitRepo volume inadvertent local repository access | not stated in OSV | none given (open-ended `introduced:"0"` range) |
| Kubernetes — kube-apiserver | v1.36.4 | GO-2025-3547 / CVE-2024-7598 / GHSA-r56h-j38w-hrqq — kube-apiserver race condition | not stated in OSV | none given (`introduced:"1.3.0"`, no `fixed` event) |
| kube-proxy image (`registry.k8s.io/kube-proxy`) | v1.34.11 | same two records as above (identical OSV response to the 1.36.4 query) | not stated in OSV | none given |
| dex (`ghcr.io/dexidp/dex`, argocd-dex-server) | v2.45.1 | GO-2024-2476 / CVE-2024-23656 / GHSA-gr79-9v6v-gc9r — TLS config discarded, serves TLS 1.0/1.1 + weak ciphers | not stated in OSV | 2.38.0 |
| External Secrets Operator (`ghcr.io/external-secrets/external-secrets`) | v2.9.0 | GO-2026-5723 / CVE-2026-42875 / GHSA-wv26-88m5-6h59 — namespace-isolation bypass in CAProvider ConfigMap resolution for SecretStore | not stated in OSV | 2.4.0 |

**Two of these are almost certainly scan noise, and I am flagging them rather than asserting them:**

- **dex / external-secrets — probable false positives.** OSV returned a hit only because the underlying Go records carry an open-ended `introduced:"0"` range while the real fixed bound sits *below* what we run (dex: affected `2.37.0 → 2.38.0`, we run 2.45.1; ESO: `fixed 2.4.0`, we run 2.9.0). The GO-2026-5723 record is marked `review_status: UNREVIEWED` and carries OSV's own "versions could not be automatically mapped" caveat. Treat as no-action, but re-check when bumping.
- **The two Kubernetes records** list no `fixed` event and no severity field in OSV, so I cannot give a remediation version. They are the only OSV entries for `k8s.io/kubernetes @ 1.36.4` — i.e. nothing newer is published against 1.36.x.
- **Version skew worth fixing regardless:** the kube-proxy image is **v1.34.11** while the apiserver reports **v1.36.4**. That is two minor versions of drift on the CNI/kube-proxy edge.

## Checked, nothing reported by OSV (clean)

| Component | Version | Result |
|---|---|---|
| cert-manager controller / cainjector / webhook (`quay.io/jetstack/*`) | v1.21.2 | OSV returned `{}` — no vulnerabilities for `github.com/cert-manager/cert-manager @ 1.21.2` |
| containerd (node runtime) | 2.2.7 | OSV returned `{}` for `github.com/containerd/containerd` |
| opentelemetry-collector (`docker.io/otel/opentelemetry-collector-contrib`) | 0.163.2 and 0.161.0 | OSV returned `{}` for both `github.com/open-telemetry/opentelemetry-collector-contrib` and core `go.opentelemetry.io/collector` — OSV has no Go entries at these versions (per-receiver modules are a blind spot) |
| agentgateway (`cr.agentgateway.dev/agentgateway`, atenet-router / atenet-egress) | v1.7.0 | OSV returned `{}` for `agentgateway` on crates.io **and** `github.com/agentgateway/agentgateway` on Go — upstream has no OSV entries at all, so treat as "no data", not "no CVEs" |

Parser sanity check: a deliberately vulnerable control query (`cert-manager @ 1.11.0`) returned the expected CVE-2024-12401 / GHSA-r4pg-vg54-wxx4, and the empty-ecosystem control (`Kubernetes` ecosystem @ 1.30.0) also returned `{}`, confirming the `{}` results above mean "no data" and not a broken parser.

## Not checked (could not map to an OSV package — no CVE claim either way)

| Image / component | Version | Why not checked |
|---|---|---|
| `substrate-enterprise/ateapi`, `atecontroller`, `ate-idp-server`, `atelet`, `kubernetes-secrets` | v1.1.0-alpha1-7354c972 | Private Solo substrate/ate images; no public Go module path or published OSV entry. Closest public analogue (`gvisor.dev/gvisor`) returned no data. |
| `substrate-enterprise/ateworker-gvisor` | v1.1.0-alpha1-7354c972 | Same; gVisor worker image, no OSV coverage for the runsc build shipped here. |
| `kagent-enterprise/kagent-enterprise-controller` | 2026.11.2 | Private enterprise image; `github.com/kagent-dev/kagent @ 0.3.1` (the OSS module) returned `{}` and the enterprise build/version does not map to a module version. |
| `solo-enterprise/solo-enterprise-ui-frontend`, `-ui-backend`, `-autoauth`, `solo-enterprise-ui-frontend` | 2026.11.2, 0.5.18, v0.2.2, v0.2.4 | Private Solo enterprise images; no public module/OSV mapping. |
| `enterprise-agentgateway/agentgateway-enterprise`, `enterprise-agentgateway-controller`, `ext-auth-service`, `rate-limiter`, `waf-server`, `redis` | 2026.11.1-patch.0 (+ redis 8.6.8-alpine) | Private enterprise agentgateway builds; upstream `agentgateway` itself has no OSV entries, so these inherit that gap. |
| `ghcr.io/kagent-dev/kagent/tools` | 0.3.1 | OSS module queried, OSV has no entries — no data to report. |
| `ghcr.io/agentevals-dev/agentevals` | 0.15.1 | Python package; no PyPI query in this run's budget. |
| nginx (kagent-ui-tls) | 1.27-alpine | Go-ecosystem query returned no data; nginx CVEs live under the CPE/Debian/Alpine ecosystems, out of this run's budget. |
| redis (argocd-redis, ext-cache) | 8.2.3-alpine, 8.6.8-alpine | Go-ecosystem query returned no data; needs the CPE/Debian/Alpine ecosystem (out of budget). |
| `clickhouse/clickhouse-server` | 26.8.36-alpine | C++ server; no OSV Go/crates mapping attempted. |
| `pgvector/pgvector` (postgres-0) | pg16 | No OSV mapping for this PostgreSQL distribution tag. |
| `rustfs/rustfs` | 1.0.3 | crates.io query returned no data for this version. |
| `fortigate-mcp` (`127.0.0.1:5000/fortigate-mcp`), `typesafe-jev-mcp` (python:3.13-slim) | dev / 3.13-slim | Local/unpinned `:dev` tag and a base Python image — no version to resolve. |
| `tailscale` homelab-router, `local-path-provisioner`, `podcertificate-controller`, `registry`, `lab-jump`/`lab-netprobe`/`edu210-jump` | various | Outside the six requested namespaces and the priority list; not queried. |
| Talos node OS package set (excluding `github.com/siderolabs/talos` Go module) | v1.13.10 | OSV covers the Talos Go module only, not the full Talos rootfs SBOM; needs Talos's own SBOM/advisory feed. |

## Suggested next actions (in priority order)

1. Bump `quay.io/argoproj/argocd` **v3.5.3 → v3.5.4** (CRITICAL CVE-2026-77459, HIGH CVE-2026-55797).
2. Bump `ghcr.io/siderolabs/flannel` **v0.27.2 → ≥0.28.2** (HIGH cross-node RCE).
3. Bump CoreDNS **v1.12.3 → ≥1.14.7** (12 advisories, 10 HIGH).
4. Investigate the **kube-proxy v1.34.11 vs apiserver v1.36.4** skew.
5. Plan Talos **v1.13.10 → v1.14.x** for CVE-2026-77564 (LOW, support-bundle credential redaction).
6. Ask the platform vendors (Solo.io substrate/agentgateway/kagent-enterprise) for their SBOM / advisory feed — a large share of this cluster's attack surface sits in private images that OSV cannot see.
7. Re-run this check with the remaining image families (redis, nginx, clickhouse, pgvector, rustfs, agentevals) under the broader ecosystems they need.

---
*Generated 2026-11-28 (America/Toronto) by the read-only `k8s_cve_checker` agent for cluster `omni-viper`. 25/25 OSV.dev queries used (24 returned data; 1 by-id lookup failed and was not retried). No CVE in this report was written from memory.*
