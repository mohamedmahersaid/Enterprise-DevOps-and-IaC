---
id: 'dv-ansible-playbook-architecture'
title: 'Ansible Playbook Architecture at Scale: Roles, Collections and Inventory Design'
level: 'Advanced'
forest: 'DevOps & IaC'
tree: 'Configuration Management at Fleet Scale'
branch: 'Ansible and Fleet Configuration'
---

# Ansible Playbook Architecture at Scale: Roles, Collections and Inventory Design

**Level:** Advanced
**Tree:** [Configuration Management at Fleet Scale](../README.md)
**Branch:** [Ansible and Fleet Configuration](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Ansible Playbook Architecture at Scale: Roles, Collections and Inventory Design

Ansible starts trivially - a playbook, a few tasks, a host list - and the transition from that to managing a real fleet is where most implementations become unmaintainable.

## Roles are the unit of reuse, playbooks are the unit of intent

A **role** packages tasks, handlers, templates, files, defaults and variables into a reusable component with a standard directory layout. A **playbook** expresses intent by mapping roles onto host groups.

The structural mistake is a long linear playbook containing hundreds of tasks. It cannot be reused, cannot be tested in isolation, and every change risks something unrelated. The corrective is that a playbook should read almost as a table of contents - which roles apply to which groups - with the actual work inside roles.

**Collections** package roles, modules and plugins for distribution and are versioned, which makes them the Ansible equivalent of a Terraform module registry. Pinning collection versions in a requirements file matters for exactly the same reason as pinning any other dependency.

## Inventory design determines everything downstream

Inventory is not just a host list - it is where the **model of the estate** lives. Group membership drives variable resolution, so groups should reflect meaningful dimensions: role or function, environment, location, and lifecycle stage.

The critical mechanic is **variable precedence**, which is deep and specific. Role defaults are the weakest and are meant to be overridden. Group variables are next, with **child groups overriding parents**. Host variables beat group variables. Extra variables passed on the command line beat almost everything.

Most confusing Ansible behaviour is a precedence question: a value is not what you expected because something higher in the order is setting it. Knowing that defaults exist to be overridden and that command-line extra vars win removes most of the mystery.

**Dynamic inventory** generated from the cloud provider or a CMDB is what keeps this honest at scale, because a static host file drifts from reality the moment infrastructure changes.

## Secrets belong in vault or an external store, never in group_vars plaintext

**Ansible Vault** encrypts variable files at rest so they can be committed. The alternative is retrieving secrets at runtime from an external store, which avoids having encrypted material in the repository at all.

The anti-pattern is a password sitting in plaintext in a group variables file, which is committed to the repository and therefore in history permanently.

## Idempotency is a property you have to write, not one you get

Ansible modules are largely idempotent, but a playbook is only idempotent if it is written to be. The **command** and **shell** modules run every time and report changed unless guarded, which both breaks change reporting and makes a second run unsafe.

The guards are **creates**, **removes**, and **changed_when** so a shell task reports honestly. A playbook whose second consecutive run reports zero changed is the practical test - if it reports changes on an unchanged system, something is not idempotent and the change count has become meaningless as a signal.

## Architecture and flow

```mermaid
flowchart TD
    A[Role = unit of REUSE] --> B["tasks, handlers, templates, defaults, vars"]
    C[Playbook = unit of INTENT] --> D["maps roles onto host groups"]
    D --> E["Should read like a TABLE OF CONTENTS"]
    F["Anti-pattern: long linear playbook, hundreds of tasks"] --> G["Cannot reuse, cannot test in isolation"]
    G --> H["Every change risks something unrelated"]
    I[Collections] --> J["Package roles, modules, plugins - VERSIONED"]
    J --> K["Pin versions in requirements, same reason as any dependency"]
    L[Inventory is the MODEL OF THE ESTATE] --> M["Groups by function, environment, location, lifecycle"]
    M --> N[Group membership drives VARIABLE RESOLUTION]
    N --> O["Role defaults - WEAKEST, meant to be overridden"]
    O --> P["Group vars - child groups override parents"]
    P --> Q["Host vars beat group vars"]
    Q --> R["Command-line extra vars beat almost everything"]
    R --> S["Most confusing Ansible behaviour is a PRECEDENCE question"]
    L --> T["Dynamic inventory from cloud or CMDB"]
    T --> U["A static host file drifts the moment infrastructure changes"]
    V[Secrets] --> W["Ansible Vault encrypts at rest, safe to commit"]
    V --> X["Or retrieve at runtime from an external store"]
    W --> Y["NEVER plaintext in group_vars - that is permanent in history"]
    Z[Idempotency is WRITTEN, not given] --> AA["command and shell run every time, report changed"]
    AA --> AB["Guard with creates, removes, changed_when"]
    AB --> AC["Test: second consecutive run must report ZERO changed"]
```

## Commands

### Command 1

Group hierarchy and host membership, which is what drives variable resolution

```text
ansible-inventory -i inventory --graph
```

### Command 2

Every variable resolved for one host after precedence is applied - the answer to most surprises

```text
ansible-inventory -i inventory --host HOSTNAME --yaml
```

### Command 3

Dry run showing what would change without applying it

```text
ansible-playbook site.yml --check --diff
```

### Command 4

What would run and where, before running anything

```text
ansible-playbook site.yml --list-tasks --list-hosts
```

### Command 5

Install pinned collection versions from a requirements file

```text
ansible-galaxy collection install -r requirements.yml
```

### Command 6

Installed collections and their versions, to confirm what is actually in use

```text
ansible-galaxy collection list
```

### Command 7

Encrypt a variable file so it can be committed safely

```text
ansible-vault encrypt group_vars/prod/vault.yml
```

### Command 8

Catches unguarded shell tasks, deprecated syntax and idempotency problems statically

```text
ansible-lint site.yml
```

## Automation scripts

### Ansible repository structure and idempotency auditor

```bash
#!/usr/bin/env bash
# Checks the things that make an Ansible repo unmaintainable: monolithic playbooks,
# unguarded shell tasks, plaintext secrets and unpinned collections.
set -uo pipefail
rc=0
DIR="${1:-.}"

echo "== playbook size (monolith detection) =="
find "$DIR" -maxdepth 2 -name "*.yml" -not -path "*/roles/*" 2>/dev/null | while read -r pb; do
  tasks=$(grep -cE "^ *- +(name|ansible\.builtin|command|shell):" "$pb" 2>/dev/null || true)
  roles=$(grep -cE "^ *- +role:|^ *roles:" "$pb" 2>/dev/null || true)

  [ "${tasks:-0}" -lt 5 ] && continue
  echo "  ${pb}: ~${tasks} task line(s), ${roles:-0} role reference(s)"

  if [ "${tasks:-0}" -gt 40 ] && [ "${roles:-0}" -eq 0 ]; then
    echo "    MONOLITH: many tasks and no roles"
    echo "      cannot be reused or tested in isolation - move work into roles"
    rc=1
  fi
done

echo
echo "== unguarded shell and command tasks (break idempotency) =="
grep -rn -A4 -E "^ *(ansible\.builtin\.)?(shell|command):" "$DIR" --include="*.yml" 2>/dev/null \
| grep -B1 -E "^[^-]*-{2}$|^.*(shell|command):" | grep -E "(shell|command):" \
| head -20 | while IFS=: read -r file line rest; do
    [ -n "${file:-}" ] || continue

    # A guard within a few lines makes it honest.
    ctx=$(sed -n "${line},$((line+5))p" "$file" 2>/dev/null)

    if ! printf %s "$ctx" | grep -qE "creates:|removes:|changed_when:|when:"; then
      echo "  ${file}:${line} unguarded"
      echo "    reports changed on every run - breaks change reporting and repeat safety"
      rc=1
    fi
  done

echo
echo "== plaintext secrets in group_vars or host_vars =="
grep -rniE "(password|secret|api_key|token|private_key) *:" "$DIR" --include="*.yml" 2>/dev/null \
| grep -iE "group_vars|host_vars" | while IFS=: read -r file line rest; do
    # Vault-encrypted files start with the vault header.
    if ! head -1 "$file" 2>/dev/null | grep -q "ANSIBLE_VAULT"; then
      echo "  ${file}:${line}"
      echo "    plaintext secret in a committed variable file - permanent in git history"
      rc=1
    fi
  done

echo
echo "== collection version pinning =="
if [ -f "${DIR}/requirements.yml" ]; then
  unpinned=$(grep -A2 -E "^ *- +name:" "${DIR}/requirements.yml" 2>/dev/null \
    | grep -c "version:" || true)
  total=$(grep -cE "^ *- +name:" "${DIR}/requirements.yml" 2>/dev/null || true)
  echo "  ${unpinned:-0} of ${total:-0} entries pinned to a version"
  [ "${unpinned:-0}" -lt "${total:-0}" ] && { echo "    unpinned collections can change under you between runs"; rc=1; }
else
  echo "  no requirements.yml - collection versions are whatever happens to be installed"
  rc=1
fi

echo
echo "== idempotency check hint =="
echo "  run the playbook twice; the SECOND run must report zero changed"
echo "  if it reports changes on an unchanged system, the change count is meaningless"
exit $rc
```

## Lab

**Objective:** Refactor a monolithic playbook into roles, then trace a variable through precedence and prove a shell task breaks idempotency.

### Steps

1. Write a single playbook containing many tasks for several host types, and confirm it is difficult to apply only part of it.
2. Refactor into roles so the playbook maps roles onto groups, and confirm a single role can now be applied and tested independently.
3. Set the same variable in role defaults, group vars, a child group, and host vars, then resolve it for one host and confirm which value wins.
4. Override it with a command-line extra variable and confirm it beats all of the above.
5. Add a shell task with no guard, run the playbook twice, and confirm the second run still reports changed.
6. Add creates or changed_when to the task, run twice again, and confirm the second run reports zero changed.

### Validation

You have converted a monolith into reusable roles, traced variable precedence to its resolved value, and made a shell task report honestly across repeat runs.

## Operational automation

## Automating Ansible maintainability

**Keep playbooks as a mapping of roles to groups and put the work in roles.** A long linear playbook cannot be reused or tested in isolation, and every edit risks unrelated hosts.

**Pin collection versions in a requirements file.** An unpinned collection changes under you between runs, which is the same reproducibility problem as an unpinned Terraform provider or a missing lock file.

**Guard every shell and command task with creates, removes or changed_when.** Without a guard they report changed on every run, which destroys change reporting as a signal and makes a repeat run unsafe.

**Test idempotency by running twice and requiring zero changed on the second run.** It is a cheap, objective check that catches non-idempotent tasks before they reach a fleet, and it is easy to automate in CI.

## Troubleshooting

### Scenario 1: A variable has an unexpected value on some hosts

**Likely cause:** Something higher in the variable precedence order is overriding it - commonly a host variable or a child group beating a parent group

**Resolution:** Resolve the full variable set for that host with ansible-inventory and identify which level is setting the value

### Scenario 2: Every playbook run reports many changed tasks even when nothing has changed

**Likely cause:** Shell or command tasks run unconditionally and report changed by default, so the change count no longer reflects real changes

**Resolution:** Add creates, removes or changed_when guards so those tasks report honestly and become idempotent

### Scenario 3: A playbook behaves differently on two machines with the same code

**Likely cause:** Collection versions are unpinned, so each environment resolved different module versions

**Resolution:** Declare collections in requirements.yml with explicit versions and install from that file everywhere

### Scenario 4: A secret was found committed in a group variables file

**Likely cause:** Secrets were placed in plaintext group_vars rather than encrypted with Ansible Vault or retrieved at runtime

**Resolution:** Rotate the secret since it is permanent in git history, then move to Ansible Vault or an external secret store

## Interview questions

### 1. How should a large Ansible codebase be structured?

With roles as the unit of reuse and playbooks as the unit of intent. A role packages the tasks, handlers, templates, files and default variables for one coherent piece of configuration, in a standard directory layout, so it can be applied, versioned and tested on its own. A playbook then maps roles onto host groups, and ideally reads almost like a table of contents - these roles apply to web servers, those apply to database servers. The structural failure that causes most unmaintainable Ansible is the opposite: a single playbook that has accumulated hundreds of tasks linearly. That cannot be reused anywhere else, cannot be tested in isolation because everything runs together, and becomes risky to change because a modification intended for one host type sits in the same file as everything else. Above roles, collections package roles and modules for distribution and are versioned, which makes them the equivalent of a module registry, and pinning collection versions in a requirements file matters for the same reason as pinning any dependency - otherwise the code you run changes without any commit in your repository.

### 2. Why is variable precedence such a common source of confusion?

Because the order is deep, specific, and invisible at the point where you are reading the value. Ansible resolves variables from many sources - role defaults, inventory group variables, child group variables, host variables, play variables, task variables, and command-line extra variables - and each level beats the ones before it. So when a value is not what you expect, nothing in the file you are looking at explains why; the explanation is somewhere else in the hierarchy. The two rules that resolve most confusion are that role defaults are the weakest level and exist specifically to be overridden, so putting a value there and expecting it to win is backwards, and that child groups override parent groups, which surprises people who assume a more general group is more authoritative. Command-line extra variables beating almost everything is also worth knowing, because it means a value set for a one-off run silently overrides the entire configured hierarchy. The practical tool is resolving the complete variable set for a specific host with ansible-inventory, which shows the final answer after precedence rather than making you reason about it.

### 3. Is Ansible idempotent?

The modules largely are; a playbook is only idempotent if it is written to be, and that distinction matters. Most well-written modules describe desired state - ensure this package is installed, ensure this line is present in this file - and correctly report no change when the system already matches. But the command and shell modules simply execute what you give them, every single time, and report changed by default because Ansible has no way to know whether running an arbitrary command altered anything. So a playbook containing unguarded shell tasks is not idempotent regardless of how idempotent the rest of it is. That causes two problems: the change count stops being a useful signal, because every run reports changes whether or not anything happened, and a repeat run may not be safe if the command is not itself repeatable. The fixes are the guards that exist for exactly this - creates and removes make a task skip when the outcome is already present, and changed_when lets you tell Ansible how to judge whether the command actually altered anything. The objective test is running the playbook twice in a row: the second run should report zero changed, and if it does not, something is not idempotent.

## Certification alignment

- Red Hat Certified Specialist in Ansible Automation
- Red Hat Certified Engineer (RHCE)
- Azure AZ-400 - DevOps Engineer Expert
- Ansible Automation Platform administration

## References

- Ansible documentation - Roles, collections and playbook best practices
- Ansible documentation - Variable precedence and where to put variables
- Ansible documentation - Dynamic inventory plugins
- Ansible documentation - Ansible Vault and protecting sensitive data

## Suggested video search

Ansible roles collections inventory design variable precedence group_vars dynamic inventory vault idempotency tutorial

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
