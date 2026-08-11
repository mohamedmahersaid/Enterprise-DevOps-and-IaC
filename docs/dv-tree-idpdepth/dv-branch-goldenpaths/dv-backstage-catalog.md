---
id: 'dv-backstage-catalog'
title: 'Backstage Software Catalogue and Service Ownership: Components, Metadata and Decay'
level: 'Advanced'
forest: 'DevOps & IaC'
tree: 'Internal Developer Platform Engineering'
branch: 'Golden Paths, Catalogue and Operating Model'
---

# Backstage Software Catalogue and Service Ownership: Components, Metadata and Decay

**Level:** Advanced
**Tree:** [Internal Developer Platform Engineering](../README.md)
**Branch:** [Golden Paths, Catalogue and Operating Model](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Backstage Software Catalogue and Service Ownership: Components, Metadata and Decay

A software catalogue answers questions an organisation of any size struggles with: what services exist, who owns each one, what depends on what, and where the runbook is. The engineering is straightforward; keeping it **true** is the hard part.

## The entity model and why relationships matter

Backstage models an estate as entities. A **Component** is something you build and run - a service, a library, a website. A **System** groups components that together deliver a capability. A **Resource** is infrastructure a component depends on - a database, a queue. An **API** is a declared interface a component provides or consumes. **Groups** and **Users** express ownership.

The value is not the list, it is the **relationships**. Once components declare which APIs they consume and which resources they use, the catalogue can answer questions nobody can otherwise answer reliably: what breaks if this database is unavailable, who needs telling before this API changes, which services are affected by a vulnerability in a shared library.

## Ownership must be a team, and must be enforced

An entity owned by an individual becomes unowned when that person changes role, and an entity owned by nobody is the one that fails at three in the morning with no obvious person to call.

Ownership should point at a **group** rather than a person, and the group must map to something real - a team that exists, with an on-call rotation or at least an accountable lead. Ownership pointing at a group that was reorganised out of existence is the same as no ownership while looking healthy in a dashboard.

## Catalogue decay is the default outcome

A catalogue is trusted or it is useless, and trust collapses quickly. If a few entries are wrong, people stop believing any of them and go back to asking colleagues - at which point the catalogue is maintenance cost with no return.

The decay mechanism is predictable: a catalogue maintained by hand is updated when someone remembers, which is at creation and rarely afterwards. Services are decommissioned but not removed. Teams reorganise but ownership is not updated. Descriptions describe what a service did two years ago.

The defence is **discovery rather than declaration**. Definitions should live **in the service repository** next to the code, so they are updated by the same pull request that changes the service, and the catalogue should ingest them automatically. Anything requiring a separate update step in a separate system will not be done.

## Reconcile against reality, because the catalogue only knows what it was told

Even repository-sourced catalogues drift from the running estate. The useful check is comparing the catalogue against what is actually deployed: **running services with no catalogue entry** are unmanaged and unowned, while **catalogue entries with nothing running** are stale and inflate the apparent estate.

## Metadata is only worth collecting if it is used

Every required field is a tax on service creation, and fields nobody consumes get filled with placeholder values that make the catalogue look complete while carrying no information. Requiring owner, lifecycle stage and a link to the runbook earns its cost. Requiring a dozen fields for a report nobody reads produces confident-looking data that is quietly false.

## Architecture and flow

```mermaid
flowchart TD
    A[Entity model] --> B["Component - something you build and run"]
    A --> C["System - components delivering a capability together"]
    A --> D["Resource - infrastructure a component depends on"]
    A --> E["API - declared interface provided or consumed"]
    A --> F["Group / User - ownership"]
    G["Value is the RELATIONSHIPS, not the list"] --> H["What breaks if this database is down?"]
    G --> I["Who do I tell before changing this API?"]
    G --> J["Which services use the vulnerable library?"]
    K[Ownership] --> L["Must point at a GROUP, not a person"]
    L --> M["A person changes role and the entity becomes unowned"]
    L --> N["Group must map to a REAL team with a rotation"]
    N --> O["A reorganised-away group looks healthy and owns nothing"]
    P[CATALOGUE DECAY is the default] --> Q["Trusted or useless - trust collapses fast"]
    Q --> R["A few wrong entries and people stop believing any of them"]
    P --> S["Hand-maintained = updated at creation, rarely after"]
    S --> T["Decommissioned services stay; reorgs are not reflected"]
    U[Defence: DISCOVERY not declaration] --> V["Definition lives IN the service repository"]
    V --> W["Updated by the same PR that changes the service"]
    W --> X["A separate update step in a separate system will not be done"]
    Y[Reconcile against reality] --> Z["Running with no entry = unmanaged and unowned"]
```

## Commands

### Command 1

Services declaring a catalogue entity alongside their code, which is what keeps entries current

```text
find . -name "catalog-info.yaml" | wc -l
```

### Command 2

Component entities defined in repositories rather than maintained centrally

```text
grep -rl "kind: Component" --include="catalog-info.yaml" . | wc -l
```

### Command 3

Ownership distribution - an owner appearing on very many entities is often a placeholder

```text
grep -rh "owner:" --include="catalog-info.yaml" . | sort | uniq -c | sort -rn
```

### Command 4

Catalogue entries with no owner declared at all

```text
grep -rL "owner:" --include="catalog-info.yaml" .
```

### Command 5

Entities the running catalogue actually holds, which can differ from what repositories declare

```text
curl -s localhost:7007/api/catalog/entities --header "Accept: application/json" | head -c 600
```

### Command 6

Component count in the live catalogue, the numerator for reconciliation against running services

```text
curl -s "localhost:7007/api/catalog/entities?filter=kind=component" | grep -o "\"name\":\"[^\"]*\"" | wc -l
```

### Command 7

Running services, to compare against catalogue entries and find unmanaged ones

```text
kubectl get namespaces -o custom-columns=NAME:.metadata.name --no-headers | grep -vE "^kube-|^default"
```

### Command 8

Lifecycle distribution - everything marked production usually means the field is not maintained

```text
grep -rh "lifecycle:" --include="catalog-info.yaml" . | sort | uniq -c
```

## Automation scripts

### Catalogue coverage and metadata quality reporter

```bash
#!/usr/bin/env bash
# Reconciles the catalogue against what is actually running, and flags the metadata
# patterns that indicate a catalogue is decaying rather than being maintained.
set -uo pipefail
rc=0
DIR="${1:-.}"

echo "== catalogue definitions in repositories =="
defs=$(find "$DIR" -name "catalog-info.yaml" 2>/dev/null | grep -c . || true)
echo "  catalog-info.yaml files: ${defs:-0}"

if [ "${defs:-0}" -eq 0 ]; then
  echo "  none found - if the catalogue is maintained centrally it will decay,"
  echo "  because updating it is a separate step in a separate system"
  rc=1
fi

echo
echo "== ownership quality =="
noowner=0
find "$DIR" -name "catalog-info.yaml" 2>/dev/null | while read -r f; do
  if ! grep -q "owner:" "$f" 2>/dev/null; then
    echo "  ${f}: no owner declared"
    rc=1
  else
    own=$(grep "owner:" "$f" 2>/dev/null | head -1 | sed "s/.*owner: *//" | tr -d \" )

    # Ownership by an individual becomes ownership by nobody after a role change.
    case "$own" in
      *@*|user:*)
        echo "  ${f}: owned by an individual (${own})"
        echo "    becomes unowned when that person changes role - point at a group"
        rc=1
        ;;
    esac
  fi
done

echo
echo "== ownership concentration =="
grep -rh "owner:" --include="catalog-info.yaml" "$DIR" 2>/dev/null \
  | sed "s/.*owner: *//" | tr -d \" | sort | uniq -c | sort -rn | head -5 \
| while read -r n owner; do
    echo "  ${owner}: ${n} entit(ies)"
  done
echo "  one owner on a large share of entities is usually a placeholder, not real ownership"

echo
echo "== lifecycle field honesty =="
grep -rh "lifecycle:" --include="catalog-info.yaml" "$DIR" 2>/dev/null \
  | sed "s/.*lifecycle: *//" | tr -d \" | sort | uniq -c | sort -rn | sed "s/^/  /"
echo "  everything marked production usually means the field is not maintained"

echo
echo "== reconciliation against running services =="
if command -v kubectl >/dev/null 2>&1; then
  running=$(kubectl get namespaces --no-headers 2>/dev/null \
    | grep -vcE "^(kube-|default)" || true)
  echo "  running service namespaces: ${running:-0}"
  echo "  catalogue definitions:      ${defs:-0}"

  if [ "${running:-0}" -gt "${defs:-0}" ]; then
    gap=$(( running - defs ))
    echo "  GAP: ~${gap} running service(s) with no catalogue entry"
    echo "       these are unmanaged and unowned - the ones nobody can find at 3am"
    rc=1
  fi
fi

echo
echo "REMINDER: a catalogue is trusted or it is useless. A few wrong entries and people"
echo "          go back to asking colleagues, leaving pure maintenance cost."
exit $rc
```

## Lab

**Objective:** Build a discovered catalogue, use relationships to answer a real question, then cause decay and detect it.

### Steps

1. Define catalogue entities in each service repository rather than centrally, and confirm the catalogue ingests them automatically.
2. Declare API and resource relationships, then use the catalogue to answer which components would be affected if one database became unavailable.
3. Assign ownership to an individual, simulate that person leaving, and confirm the entity is now effectively unowned while still appearing valid.
4. Reassign ownership to a group and confirm the entity survives a personnel change.
5. Decommission a service without removing its catalogue entry, and confirm the catalogue now overstates the estate.
6. Run a reconciliation comparing catalogue entries against running services, and identify both stale entries and running services with no entry.

### Validation

You have answered a genuine dependency question from catalogue relationships, and demonstrated both directions of catalogue drift through reconciliation.

## Operational automation

## Automating catalogue accuracy

**Keep entity definitions in the service repository, not in a central system.** Anything requiring a separate update in a separate tool is updated at creation and never again, which is exactly how catalogues decay.

**Require ownership by a group that maps to a real team.** Individual ownership becomes no ownership after a role change, and a group that was reorganised away owns nothing while still looking healthy in a dashboard.

**Reconcile the catalogue against running services on a schedule.** Both directions matter - running services with no entry are unmanaged and unowned, and entries with nothing running inflate the apparent estate and erode trust in the data.

**Only require metadata that something consumes.** Every required field taxes service creation, and fields nobody reads get placeholder values that make the catalogue look complete while carrying no information at all.

## Troubleshooting

### Scenario 1: Nobody trusts the catalogue and people ask colleagues instead

**Likely cause:** Enough entries are wrong that the whole thing is assumed unreliable, which happens quickly once accuracy slips

**Resolution:** Move definitions into service repositories so they are updated with the code, and reconcile against running services to remove stale entries

### Scenario 2: A service failed and no owner could be identified

**Likely cause:** Ownership pointed at an individual who has changed role, or at a group that no longer exists after a reorganisation

**Resolution:** Require group ownership and validate that owner groups map to teams that currently exist with an accountable contact

### Scenario 3: The catalogue lists substantially more services than are actually running

**Likely cause:** Decommissioned services were never removed, because removal is a manual step nobody is prompted to take

**Resolution:** Reconcile against the running estate on a schedule and remove or archive entries with nothing deployed

### Scenario 4: Catalogue metadata is complete but obviously inaccurate

**Likely cause:** Required fields nobody consumes are filled with placeholder values to satisfy validation

**Resolution:** Remove fields that are not actually used, keeping only metadata that something reads such as owner, lifecycle and runbook links

## Interview questions

### 1. What makes a software catalogue valuable beyond being a list of services?

The relationships. A list of services is mildly useful and most organisations can approximate it from a repository listing. What a catalogue adds is the graph - components declaring which APIs they provide and consume, which resources like databases and queues they depend on, and which system they belong to. That is what lets it answer questions that are otherwise genuinely hard to answer reliably: if this database goes down, what breaks; if I change this API, who do I need to tell; a vulnerability was announced in this library, which services include it. Today those questions are usually answered by asking around and hoping the most knowledgeable person is available, and the answer is often incomplete in ways nobody discovers until an incident. Ownership is the other half - knowing not just that a service exists but which team is accountable for it, which is the question that matters most at three in the morning. The list is table stakes; the graph and the ownership are where the value actually is.

### 2. Why do software catalogues decay, and what prevents it?

They decay because maintaining them is a separate action from doing the work, and separate actions do not happen consistently. If the catalogue lives in its own system with its own interface, then updating it after renaming a service, changing ownership or decommissioning something is an extra step that nobody is prompted to take and nothing breaks if they skip. So entries get created when a service is born and then diverge steadily from reality - decommissioned services remain, teams reorganise without ownership being updated, descriptions describe what a service did two years ago. The dangerous part is how quickly this destroys the whole thing: a catalogue is trusted or it is useless, and once someone has been misled by a couple of entries they stop believing any of them and go back to asking colleagues, at which point you are paying maintenance cost for nothing. The prevention is discovery rather than declaration - put the entity definition in the service repository next to the code, so it is updated by the same pull request that changes the service, and have the catalogue ingest it automatically. That makes the catalogue a by-product of normal work rather than an additional chore, which is the only way it stays true.

### 3. Why does ownership need to be a group rather than a person?

Because people change roles and teams persist, so individual ownership has a built-in expiry that nothing surfaces. If a service is owned by a named person and that person moves to another team or leaves the organisation, the entity does not become visibly unowned - it continues to show an owner, and the record looks perfectly healthy right up until an incident when someone pages a person who has not touched that service in a year. Group ownership survives personnel change, because the group persists and its membership is maintained elsewhere. There is a caveat worth adding though, because group ownership can fail the same way more subtly: if ownership points at a group that was dissolved in a reorganisation, or a group that exists in the catalogue but has no members and no on-call rotation, then it is the same nobody-owns-this situation while presenting as compliant. So the useful validation is not just that the owner field contains a group, but that the group resolves to a team that currently exists with an accountable lead or rotation - which is a check worth automating, because reorganisations are exactly the events that create these orphans.

## Certification alignment

- Azure AZ-400 - DevOps Engineer Expert
- CNCF platform engineering practice
- ITIL 4 - service configuration management and CMDB practice
- Google Cloud Professional Cloud DevOps Engineer

## References

- Backstage documentation - Software Catalog and the descriptor format
- Backstage documentation - System Model and entity relationships
- Team Topologies - team ownership and cognitive load
- CNCF Platforms White Paper - service catalogue capabilities

## Suggested video search

Backstage software catalog catalog-info.yaml entity model component system ownership discovery metadata quality tutorial

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
