# k8s-cve - 2026-11-29

**Verdict: ACTION NEEDED** — Argo CD 3.5.3 is exposed to two Critical/High exploitable advisories (fixed in 3.5.4), the node container runtime (containerd 2.2.7), CoreDNS 1.12.3 and Flannel 0.27.2 are all several fixes behind, and Talos 1.13.10 has an unpatched credential-redaction advisory.

- **Cluster:** omni-viper (single node `talos-cyv-ekb`, Talos control-plane)
- **Kubernetes server:** v1.36.4 · **Talos:** v1.13.10 · **kernel:** 6.18.48-talos · **containerd:** 2.2.7
- **Date:** 2026-11-29 (America/Toronto) · **Source:** OSV.dev (`/v1/query`, `/v1/vulns`) — reachable, all rows below are direct OSV responses from this session
- **Scope checked:** Kubernetes version + the platform images in `kagent`, `ate-system`, `agentgateway-system`, `argocd`, `external-secrets`, `cert-manager`, `kube-system`

## Findings

| Component | Version | CVE / advisory | Severity (CVSS from OSV) | Fixed version |
|---|---|---|---|---|
| **Argo CD** (`quay.io/argoproj/argocd` — applicationset, notifications, repo-server, server, application-controller) | v3.5.3 | **CVE-2026-77459** · GHSA-fmxq-cgp8-87wp · GO-2026-6784 — AppProject destination-namespace / resource restrictions bypassed by PreDelete/PostDelete hooks | **Critical** — `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` | **3.5.4** (also 3.3.15 / 3.4.10) |
| **Argo CD** (repo-server) | v3.5.3 | **CVE-2026-55797** · GHSA-j6cw-g6p4-7hch · GO-2026-6701 — repo-server command injection via crafted SSH repo SOCKS5 proxy URL | **High** — `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` | **3.5.4** (also 3.3.15 / 3.4.10) |
| **containerd** (node runtime, shipped by Talos) | 2.2.7 | **CVE-2026-95839** · GHSA-vwhp-8p66-mq4f · GO-2026-7007 — image-triggered daemon crash via malformed digest in subject-annotated descriptor | **High** — `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/…/VA:H` | **2.2.10** |
| **containerd** | 2.2.7 | CVE-2026-53493 · GHSA-pg57-6jwg-q645 · GO-2026-6597 — image-pull DoS via crafted OCI index graph amplification | Medium — `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/…/VA:L` | 2.2.9 |
| **containerd** | 2.2.7 | CVE-2026-53495 · GHSA-7jxh-36q5-gcqv · GO-2026-6444 — CRI ExecSync goroutine leak → node-level DoS | Medium — `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/…/VA:H` | 2.2.8 |
| **containerd** | 2.2.7 | CVE-2026-95838 · GHSA-rp3h-jf77-q9p4 · GO-2026-6796 — unpack DoS via repeated opaque whiteouts | Low — `CVSS:4.0/AV:L/…/PR:N/UI:A/…/VA:L` | 2.2.8 |
| **kube-flannel** (`ghcr.io/siderolabs/flannel`) | v0.27.2 | **CVE-2026-32241** · GHSA-vchx-5pr6-ffx2 · GO-2026-4894 — cross-node RCE via extension-backend `BackendData` injection | **High** — `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` | **0.28.2** |
| **CoreDNS** (`registry.k8s.io/coredns/coredns`) | v1.12.3 | **CVE-2026-33190** · GHSA-qhmp-q7xh-99rh · GO-2026-5583 — TSIG auth bypass on DoT/DoH/DoH3/DoQ/gRPC | **High** — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` | **1.14.3** |
| **CoreDNS** | v1.12.3 | **CVE-2026-35579** · GHSA-vp29-5652-4fw9 · GO-2026-5667 — TSIG auth bypass on gRPC and QUIC transports | **High** — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` | **1.14.3** |
| **CoreDNS** | v1.12.3 | **CVE-2026-33489** · GHSA-h8mm-c463-wjq3 · GO-2026-5417 — `transfer` stanza lexicographic compare → subzone ACL bypass | **High** — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` | **1.14.3** |
| **CoreDNS** | v1.12.3 | **CVE-2026-26017** · GHSA-c9v3-4pv7-87pr · GO-2026-4630 — ACL bypass | **High** — `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` | **1.14.2** |
| **CoreDNS** | v1.12.3 | CVE-2026-86003 · GHSA-9gm5-9rfh-m6vx · GO-2026-6506 — DoH/DoQ/gRPC bypass UPDATE rejection enforced on UDP/TCP | High — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` | 1.14.7 |
| **CoreDNS** | v1.12.3 | CVE-2026-82399 · GHSA-mrg3-qvqr-jw29 · GO-2026-6507 — unauthenticated memory exhaustion in custom transports | High (DoS) — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` | 1.14.7 |
| **CoreDNS** | v1.12.3 | CVE-2025-68151 · GHSA-527x-5wrf-22m2 · GO-2026-4289 — gRPC/HTTPS/HTTP3 servers lack resource limits → DoS | High (DoS) — `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/…/VA:H` | 1.14.0 |
| **CoreDNS** | v1.12.3 | CVE-2026-26018 · GHSA-h75p-j8xm-m278 · GO-2026-4635 — loop-detection DoS | High (DoS) — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` | 1.14.2 |
| **CoreDNS** | v1.12.3 | CVE-2026-32934 · GHSA-2wpx-qpw2-g5h5 · GO-2026-4969 — DoQ worker pool does not bound stream backlog | Medium/High (DoS) — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` | 1.14.3 |
| **CoreDNS** | v1.12.3 | CVE-2026-32936 · GHSA-63cw-r7xf-jmwr · GO-2026-5164 — DoH GET oversized `dns=` param → pre-validation CPU/memory amplification | Medium/High (DoS) — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` | 1.14.3 |
| **CoreDNS** | v1.12.3 | CVE-2025-58063 · GHSA-93mf-426m-g6x9 · GO-2025-3942 — DNS cache pinning via etcd lease-ID confusion | Medium — `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:L/A:H` | **1.12.4** (min.) / 1.14.x |
| **CoreDNS** | v1.12.3 | CVE-2026-62994 · GHSA-74w3-63xv-x9mv · GO-2026-6805 — `k8s_external` headless AXFR panics the `transfer` plugin | Low — `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:L` | 1.14.5 |
| **Talos Linux** (node OS) | v1.13.10 | CVE-2026-77564 · GHSA-7cxh-94cf-mfp6 — support bundle does not redact registry credentials | Low — `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:L/I:N/A:N` | 1.14 (`1.14.0-alpha.0.0.20260513110206-76080416beee`) |
| **Kubernetes API** (kube-apiserver / controller-manager / scheduler) | v1.36.4 | CVE-2025-1767 · GO-2025-3521 · GHSA-3wgm-2gw2-vh5m — GitRepo volume inadvertent local repository access | Not stated by OSV (no CVSS in record; `review_status: REVIEWED`) | **none published in OSV** (open-ended `introduced: 0`) |
| **Kubernetes API** | v1.36.4 | CVE-2024-7598 · GO-2025-3547 · GHSA-r56h-j38w-hrqq — kube-apiserver race condition | Not stated by OSV (`review_status: REVIEWED`) | **none published in OSV** (open-ended `introduced: 1.3.0`) |
| **kube-proxy** (`registry.k8s.io/kube-proxy`) | v1.34.11 ⚠️ | Same two Kubernetes advisories as above (GO-2025-3521 / GO-2025-3547) | Not stated by OSV | none published in OSV |
| cert-manager (controller / cainjector / webhook) | v1.21.2 | *no OSV records for `github.com/cert-manager/cert-manager` at 1.21.2* | Clean | n/a |
| Tailscale sidecar (`ghcr.io/tailscale/tailscale`) | v1.102.4 | *no OSV records for `tailscale.com` at 1.102.4* | Clean | n/a |
| OSS agentgateway (`cr.agentgateway.dev/agentgateway`, atenet-router / atenet-egress) | v1.7.0 | *no OSV records returned for `agentgateway` @ 1.7.0 (crates.io)* | No known advisories | n/a |

### Advisories returned by OSV but assessed as NOT affecting this deployment (scanner false positives)

| Component | Version | Advisory | Why not counted |
|---|---|---|---|
| external-secrets (operator, cert-controller, webhook) | v2.9.0 | CVE-2026-42875 · GO-2026-5723 · GHSA-wv26-88m5-6h59 — CAProvider ConfigMap namespace-isolation bypass | OSV's Go SEMVER range is open-ended (`introduced: 0`, no fixed), so 2.9.0 is matched, but the record's own text states the real affected range is *"github.com/external-secrets/external-secrets **before v2.4.0**"* (`review_status: UNREVIEWED`). 2.9.0 ≥ 2.4.0 → **not affected**. No action. |
| argocd-dex-server (`ghcr.io/dexidp/dex`) | v2.45.1 | CVE-2024-23656 · GO-2024-2476 · GHSA-gr79-9v6v-gc9r — TLS config discarded, serves TLS 1.0/1.1 | Open-ended Go range vs. `custom_ranges` of **2.37.0 → fixed 2.38.0**. 2.45.1 > 2.38.0 → **not affected**. |

### Recommended actions (priority order)

1. **Argo CD v3.5.3 → v3.5.4** — two network-facing Critical/High issues on shared components; the SOCKS5-proxy repo-server bug is remote command execution, and the hooks bug bypasses AppProject namespace isolation. Highest priority.
2. **Talos v1.13.10 → latest patched v1.13.x / v1.14.x** — this is what actually delivers **containerd ≥ 2.2.10** (fixes CVE-2026-95839, -53493, -53495, -95838) and also closes CVE-2026-77564.
3. **CoreDNS v1.12.3 → 1.14.7** — clears all 12 advisories in one step (TSIG auth bypass, subzone ACL bypass, several unauthenticated DoS).
4. **Flannel v0.27.2 → 0.28.2** — cross-node RCE (`BackendData` injection); note the Sidero-mirrored `ghcr.io/siderolabs/flannel` tag must be refreshed.
5. **Version skew:** `kube-proxy` is **v1.34.11** while the control plane is **v1.36.4** (and `registry.k8s.io/kubectl:v1.36.2` in the substrate job). Align kube-proxy with the control plane at next maintenance window.
6. Kubernetes itself reports only two Go advisories at 1.36.4 and **neither has a published fix in OSV**; both are low-relevance vectors on a single-node Talos cluster (GitRepo volumes, apiserver race). Track upstream, no immediate patch available.

## Not checked

Images that could not be mapped to an OSV package/module (no OSV ecosystem entry, private/unpublished build, or OS-base images whose package sets can only be enumerated from the image manifest, which is not reachable from this shell). All are listed here rather than assumed clean:

- **Solo.io enterprise agentgateway stack** (`us-docker.pkg.dev/solo-public/enterprise-agentgateway/*` @ 2026.11.1-patch.0): `agentgateway-enterprise` (agentgateway-proxy + bedrock-proxy), `enterprise-agentgateway-controller`, `ext-auth-service`, `rate-limiter`, `waf-server` — closed-source; no public Go/Rust module coordinates in OSV
- **Solo enterprise UI/telemetry**: `solo-enterprise-ui-frontend`, `solo-enterprise-ui-backend`, `solo-enterprise-autoauth` (v0.2.4 / v0.2.2) — closed-source
- **Substrate / ATE** (`us-docker.pkg.dev/solo-public/substrate-enterprise/*` @ v1.1.0-alpha1-7354c972): `ateapi`, `atecontroller`, `ate-idp-server`, `atelet`, `atenet-*` payload, `kubernetes-secrets`, `podcertcontroller`, `ateworker-gvisor` — closed-source; a `substrate`/`ate` Go module lookup returned no OSV package
- **kagent enterprise**: `kagent-enterprise-controller:2026.11.2`, `solo-enterprise-ui-frontend:2026.11.2`, `solo-enterprise-autoauth:v0.2.2` — closed-source (`kagent/tools:0.3.1` was queried as `github.com/kagent-dev/kagent` and returned no records, but that module mapping is unverified)
- **Redis**: `public.ecr.aws/docker/library/redis:8.2.3-alpine` (argocd-redis), `…/enterprise-agentgateway/redis:8.6.8-alpine` (ext-cache) — OS/base-image advisories not enumerable from this shell
- **ClickHouse**: `clickhouse/clickhouse-server:26.8.36-alpine` (kagent), `26.3.62.3-alpine` (agentgateway management) — not in OSV under a usable package name
- **OpenTelemetry Collector contrib**: `docker.io/otel/opentelemetry-collector-contrib:0.163.2` and `:0.161.0` — would need `go.opentelemetry.io/collector` component-level queries; out of query budget
- **Postgres**: `pgvector/pgvector:pg16` — PostgreSQL + OS packages not enumerable here
- **Language/base runtimes**: `nginx:1.27-alpine` (kagent-ui-tls), `python:3.13-slim` (typesafe-jev-mcp), `python:3.11-slim` (agent-desk), `amazon/aws-cli:2.38.5`, `registry:2`, `127.0.0.1:5000/fortigate-mcp:dev`, `ghcr.io/agentevals-dev/agentevals:0.15.1` — distro/base-image advisories (Debian/Alpine package level) require a registry manifest, which is not reachable; only `https://api.osv.dev` is available
- **Also not separately queried** (same Kubernetes advisory set as the control plane): `registry.k8s.io/kubectl:v1.36.2`

## Method / caveats

- Kubernetes version queried as `k8s.io/kubernetes` in the Go ecosystem at `1.36.4`; kube-proxy queried at its own image tag `1.34.11`.
- Go images queried at their image tag; where OSV's Go SEMVER range disagreed with the advisory's own stated range, the record was fetched via `/v1/vulns/<id>` and the discrepancy is called out above rather than silently reported.
- Severity strings are the exact CVSS vectors returned by OSV; bands (Critical/High/Medium/Low) are a qualitative reading of those vectors. OSV returned no CVSS for the two `k8s.io/kubernetes` records and for the two false-positive records.
- ~21 OSV `/v1/query` calls plus 3 `/v1/vulns` record fetches; queries were prioritised per the time budget (Kubernetes version first, then the platform images), which is why the base-image/OS-package layer is deferred to the list above.
- Every CVE in this report appears verbatim in an OSV.dev response obtained during this run; nothing was added from memory.
