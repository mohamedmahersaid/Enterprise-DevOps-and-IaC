---
id: 'dv-tf-state'
title: 'Terraform State & Backends'
level: 'Advanced'
forest: 'DevOps & IaC'
tree: 'Infrastructure as Code'
branch: 'Terraform'
---

# Terraform State & Backends

**Level:** Advanced
**Tree:** [Infrastructure as Code](../README.md)
**Branch:** [Terraform](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Terraform State Management

Terraform's **state file** maps configuration addresses to real resource IDs and caches attributes, letting plan compute a diff between desired and actual. State is the single most operationally sensitive artifact in a Terraform estate: it contains secrets in plaintext (database passwords, keys emitted by providers), and corrupting or losing it orphans infrastructure.

Production rules: never use local state. Use a **remote backend** — Azure Storage with blob lease-based locking, S3 with DynamoDB (or the newer S3 native lockfile) locking, GCS, or Terraform Cloud/Enterprise which adds runs, RBAC, and policy. Enable versioning and soft delete on the backing store so state can be rolled back; encrypt at rest; restrict access tightly since reading state equals reading secrets.

**Locking** prevents concurrent applies from interleaving writes. A stuck lock (crashed pipeline) is cleared with terraform force-unlock only after confirming no run is active. **Workspaces** give multiple state instances per configuration but are a weak isolation mechanism; enterprises prefer separate state per environment via directory layout or separate backend keys, so blast radius and permissions differ per environment.

Surgical state operations: terraform state mv relocates addresses during refactors (or the moved block, which is declarative and reviewable), terraform import / import blocks adopt existing resources, terraform state rm forgets a resource without destroying it. Drift is detected with terraform plan -refresh-only and reconciled deliberately.

Split state by blast radius: network, identity, and each application in separate root modules, wired together with terraform_remote_state or, better, data sources — keeping any single apply small, fast, and reviewable.

## Architecture and flow

```mermaid
flowchart TD
  DEV[Engineer / Pipeline] -->|terraform plan/apply| CORE[Terraform Core]
  CORE --> P1[AzureRM Provider]
  CORE --> P2[AWS Provider]
  CORE <--> SB[(Remote Backend: Azure Blob + Lease Lock)]
  SB --> V[Versioning + Soft Delete]
  CORE -->|diff| PLAN[Execution Plan]
  PLAN -->|approved| APPLY[Apply -> Real Infrastructure]
```

## Commands

### Command 1

Initialize with an environment-specific backend configuration

```text
terraform init -backend-config=env/prod.backend.hcl
```

### Command 2

Detect drift between state and real infrastructure without proposing changes

```text
terraform plan -refresh-only
```

### Command 3

Move a resource address during a module refactor without recreate

```text
terraform state mv 'azurerm_subnet.app' 'module.network.azurerm_subnet.app'
```

### Command 4

Clear a stale lock after verifying no apply is running

```text
terraform force-unlock 7f9c1a2b-3d4e-5f60-7a8b-9c0d1e2f3a4b
```

## Automation scripts

### backup_tfstate.sh

```bash
#!/usr/bin/env bash
# Snapshots remote state to a timestamped local backup before risky operations
set -euo pipefail
OUT_DIR="\${1:-state-backups}"
mkdir -p "\$OUT_DIR"
STAMP=\$(date -u +%Y%m%dT%H%M%SZ)
FILE="\$OUT_DIR/terraform-\$STAMP.tfstate"
if ! terraform state pull > "\$FILE"; then
  echo 'ERROR: state pull failed - check backend auth' >&2
  exit 1
fi
SERIAL=\$(grep -o '"serial": [0-9]*' "\$FILE" | head -n1)
echo "Backed up state (\$SERIAL) to \$FILE"
find "\$OUT_DIR" -name 'terraform-*.tfstate' -mtime +30 -delete
echo 'Pruned backups older than 30 days.'
```

## Lab

**Objective:** Migrate local state to a locked Azure Storage backend, then perform a zero-recreate refactor with moved blocks.

### Steps

1. Write a configuration creating a resource group and storage account with local state; apply it.
2. Create a dedicated state storage account with versioning, then add an azurerm backend block.
3. Run terraform init -migrate-state and confirm the blob exists.
4. Refactor the resources into a module and add moved blocks mapping old to new addresses.
5. Run terraform plan and confirm zero add/destroy.
6. Open two terminals, start an apply in one, and observe the lock error in the second.

### Validation

State blob visible in the container with version history enabled.,Post-refactor plan reports: 0 to add, 0 to change, 0 to destroy.,Concurrent plan fails with a state lock error naming the holder ID.

## Operational automation

## State operations in pipelines

- Backend config injected per environment from pipeline variables; never hardcoded.
- Pipelines run plan with -out and apply that exact plan file after approval, guaranteeing what was reviewed is what ships.
- Nightly drift job: terraform plan -refresh-only -detailed-exitcode; exit code 2 raises a ticket.
- State backups: scheduled state pull to an immutable container; retention aligned to change-management policy.
- Restrict force-unlock and state rm to a break-glass pipeline with mandatory approval.

## Troubleshooting

### Scenario 1: Error acquiring the state lock

**Likely cause:** A previous run crashed leaving the lease/lock record, or another apply is genuinely running

**Resolution:** Check pipeline history for active runs; if none, terraform force-unlock with the printed ID; on Azure also break the blob lease if orphaned

### Scenario 2: Plan wants to destroy and recreate everything after a refactor

**Likely cause:** Resource addresses changed (moved into modules or renamed) so Terraform sees new resources

**Resolution:** Add moved blocks or run terraform state mv for each address before planning; verify with plan showing no destroy

### Scenario 3: State file contains a resource that no longer exists in the cloud

**Likely cause:** Resource deleted out-of-band via portal or another tool

**Resolution:** Run terraform plan -refresh-only and apply the refresh, or terraform state rm the address if it must be forgotten; then close the drift source with deny policies on manual changes

## Interview questions

### 1. Why does Terraform need state at all when it could query the cloud each run?

State maps config addresses to real IDs (multiple identical resources can exist), stores dependency ordering for destroys, caches attributes for performance and cross-resource references, and records metadata like provider versions. Pure API scanning cannot tell which of two identical VMs the config owns.

### 2. How do you structure state for a 50-team platform?

Separate root modules and state per domain and environment — network, identity, per-app — each with its own backend key and pipeline permissions. Cross-stack references via data sources rather than one mega-state; this bounds blast radius, keeps plans fast, and lets RBAC differ between prod and dev state.

### 3. State contains secrets — how do you mitigate?

Treat the backend as a secret store: encryption at rest, tight RBAC, no developer read access in prod, audit logging, versioning for recovery. Reduce secret material by using ephemeral resources/write-only arguments where the provider supports them, and fetch secrets at runtime from Key Vault instead of passing them through Terraform.

### 4. moved block versus terraform state mv?

moved blocks are declarative, live in code, are visible in review, and execute during plan/apply — the right tool for refactors shipped to many environments. state mv is imperative surgery on one state, useful ad hoc but invisible to review and easy to fat-finger.

## Certification alignment

- HashiCorp Terraform Associate 003 - manage state, backends, workspaces
- AZ-305 - design an IaC strategy for landing zones
- AWS SAA-C03 - IaC concepts within deployment design

## References

- HashiCorp documentation: State, backends, and locking
- HashiCorp documentation: Refactoring with moved blocks
- Microsoft Learn: Store Terraform state in Azure Storage

## Suggested video search

Terraform state deep dive remote backend locking import moved blocks

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
