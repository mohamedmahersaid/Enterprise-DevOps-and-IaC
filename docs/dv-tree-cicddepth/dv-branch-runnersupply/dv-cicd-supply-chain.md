---
id: 'dv-cicd-supply-chain'
title: 'Software Supply Chain Integrity in CI/CD: Provenance, SLSA, SBOM and Dependency Confusion'
level: 'Expert'
forest: 'DevOps & IaC'
tree: 'CI/CD Engineering Depth'
branch: 'Runner Security and Software Supply Chain'
---

# Software Supply Chain Integrity in CI/CD: Provenance, SLSA, SBOM and Dependency Confusion

**Level:** Expert
**Tree:** [CI/CD Engineering Depth](../README.md)
**Branch:** [Runner Security and Software Supply Chain](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Software Supply Chain Integrity in CI/CD: Provenance, SLSA, SBOM and Dependency Confusion

Supply chain security asks a question ordinary testing does not: **can you prove this artefact came from the source you think it did, built by a process you trust?** Signing the artefact answers only part of it.

## Provenance is the claim that matters

A signature proves an artefact has not changed since signing. **Provenance** is a signed statement describing **how it was produced** - which source commit, which builder, which build parameters, at what time.

The distinction is practical. A signature confirms the artefact you have is the artefact that was signed. Provenance lets you verify it was built from the expected commit by the expected system, which is what detects an artefact built from modified source or on a compromised builder.

**SLSA** frames this as levels of increasing rigour, and the progression is useful even if the labels are not: scripted builds, then signed provenance, then builds on a **hardened builder** the submitter cannot influence, and ultimately a **non-falsifiable** provenance chain. Most organisations gain the majority of the benefit by reaching signed provenance from a trusted builder.

## SBOM answers a different question

An **SBOM** enumerates the components in an artefact. Its value is not preventing anything - it is **answering questions after the fact**. When a vulnerability is disclosed in a widely used library, the question is which of your artefacts contain it, and without an SBOM that takes days of investigation.

An SBOM is only useful if it is **generated at build time**, when the actual resolved dependency tree is known, and **stored where it can be queried across every artefact**. An SBOM generated later by scanning is an approximation, and one sitting unqueried in a bucket answers nothing.

## Dependency confusion exploits resolution order

If a build resolves packages from both a public registry and an internal one, and an attacker publishes a package to the public registry using the **same name as one of your internal packages** with a higher version number, many package managers will prefer it - and the build pulls attacker code.

The defences are specific: **scoped or namespaced internal packages**, configuring the package manager so internal names resolve **only** from the internal registry, and using a **pull-through proxy** that will not substitute a public package for a known internal name.

## Pinning and lock files apply the same discipline

A dependency specified as a range resolves to whatever is current at build time, so two builds of the same commit can differ. **Lock files** make dependency resolution reproducible, and committing them is the same argument as the Terraform lock file - identical input should produce identical output.

For build-time dependencies such as base images and actions, pinning by **digest or commit SHA** rather than a mutable tag closes the equivalent gap.

## Verification has to happen somewhere

Producing provenance without verifying it achieves nothing. Verification belongs at the point of deployment - an admission controller checking that an image carries provenance from the expected builder and source repository, which is where this connects to Kubernetes admission policy. Signing in CI and never checking at deploy time is a common and comfortable half-measure.

## Architecture and flow

```mermaid
flowchart TD
    A["Can you prove this artefact came from the source you think?"] --> B[Signature]
    B --> C["Proves it has not CHANGED since signing"]
    A --> D[PROVENANCE]
    D --> E["Signed statement of HOW it was produced"]
    E --> F["source commit, builder, parameters, time"]
    F --> G["Detects an artefact built from MODIFIED SOURCE"]
    F --> H["Detects a build on a COMPROMISED builder"]
    I[SLSA levels] --> J["scripted build, then signed provenance"]
    J --> K["then a HARDENED builder the submitter cannot influence"]
    K --> L["Most value arrives at signed provenance from a trusted builder"]
    M[SBOM] --> N["Enumerates components - prevents NOTHING"]
    N --> O["Answers: which artefacts contain the newly-disclosed CVE?"]
    O --> P["Must be generated AT BUILD TIME - resolved tree is known then"]
    P --> Q["And stored where it can be QUERIED across all artefacts"]
    Q --> R["An SBOM nobody can query answers nothing"]
    S[Dependency confusion] --> T["Build resolves from public AND internal registries"]
    T --> U["Attacker publishes your INTERNAL NAME publicly, higher version"]
    U --> V["Package manager prefers it - build pulls attacker code"]
    V --> W["Defend: scoped names, internal-only resolution, pull-through proxy"]
    X[Verification] --> Y["Producing provenance without CHECKING it achieves nothing"]
    Y --> Z["Verify at DEPLOY time - admission controller checks builder + repo"]
```

## Commands

### Command 1

Sign an artefact so tampering after the fact is detectable

```text
cosign sign --key cosign.key IMAGE
```

### Command 2

Verify a signature - producing signatures without verifying them achieves nothing

```text
cosign verify --key cosign.pub IMAGE
```

### Command 3

Attach a signed provenance attestation describing how the artefact was built

```text
cosign attest --predicate provenance.json --type slsaprovenance IMAGE
```

### Command 4

Verify provenance, which checks the builder and source rather than only integrity

```text
cosign verify-attestation --type slsaprovenance --key cosign.pub IMAGE
```

### Command 5

Generate an SBOM at build time when the resolved dependency tree is actually known

```text
syft IMAGE -o spdx-json > sbom.json
```

### Command 6

Scan a stored SBOM against current vulnerability data without rebuilding the artefact

```text
grype sbom:sbom.json
```

### Command 7

Which registries the package manager resolves from - the input to dependency confusion risk

```text
npm config get registry && cat .npmrc 2>/dev/null | grep -i registry
```

### Command 8

Provenance attached to a container image by the builder

```text
docker buildx imagetools inspect IMAGE --format "{{json .Provenance}}"
```

## Automation scripts

### Supply chain posture and dependency confusion checker

```bash
#!/usr/bin/env bash
# Checks the supply chain gaps that matter: unpinned build inputs, missing lock
# files, dependency confusion exposure, and provenance produced but never verified.
set -uo pipefail
rc=0
DIR="${1:-.}"

echo "== dependency lock files (reproducible resolution) =="
found=0
for lf in package-lock.json yarn.lock pnpm-lock.yaml poetry.lock Pipfile.lock go.sum Gemfile.lock Cargo.lock; do
  if [ -f "${DIR}/${lf}" ]; then
    echo "  ${lf}: present"
    found=1
  fi
done

if [ "${found:-0}" -eq 0 ]; then
  # A manifest without a lock file means resolution varies per build.
  for mf in package.json requirements.txt go.mod Gemfile; do
    if [ -f "${DIR}/${mf}" ]; then
      echo "  ${mf} present but NO lock file"
      echo "    two builds of the same commit can resolve different dependencies"
      rc=1
    fi
  done
fi

echo
echo "== dependency confusion exposure =="
if [ -f "${DIR}/package.json" ]; then
  # Unscoped internal-looking packages are the exposure.
  internal=$(grep -oE "\"@?[a-z0-9-]+/?[a-z0-9-]*\": *\"" "${DIR}/package.json" 2>/dev/null \
    | grep -vE "\"@" | head -10 || true)

  if [ -f "${DIR}/.npmrc" ]; then
    echo "  .npmrc present:"
    grep -iE "registry|scope" "${DIR}/.npmrc" 2>/dev/null | sed "s/^/    /"

    if ! grep -qE "^@[a-z0-9-]+:registry" "${DIR}/.npmrc" 2>/dev/null; then
      echo "    WARN: no scoped registry mapping"
      echo "          internal package names may resolve from the PUBLIC registry"
      rc=1
    fi
  else
    echo "  no .npmrc - all packages resolve from the default public registry"
    echo "    if any internal package name is unscoped, an attacker can publish it publicly"
    rc=1
  fi
fi

echo
echo "== unpinned build inputs =="
if [ -f "${DIR}/Dockerfile" ]; then
  grep -nE "^FROM " "${DIR}/Dockerfile" 2>/dev/null | while IFS=: read -r line content; do
    case "$content" in
      *@sha256:*) echo "  Dockerfile:${line} pinned by digest - good" ;;
      *:latest*)  echo "  Dockerfile:${line} uses :latest - reproducibility is impossible"; rc=1 ;;
      *)          echo "  Dockerfile:${line} tag-pinned only - a tag can be repointed" ;;
    esac
  done
fi

echo
echo "== SBOM generation in CI =="
if grep -rqiE "syft|cyclonedx|spdx|sbom" "${DIR}/.github/workflows" "${DIR}/.gitlab-ci.yml" 2>/dev/null; then
  echo "  SBOM generation referenced in CI"
  echo "  confirm it is STORED somewhere queryable across all artefacts, not just produced"
else
  echo "  no SBOM generation found"
  echo "    when a CVE lands, answering which artefacts contain it becomes days of work"
  rc=1
fi

echo
echo "== signing produced vs VERIFIED =="
signs=$(grep -rlciE "cosign sign|cosign attest" "${DIR}/.github/workflows" 2>/dev/null | grep -c . || true)
verifies=$(grep -rlciE "cosign verify" "${DIR}/.github/workflows" 2>/dev/null | grep -c . || true)
echo "  workflows signing: ${signs:-0}   verifying: ${verifies:-0}"

if [ "${signs:-0}" -gt 0 ] && [ "${verifies:-0}" -eq 0 ]; then
  echo "  GAP: artefacts are signed but nothing verifies them"
  echo "       verification belongs at DEPLOY time - otherwise signing achieves nothing"
  rc=1
fi
exit $rc
```

## Lab

**Objective:** Show a signature failing to detect a rebuilt artefact, then catch it with provenance, and exploit dependency confusion.

### Steps

1. Build and sign an artefact, verify the signature, and confirm verification succeeds.
2. Rebuild the same artefact from deliberately modified source, sign it with the same key, and confirm signature verification still passes - demonstrating a signature says nothing about origin.
3. Attach SLSA provenance recording the source commit and builder, then verify provenance and confirm the modified build is now detectable.
4. Generate an SBOM at build time, store it, and query across stored SBOMs to find which artefacts contain a specific library version.
5. Create an internal package with an unscoped name, publish a higher-numbered package of the same name to a public registry in a test setup, and confirm the build resolves the public one.
6. Fix it by scoping the package and configuring the package manager to resolve that scope only from the internal registry, then confirm resolution is correct.

### Validation

You have shown a valid signature on a maliciously rebuilt artefact, detected it with provenance, and reproduced then fixed dependency confusion.

## Operational automation

## Automating supply chain integrity

**Generate provenance, not only signatures.** A signature proves an artefact is unchanged since signing, which says nothing about whether it was built from the expected source on a trusted builder - provenance is what makes that verifiable.

**Verify at deploy time or the whole chain achieves nothing.** Signing in CI and never checking at admission is a comfortable half-measure; the verification is what actually blocks an untrusted artefact, and it belongs in an admission controller.

**Generate SBOMs at build time and store them somewhere queryable.** Their entire value is answering which artefacts contain a newly disclosed vulnerability, and an SBOM generated later by scanning is an approximation while one nobody can query answers nothing.

**Scope internal package names and resolve them only from the internal registry.** Dependency confusion works by publishing your internal name publicly with a higher version, and package managers frequently prefer it - the fix is resolution configuration, not vigilance.

## Troubleshooting

### Scenario 1: A signed artefact turned out to have been built from modified source

**Likely cause:** A signature only proves the artefact is unchanged since it was signed; it carries no information about the source or builder

**Resolution:** Produce and verify SLSA provenance recording the source commit and builder identity, so origin is verifiable rather than assumed

### Scenario 2: A newly disclosed CVE required days of investigation to find affected artefacts

**Likely cause:** No SBOM is generated at build time, so the resolved dependency tree of each artefact is unknown after the fact

**Resolution:** Generate SBOMs during the build when the resolved tree is known, and store them in a system that can be queried across all artefacts

### Scenario 3: A build began pulling an unexpected package from a public registry

**Likely cause:** Dependency confusion - an attacker published a package with the same name as an internal one at a higher version, and the resolver preferred it

**Resolution:** Use scoped package names and configure the package manager so that scope resolves only from the internal registry

### Scenario 4: Two builds of the same commit produced different artefacts

**Likely cause:** Dependencies are specified as ranges with no lock file, and base images or actions are referenced by mutable tags

**Resolution:** Commit lock files and pin base images by digest and actions by commit SHA so identical input produces identical output

## Interview questions

### 1. What does provenance give you that a signature does not?

Origin rather than integrity. A signature proves that the artefact you are holding is byte-for-byte the artefact that was signed, and that it has not been tampered with since - which is genuinely useful, but it says nothing at all about where it came from. If an attacker can get a build to run from modified source, or can compromise the build system itself, the resulting malicious artefact gets signed with your legitimate key through your legitimate process, and signature verification passes perfectly. Provenance is a signed statement describing how the artefact was produced: which source commit, which builder, which build parameters, at what time. That lets a verifier check not just that the artefact is intact but that it was built from the commit you expect, by the builder you trust. That is what detects the modified-source and compromised-builder cases, which are precisely the supply chain attacks that matter. SLSA formalises this as a progression, and while the level labels are less important than the underlying ideas, the sequence is useful: get builds scripted, then produce signed provenance, then move builds onto a hardened builder that the person submitting the build cannot influence.

### 2. What is dependency confusion and why does it work?

It exploits how package managers resolve a name when more than one registry could satisfy it. Many organisations have internal packages published to a private registry, and builds are configured to consult both that internal registry and the public one - because they obviously also need public packages. If an attacker learns the name of one of your internal packages, which is often visible in a public repository, a leaked lock file, or an error message, they can publish a package with exactly that name to the public registry with a very high version number. Many package managers, faced with the same name available from two sources, will prefer the higher version - and pull the attacker code into your build, where it executes with your build credentials. It works because the resolution behaviour is doing exactly what it was designed to do; nothing is malfunctioning. The defences are all about resolution configuration rather than vigilance: use scoped or namespaced names for internal packages so they cannot be squatted in the public namespace, configure the package manager so that scope resolves only from the internal registry, and use a pull-through proxy that will not substitute a public package for a name it knows to be internal.

### 3. What is the most common gap in a supply chain programme?

Producing artefacts and never verifying them. It is very common to find a pipeline that signs images, generates SBOMs and even attaches provenance - all the right activities - with nothing anywhere in the deployment path that actually checks any of it. That is a comfortable state to be in because every dashboard is green and the tooling is visibly present, but it provides essentially no protection: an attacker who pushes an unsigned or differently-signed image to the registry finds nothing standing in the way, because the signature was never a gate. Verification has to happen at the point where the artefact is consumed, which for most organisations means an admission controller in Kubernetes checking that the image carries a valid signature and provenance from the expected builder and source repository before it is allowed to run. That is where this topic connects directly to admission policy. The same applies to SBOMs - generating them is only half the work, and the value only materialises when they are stored somewhere that can be queried across every artefact you have shipped, so that when a vulnerability is disclosed you can answer the question in minutes rather than days.

## Certification alignment

- Certified Kubernetes Security Specialist (CKS)
- Azure AZ-400 - DevOps Engineer Expert
- AWS Certified DevOps Engineer - Professional
- SLSA framework and NIST SSDF secure software development practices

## References

- SLSA specification - build provenance and levels
- Sigstore and cosign documentation - signing and attestation
- CycloneDX and SPDX - SBOM formats and generation
- NIST SP 800-218 Secure Software Development Framework

## Suggested video search

software supply chain SLSA provenance attestation sigstore cosign SBOM dependency confusion lock files verification tutorial

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
