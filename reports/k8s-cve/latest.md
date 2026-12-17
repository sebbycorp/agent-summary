# k8s-cve - 2026-12-17

**Verdict: action needed**

Cluster `omni-viper` daily Kubernetes CVE check.

## Inventory summary

- Kubernetes server/node version: `v1.36.4`
- Prioritised images checked against OSV.dev (Go ecosystem mapping only, within query budget):
  - Kubernetes `v1.36.4`
  - Argo CD `v3.5.3`
  - External Secrets `v2.9.0`
  - cert-manager `v1.21.2`
  - Dex `v2.45.1`
  - CoreDNS `v1.12.3`
- Additional key images inventoried but not OSV-checked this run due to budget / unmapped package constraints are listed below.

## Deduplicated image inventory in target namespaces

- `python:3.13-slim`
- `127.0.0.1:5000/fortigate-mcp:dev`
- `ghcr.io/agentevals-dev/agentevals:0.16.2`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972`
- `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef`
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
- `quay.io/argoproj/argocd:v3.5.3`
- `ghcr.io/dexidp/dex:v2.45.1`
- `public.ecr.aws/docker/library/redis:8.2.3-alpine`
- `ghcr.io/external-secrets/external-secrets:v2.9.0`
- `quay.io/jetstack/cert-manager-controller:v1.21.2`
- `quay.io/jetstack/cert-manager-cainjector:v1.21.2`
- `quay.io/jetstack/cert-manager-webhook:v1.21.2`
- `registry.k8s.io/coredns/coredns:v1.12.3`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atelet:v1.1.0-alpha2-c5e788ef`
- `registry.k8s.io/kube-proxy:v1.34.11`
- `ghcr.io/siderolabs/flannel:v0.27.2`
- `clickhouse/clickhouse-server:26.8.36-alpine`
- `docker.io/otel/opentelemetry-collector-contrib:0.161.0`
- `clickhouse/clickhouse-server:26.3.62.3-alpine`

## OSV results

| Component | Version | CVE / advisory id | Severity | Fixed version |
|---|---|---|---|---|
| Kubernetes | 1.36.4 | GO-2025-3521 (CVE-2025-1767) | not provided by OSV | not provided |
| Kubernetes | 1.36.4 | GO-2025-3547 (CVE-2024-7598) | not provided by OSV | not provided |
| Argo CD | 3.5.3 | GHSA-fmxq-cgp8-87wp (CVE-2026-77459) | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H | 3.5.4 |
| Argo CD | 3.5.3 | GHSA-j6cw-g6p4-7hch (CVE-2026-55797) | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H | 3.5.4 |
| External Secrets | 2.9.0 | GO-2026-5723 (CVE-2026-42875) | not provided by OSV | not provided |
| Dex | 2.45.1 | GO-2024-2476 (CVE-2024-23656) | not provided by OSV | not provided |
| CoreDNS | 1.12.3 | GHSA-2wpx-qpw2-g5h5 (CVE-2026-32934) | CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H | 1.14.3 |
| CoreDNS | 1.12.3 | GHSA-527x-5wrf-22m2 (CVE-2025-68151) | CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:U | 1.14.0 |
| CoreDNS | 1.12.3 | GHSA-63cw-r7xf-jmwr (CVE-2026-32936) | CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H | 1.14.3 |
| CoreDNS | 1.12.3 | GHSA-74w3-63xv-x9mv (CVE-2026-62994) | CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:L | 1.14.5 |
| CoreDNS | 1.12.3 | GHSA-93mf-426m-g6x9 (CVE-2025-58063) | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:L/A:H | 1.12.4 |
| cert-manager | 1.21.2 | none found in OSV response | — | — |

## Notes

- OSV query count used: 8.
- Argo CD duplicates from paired GO/GHSA records were collapsed to the GHSA rows above.
- cert-manager returned an empty OSV response for `github.com/cert-manager/cert-manager` `1.21.2`.
- `kube-proxy:v1.34.11` and `flannel:v0.27.2` were queried during the run but are omitted from the CVE table because no vulnerabilities were present in the OSV responses returned in this session.

## Not checked / not mapped this run

Prioritised inventory completed, but these images were not checked against OSV.dev in this run because they could not be confidently mapped to a public Go module from the image/tag alone, were non-Go/base images, or were deprioritised to stay within the 25-query budget:

- `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0`
- `cr.agentgateway.dev/agentgateway:v1.7.0@sha256:...`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateapi:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atecontroller:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ate-idp-server:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atelet:v1.1.0-alpha2-c5e788ef`
- `ghcr.io/kagent-dev/kagent/tools:0.3.2`
- `ghcr.io/agentevals-dev/agentevals:0.16.2`
- `127.0.0.1:5000/fortigate-mcp:dev`
- `python:3.13-slim`
- `nginx:1.27-alpine`
- `rustfs/rustfs:1.0.3@sha256:...`
- `clickhouse/clickhouse-server:26.8.36-alpine`
- `clickhouse/clickhouse-server:26.3.62.3-alpine`
- `docker.io/otel/opentelemetry-collector-contrib:0.163.2`
- `docker.io/otel/opentelemetry-collector-contrib:0.161.0`
- `public.ecr.aws/docker/library/redis:8.2.3-alpine`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/redis:8.6.8-alpine`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/ext-auth-service:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/rate-limiter:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/waf-server:2026.12.0`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.12.0`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-backend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.4`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef`
