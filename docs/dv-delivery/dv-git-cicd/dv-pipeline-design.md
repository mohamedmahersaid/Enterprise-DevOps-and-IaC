---
id: 'dv-pipeline-design'
title: 'CI/CD Pipeline Architecture & Supply-Chain Security'
level: 'Enterprise'
forest: 'DevOps & IaC'
tree: 'CI/CD & GitOps'
branch: 'Git Strategy & Pipeline Architecture'
---

# CI/CD Pipeline Architecture & Supply-Chain Security

**Level:** Enterprise
**Tree:** [CI/CD & GitOps](../README.md)
**Branch:** [Git Strategy & Pipeline Architecture](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Pipeline Architecture and Supply-Chain Security

A production pipeline is a factory line: **CI** proves every commit (build, unit tests, lint, SAST, dependency and secret scanning, artifact packaging), **CD** promotes one immutable artifact through environments with increasing confidence (integration tests, canary, production). The cardinal rule is **build once, deploy many** — rebuilding per environment invalidates all prior testing.

Design concerns: stage the pipeline for fast feedback (sub-ten-minute CI via caching, parallel jobs, test sharding); make deployments idempotent and rollback-capable; isolate runners (ephemeral, per-job containers or VMs) so one job cannot poison the next; and template shared logic (GitHub reusable workflows, Azure DevOps templates) so hundreds of repos inherit one hardened pipeline definition.

**Supply-chain security** is now a first-class requirement (SLSA framework, Executive Order 14028 fallout). Controls: pin third-party actions/tasks to commit SHAs, generate an **SBOM** (syft, CycloneDX) per build, scan dependencies (Dependabot, osv-scanner) and containers (trivy, grype), **sign artifacts** with cosign (keyless via OIDC + Sigstore transparency log), and generate **provenance attestations** so deploy-time policy can verify an image was built by your pipeline from your repo. Secrets come from a vault via OIDC federation, never from pipeline variables typed in by hand; runner egress is restricted; and the pipeline definition itself sits behind CODEOWNERS because modifying the pipeline is equivalent to modifying production.

Measure the factory with DORA metrics — deployment frequency, lead time, change failure rate, time to restore — and treat pipeline flakiness as a P1 defect: an untrusted pipeline drives teams back to manual deploys.

## Architecture and flow

```mermaid
flowchart TD
  C[Commit] --> B[Build + Unit Tests + SAST + Secret Scan]
  B --> SBOM[SBOM + Dependency Scan]
  SBOM --> IMG[Container Image]
  IMG --> SIGN[cosign sign + provenance attestation]
  SIGN --> REG[(Registry)]
  REG --> STG[Deploy Staging + Integration Tests]
  STG --> GATE[Approval / Automated Gate]
  GATE --> CAN[Canary 10%]
  CAN -->|metrics healthy| PROD[Full Production]
  CAN -->|SLO breach| RB[Auto Rollback]
  ADM[Admission Policy: verify signature] -.-> PROD
```

## Commands

### Command 1

Generate a CycloneDX SBOM for the build

```text
syft packages dir:. -o cyclonedx-json > sbom.json
```

### Command 2

Fail the build on high/critical image vulnerabilities

```text
trivy image --severity HIGH,CRITICAL --exit-code 1 registry.corp.com/app:1.4.2
```

### Command 3

Keyless-sign the image via OIDC and the Sigstore transparency log

```text
cosign sign --yes registry.corp.com/app:1.4.2
```

### Command 4

Verify image signature and builder identity before deploy

```text
cosign verify --certificate-identity-regexp 'https://github.com/corp/.*' --certificate-oidc-issuer https://token.actions.githubusercontent.com registry.corp.com/app:1.4.2
```

## Automation scripts

### ci-cd-secure.yml

```yaml
# Secure build-sign-deploy skeleton (GitHub Actions)
name: secure-delivery
on:
  push:
    branches: [main]
permissions:
  contents: read
  id-token: write
  packages: write
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      digest: \${{ steps.push.outputs.digest }}
    steps:
      - uses: actions/checkout@8e8c483db84b4bee98b60c0593521ed34d9990e8
      - name: Unit tests
        run: make test
      - name: Build image
        run: docker build -t ghcr.io/corp/app:\${{ github.sha }} .
      - name: Scan image
        run: |
          curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin
          trivy image --severity HIGH,CRITICAL --exit-code 1 ghcr.io/corp/app:\${{ github.sha }}
      - name: Push
        id: push
        run: |
          echo \${{ secrets.GITHUB_TOKEN }} | docker login ghcr.io -u \${{ github.actor }} --password-stdin
          docker push ghcr.io/corp/app:\${{ github.sha }}
          DIGEST=\$(docker inspect --format='{{index .RepoDigests 0}}' ghcr.io/corp/app:\${{ github.sha }})
          echo "digest=\$DIGEST" >> "\$GITHUB_OUTPUT"
      - name: Sign
        run: |
          curl -sLo cosign https://github.com/sigstore/cosign/releases/latest/download/cosign-linux-amd64
          chmod +x cosign
          ./cosign sign --yes \${{ steps.push.outputs.digest }}
  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - name: Deploy by digest
        run: echo "kubectl set image deploy/app app=\${{ needs.build.outputs.digest }}"
```

## Lab

**Objective:** Construct a pipeline that builds once, signs the artifact, verifies the signature at deploy time, and rolls back on failed health checks.

### Steps

1. Create CI that builds a container image tagged with the commit SHA and generates an SBOM.
2. Add trivy scanning with exit-code 1 on HIGH/CRITICAL.
3. Sign the pushed image with cosign keyless and store the digest as a job output.
4. Deploy to a staging namespace referencing the image by digest, not tag.
5. Add a deploy-time cosign verify step that fails if identity or issuer mismatch.
6. Deploy a deliberately failing health endpoint and demonstrate automated rollback to the previous digest.

### Validation

Rekor transparency log contains the signing entry.,Tampering with the tag (retag another image) causes deploy-time verification failure.,Rollback restores the previous digest within the pipeline run.

## Operational automation

## Scaling the factory

- Centralize as **reusable workflows/templates** with pinned SHAs; product repos own only parameters.
- Enforce org-wide policies: required workflows, blocked unpinned actions, mandatory scanning via repository rulesets.
- Auto-generate DORA dashboards from deployment events; alert on change-failure-rate regression.
- Kubernetes admission (Kyverno verifyImages or sigstore policy-controller) enforces signature and provenance cluster-side, closing the bypass-the-pipeline hole.

## Troubleshooting

### Scenario 1: Deployments reference :latest and staging differs from prod

**Likely cause:** Mutable tags re-resolved at each deploy break build-once-deploy-many

**Resolution:** Deploy by immutable digest recorded from the build job; forbid latest tags with registry or admission policy

### Scenario 2: Pipeline compromised via a malicious third-party action update

**Likely cause:** Actions referenced by mutable tag (v3) allowing upstream substitution

**Resolution:** Pin all actions to full commit SHAs, restrict allowed actions org-wide, and monitor with dependency review; rotate any credentials the job could read

### Scenario 3: CI takes 40 minutes and developers batch changes

**Likely cause:** Serial stages, no caching, monolithic test suite

**Resolution:** Parallelize jobs, cache dependencies and Docker layers, shard tests, move slow suites to post-merge or nightly, and set a sub-10-minute CI SLO

## Interview questions

### 1. Why is 'build once, deploy many' non-negotiable?

Every rebuild is a new artifact: different dependency resolutions, base-image drift, timestamps. If prod is rebuilt rather than promoted, staging tested a different artifact and your test evidence is void. Immutable digest-referenced artifacts also make rollback and audit trivial.

### 2. Explain keyless signing with cosign.

The pipeline authenticates via its OIDC token; Fulcio issues a short-lived certificate binding the signing key to that workflow identity; the signature and cert go to the Rekor transparency log. Verification checks the signature plus the builder identity/issuer — no long-lived private keys to manage or leak.

### 3. What are the highest-value pipeline hardening controls?

OIDC federation instead of stored cloud secrets; pinning third-party actions to SHAs; ephemeral isolated runners; least-privilege job token permissions; CODEOWNERS on workflow files; artifact signing with deploy-time verification; and secret scanning with push protection. Together they address the common real-world pipeline attacks.

### 4. How do DORA metrics guide pipeline investment?

Long lead time points at slow CI or approval queues; high change-failure rate points at test coverage or canary gaps; slow restore time points at rollback automation. Measuring per-team from pipeline events turns delivery debates into an engineering optimization with baselines.

## Certification alignment

- AZ-400 - Design and implement build and release pipelines, dependency scanning
- CKS - Supply chain security: image signing, SBOM, admission verification
- GitHub Advanced Security certification - secret scanning, code scanning

## References

- SLSA framework (slsa.dev) - supply-chain levels and provenance
- Sigstore documentation: cosign, Fulcio, Rekor
- OWASP CI/CD Security Top 10

## Suggested video search

CI/CD pipeline security SLSA SBOM cosign signing supply chain

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
