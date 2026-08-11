---
id: 'dv-bicep-fundamentals'
title: 'Bicep Language & Deployment Model'
level: 'Intermediate'
forest: 'DevOps & IaC'
tree: 'Infrastructure as Code'
branch: 'Bicep & Azure-Native IaC'
---

# Bicep Language & Deployment Model

**Level:** Intermediate
**Tree:** [Infrastructure as Code](../README.md)
**Branch:** [Bicep & Azure-Native IaC](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Bicep Fundamentals

Bicep is Azure's domain-specific IaC language that transpiles to ARM JSON and deploys through Azure Resource Manager. Because ARM is the deployment engine, Bicep needs **no state file** — ARM compares the template against the actual resource properties each deployment, which removes the entire state-management problem class Terraform carries (at the cost of weaker delete semantics).

Core language: resource declarations with strongly typed API versions, param with decorators (@allowed, @minLength, @secure), var for computed values, output for cross-deployment wiring, and loops/conditions via for and if expressions. **Modules** are just Bicep files referenced by path or from a **registry** (ACR-backed, br: references) or template specs. Existing resources are referenced read-only with the existing keyword — the idiomatic way to attach a subnet or Key Vault owned by another deployment.

Deployments target four scopes — resource group, subscription, management group, tenant — so a single Bicep entry point can create subscriptions' worth of governance (policy assignments, role assignments, resource groups) in one pass, which is exactly how Azure Landing Zones Bicep works.

Operationally: **what-if** previews changes before deploy (the plan analogue); deployment **modes** are Incremental (default; leaves unmanaged resources alone) and Complete (deletes resources absent from the template — powerful and dangerous, resource-group scope only). **Deployment stacks** are the modern answer to lifecycle management, tracking managed resources and supporting deny settings plus cleanup of removed resources.

Choose Bicep when the estate is Azure-only and you want first-class day-zero support for new Azure features; choose Terraform for multi-cloud estates or where its ecosystem (providers for SaaS, Kubernetes, GitHub) matters.

## Architecture and flow

```mermaid
flowchart TD
  B[main.bicep] -->|transpile| J[ARM JSON]
  B --> M1[module network.bicep]
  B --> M2[br:acr.azurecr.io/modules/aks:1.4.0]
  J --> ARM[Azure Resource Manager]
  ARM -->|what-if diff| PREVIEW[Change Preview]
  ARM -->|incremental deploy| AZ[Azure Resources]
  STACK[Deployment Stack] -. tracks + denySettings .-> AZ
```

## Commands

### Command 1

Preview changes before deploying (plan equivalent)

```text
az deployment group what-if --resource-group rg-app --template-file main.bicep --parameters main.bicepparam
```

### Command 2

Deploy at subscription scope (resource groups, policy, RBAC)

```text
az deployment sub create --location westeurope --template-file platform.bicep
```

### Command 3

Transpile to ARM JSON and lint against best-practice rules

```text
bicep build main.bicep && bicep lint main.bicep
```

### Command 4

Deploy as a stack with cleanup and delete protection

```text
az stack group create --name app-stack --resource-group rg-app --template-file main.bicep --action-on-unmanage deleteResources --deny-settings-mode denyDelete
```

## Automation scripts

### webapp-baseline.bicep

```bicep
// Baseline web app with plan, HTTPS-only, and diagnostics
@description('Workload name used in resource names')
@minLength(3)
@maxLength(12)
param workload string

@allowed(['dev', 'test', 'prod'])
param env string

param location string = resourceGroup().location
param logAnalyticsId string

var planSku = env == 'prod' ? 'P1v3' : 'B1'
var baseName = toLower('\u0024{workload}-\u0024{env}')

resource plan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: 'asp-\u0024{baseName}'
  location: location
  sku: { name: planSku }
  properties: { reserved: true }
}

resource site 'Microsoft.Web/sites@2023-12-01' = {
  name: 'app-\u0024{baseName}'
  location: location
  identity: { type: 'SystemAssigned' }
  properties: {
    serverFarmId: plan.id
    httpsOnly: true
    siteConfig: {
      minTlsVersion: '1.2'
      ftpsState: 'Disabled'
      linuxFxVersion: 'DOTNETCORE|8.0'
    }
  }
}

resource diag 'Microsoft.Insights/diagnosticSettings@2021-05-01-preview' = {
  name: 'diag-\u0024{baseName}'
  scope: site
  properties: {
    workspaceId: logAnalyticsId
    logs: [ { categoryGroup: 'allLogs', enabled: true } ]
    metrics: [ { category: 'AllMetrics', enabled: true } ]
  }
}

output principalId string = site.identity.principalId
output hostname string = site.properties.defaultHostName
```

## Lab

**Objective:** Build a modular Bicep deployment with what-if gating and verify identity-based wiring between resources.

### Steps

1. Author a network module (VNet + subnet) and a web app module accepting a subnet ID for VNet integration.
2. Compose both from main.bicep with a .bicepparam file per environment.
3. Run what-if and review the predicted changes.
4. Deploy to a resource group; grant the app's managed identity Key Vault Secrets User via a role assignment resource in Bicep.
5. Change a property (SKU) and re-run what-if to see a Modify-only diff.
6. Redeploy the same template and confirm idempotency (no changes).

### Validation

what-if output lists Create on first run and NoChange on identical re-run.,Web app shows VNet integration to the module-created subnet.,Role assignment exists for the site's system-assigned identity on the vault.

## Operational automation

## Bicep in delivery pipelines

- Pipeline stages: bicep lint and build, PSRule for Azure well-architected checks, what-if posted as a PR comment, manual approval, deploy.
- Publish shared modules to an **ACR Bicep registry** with SemVer tags; consumers reference br: paths pinned to versions.
- Use **deployment stacks** for app lifecycles so removing a resource from the template removes it from Azure under change control.
- Subscription-vending: a subscription-scope Bicep entry point creates RGs, budgets, policy, and RBAC for every new landing zone.

## Troubleshooting

### Scenario 1: Deployment succeeds but a resource was not updated as expected

**Likely cause:** Incremental mode only sets properties present in the template; omitted properties keep existing values, and some (like tags) merge unexpectedly

**Resolution:** Declare desired properties explicitly, review with what-if, and consider deployment stacks for authoritative lifecycle

### Scenario 2: InvalidTemplateDeployment citing API version or property not found

**Likely cause:** Resource API version too old/new for the property being set

**Resolution:** Check the ARM template reference for the property's supported API versions and align the resource declaration; run bicep upgrade guidance via linter

### Scenario 3: Cross-module reference fails with 'resource not found' during deployment

**Likely cause:** Implicit dependency missing because a name string was passed instead of a resource reference/ID output

**Resolution:** Pass module outputs (IDs) rather than constructed names so Bicep infers dependsOn, or add explicit dependsOn where inference is impossible

## Interview questions

### 1. Why does Bicep not need a state file, and what is the trade-off?

ARM is the source of truth — every deployment diffs the template against live resource properties. The trade-off is lifecycle: plain incremental deployments never delete removed resources, so cleanup needs Complete mode or, in the modern approach, deployment stacks that track and prune managed resources.

### 2. Bicep versus Terraform for an Azure-only enterprise?

Bicep: zero state operations, same-day support for new Azure API versions, native what-if, free tooling, subscription/MG scope deployments for governance. Terraform: multi-cloud and SaaS providers, mature module ecosystem, plan-file-based approvals. Many enterprises use Terraform for landing-zone plumbing and either for workloads — the deciding factors are cloud scope and team skills.

### 3. What are deployment stacks and what problem do they solve?

A stack is a management resource that records the set of resources a deployment manages, supports denySettings to block out-of-band writes or deletes, and applies actionOnUnmanage so resources dropped from the template are deleted or detached — bringing Terraform-like lifecycle semantics to native Azure deployments.

### 4. How do you preview and gate Bicep changes in CI/CD?

Run what-if against each target scope and publish the diff to the PR; fail the pipeline on delete operations unless explicitly acknowledged; layer PSRule/policy checks over the compiled template; deploy only the approved commit with environment-protected pipeline stages.

## Certification alignment

- AZ-104 - Deploy resources by using ARM templates and Bicep
- AZ-305 - Design an IaC and deployment strategy
- AZ-400 - Implement infrastructure as code in pipelines

## References

- Microsoft Learn: Bicep documentation and best practices
- Microsoft Learn: Deployment stacks overview
- Azure Landing Zones ALZ-Bicep repository (Azure on GitHub)

## Suggested video search

Bicep tutorial modules what-if deployment stacks AZ-104

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
