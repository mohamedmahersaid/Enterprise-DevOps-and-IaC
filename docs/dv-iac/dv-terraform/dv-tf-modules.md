---
id: 'dv-tf-modules'
title: 'Terraform Modules & Enterprise Patterns'
level: 'Enterprise'
forest: 'DevOps & IaC'
tree: 'Infrastructure as Code'
branch: 'Terraform'
---

# Terraform Modules & Enterprise Patterns

**Level:** Enterprise
**Tree:** [Infrastructure as Code](../README.md)
**Branch:** [Terraform](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Terraform Module Design at Scale

Modules are Terraform's unit of reuse and the backbone of a platform engineering offering. A well-designed module is a product: versioned, documented, tested, and consumed through a **registry** (Terraform Cloud private registry, Azure DevOps/GitHub with SemVer git tags).

Design principles: keep modules **thin and composable** — a module should own one cohesive concern (a VNet with subnets and NSGs; an AKS cluster with its diagnostics), not an entire landing zone in one blob. Expose intent-based variables with sensible defaults and strong **validation blocks**; return rich outputs so modules compose. Avoid provider blocks inside reusable modules (pass providers from the root), never hardcode names — accept a naming/tagging object so corporate standards flow through. Use **for_each over count** for stable addressing, and guard against breaking changes: removing a variable or renaming resources is a major version bump.

Testing ladder: terraform validate and fmt in pre-commit; **tflint** and **checkov/trivy** for lint and security; **terraform test** (native since 1.6) with run blocks asserting plan and apply behavior against ephemeral resources; integration tests in a sandbox subscription on a schedule.

Consumption model: application teams call approved modules with pinned versions (source = registry, version = ~> 2.1). A renovate-style bot raises PRs for module updates so estates do not fossilize. Combined with policy-as-code gates (OPA, Sentinel, or Azure Policy at deploy time), this creates a paved road: teams move fast inside guardrails, and platform engineers evolve standards in one place rather than in five hundred copied snippets.

## Architecture and flow

```mermaid
flowchart TD
  PR[Module PR] --> CI[CI: fmt + validate + tflint + trivy + terraform test]
  CI -->|pass| TAG[SemVer Tag v2.1.0]
  TAG --> REG[(Private Module Registry)]
  REG --> A1[App Team 1 root module]
  REG --> A2[App Team 2 root module]
  A1 --> PLAN[Pipeline plan + OPA policy gate]
  PLAN -->|approval| APPLY[Apply to Prod]
  BOT[Update Bot] -->|version PRs| A1
```

## Commands

### Command 1

Run native .tftest.hcl test suites with plan/apply assertions

```text
terraform test
```

### Command 2

Lint all modules with provider-specific rulesets

```text
tflint --init && tflint --recursive
```

### Command 3

Generate module input/output documentation

```text
terraform-docs markdown table . > README.md
```

### Command 4

Scan Terraform code for security misconfigurations

```text
trivy config --severity HIGH,CRITICAL .
```

## Automation scripts

### module-ci.yml

```yaml
# GitHub Actions CI for a Terraform module
name: module-ci
on:
  pull_request:
    paths: ['**.tf', '**.tftest.hcl']
permissions:
  contents: read
  id-token: write
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.9.5
      - name: Format check
        run: terraform fmt -check -recursive
      - name: Init and validate
        run: |
          terraform init -backend=false
          terraform validate
      - name: Lint
        uses: terraform-linters/setup-tflint@v4
      - run: tflint --recursive --format compact
      - name: Security scan
        uses: aquasecurity/trivy-action@0.24.0
        with:
          scan-type: config
          severity: HIGH,CRITICAL
          exit-code: '1'
      - name: Azure OIDC login
        uses: azure/login@v2
        with:
          client-id: \${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: \${{ secrets.AZURE_TENANT_ID }}
          subscription-id: \${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - name: Terraform test
        run: terraform test
```

## Lab

**Objective:** Author, test, and version a reusable VNet module consumed by a root configuration at a pinned version.

### Steps

1. Create a module with variables (name prefix, address space, subnet map, tags object) including validation blocks.
2. Add outputs for VNet ID and a subnet name-to-ID map.
3. Write a .tftest.hcl suite asserting subnet count and CIDR math from a plan run.
4. Push to a git repo and tag v1.0.0.
5. Consume it from a root module via git source with ref=v1.0.0 and apply.
6. Release v1.1.0 adding an NSG option; bump the root pin and show the plan changes only the new resource.

### Validation

terraform test passes all assertions.,Root plan with v1.0.0 pins reproduces identically on re-run.,Version bump to v1.1.0 shows additive-only plan output.

## Operational automation

## Module lifecycle automation

- CI on every module PR: fmt, validate, tflint, trivy, terraform test; release pipeline tags SemVer and publishes to the registry.
- **Renovate/Dependabot** raises version-bump PRs in consumer repos with changelog links.
- **OPA/Conftest** policies in consumer pipelines verify only registry modules at pinned versions are used (no ad-hoc resources for governed types).
- Nightly integration environment applies the module matrix against a sandbox subscription and destroys it, catching provider regressions early.

## Troubleshooting

### Scenario 1: Count/for_each error: value depends on resource attributes not known until apply

**Likely cause:** Module iterates over computed values (IDs) rather than known keys

**Resolution:** Key for_each maps on user-supplied names, not resource outputs; restructure so map keys are static and only values are computed

### Scenario 2: Consumer upgrade to a new module version wants to destroy resources

**Likely cause:** Module renamed internal resource addresses without moved blocks — a breaking change shipped as a minor

**Resolution:** Add moved blocks inside the module for renamed addresses, release a patch, and adopt a policy that address changes require a major version

### Scenario 3: Module works in dev root but fails in another with provider configuration errors

**Likely cause:** Provider block declared inside the shared module conflicting with the consumer's provider setup

**Resolution:** Remove provider blocks from the reusable module, declare required_providers only, and pass aliased providers explicitly from each root

## Interview questions

### 1. What makes a Terraform module 'enterprise-grade'?

Single cohesive responsibility, SemVer with a changelog, validation on inputs, no embedded providers or hardcoded names, rich outputs, generated docs, automated tests (lint, security scan, terraform test), registry distribution, and a deprecation policy — treated as a product with consumers, not a snippet.

### 2. How do you roll out a breaking module change across 100 consumers?

Ship it as a major version so nobody is force-upgraded; include moved blocks to prevent recreates where possible; publish a migration guide; drive adoption with bot-raised PRs batched per team; and after a deprecation window enforce minimum versions with a pipeline policy check.

### 3. for_each versus count?

count indexes resources numerically, so inserting or removing an element shifts addresses and forces recreates. for_each keys resources by stable map keys, making adds/removes surgical. count remains for genuinely identical replicas or boolean-style conditional creation.

### 4. How do policy-as-code and modules interact?

Modules are the paved road (make the right thing easy); policy is the guardrail (make the wrong thing impossible). OPA/Sentinel in the pipeline checks plans — allowed SKUs, mandatory tags, registry-only modules — and cloud-side policy (Azure Policy/SCP) backstops anything bypassing pipelines.

## Certification alignment

- HashiCorp Terraform Associate 003 - modules, registry, and workflow
- AZ-305 - design deployment standards and platform engineering approach
- CKS - comparative: supply-chain thinking applied to IaC

## References

- HashiCorp: Module creation best practices and standard module structure
- HashiCorp documentation: terraform test framework
- Google Cloud / Azure CAF guidance on Terraform landing zone modules

## Suggested video search

Terraform module design best practices private registry terraform test

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
