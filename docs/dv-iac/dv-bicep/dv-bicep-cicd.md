---
id: 'dv-bicep-cicd'
title: 'Pipeline-Driven Azure Deployments'
level: 'Advanced'
forest: 'DevOps & IaC'
tree: 'Infrastructure as Code'
branch: 'Bicep & Azure-Native IaC'
---

# Pipeline-Driven Azure Deployments

**Level:** Advanced
**Tree:** [Infrastructure as Code](../README.md)
**Branch:** [Bicep & Azure-Native IaC](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Pipeline-Driven Azure Deployments

Enterprise Azure delivery treats every environment change as a pipeline artifact: pull request, automated checks, preview, approval, deployment, verification. The pattern applies equally to GitHub Actions and Azure DevOps.

**Authentication** is the first architectural decision. The modern standard is **workload identity federation (OIDC)**: the pipeline exchanges its runner token for an Entra token against an app registration or managed identity with federated credentials scoped to a specific repo, branch, or environment. No client secrets exist to rotate or leak — a direct SC-100-relevant control. Service connections in Azure DevOps and azure/login in GitHub both support it.

**Environment promotion**: identical template, different parameter files (.bicepparam or tfvars) per environment; environments protected by required reviewers, branch policies, and deployment gates (health checks, change-window checks). Secrets never live in YAML — they come from Key Vault at runtime via managed identity.

**Safety mechanisms**: what-if/plan output attached to the PR; policy checks (PSRule for Azure, OPA) on compiled templates; deployment to a canary resource group or slot first; automatic rollback by redeploying the previous artifact version (made trivial because templates are immutable build artifacts). Deployment history at each scope provides an audit trail tying every change to a commit and approver — the evidence chain auditors ask for under ISO 27001 change management.

Anti-patterns to eliminate: personal access tokens with broad scopes, shared service principals with Owner across all subscriptions, pipelines that build templates at deploy time instead of promoting a tested artifact, and click-ops hotfixes that bypass the pipeline and create drift.

## Architecture and flow

```mermaid
flowchart TD
  PR[Pull Request] --> CHK[CI: lint + build + PSRule + what-if comment]
  CHK --> APPR[Reviewer Approval]
  APPR --> ART[Immutable Artifact: compiled template + params]
  ART --> DEV[Deploy Dev - auto]
  DEV --> TEST[Smoke Tests]
  TEST --> GATE[Environment Gate: reviewers + change window]
  GATE --> PROD[Deploy Prod via OIDC federated identity]
  PROD --> VERIFY[Post-deploy verification + alerts]
```

## Commands

### Command 1

Create a federated credential trusting a specific GitHub environment

```text
az ad app federated-credential create --id <appId> --parameters '{"name":"gh-prod","issuer":"https://token.actions.githubusercontent.com","subject":"repo:corp/platform:environment:prod","audiences":["api://AzureADTokenExchange"]}'
```

### Command 2

Deploy the compiled artifact with a traceable deployment name

```text
az deployment group create --resource-group rg-app --template-file build/main.json --parameters build/prod.parameters.json --name deploy-$BUILD_ID
```

### Command 3

Review recent deployment history for audit

```text
az deployment group list --resource-group rg-app --query '[0:5].{name:name,state:properties.provisioningState,ts:properties.timestamp}' -o table
```

### Command 4

Check recent Azure DevOps pipeline runs

```text
az pipelines runs list --project Platform --pipeline-ids 42 --top 5 -o table
```

## Automation scripts

### deploy-bicep.yml

```yaml
# GitHub Actions: gated Bicep deployment with OIDC
name: deploy-infra
on:
  push:
    branches: [main]
    paths: ['infra/**']
permissions:
  id-token: write
  contents: read
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: azure/login@v2
        with:
          client-id: \${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: \${{ secrets.AZURE_TENANT_ID }}
          subscription-id: \${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - name: What-if
        run: |
          az deployment group what-if \
            --resource-group rg-app-prod \
            --template-file infra/main.bicep \
            --parameters infra/prod.bicepparam
  deploy:
    needs: validate
    runs-on: ubuntu-latest
    environment: prod   # required reviewers configured on the environment
    steps:
      - uses: actions/checkout@v4
      - uses: azure/login@v2
        with:
          client-id: \${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: \${{ secrets.AZURE_TENANT_ID }}
          subscription-id: \${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - name: Deploy
        run: |
          az deployment group create \
            --resource-group rg-app-prod \
            --template-file infra/main.bicep \
            --parameters infra/prod.bicepparam \
            --name deploy-\${{ github.run_number }}
```

## Lab

**Objective:** Build a two-stage OIDC-authenticated pipeline deploying Bicep to dev automatically and prod behind an approval.

### Steps

1. Create an app registration with federated credentials for repo branch main (dev) and environment prod.
2. Assign it Contributor on the dev RG and a narrower custom role on prod.
3. Create GitHub environments dev and prod; add a required reviewer on prod.
4. Commit the workflow with validate (what-if) and deploy jobs per environment.
5. Push a change; confirm dev deploys automatically and prod waits for approval.
6. Approve and verify the prod deployment history entry links to the commit SHA.

### Validation

No client secret exists on the app registration (only federated credentials).,Prod job shows 'Waiting for review' until approved.,az deployment group list shows the run-numbered deployment with succeeded state.

## Operational automation

## Hardening the pipeline itself

- Scope federated credentials to environment-level subjects so a dev-branch run can never mint a prod token.
- Add **PSRule for Azure** and secret scanning as required checks; block merge on failure.
- Emit deployment annotations to Azure Monitor so incident timelines correlate with releases.
- Nightly drift detection: what-if against main; non-empty diff opens an issue automatically.
- Protect the workflow files with CODEOWNERS so pipeline changes need platform-team review.

## Troubleshooting

### Scenario 1: AADSTS70021 no matching federated identity record

**Likely cause:** The OIDC subject claim (repo, branch, environment) does not exactly match the federated credential subject

**Resolution:** Print the token claims in a debug step, then align the credential subject string exactly, including environment: vs ref: forms

### Scenario 2: Pipeline succeeds but prod resources differ from the template

**Likely cause:** Out-of-band portal changes after deployment (drift)

**Resolution:** Run scheduled what-if drift checks, restrict portal write access with PIM plus deployment-stack deny settings, and re-align by redeploying the artifact

### Scenario 3: Deployment fails only in prod with authorization errors

**Likely cause:** Prod identity intentionally holds a narrower custom role missing a new action introduced by the template

**Resolution:** Diff the required actions from the error against the custom role, extend the role via change control, and record why the action is needed

## Interview questions

### 1. Why is workload identity federation superior to service principal secrets in pipelines?

There is no stored credential: the runner's OIDC token is exchanged for a short-lived Entra token only when the issuer, repo, branch/environment subject, and audience all match. Nothing to leak, nothing to rotate, and trust is scoped per environment, so compromising a dev workflow cannot yield prod tokens.

### 2. How do you implement rollback for infrastructure deployments?

Because artifacts are immutable and versioned, rollback is redeploying the previous artifact. For data-bearing resources, rollback plans include restore points and feature-flag decoupling so infra rollback does not lose data. Deployment history plus tagged releases make the previous-known-good unambiguous.

### 3. Where do policy checks belong: pipeline or platform?

Both. Pipeline checks (PSRule, OPA on plans) fail fast with developer-friendly feedback before anything ships; platform enforcement (Azure Policy deny) is the guarantee that catches anything bypassing pipelines. Pipeline-only enforcement is advisory; platform-only enforcement gives slow, opaque failures.

### 4. How do you keep pipeline identities least-privileged?

One identity per environment, roles scoped to the target RGs, custom roles rather than Contributor where feasible, no subscription Owner ever, federated subjects locked to protected branches/environments, and periodic access reviews of pipeline identities exactly as for humans.

## Certification alignment

- AZ-400 - Design and implement release pipelines with approvals and gates
- AZ-305 - Design deployment automation and governance
- SC-100 - Secure DevOps and workload identity strategy

## References

- Microsoft Learn: Workload identity federation for GitHub Actions
- Microsoft Learn: PSRule for Azure
- Azure Well-Architected Framework: Operational excellence - safe deployment practices

## Suggested video search

GitHub Actions Azure OIDC workload identity federation Bicep deployment pipeline

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
