# k8s-cve - 2026-12-24

**Verdict:** action needed

## Scope
- Cluster: omni-viper
- Kubernetes server/node version observed: `v1.36.4`
- Inventory namespaces reviewed: `kagent`, `ate-system`, `agentgateway-system`, `argocd`, `external-secrets`, `cert-manager`, `kube-system`
- OSV query budget used: 8 / 25

## Inventory summary
### Prioritised mappable components checked in OSV
- Kubernetes `v1.36.4`
- Argo CD `v3.5.3`
- Dex `v2.45.1`
- external-secrets `v2.9.0`
- cert-manager `v1.21.2`
- kagent-tools `0.3.2`
- agentevals `0.16.2`
- OpenTelemetry Collector Contrib `0.163.2`

### Deduplicated images seen in scope
- `127.0.0.1:5000/fortigate-mcp:dev`
- `cr.agentgateway.dev/agentgateway:v1.7.0@sha256:60216aafb03d37f94e952ff3d51d2f630a65b10ecaebdc0a864882f92610c45b`
- `docker.io/otel/opentelemetry-collector-contrib:0.163.2`
- `ghcr.io/agentevals-dev/agentevals:0.16.2`
- `ghcr.io/dexidp/dex:v2.45.1`
- `ghcr.io/external-secrets/external-secrets:v2.9.0`
- `ghcr.io/kagent-dev/kagent/tools:0.3.2`
- `nginx:1.27-alpine`
- `public.ecr.aws/docker/library/redis:8.2.3-alpine`
- `python:3.13-slim`
- `quay.io/argoproj/argocd:v3.5.3`
- `quay.io/jetstack/cert-manager-cainjector:v1.21.2`
- `quay.io/jetstack/cert-manager-controller:v1.21.2`
- `quay.io/jetstack/cert-manager-webhook:v1.21.2`
- `registry.k8s.io/coredns/coredns:v1.12.3`
- `rustfs/rustfs:1.0.3@sha256:9ca9559533b537d10482fe923288b676ad08f92a7069d9a17327fbae3cab688b`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/ext-auth-service:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/rate-limiter:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/redis:8.6.8-alpine`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/waf-server:2026.12.0`
- `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.4`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-backend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.12.0`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ate-idp-server:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateapi:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atecontroller:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef`

## CVE / advisory findings
| Component | Version | CVE / advisory id | Severity | Fixed version |
|---|---|---|---|---|
| Kubernetes | 1.36.4 | GO-2025-3521 (aliases: CVE-2025-1767, GHSA-3wgm-2gw2-vh5m) | n/a | n/a |
| Kubernetes | 1.36.4 | GO-2025-3547 (aliases: CVE-2024-7598, GHSA-r56h-j38w-hrqq) | n/a | n/a |
| Argo CD | v3.5.3 | GHSA-fmxq-cgp8-87wp (aliases: CVE-2026-145491, CVE-2026-77459) | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H | 3.5.4 |
| Argo CD | v3.5.3 | GHSA-j6cw-g6p4-7hch (aliases: CVE-2026-55797) | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H | 3.5.4 |
| Dex | v2.45.1 | GO-2024-2476 (aliases: CVE-2024-23656, GHSA-gr79-9v6v-gc9r) | n/a | 2.38.0 |

## Checked components with no OSV findings returned
- external-secrets `v2.9.0`
- cert-manager `v1.21.2`
- kagent-tools `0.3.2`
- agentevals `0.16.2`
- OpenTelemetry Collector Contrib `0.163.2`

## Not checked / could not be confidently mapped to an OSV package
Prioritised custom/platform images left unqueried or not confidently mappable within the query budget:
- `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/ext-auth-service:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/rate-limiter:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/waf-server:2026.12.0`
- `cr.agentgateway.dev/agentgateway:v1.7.0@sha256:60216aafb03d37f94e952ff3d51d2f630a65b10ecaebdc0a864882f92610c45b`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateapi:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atecontroller:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ate-idp-server:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.4`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-backend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.12.0`

Other non-prioritised/base images not checked:
- `registry.k8s.io/coredns/coredns:v1.12.3`
- `public.ecr.aws/docker/library/redis:8.2.3-alpine`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/redis:8.6.8-alpine`
- `nginx:1.27-alpine`
- `python:3.13-slim`
- `rustfs/rustfs:1.0.3@sha256:9ca9559533b537d10482fe923288b676ad08f92a7069d9a17327fbae3cab688b`
- `127.0.0.1:5000/fortigate-mcp:dev`

## Notes
- Read-only check only; no cluster changes made.
- OSV responses were the sole source for findings listed in the table above.
- Kubernetes findings from OSV did not include a fixed version in the response returned during this session.
