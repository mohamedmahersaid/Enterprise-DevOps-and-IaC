---
id: 'dv-artifact-registry-mgmt'
title: 'Artifact Registry Management: Container Images, Helm Charts and Packages'
level: 'Intermediate'
forest: 'DevOps & IaC'
tree: 'Delivery Engineering'
branch: 'Artifact Management & Platform Engineering'
---

# Artifact Registry Management: Container Images, Helm Charts and Packages

**Level:** Intermediate
**Tree:** [Delivery Engineering](../README.md)
**Branch:** [Artifact Management & Platform Engineering](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Artifact and Registry Management

Every build should produce **immutable, versioned artifacts** (container images, packages, binaries) stored in a registry, with the exact same artifact promoted through environments rather than being rebuilt per stage — rebuilding introduces the risk that what is tested is not what is deployed.

Enterprise registries (Azure Container Registry, Amazon ECR, Google Artifact Registry, JFrog Artifactory, Harbor) provide more than storage: **vulnerability scanning** on push and on a recurring schedule, **retention/lifecycle policies** to prevent unbounded storage growth, **immutable tags** to stop `latest` or version tags from being silently overwritten, and **fine-grained access control** distinguishing who can push versus who can pull versus who can delete.

A critical supply-chain practice is **artifact signing and provenance** (Sigstore/cosign, in-toto attestations, SLSA framework) so a deployment pipeline can cryptographically verify an artifact was built by the expected CI system from the expected source commit, not tampered with or substituted. Combined with an SBOM (Software Bill of Materials) generated at build time, this gives full traceability from running workload back to source code and dependencies.

Multi-region/multi-cloud registries need a replication strategy (geo-replication, pull-through caches) to avoid cross-region pull latency and to keep deployments resilient to a single registry region outage. Cleanup policies should retain enough history for rollback (e.g. last 10 versions per environment) while purging old untagged/dangling images automatically to control cost.

## Architecture and flow

```mermaid
flowchart TD
  A[CI Build] --> B[Sign Artifact - cosign]
  B --> C[Push to Registry]
  C --> D[Vulnerability Scan]
  D -->|clean| E[Promote same artifact: Dev]
  E --> F[Promote same artifact: Staging]
  F --> G[Promote same artifact: Prod]
  C --> H[Generate SBOM]
  G -->|verify signature + SBOM| I[Admission Controller]
```

## Commands

### Command 1

Cryptographically sign a container image so its provenance can be verified before deployment

```text
cosign sign --key cosign.key myregistry.azurecr.io/myapp:1.4.0
```

### Command 2

Verify an image signature as an admission control step before allowing deployment

```text
cosign verify --key cosign.pub myregistry.azurecr.io/myapp:1.4.0
```

### Command 3

List image tags in Azure Container Registry ordered by push time to audit history

```text
az acr repository show-tags --name myregistry --repository myapp --orderby time_desc
```

## Automation scripts

### prune-untagged-images.sh

```bash
#!/usr/bin/env bash
set -euo pipefail
REGISTRY=$1
REPO=$2
KEEP=10

tags=$(az acr repository show-manifests --name "$REGISTRY" --repository "$REPO" \
  --orderby time_desc --query "[?tags==null].digest" -o tsv)

count=0
for digest in $tags; do
  count=$((count+1))
  if [ $count -gt $KEEP ]; then
    az acr repository delete --name "$REGISTRY" --image "$REPO@$digest" --yes
    echo "Deleted untagged manifest $digest"
  fi
done
```

## Lab

**Objective:** Build, sign, scan, and promote a single immutable artifact through dev and staging with signature verification enforced.

### Steps

1. Build a container image and push it to a registry with an immutable version tag
2. Sign the image using cosign with a generated key pair
3. Run a vulnerability scan and confirm the image passes the severity threshold
4. Deploy the same image digest to a dev namespace and then promote the identical digest to staging
5. Configure an admission controller policy that rejects unsigned images

### Validation

The exact same image digest is used in both dev and staging, not a rebuild,Signature verification succeeds for the signed image and fails for an unsigned test image,Admission controller blocks deployment of any unsigned image

## Operational automation

Integrate cosign signing and SBOM generation (Syft) as mandatory CI pipeline steps immediately after build, before the artifact is allowed to be pushed to the registry. Automate registry lifecycle policies to purge untagged/dangling manifests older than a retention window, and schedule recurring re-scans of already-pushed images to catch newly disclosed CVEs in previously clean artifacts.

## Troubleshooting

### Scenario 1: Production incident traced to an artifact that differs from what passed testing

**Likely cause:** Pipeline rebuilt the artifact separately per environment instead of promoting one immutable build

**Resolution:** Change the pipeline to build once, tag immutably, and promote the identical artifact/digest through every environment

### Scenario 2: Registry storage costs grow unbounded

**Likely cause:** No lifecycle/retention policy; every build and every untagged manifest is retained forever

**Resolution:** Configure retention policies keeping a bounded history per repository and a scheduled cleanup job for untagged manifests

### Scenario 3: Deployment blocked in production by signature verification unexpectedly

**Likely cause:** Signing key rotated or CI pipeline changed without updating the verification public key in the admission controller

**Resolution:** Coordinate key rotation between the signing pipeline and verification policy, and keep a documented key rotation runbook

## Interview questions

### 1. Why is 'build once, promote everywhere' important for artifact management?

It guarantees the artifact tested in staging is byte-for-byte identical to what runs in production, eliminating an entire class of environment-specific rebuild discrepancies that can cause a passing test suite to not reflect the deployed reality.

### 2. What problem does artifact signing with cosign/Sigstore solve?

It lets a deployment pipeline or admission controller cryptographically verify an artifact was produced by the expected build system from the expected source, preventing deployment of tampered, substituted, or unauthorized images.

### 3. Why combine an SBOM with vulnerability scanning?

An SBOM provides a full inventory of components and versions in an artifact, so when a new CVE is disclosed, teams can immediately query which running artifacts are affected without re-scanning everything from scratch.

## Certification alignment

- AZ-400 - Manage artifacts and dependencies
- AWS DOP - Artifact management

## References

- Sigstore / cosign documentation
- SLSA (Supply-chain Levels for Software Artifacts) framework
- OWASP Software Component Verification Standard

## Suggested video search

container registry artifact signing cosign sigstore SBOM SLSA

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
