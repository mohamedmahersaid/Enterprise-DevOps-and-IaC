---
id: 'dv-tf-refactor-import'
title: 'Terraform State Refactoring and Import: moved Blocks, import and State Surgery'
level: 'Expert'
forest: 'DevOps & IaC'
tree: 'Infrastructure as Code Engineering'
branch: 'Module Design and State Evolution'
---

# Terraform State Refactoring and Import: moved Blocks, import and State Surgery

**Level:** Expert
**Tree:** [Infrastructure as Code Engineering](../README.md)
**Branch:** [Module Design and State Evolution](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Terraform State Refactoring and Import: moved Blocks, import and State Surgery

Terraform state maps configuration addresses to real infrastructure. Refactoring changes addresses, and unless state is updated to match, Terraform concludes the old resource disappeared and a new one is needed - so it plans a **destroy and recreate** for something that has not actually changed.

## Why renaming a resource is dangerous

Renaming a resource block, moving it into a module, or restructuring modules all change resource addresses. Terraform compares configuration against state by address, so a rename looks exactly like a deletion plus a creation.

For a stateless resource that is merely wasteful. For a database, a storage account with data, or anything with a name that cannot be reused immediately, it is destructive and sometimes irreversible.

## moved blocks made refactoring safe and reviewable

Historically the fix was **terraform state mv**, an imperative command run by hand against state - unreviewable, unrepeatable, and easy to get wrong when several people had to run it.

**moved blocks** put the refactor in configuration: a declarative statement that a resource previously at one address is now at another. Terraform applies it during the next plan, the change is visible in code review, it is applied automatically for everyone, and it is idempotent.

The practical advice: moved blocks can be **left in place indefinitely** and removed later once every consumer of the configuration has applied at least once. Removing them too early means anyone who has not yet applied gets the destroy-and-recreate plan the block existed to prevent.

## import brings existing infrastructure under management

Infrastructure created manually - during an incident, before Terraform was adopted, by another team - can be brought under management rather than recreated.

The modern approach is the **import block**, which is declarative and appears in the plan so you can see exactly what will be adopted before doing it. The older **terraform import** command works but is imperative and does not show up in review.

Critically, **import does not write configuration**. You must write HCL matching the existing resource, and any mismatch appears as a diff Terraform wants to correct - which can mean modifying live infrastructure immediately after adopting it. The safe sequence is import, plan, and iterate on the configuration until the plan is empty, and only then treat the resource as managed.

Terraform can also **generate configuration** for imported resources, which produces a useful starting point that still needs review since generated HCL tends to include every attribute rather than the meaningful ones.

## State surgery is a last resort with real risk

**terraform state rm** removes a resource from state without touching the real infrastructure, which is how you deliberately orphan something - but it also means Terraform no longer knows it exists, so it will happily create a conflicting resource later.

**terraform state pull** and **push** allow direct manipulation. Pushing hand-edited state is genuinely dangerous: it bypasses every consistency check, and a mistake corrupts the mapping for everything in that state file.

The non-negotiable practices are **back up state before any surgery** (pull to a file first), never operate on state while another run may be in progress, and prefer declarative moved and import blocks over imperative commands wherever they can express the change.

## Architecture and flow

```mermaid
flowchart TD
    A[State maps ADDRESSES to real infrastructure] --> B["Refactoring changes addresses"]
    B --> C["Terraform compares config to state BY ADDRESS"]
    C --> D["A rename looks exactly like DELETE + CREATE"]
    D --> E["Stateless resource: wasteful"]
    D --> F["Database or data store: DESTRUCTIVE, sometimes irreversible"]
    G[Old fix: terraform state mv] --> H["Imperative, run by hand"]
    H --> I["Unreviewable, unrepeatable, easy to get wrong"]
    J[moved blocks] --> K["Declarative: was at address X, now at Y"]
    K --> L["Visible in code review"]
    K --> M["Applied automatically for everyone, idempotent"]
    M --> N["Leave in place until ALL consumers have applied once"]
    N --> O["Removing early = the destroy plan it existed to prevent"]
    P[import block] --> Q["Declarative, appears in the PLAN before adopting"]
    Q --> R["import does NOT write configuration"]
    R --> S["You must write matching HCL"]
    S --> T["Any mismatch = a diff Terraform wants to APPLY"]
    T --> U["Safe sequence: import, plan, iterate until plan is EMPTY"]
    V[State surgery - last resort] --> W["state rm: forgets the resource, infra remains"]
    W --> X["Terraform may later create a CONFLICTING resource"]
    V --> Y["state push of hand-edited state bypasses every check"]
    Y --> Z["ALWAYS pull a backup first"]
```

## Commands

### Command 1

The primary safety check - a refactor done correctly shows no destroy and no create

```text
terraform plan
```

### Command 2

Every managed resource address, the input to any refactoring or import work

```text
terraform state list
```

### Command 3

Full attribute detail for one resource, used to write matching configuration when importing

```text
terraform state show ADDRESS
```

### Command 4

Back up state before any surgery - this is the step that makes a mistake recoverable

```text
terraform state pull > state-backup.json
```

### Command 5

Generate starting configuration for resources named in import blocks

```text
terraform plan -generate-config-out=generated.tf
```

### Command 6

Imperative move - prefer a moved block, which is reviewable and applies for everyone

```text
terraform state mv OLD_ADDRESS NEW_ADDRESS
```

### Command 7

Forget a resource without destroying it - Terraform may later create a conflicting one

```text
terraform state rm ADDRESS
```

### Command 8

Older imperative import; the declarative import block is preferable because it appears in the plan

```text
terraform import ADDRESS REAL_ID
```

## Automation scripts

### Terraform refactor safety and destroy-plan detector

```bash
#!/usr/bin/env bash
# The check that matters before any refactor: does the plan destroy anything?
# Also backs up state and flags imperative state commands in scripts.
set -uo pipefail
rc=0
DIR="${1:-.}"

command -v terraform >/dev/null 2>&1 || { echo "terraform not installed"; exit 2; }
cd "$DIR" || exit 2

echo "== backing up state before anything else =="
stamp=$(date +%Y%m%d-%H%M%S)
if terraform state pull > "state-backup-${stamp}.json" 2>/dev/null; then
  size=$(wc -c < "state-backup-${stamp}.json")
  echo "  saved state-backup-${stamp}.json (${size} bytes)"
else
  echo "  WARN: could not pull state"
fi

echo
echo "== plan analysis: is anything being DESTROYED? =="
if terraform plan -out=tfplan.bin >/dev/null 2>&1; then
  terraform show -json tfplan.bin > plan.json 2>/dev/null

  destroys=$(grep -o "\"actions\":\[\"delete\"\]" plan.json 2>/dev/null | grep -c . || true)
  replaces=$(grep -o "\"actions\":\[\"delete\",\"create\"\]" plan.json 2>/dev/null | grep -c . || true)
  creates=$(grep -o "\"actions\":\[\"create\"\]" plan.json 2>/dev/null | grep -c . || true)

  echo "  create: ${creates:-0}   destroy: ${destroys:-0}   replace: ${replaces:-0}"

  if [ "${destroys:-0}" -gt 0 ] || [ "${replaces:-0}" -gt 0 ]; then
    echo "  STOP: this plan destroys or replaces resources"
    echo "        if you are REFACTORING, that is the symptom of a missing moved block"
    rc=1

    grep -oE "\"address\":\"[^\"]+\"" plan.json 2>/dev/null | head -10 | sed "s/^/    /"
  fi
else
  echo "  plan failed - resolve that before refactoring"
  rc=1
fi

echo
echo "== moved blocks present =="
moved=$(grep -rn "^moved" . --include="*.tf" 2>/dev/null | grep -c . || true)
echo "  moved blocks: ${moved:-0}"
[ "${moved:-0}" -gt 0 ] && echo "  keep these until EVERY consumer has applied at least once"

echo
echo "== import blocks pending =="
imports=$(grep -rn "^import" . --include="*.tf" 2>/dev/null | grep -c . || true)
if [ "${imports:-0}" -gt 0 ]; then
  echo "  import blocks: ${imports}"
  echo "  remember: import does NOT write config - iterate until the plan is EMPTY"
fi

echo
echo "== imperative state commands in scripts (prefer declarative blocks) =="
grep -rn "terraform state \(mv\|rm\|push\)" . --include="*.sh" --include="*.yml" --include="*.yaml" 2>/dev/null \
  | head -10 | sed "s/^/  /"
rm -f tfplan.bin plan.json 2>/dev/null || true
exit $rc
```

## Lab

**Objective:** Destroy a resource by renaming it, prevent that with a moved block, and adopt manually-created infrastructure with import.

### Steps

1. Create a resource with Terraform, apply it, and note its address in state.
2. Rename the resource block, run plan, and confirm Terraform proposes destroying and recreating it despite nothing having actually changed.
3. Add a moved block declaring the old and new addresses, run plan again, and confirm the plan is now empty.
4. Move the resource into a module and use another moved block to update the address without any destruction.
5. Create a resource manually outside Terraform, then write an import block for it and inspect the plan before applying.
6. Iterate on the configuration until the plan after import is completely empty, demonstrating that import does not write config and a mismatch would modify live infrastructure.

### Validation

You have caused and prevented a refactor-induced destroy, and adopted external infrastructure with an empty post-import plan proving the configuration matches reality.

## Operational automation

## Automating safe state evolution

**Treat any destroy or replace in a refactoring plan as a stop signal.** A pure rename or restructure should produce an empty plan; if it does not, a moved block is missing and applying would destroy real infrastructure.

**Use declarative moved and import blocks rather than imperative state commands.** They appear in code review, apply automatically for every consumer, and are idempotent - whereas terraform state mv run by hand is invisible to review and has to be repeated correctly by everyone.

**Always pull a state backup before any surgery.** It is the single step that makes a mistake recoverable, and state corruption otherwise affects every resource tracked in that file.

**After an import, iterate until the plan is empty before considering the resource managed.** Import does not generate configuration, so any mismatch between your HCL and reality is a change Terraform intends to apply to live infrastructure the moment someone runs apply.

## Troubleshooting

### Scenario 1: Renaming a resource block produced a plan that destroys and recreates it

**Likely cause:** Terraform matches configuration to state by address, so a rename appears as the old resource being deleted and a new one created

**Resolution:** Add a moved block declaring the old and new addresses, which updates state during plan without touching real infrastructure

### Scenario 2: A colleague applied a refactor successfully but another engineer got a destroy plan

**Likely cause:** The refactor was done with terraform state mv locally, which updated only that engineer state view rather than being part of the configuration

**Resolution:** Use moved blocks so the refactor is in code and applies automatically for everyone who runs Terraform

### Scenario 3: Immediately after importing a resource, Terraform wants to modify it substantially

**Likely cause:** Import adopts the resource into state but does not write configuration, so the hand-written HCL does not match the real resource attributes

**Resolution:** Compare against terraform state show output and adjust the configuration until the plan is empty, before allowing any apply

### Scenario 4: Terraform tried to create a resource that already exists, causing a naming conflict

**Likely cause:** The resource was previously removed from state with state rm, so Terraform no longer knows it exists while the real resource remains

**Resolution:** Import the existing resource back into state rather than allowing a duplicate creation attempt

## Interview questions

### 1. Why is renaming a Terraform resource potentially destructive?

Because Terraform identifies managed resources by their configuration address, and state is a mapping from those addresses to real infrastructure IDs. When you rename a resource block, move it into a module, or restructure your modules, the address changes - and Terraform compares configuration to state purely by address. It sees an address in state that no longer exists in configuration and concludes that resource should be destroyed, and an address in configuration with nothing in state and concludes a new resource should be created. So a pure rename, which changes nothing about the actual infrastructure, produces a plan that destroys and recreates it. For something stateless that is merely wasteful and causes a brief outage. For a database, a storage account holding data, or any resource whose name cannot immediately be reused, it is genuinely destructive and occasionally irreversible. This is why the rule of thumb during any refactor is that the plan should be empty - if a restructure produces destroys, something is wrong with the refactor rather than with the infrastructure.

### 2. What do moved blocks improve over terraform state mv?

They turn an imperative, invisible operation into a declarative, reviewable one. terraform state mv is a command an engineer runs by hand against state. It works, but it has three problems: it does not appear in code review, so nobody else sees that a refactor happened or can check it was correct; it has to be run by every person and every automation that holds a view of that state, and if someone misses it they get the destroy-and-recreate plan; and getting the address syntax wrong on a complex move can corrupt the mapping. A moved block is a declarative statement in the configuration saying that what used to be at address X is now at address Y. Because it lives in code, it shows up in the pull request alongside the refactor it accompanies, so a reviewer can see both halves together. Terraform applies it automatically during the next plan for anyone who runs it, so there is no coordination problem. And it is idempotent, so running it repeatedly is harmless. The one operational detail worth knowing is that moved blocks should be left in place until you are confident every consumer of the configuration has applied at least once - removing them too early means anyone who has not yet applied gets exactly the destructive plan the block was preventing.

### 3. What is the critical thing to understand about terraform import?

That it adopts a resource into state but does not write any configuration for you. Import establishes the mapping from a configuration address to an existing real resource, so Terraform now considers that resource managed. But you still have to write the HCL describing it, and Terraform will then compare your hand-written configuration against the real resource attributes it read during import. Any difference between the two is a diff, and a diff is something Terraform intends to apply - so if your configuration omits a setting the real resource has, or specifies a different value, the very next apply will modify live infrastructure that was working fine until you adopted it. That is the trap: import feels like the risky step, but it is read-only, and the actual danger arrives on the first apply afterwards. The safe sequence is to import, run plan, read the diff carefully, adjust the configuration to match reality, and repeat until the plan is completely empty - only at that point is the resource genuinely and safely under management. Terraform can generate a configuration starting point for imported resources, which helps considerably, though generated HCL tends to include every attribute rather than only the meaningful ones and still needs review.

## Certification alignment

- HashiCorp Certified: Terraform Associate
- HashiCorp Certified: Terraform Authoring and Operations Professional
- AWS Certified DevOps Engineer - Professional
- Azure AZ-400 - DevOps Engineer Expert

## References

- Terraform documentation - Refactoring with moved blocks
- Terraform documentation - Importing infrastructure with import blocks
- Terraform documentation - Command: state and state manipulation safety
- Terraform documentation - Generating configuration for imported resources

## Suggested video search

Terraform moved block refactoring import block state mv state rm state surgery generate configuration tutorial

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
