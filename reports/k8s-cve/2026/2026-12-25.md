# k8s-cve - 2026-12-25

**Verdict:** action needed

## Cluster inventory

- Cluster: omni-viper
- Kubernetes server/node version observed: `v1.36.4`
- Node OS/runtime observed: Talos `v1.13.10`, containerd `2.2.7`

### Key namespace images observed

- **kagent:** `python:3.13-slim`, `127.0.0.1:5000/fortigate-mcp:dev`, `ghcr.io/agentevals-dev/agentevals:0.16.2`, `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972`, `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.12.0`, `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2`, `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef`, `ghcr.io/kagent-dev/kagent/tools:0.3.2`, `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.12.0`, `nginx:1.27-alpine`, `clickhouse/clickhouse-server:26.8.36-alpine`, `docker.io/otel/opentelemetry-collector-contrib:0.161.0`
- **ate-system:** `us-docker.pkg.dev/solo-public/substrate-enterprise/ateapi:v1.1.0-alpha2-c5e788ef`, `us-docker.pkg.dev/solo-public/substrate-enterprise/atecontroller:v1.1.0-alpha2-c5e788ef`, `us-docker.pkg.dev/solo-public/substrate-enterprise/ate-idp-server:v1.1.0-alpha2-c5e788ef`, `cr.agentgateway.dev/agentgateway:v1.7.0@sha256:60216aafb03d37f94e952ff3d51d2f630a65b10ecaebdc0a864882f92610c45b`, `us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef`, `rustfs/rustfs:1.0.3@sha256:9ca9559533b537d10482fe923288b676ad08f92a7069d9a17327fbae3cab688b`, `us-docker.pkg.dev/solo-public/substrate-enterprise/atelet:v1.1.0-alpha2-c5e788ef`
- **agentgateway-system:** `us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0`, `us-docker.pkg.dev/solo-public/enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0`, `us-docker.pkg.dev/solo-public/enterprise-agentgateway/ext-auth-service:2026.12.0`, `us-docker.pkg.dev/solo-public/enterprise-agentgateway/redis:8.6.8-alpine`, `us-docker.pkg.dev/solo-public/enterprise-agentgateway/rate-limiter:2026.12.0`, `docker.io/otel/opentelemetry-collector-contrib:0.163.2`, `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:0.5.18`, `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-backend:0.5.18`, `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.4`, `us-docker.pkg.dev/solo-public/enterprise-agentgateway/waf-server:2026.12.0`, `clickhouse/clickhouse-server:26.3.62.3-alpine`
- **argocd:** `quay.io/argoproj/argocd:v3.5.3`, `ghcr.io/dexidp/dex:v2.45.1`, `public.ecr.aws/docker/library/redis:8.2.3-alpine`
- **external-secrets:** `ghcr.io/external-secrets/external-secrets:v2.9.0`
- **cert-manager:** `quay.io/jetstack/cert-manager-controller:v1.21.2`, `quay.io/jetstack/cert-manager-cainjector:v1.21.2`, `quay.io/jetstack/cert-manager-webhook:v1.21.2`
- **kube-system:** `registry.k8s.io/coredns/coredns:v1.12.3`, `ghcr.io/siderolabs/flannel:v0.27.2`, `registry.k8s.io/kube-proxy:v1.34.11`

## OSV results

Queried within budget and prioritised: Kubernetes, Argo CD, external-secrets, cert-manager, Dex, CoreDNS, kube-proxy, Flannel.

| component | version | CVE / advisory id | severity | fixed version |
|---|---|---|---|---|
| kubernetes | 1.36.4 | GO-2025-3521 (CVE-2025-1767) | not provided | not provided |
| kubernetes | 1.36.4 | GO-2025-3547 (CVE-2024-7598) | not provided | not provided |
| argocd | v3.5.3 | GHSA-fmxq-cgp8-87wp (CVE-2026-145491, CVE-2026-77459) | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H | 3.5.4 |
| argocd | v3.5.3 | GHSA-j6cw-g6p4-7hch (CVE-2026-55797) | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H | 3.5.4 |
| dex | v2.45.1 | GO-2024-2476 (CVE-2024-23656) | not provided | not provided |
| coredns | v1.12.3 | GHSA-527x-5wrf-22m2 (CVE-2025-68151) | CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:U | 1.14.0 |
| coredns | v1.12.3 | GHSA-63cw-r7xf-jmwr (CVE-2026-32936) | CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H, CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N | 1.14.3 |
| coredns | v1.12.3 | GHSA-74w3-63xv-x9mv (CVE-2026-62994) | CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:L | 1.14.5 |
| coredns | v1.12.3 | GHSA-93mf-426m-g6x9 (CVE-2025-58063) | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:L/A:H | 1.12.4 |
| flannel | v0.27.2 | GHSA-vchx-5pr6-ffx2 (CVE-2026-32241) | CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H | 0.28.2 |
| kube-proxy | 1.34.11 | GO-2025-3521 (CVE-2025-1767) | not provided | not provided |
| kube-proxy | 1.34.11 | GO-2025-3547 (CVE-2024-7598) | not provided | not provided |

## Clean checks

The following queried components returned no vulnerabilities from OSV in this session:

- external-secrets `v2.9.0`
- cert-manager `v1.21.2`

## Not checked / could not map within budget

Not checked because of the 25-query budget, or not mappable to a known Go module/package from the image tag alone:

- `127.0.0.1:5000/fortigate-mcp:dev`
- `ghcr.io/agentevals-dev/agentevals:0.16.2`
- `ghcr.io/kagent-dev/kagent/tools:0.3.2`
- `cr.agentgateway.dev/agentgateway:v1.7.0@sha256:60216aafb03d37f94e952ff3d51d2f630a65b10ecaebdc0a864882f92610c45b`
- `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.4`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.12.0`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-backend:0.5.18`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateapi:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atecontroller:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ate-idp-server:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atelet:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/ext-auth-service:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/rate-limiter:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/waf-server:2026.12.0`
- `docker.io/otel/opentelemetry-collector-contrib:0.161.0`
- `docker.io/otel/opentelemetry-collector-contrib:0.163.2`
- `python:3.13-slim`
- `nginx:1.27-alpine`
- `rustfs/rustfs:1.0.3@sha256:9ca9559533b537d10482fe923288b676ad08f92a7069d9a17327fbae3cab688b`
- `clickhouse/clickhouse-server:26.8.36-alpine`
- `clickhouse/clickhouse-server:26.3.62.3-alpine`
- `public.ecr.aws/docker/library/redis:8.2.3-alpine`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/redis:8.6.8-alpine`

## Notes

- Only OSV results obtained in this session are reported above.
- Argo CD and CoreDNS have fixed versions available above; those are the clearest upgrade candidates from this check.
- Kubernetes `v1.36.4` and kube-proxy `v1.34.11` both matched OSV advisories in this session; OSV did not provide fixed versions in the returned records.