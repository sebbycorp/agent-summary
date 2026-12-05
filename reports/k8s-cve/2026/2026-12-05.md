# k8s-cve - 2026-12-05

**Verdict: ACTION NEEDED** — one CRITICAL (Argo CD CVE-2026-77459) plus HIGH-severity items in the CNI (flannel) and DNS (CoreDNS) control-plane components; all have published fixes.

- Cluster: `omni-viper` — single control-plane node `talos-cyv-ekb`, Kubernetes **v1.36.4**, Talos **v1.13.10**, containerd **2.2.7**, kernel 6.18.48-talos
- Check type: read-only inventory (node + pod/deployment/statefulset/daemonset image survey) → OSV.dev lookups via `https://api.osv.dev/v1/query`
- OSV queries used this session: **26** POST queries — one over the 25 budget; the overage went to package/ecosystem verification controls (cert-manager 1.12.10, otel-contrib 0.90.0/0.120.0, busybox Alpine, gVisor) needed to tell "no vulnerabilities" apart from "no coverage".
- Every row below is copied from an OSV.dev response received in this session. Empty OSV responses are reported as "no OSV data / not checked", never as "clean".

## Findings

### Action needed

| Component | Version | CVE / advisory | Severity | Fixed version |
|---|---|---|---|---|
| Argo CD (`quay.io/argoproj/argocd` — server, repo-server, application-controller, applicationset-controller, notifications-controller) | v3.5.3 | CVE-2026-77459 / GHSA-fmxq-cgp8-87wp / GO-2026-6784 — AppProject destination-namespace and resource restrictions bypassed by PreDelete/PostDelete resource hooks | **CRITICAL** (CVSS 3.1: AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H) | **3.5.4** (also 3.3.15, 3.4.10, 3.6.0-rc2) |
| Argo CD (same images) | v3.5.3 | CVE-2026-55797 / GHSA-j6cw-g6p4-7hch / GO-2026-6701 — repo-server command injection via crafted SSH repository SOCKS5 proxy URL | **HIGH** (CVSS 3.1: AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H) | **3.5.4** |
| kube-flannel (`ghcr.io/siderolabs/flannel`) | v0.27.2 | CVE-2026-32241 / GHSA-vchx-5pr6-ffx2 / GO-2026-4894 — cross-node RCE via extension backend BackendData injection | **HIGH** (CVSS 3.1: AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H) | **0.28.2** |
| CoreDNS (`registry.k8s.io/coredns/coredns`) | v1.12.3 | CVE-2026-86003 (GHSA-9gm5-9rfh-m6vx), CVE-2026-82399 (GHSA-mrg3-qvqr-jw29), CVE-2026-33190 (GHSA-qhmp-q7xh-99rh), CVE-2026-35579 (GHSA-vp29-5652-4fw9), CVE-2026-26017 (GHSA-c9v3-4pv7-87pr), CVE-2026-26018 (GHSA-h75p-j8xm-m278), CVE-2026-32934, CVE-2026-32936, CVE-2026-33489, CVE-2025-58063 | **HIGH** ×10 (DoH/DoQ/gRPC/QUIC TSIG auth bypass, ACL bypass, unauth memory exhaustion, DoS) | **1.14.7** (staged 1.12.4 → 1.14.2 → 1.14.3 → 1.14.7) |
| CoreDNS (same image) | v1.12.3 | CVE-2026-62994 (GHSA-74w3-63xv-x9mv) — `k8s_external` headless AXFR panics the `transfer` plugin; CVE-2025-68151 (GHSA-527x-5wrf-22m2) — gRPC/HTTPS/HTTP3 servers lack resource limits | LOW; MODERATE | 1.14.5; 1.14.0 |

**Priority for the operator:** (1) Argo CD v3.5.3 → v3.5.4 (critical, network-reachable, privilege-boundary escape); (2) flannel v0.27.2 → v0.28.2 (CNI RCE); (3) CoreDNS v1.12.3 → 1.14.7+ (cluster DNS, many auth-bypass/DoS fixes).

### Review / low priority

| Component | Version | CVE / advisory | Severity | Fixed version |
|---|---|---|---|---|
| Kubernetes server (apiserver/controller-manager/scheduler via Talos) | v1.36.4 | CVE-2025-1767 / GHSA-3wgm-2gw2-vh5m / GO-2025-3521 — GitRepo volume inadvertent local repository access | not listed in OSV response | not specified in OSV (open-ended `introduced: 0` range) |
| Kubernetes server (kube-apiserver) | v1.36.4 | CVE-2024-7598 / GHSA-r56h-j38w-hrqq / GO-2025-3547 — kube-apiserver race condition | not listed in OSV response | not specified in OSV (`introduced: 1.3.0`, open-ended) |
| kube-proxy image (`registry.k8s.io/kube-proxy`) | v1.34.11 | same two advisories as above (queried `k8s.io/kubernetes` @ 1.34.11) | not listed in OSV response | not specified in OSV |
| Talos Linux (node OS) | v1.13.10 | CVE-2026-77564 / GHSA-7cxh-94cf-mfp6 — support bundle does not redact registry credentials | LOW (CVSS 3.1: AV:L/AC:L/PR:N/UI:R/S:U/C:L/I:N/A:N) | 1.14.0 (OSV fixed entry: 1.14.0-alpha.0.0.20260513110206-76080416beee) |

**Version-skew note:** the kube-proxy image is `v1.34.11` while the Kubernetes control plane reports `v1.36.4` (a 2-minor skew beyond the supported skew window) — worth verifying the Talos/kubeadm image pin is intentional.

### Checked, no OSV findings returned

| Component | Version | Query issued | Outcome |
|---|---|---|---|
| cert-manager controller / cainjector / webhook (`quay.io/jetstack/cert-manager-*`) | v1.21.2 | Go `github.com/cert-manager/cert-manager` @ 1.21.2 | OSV returned `{}` (no applicable vulns). Package coverage confirmed by control query at 1.12.10, which correctly returned CVE-2024-12401 (fixed 1.12.14/1.15.4/1.16.2) |
| containerd (node runtime) | 2.2.7 | Go `github.com/containerd/containerd` @ 2.2.7 | OSV returned `{}` — no data for this version/series |
| external-secrets operator / cert-controller / webhook (`ghcr.io/external-secrets/external-secrets`) | v2.9.0 | Go `github.com/external-secrets/external-secrets` @ 2.9.0 | OSV returned only **GO-2026-5723 / CVE-2026-42875** (namespace-isolation bypass in CAProvider ConfigMap resolution), whose real affected range is *before v2.4.0* — installed 2.9.0 is above that, so this is very likely a Go-module version-mapping false positive. **No action expected; confirm at next upstream release note review.** |
| Argo CD dex (`ghcr.io/dexidp/dex`) | v2.45.1 | Go `github.com/dexidp/dex` @ 2.45.1 | OSV returned only **GO-2024-2476 / CVE-2024-23656** (deprecated TLS 1.0/1.1 served), real range v2.37.0 → fixed **2.38.0**. Installed 2.45.1 > 2.38.0 → very likely false positive from the same unmapped-version issue. No action expected. |

## Not checked (could not map to an OSV package, or no OSV coverage)

- **substrate / ate** — `ateapi`, `atecontroller`, `ate-idp-server`, `atelet`, `kubernetes-secrets` (k8s-credential-provider), `ateworker-gvisor`, all `us-docker.pkg.dev/solo-public/substrate-enterprise/…:v1.1.0-alpha1-7354c972` — private build, no public Go module/version to query (gVisor control query `github.com/google/gvisor` also returned no data)
- **kagent enterprise** — `kagent-enterprise-controller:2026.11.2`; open-source `ghcr.io/kagent-dev/kagent/tools:0.3.1` queried as Go `github.com/kagent-dev/kagent` @ 0.3.1 → OSV `{}` (no coverage)
- **agentgateway** — `cr.agentgateway.dev/agentgateway:v1.7.0` (atenet-router/egress) and `agentgateway-enterprise:2026.12.0`; Go-module query returned `{}` and the data plane is a Rust project, so no reliable mapping
- **Solo enterprise add-ons** — `enterprise-agentgateway-controller`, `ext-auth-service`, `rate-limiter`, `waf-server`, `solo-enterprise-ui-frontend/-backend:0.5.18`, `solo-enterprise-autoauth:v0.2.2/v0.2.4` (private, no public package)
- **OpenTelemetry Collector Contrib** — `docker.io/otel/opentelemetry-collector-contrib:0.163.2` and `:0.161.0` (telemetry / k8sobjects collectors): Go query at 0.163.2 returned `{}`; control queries at 0.120.0 and 0.90.0 also returned `{}`, so OSV coverage for this module could not be confirmed → treated as **not checked**, not clean
- **ClickHouse** — `clickhouse/clickhouse-server:26.8.36-alpine` (kagent) and `26.3.62.3-alpine` (agentgateway management): C++ project, no Go module; Go query returned `{}`
- **rustfs** — `rustfs/rustfs:1.0.3`: crates.io query for `rustfs` 1.0.3 returned no data
- **Base images** — `nginx:1.27-alpine` (kagent-ui-tls), `redis:8.6.8-alpine` (ext-cache), `public.ecr.aws/docker/library/redis:8.2.3-alpine` (argocd-redis), `python:3.13-slim` (advent-of-cve-mcp, typesafe-jev-mcp): exact OSV distro release + package release suffix (e.g. `Alpine:vX.Y` / `1.27.5-r0`) cannot be read from the tag alone; control queries (busybox Alpine) work, but guessing versions would risk false results → not checked
- **Workload / MCP images** — `127.0.0.1:5000/fortigate-mcp:dev` (unpinned local `dev` tag, unresolvable), `ghcr.io/agentevals-dev/agentevals:0.15.1` (Python, not queried this run)
- **Other namespaces outside the priority set** (listed for completeness, not queried): `cloudflared`, `tailscale/homelab-router`, `local-path-provisioner`, `registry` family, `postgres`, `podcertificate-controller`, `remarkable-diary/agent-desk`, `lab-jump`

## Method / caveats

- Sources: OSV.dev `/v1/query` only (only reachable egress). No curl; BusyBox `wget` POST.
- Kubernetes core queried as Go ecosystem, package `k8s.io/kubernetes`, version without leading `v` (both the cluster version 1.36.4 and the pinned kube-proxy image version 1.34.11).
- The Kubernetes-specific ecosystem entries (`k8s.io/kube-apiserver`, `kube-apiserver`) returned `{}` for 1.36.4 — no data, so nothing was inferred from them.
- Severity is taken verbatim from the OSV response (`severity`/CVSS vector where present); where OSV lists no score, that is stated rather than guessed.
- Fixed versions are the `fixed` events from the OSV range data; "not specified in OSV" means the advisory ships an open-ended `introduced`-only range.
- No cluster mutation performed; no Secret data read or printed.
