---
id: 'dv-idp-golden-paths'
title: 'Developer Golden Paths: Self-Service Provisioning and Paved Roads'
level: 'Advanced'
forest: 'DevOps & IaC'
tree: 'Internal Developer Platform Engineering'
branch: 'Golden Paths, Catalogue and Operating Model'
---

# Developer Golden Paths: Self-Service Provisioning and Paved Roads

**Level:** Advanced
**Tree:** [Internal Developer Platform Engineering](../README.md)
**Branch:** [Golden Paths, Catalogue and Operating Model](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Developer Golden Paths: Self-Service Provisioning and Paved Roads

A golden path is a supported, opinionated route to doing a common thing - creating a service, adding a database, shipping to production - that is genuinely easier than doing it yourself. The word that matters is **easier**, because a paved road nobody prefers is just documentation.

## The problem it solves is cognitive load, not capability

Every team can technically write their own pipeline, Terraform and Kubernetes manifests. The cost is that each team then solves the same problems slightly differently, each variant needs maintaining, and standards must be enforced afterwards by review rather than being present by construction.

A golden path inverts that: the standard configuration is the default because it comes with the template, so compliance is a by-product of using the supported route rather than a separate activity.

## Paved road, not walled garden

The distinction determines whether a platform is adopted or resented. A **paved road** is the easy default with an escape hatch - teams with genuinely unusual requirements can leave it, accepting that they then own what they built. A **walled garden** forbids leaving, which guarantees that the first team with a legitimate need the platform does not serve either becomes blocked or builds a shadow platform.

The healthier framing is that leaving the path is allowed and costs you the support that came with it. That keeps the platform honest, because teams leaving in numbers is a signal the path is inadequate rather than that the teams are difficult.

## Self-service means without waiting for a person

The test is not whether a form exists but whether a developer can go from intent to running infrastructure **without a human in the loop**. A portal that raises a ticket for someone to action is a nicer-looking queue, not self-service, and it retains the delay that made the old process painful.

That requires the provisioning to be fully automated, permissions to allow it, and guardrails to be **preventive rather than procedural** - policy that blocks a non-compliant request at admission rather than a rule in a document that someone is meant to have read.

## Templates decay unless they are versioned and owned

A scaffolding template creates a service and then the platform team moves on. Six months later the template has been superseded, and the services created from it are now the old shape - so an estate of supposedly standardised services quietly diverges by generation.

The controls are **versioning templates**, recording **which template version produced each service**, and having a mechanism to propagate change - whether an automated update pull request or a scheduled migration. Without that, standardisation is a snapshot rather than a property.

## Measure adoption honestly

The meaningful measures are what proportion of new services use the path, time from intent to running service, and how many teams have left it and why. Counting the templates that exist measures effort, not outcome - and a platform reporting healthy template counts while most teams route around it is the common failure.

## Architecture and flow

```mermaid
flowchart TD
    A[Golden path] --> B["Supported, opinionated route to a common thing"]
    B --> C["Must be genuinely EASIER than doing it yourself"]
    C --> D["A paved road nobody prefers is just documentation"]
    E[Problem solved is COGNITIVE LOAD, not capability] --> F["Every team CAN write their own pipeline and manifests"]
    F --> G["Cost: same problems solved differently, each variant maintained"]
    G --> H["Standards enforced by REVIEW rather than by construction"]
    B --> I["Standard config is the DEFAULT because it ships in the template"]
    I --> J["Compliance becomes a by-product of the supported route"]
    K[PAVED ROAD] --> L["Easy default WITH an escape hatch"]
    L --> M["Leave it and you own what you built"]
    K --> N[vs WALLED GARDEN]
    N --> O["Forbids leaving"]
    O --> P["First unmet legitimate need = blocked team or shadow platform"]
    M --> Q["Teams leaving in numbers = the PATH is inadequate"]
    R[Self-service test] --> S["Intent to running infra with NO HUMAN IN THE LOOP"]
    S --> T["A portal that raises a ticket is a nicer-looking QUEUE"]
    S --> U["Guardrails must be PREVENTIVE, not procedural"]
    V[Templates decay] --> W["Service created, template later superseded"]
    W --> X["Estate diverges by GENERATION"]
    X --> Y["Version templates, record which version made each service"]
```

## Commands

### Command 1

Resources created through the supported path, distinguishable from hand-built ones

```text
kubectl get namespaces -l created-by=platform-template --show-labels
```

### Command 2

Which template version produced each service - the input to detecting generational drift

```text
kubectl get namespaces -l template-version --sort-by=.metadata.labels.template-version
```

### Command 3

Repositories scaffolded from a supported template, identified by topic

```text
gh repo list ORG --limit 100 --json name,createdAt,topics --jq ".[] | select(.topics[]==\"golden-path\")"
```

### Command 4

How many repositories were created from a template versus from scratch

```text
gh api /orgs/ORG/repos --jq "[.[] | select(.template_repository != null)] | length"
```

### Command 5

Template versions available, which only helps if services record the one they used

```text
gh api /repos/ORG/service-template/tags --jq ".[].name"
```

### Command 6

Preventive guardrails, which are what make self-service safe without a human reviewer

```text
kubectl get validatingadmissionpolicy
```

### Command 7

New services in a period, the denominator for a golden-path adoption rate

```text
gh api /orgs/ORG/repos --jq "[.[] | select(.created_at > \"2024-01-01\")] | length"
```

### Command 8

Services built outside the supported route - the number that matters more than template count

```text
kubectl get namespaces -l created-by!=platform-template --no-headers | wc -l
```

## Automation scripts

### Golden path adoption and template generation reporter

```bash
#!/usr/bin/env bash
# Measures the things that matter: what proportion of services use the supported
# path, and how many template GENERATIONS are live across the estate.
set -uo pipefail
rc=0
ORG="${1:-}"

command -v kubectl >/dev/null 2>&1 || { echo "kubectl not installed"; exit 2; }

echo "== golden path adoption =="
total=$(kubectl get namespaces --no-headers 2>/dev/null | grep -vcE "^(kube-|default)" || true)
viaPath=$(kubectl get namespaces -l created-by=platform-template --no-headers 2>/dev/null | grep -c . || true)

echo "  service namespaces: ${total:-0}"
echo "  created via template: ${viaPath:-0}"

if [ "${total:-0}" -gt 0 ]; then
  pct=$(awk -v a="${viaPath:-0}" -v t="$total" "BEGIN{printf \"%.0f\", (a/t)*100}")
  echo "  adoption: ${pct}%"

  if [ "${pct:-0}" -lt 60 ]; then
    echo "  LOW: most services are built outside the supported route"
    echo "       that is a signal the path is inadequate, not that teams are difficult"
    rc=1
  fi
fi

echo
echo "== template generations live in the estate =="
kubectl get namespaces -l template-version --no-headers \
  -o custom-columns=NAME:.metadata.name,VER:.metadata.labels.template-version 2>/dev/null \
| awk "{print \$2}" | sort | uniq -c | sort -rn | while read -r n ver; do
    [ -n "${ver:-}" ] || continue
    echo "  ${ver}: ${n} service(s)"
  done

gens=$(kubectl get namespaces -l template-version --no-headers \
  -o custom-columns=VER:.metadata.labels.template-version 2>/dev/null | sort -u | grep -c . || true)

echo "  distinct generations: ${gens:-0}"
if [ "${gens:-0}" -gt 3 ]; then
  echo "  WARN: many generations live - standardisation has become a snapshot, not a property"
  echo "        needs a propagation mechanism: automated update PRs or scheduled migration"
  rc=1
fi

unversioned=$(kubectl get namespaces -l created-by=platform-template --no-headers 2>/dev/null \
  | grep -c . || true)
labelled=$(kubectl get namespaces -l template-version --no-headers 2>/dev/null | grep -c . || true)

if [ "${unversioned:-0}" -gt "${labelled:-0}" ]; then
  echo "  ${unversioned} template-created service(s) but only ${labelled} record a version"
  echo "    without the version recorded you cannot tell which services are out of date"
  rc=1
fi

echo
echo "== preventive guardrails (what makes self-service safe) =="
vap=$(kubectl get validatingadmissionpolicy --no-headers 2>/dev/null | grep -c . || true)
pol=$(kubectl get clusterpolicy --no-headers 2>/dev/null | grep -c . || true)
echo "  admission policies: ${vap:-0} built-in, ${pol:-0} engine"

if [ $(( ${vap:-0} + ${pol:-0} )) -eq 0 ]; then
  echo "  none - guardrails are procedural, so self-service means unreviewed changes"
  rc=1
fi
exit $rc
```

## Lab

**Objective:** Build a self-service path, prove it is faster than the manual route, then create generational drift and detect it.

### Steps

1. Document the manual route to creating a new service and time it end to end, including any waits for another person.
2. Build a template that scaffolds the repository, pipeline and infrastructure with standard configuration already applied.
3. Provision a service through the template with no human approval step and compare the elapsed time against the manual baseline.
4. Add a preventive admission policy so a non-compliant request is rejected automatically rather than caught in review.
5. Change the template, create a second service, and confirm the two services are now different generations.
6. Label each service with its template version, report the generation spread, and implement an automated update pull request to propagate a template change to existing services.

### Validation

You have made the supported route measurably faster than the manual one, enforced standards preventively, and detected and propagated generational template drift.

## Operational automation

## Automating golden paths

**Make the supported route genuinely faster than the alternative.** A paved road that is merely approved rather than easier will be routed around, and adoption is the only measure that matters - counting templates measures effort, not outcome.

**Keep the escape hatch open and treat departures as feedback.** A walled garden guarantees that the first team with a legitimate unmet need either becomes blocked or builds a shadow platform, and neither is visible to the platform team until it is entrenched.

**Record the template version on every scaffolded service.** Without it you cannot tell which services are out of date, so standardisation degrades into a snapshot taken at creation rather than a property of the estate.

**Make guardrails preventive rather than procedural.** Self-service means no human reviews the request, so a rule in a document enforces nothing - the control has to reject a non-compliant request at admission.

## Troubleshooting

### Scenario 1: A developer portal exists but teams still build services by hand

**Likely cause:** The supported route is not actually faster or does not cover what teams need, so bypassing it is rational

**Resolution:** Measure time from intent to running service on both routes, and treat the gap and the reasons teams leave as the platform backlog

### Scenario 2: Services created a year apart have substantially different configuration

**Likely cause:** The scaffolding template evolved but existing services were never updated, so the estate diverges by generation

**Resolution:** Record the template version on each service and add a propagation mechanism such as automated update pull requests

### Scenario 3: Self-service provisioning still takes days

**Likely cause:** The portal raises a ticket for a human to action, which is a queue with a better interface rather than self-service

**Resolution:** Automate the provisioning end to end and replace approval steps with preventive policy that rejects non-compliant requests automatically

### Scenario 4: A team built a parallel deployment system of their own

**Likely cause:** The platform did not serve a legitimate requirement and offered no supported way to deviate, so they built a shadow platform

**Resolution:** Provide an explicit escape hatch, and treat this instance as evidence of a gap in the path rather than as non-compliance

## Interview questions

### 1. What is the difference between a paved road and a walled garden?

Whether leaving is permitted. A paved road is the easy, supported default that most teams use because it is genuinely the fastest way to get something done - but a team with a real requirement the platform does not serve can step off it, accepting that they then own and maintain whatever they build instead. A walled garden forbids that, mandating the platform as the only route. The reason the distinction matters so much is what happens on first contact with a legitimate exception, and there will always be one: under a walled garden that team is either blocked, which makes the platform an obstacle to the business, or they quietly build a shadow platform, which is worse because it is now unsupported, unmonitored and invisible. A paved road absorbs that case gracefully. It also keeps the platform team honest, because departures become a measurable signal - if several teams have left the path, that is evidence the path is inadequate rather than evidence the teams are difficult, and it points directly at what to build next.

### 2. What actually makes something self-service?

That a developer can go from intent to a running result without waiting for another person. That is the whole test, and a lot of things that are described as self-service fail it. A portal with a nice form that submits a ticket for the platform team to action is not self-service - it is a queue with better presentation, and it preserves exactly the delay that made the previous process frustrating. What it requires underneath is that the provisioning is genuinely automated end to end, that the requesting developer has permissions to cause it to happen, and critically that the guardrails are preventive rather than procedural. That last one is the part teams underestimate: if nobody is reviewing the request, then a standard written in a document enforces nothing at all, because the only thing that reads it is a person who is no longer in the loop. The controls have to be policy that rejects a non-compliant request automatically at admission. Get that right and removing the human is safe; get it wrong and self-service means unreviewed changes reaching production.

### 3. Why do scaffolding templates cause drift rather than prevent it?

Because a template applies once, at creation, and then the relationship ends. A team scaffolds a service, gets the current standard configuration, and moves on. The platform team improves the template - a better base image, a new required security setting, an updated pipeline structure - and every service created after that point gets the improvement while every service created before it does not. Repeat that over a year and you have an estate where services are standardised within their generation and divergent across generations, which is arguably harder to reason about than no standard at all, because people assume uniformity that is not there. The fix has two parts. First, version the templates and record on each service which template version produced it, because without that you simply cannot tell which services are behind. Second, have an actual propagation mechanism - most commonly automated pull requests that apply a template change to existing repositories, or a scheduled migration for infrastructure. Without propagation, standardisation is a snapshot taken at creation rather than a property the estate continues to have.

## Certification alignment

- Azure AZ-400 - DevOps Engineer Expert
- AWS Certified DevOps Engineer - Professional
- CNCF platform engineering practice
- Google Cloud Professional Cloud DevOps Engineer

## References

- Team Topologies - platform as an enabling capability and cognitive load
- CNCF Platforms White Paper - platform capabilities and maturity
- Backstage documentation - software templates and scaffolding
- Thoughtworks Technology Radar - paved roads and golden paths

## Suggested video search

internal developer platform golden path paved road self-service provisioning scaffolding templates Backstage software templates tutorial

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
