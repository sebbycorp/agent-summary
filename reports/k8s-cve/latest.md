# k8s-cve - 2026-12-15

**Verdict:** action needed

Cluster: omni-viper  
Kubernetes server/node version observed: `v1.36.4`

## Checked scope
Namespaces inventoried for running workload images: `kagent`, `ate-system`, `agentgateway-system`, `argocd`, `external-secrets`, `cert-manager`, `kube-system`.

Prioritized OSV queries used: 5 / 25.

## CVE/advisory findings

| Component | Version | CVE / advisory id | Severity | Fixed version |
|---|---|---|---|---|
| Kubernetes | 1.36.4 | GO-2025-3521 (CVE-2025-1767) | not provided | not provided |
| Kubernetes | 1.36.4 | GO-2025-3547 (CVE-2024-7598) | not provided | not provided |
| Argo CD | 3.5.3 | GHSA-fmxq-cgp8-87wp (CVE-2026-77459, CVE-2026-145491) | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H | 3.5.4 |
| Argo CD | 3.5.3 | GHSA-j6cw-g6p4-7hch (CVE-2026-55797) | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H | 3.5.4 |
| External Secrets | 2.9.0 | GO-2026-5723 (CVE-2026-42875) | not provided | not provided in queried range data |
| Dex | 2.45.1 | GO-2024-2476 (CVE-2024-23656) | not provided | not applicable to 2.45.1; OSV record lists affected custom range 2.37.0 to before 2.38.0 |

## Notes on interpretation
- Argo CD `v3.5.3` is directly within OSV-listed affected `3.5.x` range and has a listed fix at `3.5.4`.
- Kubernetes `v1.36.4` returned two OSV entries, but the queried OSV records did not include a fixed version for `k8s.io/kubernetes` in the response fields requested here.
- External Secrets `v2.9.0` returned one OSV entry, but the response did not provide a standard fixed semver in the normal affected range fields.
- Dex `v2.45.1` returned an OSV record whose custom affected range is `2.37.0` to before `2.38.0`; this suggests the installed version is newer than the affected window, but the row is retained because OSV returned it for the queried version and this report does not invent filtering beyond that session response.

## Not checked
Images inventoried but not checked against OSV because they were not mapped to a clear Go module within the 25-query budget, or are non-Go/base/vendor images:

- `python:3.13-slim`
- `127.0.0.1:5000/fortigate-mcp:dev`
- `ghcr.io/agentevals-dev/agentevals:0.16.2`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2`
- `ghcr.io/kagent-dev/kagent/tools:0.3.2`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.12.0`
- `nginx:1.27-alpine`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateapi:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atecontroller:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ate-idp-server:v1.1.0-alpha2-c5e788ef`
- `cr.agentgateway.dev/agentgateway:v1.7.0@sha256:60216aafb03d37f94e952ff3d51d2f630a65b10ecaebdc0a864882f92610c45b`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef`
- `rustfs/rustfs:1.0.3@sha256:9ca9559533b537d10482fe923288b676ad08f92a7069d9a17327fbae3cab688b`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/ext-auth-service:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/redis:8.6.8-alpine`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/rate-limiter:2026.12.0`
- `docker.io/otel/opentelemetry-collector-contrib:0.163.2`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-backend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.4`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/waf-server:2026.12.0`
- `public.ecr.aws/docker/library/redis:8.2.3-alpine`
- `registry.k8s.io/coredns/coredns:v1.12.3`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atelet:v1.1.0-alpha2-c5e788ef`
- `ghcr.io/siderolabs/flannel:v0.27.2`
- `registry.k8s.io/kube-proxy:v1.34.11`
- `clickhouse/clickhouse-server:26.8.36-alpine`
- `docker.io/otel/opentelemetry-collector-contrib:0.161.0`
- `clickhouse/clickhouse-server:26.3.62.3-alpine`

## Deduplicated image inventory observed
- `127.0.0.1:5000/fortigate-mcp:dev`
- `clickhouse/clickhouse-server:26.3.62.3-alpine`
- `clickhouse/clickhouse-server:26.8.36-alpine`
- `cr.agentgateway.dev/agentgateway:v1.7.0@sha256:60216aafb03d37f94e952ff3d51d2f630a65b10ecaebdc0a864882f92610c45b`
- `docker.io/otel/opentelemetry-collector-contrib:0.161.0`
- `docker.io/otel/opentelemetry-collector-contrib:0.163.2`
- `ghcr.io/agentevals-dev/agentevals:0.16.2`
- `ghcr.io/dexidp/dex:v2.45.1`
- `ghcr.io/external-secrets/external-secrets:v2.9.0`
- `ghcr.io/kagent-dev/kagent/tools:0.3.2`
- `ghcr.io/siderolabs/flannel:v0.27.2`
- `nginx:1.27-alpine`
- `public.ecr.aws/docker/library/redis:8.2.3-alpine`
- `python:3.13-slim`
- `quay.io/argoproj/argocd:v3.5.3`
- `quay.io/jetstack/cert-manager-cainjector:v1.21.2`
- `quay.io/jetstack/cert-manager-controller:v1.21.2`
- `quay.io/jetstack/cert-manager-webhook:v1.21.2`
- `registry.k8s.io/coredns/coredns:v1.12.3`
- `registry.k8s.io/kube-proxy:v1.34.11`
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
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atelet:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef`
