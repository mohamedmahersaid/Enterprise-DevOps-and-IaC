---
id: 'dv-tf-module-design'
title: 'Terraform Module Design, Composition and Versioning'
level: 'Advanced'
forest: 'DevOps & IaC'
tree: 'Infrastructure as Code Engineering'
branch: 'Module Design and State Evolution'
---

# Terraform Module Design, Composition and Versioning

**Level:** Advanced
**Tree:** [Infrastructure as Code Engineering](../README.md)
**Branch:** [Module Design and State Evolution](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Terraform Module Design, Composition and Versioning

Modules are how Terraform scales beyond one team, and the design mistakes made early are expensive later because every consumer is coupled to the interface you chose.

## The layering that works

A useful split is three layers. **Resource modules** wrap a small set of related resources with sensible defaults - a storage account with encryption and network rules configured correctly. **Composition modules** assemble resource modules into something meaningful - a landing zone, an application platform. **Root modules** are what actually runs, holding the backend configuration and the environment-specific inputs.

The failure at each end is recognisable. A module that wraps exactly one resource and passes through every argument adds indirection with no value - consumers would be better off using the resource directly. A module that provisions an entire environment in one call is impossible to test, impossible to reuse and produces a plan nobody can review.

## Interface design is the durable decision

Inputs and outputs are a **public API**. Once teams depend on them, changing them is a breaking change, so the discipline that matters is being deliberate about what you expose.

Accept **typed variables with validation** rather than untyped strings - Terraform supports object types and validation blocks, and pushing a bad value to a clear error at plan time is far better than an opaque provider error at apply time. Expose **outputs consumers actually need**, because every output is a commitment. And resist the pattern of accepting a large untyped map that is passed straight through, because it makes the module interface undiscoverable and moves every error to apply time.

**Optional object attributes** with defaults are what let a module grow without breaking existing callers, which is the practical mechanism for evolving an interface safely.

## Versioning modules is not optional at scale

A module referenced by a Git branch changes under its consumers without warning - someone merges to main and every consumer picks it up on their next apply, including changes they have not reviewed.

Modules should be referenced by **immutable version tags** and follow **semantic versioning**, where a major bump signals a breaking interface change. Consumers pin a version and upgrade deliberately. A **private module registry** makes this discoverable, though tagged Git references work perfectly well.

The practical rule: **any change to variables or outputs is potentially breaking**, and renaming a variable definitely is.

## count and for_each are not interchangeable

This is the most consequential mechanical detail in module design. **count** produces resources indexed by **position**, so removing an item from the middle of a list shifts every subsequent index - Terraform sees this as destroying and recreating everything after the removed element.

**for_each** keys resources by a **map key or set value**, which is stable regardless of ordering. Removing one entry affects only that entry.

For anything where items may be added or removed over time, for_each is correct and count is a latent outage. count remains appropriate for a genuine on-or-off toggle where the value is zero or one.

## Provider configuration belongs in the root

Modules should **declare which providers they require** but not configure them. A module containing its own provider block cannot be used with multiple provider aliases, and Terraform cannot cleanly remove it, which makes deletion awkward. Providers are configured in the root module and passed down.

## Architecture and flow

```mermaid
flowchart TD
    A[Three module layers] --> B["RESOURCE modules - wrap related resources with good defaults"]
    A --> C["COMPOSITION modules - assemble resource modules"]
    A --> D["ROOT modules - what actually runs, holds backend + env inputs"]
    B --> E["Anti-pattern: wraps ONE resource, passes everything through"]
    E --> F["Indirection with no value"]
    C --> G["Anti-pattern: provisions a whole environment in one call"]
    G --> H["Untestable, unreusable, unreviewable plan"]
    I["Inputs/outputs are a PUBLIC API"] --> J["Typed variables + validation blocks"]
    J --> K["Bad value fails at PLAN time with a clear error"]
    I --> L["Every output is a commitment"]
    I --> M["Optional object attributes let the interface GROW safely"]
    N[Versioning] --> O["Git BRANCH reference = changes under consumers unannounced"]
    O --> P["Someone merges to main, every consumer picks it up"]
    N --> Q["Immutable version TAGS + semantic versioning"]
    Q --> R["Consumers pin and upgrade deliberately"]
    S["count vs for_each"] --> T["count indexes by POSITION"]
    T --> U["Remove a middle item = every later index SHIFTS"]
    U --> V["Terraform destroys and recreates everything after it"]
    S --> W["for_each keys by MAP KEY - stable regardless of order"]
    W --> X["Removing one entry affects only that entry"]
    X --> Y["count is a latent outage for changeable collections"]
```

## Commands

### Command 1

Re-resolve module and provider versions against their constraints

```text
terraform init -upgrade
```

### Command 2

Fetch or refresh module sources without touching provider plugins

```text
terraform get -update
```

### Command 3

The provider requirements Terraform resolved across the root module and every child module

```text
terraform providers
```

### Command 4

Check syntax and internal consistency including variable type constraints

```text
terraform validate
```

### Command 5

Interactively evaluate expressions and inspect module outputs while designing an interface

```text
terraform console
```

### Command 6

Resource addresses grouped by module, which reveals the actual module structure in state

```text
terraform state list | grep module
```

### Command 7

All root module outputs as JSON, the interface other systems consume

```text
terraform output -json
```

### Command 8

Module dependency edges, useful for spotting unintended coupling between modules

```text
terraform graph | grep module
```

## Automation scripts

### Terraform module hygiene checker

```bash
#!/usr/bin/env bash
# Flags the module design problems that are expensive to fix later: unpinned module
# sources, count used on collections, untyped variables and provider blocks in modules.
set -uo pipefail
rc=0
DIR="${1:-.}"

command -v terraform >/dev/null 2>&1 || echo "note: terraform not installed, static checks only"

echo "== module sources without a pinned version =="
grep -rn "source *=" "$DIR" --include="*.tf" 2>/dev/null \
| grep -vE "source *= *\"\./|source *= *\"\.\./" \
| while IFS=: read -r file line content; do
    # A registry or git source should carry a version or a ref.
    if ! printf %s "$content" | grep -qE "version|ref="; then
      echo "  ${file}:${line}"
      echo "    ${content}"
      echo "    unpinned - this module can change under you without review"
      rc=1
    fi
  done

echo
echo "== source referencing a BRANCH rather than a tag =="
grep -rn "ref=" "$DIR" --include="*.tf" 2>/dev/null \
| grep -iE "ref=(main|master|develop|HEAD)" | sed "s/^/  /" \
| while read -r hit; do
    echo "$hit"
    echo "    branch reference - consumers pick up unreviewed changes on next apply"
    rc=1
  done

echo
echo "== count used where for_each is likely correct =="
grep -rn "count *=" "$DIR" --include="*.tf" 2>/dev/null \
| grep -viE "count *= *(0|1|var\.[a-z_]*enabled|var\.[a-z_]*create)" \
| while IFS=: read -r file line content; do
    echo "  ${file}:${line}"
    echo "    ${content}"
    echo "    count indexes by POSITION - removing a middle item recreates everything after it"
    rc=1
  done

echo
echo "== provider blocks inside modules =="
find "$DIR" -mindepth 2 -name "*.tf" 2>/dev/null | while read -r f; do
  if grep -qE "^provider +\"" "$f" 2>/dev/null; then
    echo "  ${f}: contains a provider block"
    echo "    modules should REQUIRE providers, not configure them - blocks alias use and removal"
    rc=1
  fi
done

echo
echo "== variables with no type constraint =="
grep -rn -A3 "^variable " "$DIR" --include="*.tf" 2>/dev/null \
| grep -B2 "^--" | grep "^.*variable " | while IFS=: read -r file line content; do
    var=$(printf %s "$content" | sed "s/.*variable *\"\([^\"]*\)\".*/\1/")
    block=$(grep -A5 "variable \"${var}\"" "$file" 2>/dev/null)

    if ! printf %s "$block" | grep -q "type *="; then
      echo "  ${file}: variable ${var} has no type"
      echo "    untyped input fails at APPLY time with an opaque provider error"
    fi
  done
exit $rc
```

## Lab

**Objective:** Experience the count index shift destroying resources, then design a versioned module interface that can evolve safely.

### Steps

1. Write a module creating several resources from a list using count, apply it, and record the resource addresses in state.
2. Remove an item from the middle of the list, run plan, and confirm Terraform proposes destroying and recreating every resource after the removed one.
3. Rewrite the same module using for_each keyed by a stable map key, apply, then remove a middle entry and confirm only that one resource is affected.
4. Publish the module to a Git repository with a semantic version tag and consume it from a root module pinned to that tag.
5. Make a breaking change by renaming a variable, tag it as a major version, and confirm the pinned consumer is unaffected until it deliberately upgrades.
6. Add a new optional object attribute with a default, release it as a minor version, and confirm existing consumers upgrade without changing their code.

### Validation

You have seen count index shifting destroy resources unnecessarily, fixed it with for_each, and evolved a versioned module interface without breaking pinned consumers.

## Operational automation

## Automating module quality

**Pin every module source to an immutable version tag, never a branch.** A branch reference means consumers pick up whatever was merged on their next apply, including changes nobody reviewed in the context of their environment.

**Use for_each rather than count for any collection that can change.** count indexes by position, so removing an item from the middle shifts every subsequent index and Terraform destroys and recreates everything after it - a genuine outage produced by a list edit.

**Type and validate every variable.** A validation block turns a bad input into a clear error at plan time, whereas an untyped passthrough surfaces as an opaque provider error at apply time, often after other resources have already been created.

**Keep provider blocks out of modules.** A module that configures its own provider cannot be used with aliases and cannot be cleanly removed - modules declare what they require, and the root module configures and passes providers down.

## Troubleshooting

### Scenario 1: Removing one item from a list caused Terraform to plan destruction of many unrelated resources

**Likely cause:** The resources use count, which indexes by position, so removing a middle element shifts every subsequent index and Terraform treats them as different resources

**Resolution:** Migrate to for_each keyed by a stable identifier, using moved blocks or state mv to preserve existing resources during the transition

### Scenario 2: A module change broke several teams simultaneously with no warning

**Likely cause:** Consumers reference the module by branch rather than by version tag, so a merge propagated to everyone on their next apply

**Resolution:** Publish tagged releases and have consumers pin to a version, upgrading deliberately rather than implicitly

### Scenario 3: A module cannot be used with multiple provider configurations

**Likely cause:** The module contains its own provider block rather than declaring a provider requirement

**Resolution:** Remove the provider block, declare the requirement in required_providers, and pass configured providers from the root module

### Scenario 4: Invalid input values produce confusing provider errors during apply rather than being caught earlier

**Likely cause:** Variables are untyped or lack validation, so bad values pass through to the provider before failing

**Resolution:** Add explicit type constraints and validation blocks so invalid input fails at plan time with an actionable message

## Interview questions

### 1. What is the practical difference between count and for_each?

count creates resources indexed by position, so the address of each resource depends on where it sits in the list. for_each creates them keyed by a map key or set value, which is stable regardless of ordering. That distinction sounds academic until you remove an item. With count, removing an element from the middle of a list shifts every subsequent index down by one, and because Terraform identifies resources by address, it sees the resource formerly at index three now being at index two and concludes those are different resources - so it plans to destroy and recreate everything after the removed element. For a list of storage buckets that is disruptive; for a list of database instances it is an outage caused by editing a list. With for_each, each resource is keyed by something meaningful like a name, so removing one entry destroys exactly that one resource and leaves everything else untouched. The practical rule is that for_each is correct for any collection whose membership can change over time, and count should be reserved for a genuine boolean toggle where the value is zero or one - creating a resource conditionally rather than creating many of them.

### 2. How should module interfaces be versioned?

Treat the inputs and outputs as a public API, and version the module with semantic versioning behind immutable tags. The core problem is that referencing a module by a Git branch means the module can change under its consumers without any of them asking for it - someone merges to main, and the next time any team runs apply they pick up that change, potentially in a production environment, without having reviewed it in their own context. Tagged releases invert that: consumers pin to a specific version and upgrade deliberately when they choose to. Semantic versioning then communicates intent, where a major bump signals a breaking interface change. What counts as breaking is worth being strict about - renaming a variable is definitively breaking, removing an output is breaking, and changing a default value can be breaking in effect even if it does not fail to parse. The mechanism that lets a module evolve without breaking anyone is optional object attributes with defaults, which allow adding new capability that existing callers simply do not use. A private module registry makes all this discoverable, but tagged Git references achieve the same guarantee.

### 3. Why should a module not contain its own provider block?

Two reasons, one about flexibility and one about deletion. On flexibility, if a module configures its own provider, it is locked to that one configuration - you cannot use the module twice against different regions, subscriptions or accounts, because there is no way to pass it a different provider. Modules that declare what providers they require and let the root module configure and pass them down can be instantiated any number of times with different aliased providers, which is exactly what you need for a multi-region or multi-account deployment. On deletion, Terraform needs a configured provider to destroy resources, and if the provider configuration lives inside the module then removing the module from your configuration removes the provider too, leaving Terraform unable to plan the destruction of the resources it manages. That produces a genuinely awkward situation where you have to re-add the module, destroy through it, and then remove it. The convention is therefore that modules contain required_providers to state their requirements and constraints, and the root module contains provider blocks with actual configuration.

## Certification alignment

- HashiCorp Certified: Terraform Associate
- Azure AZ-400 - DevOps Engineer Expert
- AWS Certified DevOps Engineer - Professional
- Google Cloud Professional Cloud DevOps Engineer

## References

- Terraform documentation - Module Development and standard module structure
- Terraform documentation - count and for_each meta-arguments
- Terraform documentation - Provider Configuration within modules
- Terraform Registry - module publishing and semantic versioning conventions

## Suggested video search

Terraform module design composition versioning semantic versioning count vs for_each optional attributes tutorial

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
