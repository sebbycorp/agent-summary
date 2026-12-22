# k8s-cve - 2026-12-22

**Verdict:** action needed

## Scope
- Cluster: omni-viper
- Kubernetes server/node version observed: `v1.36.4`
- Namespaces inventoried for images: `kagent`, `ate-system`, `agentgateway-system`, `argocd`, `external-secrets`, `cert-manager`, `kube-system`
- OSV query budget used: 7 / 25

## CVE / advisory table

| component | version | CVE / advisory id | severity | fixed version |
|---|---|---|---|---|
| Kubernetes | 1.36.4 | GO-2025-3521 (aliases: CVE-2025-1767, GHSA-3wgm-2gw2-vh5m) | n/a | not given |
| Kubernetes | 1.36.4 | GO-2025-3547 (aliases: CVE-2024-7598, GHSA-r56h-j38w-hrqq) | n/a | not given |
| Argo CD | 3.5.3 | GHSA-fmxq-cgp8-87wp (aliases: BIT-argo-cd-2026-145491, BIT-argo-cd-2026-77459, CVE-2026-145491, CVE-2026-77459, GO-2026-6784) | CRITICAL | 3.5.4 |
| Argo CD | 3.5.3 | GHSA-j6cw-g6p4-7hch (aliases: BIT-argo-cd-2026-55797, CVE-2026-55797, GO-2026-6701) | HIGH | 3.5.4 |
| Dex | 2.45.1 | GO-2024-2476 (aliases: CVE-2024-23656, GHSA-gr79-9v6v-gc9r) | n/a | not given |
| Flannel | 0.27.2 | GHSA-vchx-5pr6-ffx2 (aliases: CVE-2026-32241, GO-2026-4894) | HIGH | 0.28.2 |
| CoreDNS | 1.12.3 | GHSA-2wpx-qpw2-g5h5 (aliases: CVE-2026-32934, GO-2026-4969) | HIGH | 1.14.3 |
| CoreDNS | 1.12.3 | GHSA-527x-5wrf-22m2 (aliases: CVE-2025-68151, GO-2026-4289) | MODERATE | 1.14.0 |
| CoreDNS | 1.12.3 | GHSA-63cw-r7xf-jmwr (aliases: CVE-2026-32936, GO-2026-5164) | HIGH | 1.14.3 |
| CoreDNS | 1.12.3 | GHSA-74w3-63xv-x9mv (aliases: CVE-2026-62994, GO-2026-6805) | LOW | 1.14.5 |
| CoreDNS | 1.12.3 | GHSA-93mf-426m-g6x9 (aliases: CVE-2025-58063, GO-2025-3942) | HIGH | 1.12.4 |

## Checked components with no OSV vulns returned
- External Secrets `2.9.0` (`github.com/external-secrets/external-secrets/v2`)
- cert-manager `1.21.2` (`github.com/cert-manager/cert-manager`)

## Prioritised image inventory observed
- Kubernetes: `v1.36.4`
- kagent / substrate / ate:
  - `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.12.0`
  - `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef`
  - `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972`
  - `us-docker.pkg.dev/solo-public/substrate-enterprise/ateapi:v1.1.0-alpha2-c5e788ef`
  - `us-docker.pkg.dev/solo-public/substrate-enterprise/atecontroller:v1.1.0-alpha2-c5e788ef`
  - `us-docker.pkg.dev/solo-public/substrate-enterprise/ate-idp-server:v1.1.0-alpha2-c5e788ef`
  - `us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef`
  - `us-docker.pkg.dev/solo-public/substrate-enterprise/atelet:v1.1.0-alpha2-c5e788ef`
- agentgateway:
  - `cr.agentgateway.dev/agentgateway:v1.7.0@sha256:60216aafb03d37f94e952ff3d51d2f630a65b10ecaebdc0a864882f92610c45b`
  - `us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0`
  - `us-docker.pkg.dev/solo-public/enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0`
  - `us-docker.pkg.dev/solo-public/enterprise-agentgateway/ext-auth-service:2026.12.0`
  - `us-docker.pkg.dev/solo-public/enterprise-agentgateway/rate-limiter:2026.12.0`
  - `us-docker.pkg.dev/solo-public/enterprise-agentgateway/waf-server:2026.12.0`
- argocd:
  - `quay.io/argoproj/argocd:v3.5.3`
  - `ghcr.io/dexidp/dex:v2.45.1`
- external-secrets:
  - `ghcr.io/external-secrets/external-secrets:v2.9.0`
- cert-manager:
  - `quay.io/jetstack/cert-manager-controller:v1.21.2`
  - `quay.io/jetstack/cert-manager-cainjector:v1.21.2`
  - `quay.io/jetstack/cert-manager-webhook:v1.21.2`
- kube-system:
  - `registry.k8s.io/coredns/coredns:v1.12.3`
  - `ghcr.io/siderolabs/flannel:v0.27.2`
  - `registry.k8s.io/kube-proxy:v1.34.11`

## Not checked
Prioritised Go-package lookups were completed for Kubernetes and the main platform images we could confidently map within budget. These observed images were **not checked** because they are either non-Go/runtime/base images, vendor/private images without a confident public Go-module mapping from the image name alone, or were de-prioritised to stay within the 25-query budget:

- `127.0.0.1:5000/fortigate-mcp:dev`
- `ghcr.io/agentevals-dev/agentevals:0.16.2`
- `ghcr.io/kagent-dev/kagent/tools:0.3.2`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.4`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.12.0`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-backend:0.5.18`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/redis:8.6.8-alpine`
- `public.ecr.aws/docker/library/redis:8.2.3-alpine`
- `docker.io/otel/opentelemetry-collector-contrib:0.163.2`
- `docker.io/otel/opentelemetry-collector-contrib:0.161.0`
- `clickhouse/clickhouse-server:26.8.36-alpine`
- `clickhouse/clickhouse-server:26.3.62.3-alpine`
- `rustfs/rustfs:1.0.3@sha256:9ca9559533b537d10482fe923288b676ad08f92a7069d9a17327fbae3cab688b`
- `python:3.13-slim`
- `nginx:1.27-alpine`
- `registry.k8s.io/kube-proxy:v1.34.11`

## Notes
- Image inventory was collected read-only from workload specs in the requested namespaces and deduplicated for reporting.
- OSV results above include only advisories actually returned during this session.
- For Kubernetes, OSV returned advisories but no fixed version field in the response excerpt used here.
- For CoreDNS, the OSV response was truncated by tool output size; only entries visible in this session are included above.
