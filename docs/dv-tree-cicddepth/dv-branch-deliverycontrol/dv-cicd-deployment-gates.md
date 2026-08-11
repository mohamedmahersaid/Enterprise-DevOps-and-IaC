---
id: 'dv-cicd-deployment-gates'
title: 'CI/CD Deployment Gates and Environments: Approvals, Auditability and Rollback Readiness'
level: 'Advanced'
forest: 'DevOps & IaC'
tree: 'CI/CD Engineering Depth'
branch: 'Build Efficiency and Delivery Control'
---

# CI/CD Deployment Gates and Environments: Approvals, Auditability and Rollback Readiness

**Level:** Advanced
**Tree:** [CI/CD Engineering Depth](../README.md)
**Branch:** [Build Efficiency and Delivery Control](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# CI/CD Deployment Gates and Environments: Approvals, Auditability and Rollback Readiness

A pipeline that can deploy to production is a production access path, and it should be governed like one. The question is how to add control without recreating the change-advisory bottleneck that continuous delivery exists to remove.

## Environments make the deployment target a first-class object

Declaring **environments** rather than treating deployment as an arbitrary script step gives several things at once: a place to attach **protection rules**, environment-scoped **secrets and credentials**, and a **deployment history** per target answering what is running where and who put it there.

Without that, deployment is just a step running commands, and the answers to those questions live only in log output.

## Approvals should be scarce and meaningful

An approval gate is only a control if the approver has enough context to make a decision. In practice most approval steps degrade into rubber-stamping, because the reviewer sees a run identifier and a button rather than what will actually change.

The things that make approval meaningful are showing **what is changing** - the diff, the plan, the image digest and its provenance - identifying **who is asking** and whether they are permitted, and applying it to **consequential changes only**. Requiring approval for every deployment trains people to click through, which removes the value of the gate precisely when it matters.

A useful split: automatic promotion to lower environments, approval for production, and **stronger approval** for anything touching data or irreversible operations.

## Deployment windows and freezes are a real trade

Restricting deployment to business hours means an incident fix waits, and a freeze period means a backlog of changes releases together afterwards - which is a **larger batch and therefore riskier** than continuous small releases would have been.

The defensible position is that windows and freezes suit organisations whose rollback capability is weak, and that improving rollback is the better investment than restricting when changes can happen. A freeze with an explicit emergency path is workable; one without simply means the emergency path is undocumented rather than absent.

## Rollback readiness is what makes speed safe

The honest measure of deployment safety is **how quickly a bad change can be reversed**, not how carefully it was reviewed. Reviews catch some problems; rollback handles the rest.

Rollback readiness needs specifics rather than intent. The **previous version must remain deployable** - retained artefacts, not a rebuild from a moving branch. **Database migrations must be backward compatible** for at least one version, because code rolls back and schema often cannot. And rollback must be **tested**, because a rollback path exercised for the first time during an incident frequently does not work.

**Expand-and-contract** is the practical pattern for schema: add the new column, deploy code writing both, backfill, deploy code reading the new, and only then remove the old - so every intermediate state is safe to roll back from.

## Auditability is a by-product of doing this properly

Who deployed what, when, approved by whom, from which commit is a question regulators ask and incident reviews need. Environments with deployment history and recorded approvals answer it as a by-product of the mechanism, whereas reconstructing it from pipeline logs after the fact is slow and incomplete.

## Architecture and flow

```mermaid
flowchart TD
    A["A pipeline that deploys to production IS a production access path"] --> B[Govern it like one]
    C[Declared environments] --> D["A place to attach PROTECTION RULES"]
    C --> E["Environment-scoped secrets and credentials"]
    C --> F["Deployment HISTORY per target"]
    F --> G["What is running where, and who put it there"]
    H[Approvals] --> I["Only a control if the approver has CONTEXT"]
    I --> J["Most approval steps degrade into rubber-stamping"]
    J --> K["Reviewer sees a run ID and a button, not the change"]
    I --> L["Show the diff, the plan, the image digest and provenance"]
    H --> M["Apply to CONSEQUENTIAL changes only"]
    M --> N["Approving everything trains people to click through"]
    N --> O["Removing the value exactly when it matters"]
    P[Windows and freezes] --> Q["Incident fixes wait"]
    P --> R["Freeze creates a BACKLOG released together"]
    R --> S["Larger batch = RISKIER than continuous small releases"]
    S --> T["Better investment: improve ROLLBACK, not restrict timing"]
    U[Rollback readiness] --> V["Previous version must remain DEPLOYABLE"]
    V --> W["Retained artefacts, not a rebuild from a moving branch"]
    U --> X["Migrations backward compatible for at least one version"]
    X --> Y["Code rolls back; schema often cannot"]
    U --> Z["Rollback must be TESTED - first use during an incident often fails"]
    Y --> AA["Expand-and-contract: add, write both, backfill, read new, remove old"]
```

## Commands

### Command 1

Declared environments and whether protection rules genuinely require approval

```text
gh api /repos/OWNER/REPO/environments --jq ".environments[] | {name, protection_rules}"
```

### Command 2

Deployment history answering what went where, when and by whom

```text
gh api /repos/OWNER/REPO/deployments --jq ".[] | {environment, ref, created_at, creator: .creator.login}"
```

### Command 3

Status transitions for one deployment, including failures and rollbacks

```text
gh api /repos/OWNER/REPO/deployments/ID/statuses --jq ".[] | {state, created_at}"
```

### Command 4

Recent deployment runs with their outcome and source branch

```text
gh run list --workflow=deploy.yml --limit 20 --json conclusion,headBranch,createdAt
```

### Command 5

Branch protection, which governs what can reach the branch that deploys

```text
gh api /repos/OWNER/REPO/branches/main/protection --jq "."
```

### Command 6

Revisions available to roll back to, which is the practical measure of rollback readiness

```text
kubectl rollout history deployment/APP
```

### Command 7

Execute a rollback - worth rehearsing outside an incident rather than during one

```text
kubectl rollout undo deployment/APP --to-revision=N
```

### Command 8

Retained build artefacts - an expired artefact means the previous version cannot be redeployed without rebuilding

```text
gh api /repos/OWNER/REPO/actions/artifacts --jq ".artifacts[] | {name, expired, created_at}"
```

## Automation scripts

### Deployment gate and rollback readiness auditor

```bash
#!/usr/bin/env bash
# Checks whether deployment control is real: protected environments, meaningful
# approvals, retained artefacts and a rollback path that has actually been used.
set -uo pipefail
rc=0
REPO="${1:-}"

command -v gh >/dev/null 2>&1 || { echo "gh not installed"; exit 2; }
[ -n "${REPO:-}" ] || { echo "usage: $0 OWNER/REPO"; exit 2; }

echo "== declared environments and protection =="
envs=$(gh api "/repos/${REPO}/environments" --jq ".environments[].name" 2>/dev/null || true)

if [ -z "${envs:-}" ]; then
  echo "  NONE declared"
  echo "    deployment is just a script step - no protection rules, no scoped secrets,"
  echo "    and no deployment history to answer what is running where"
  rc=1
else
  printf %s "$envs" | while read -r env; do
    [ -n "${env:-}" ] || continue

    rules=$(gh api "/repos/${REPO}/environments/${env}" --jq ".protection_rules | length" 2>/dev/null)
    echo "  ${env}: ${rules:-0} protection rule(s)"

    case "$env" in
      *prod*|*production*|*live*)
        if [ "${rules:-0}" -eq 0 ]; then
          echo "    RISK: production-like environment with NO protection rules"
          echo "          any workflow run can deploy here without approval"
          rc=1
        fi
        ;;
    esac
  done
fi

echo
echo "== deployment history and auditability =="
deploys=$(gh api "/repos/${REPO}/deployments" --jq "length" 2>/dev/null || echo 0)
echo "  recorded deployments: ${deploys:-0}"

if [ "${deploys:-0}" -gt 0 ]; then
  gh api "/repos/${REPO}/deployments" \
    --jq ".[:5][] | \"    \" + .environment + \"  ref=\" + .ref + \"  by=\" + .creator.login" 2>/dev/null
else
  echo "    no deployment records - who deployed what and when is only in log output"
  rc=1
fi

echo
echo "== artefact retention (can the previous version be redeployed?) =="
expired=$(gh api "/repos/${REPO}/actions/artifacts" --jq "[.artifacts[] | select(.expired)] | length" 2>/dev/null || echo 0)
live=$(gh api "/repos/${REPO}/actions/artifacts" --jq "[.artifacts[] | select(.expired | not)] | length" 2>/dev/null || echo 0)
echo "  artefacts: ${live:-0} available, ${expired:-0} expired"

if [ "${live:-0}" -eq 0 ]; then
  echo "    WARN: no retained artefacts - rolling back means REBUILDING from a moving branch"
  echo "          which is not the same artefact and may not reproduce"
  rc=1
fi

echo
echo "== rollback rehearsal =="
if command -v kubectl >/dev/null 2>&1; then
  kubectl get deployments -A --no-headers \
    -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name 2>/dev/null \
  | head -8 | while read -r ns name; do
      [ -n "${name:-}" ] || continue
      revs=$(kubectl rollout history deployment/"$name" -n "$ns" 2>/dev/null | grep -c "^[0-9]" || true)
      echo "  ${ns}/${name}: ${revs:-0} revision(s) available"
      [ "${revs:-0}" -le 1 ] && echo "    only one revision - there is nothing to roll back to"
    done
fi

echo
echo "REMINDER: a rollback path first exercised during an incident frequently does not work."
exit $rc
```

## Lab

**Objective:** Add real deployment control, then discover that a schema change makes rollback impossible and fix it with expand-and-contract.

### Steps

1. Deploy to production from a pipeline with no declared environment, and confirm there is no record of who deployed what beyond log output.
2. Declare a production environment with required reviewers, and confirm deployment now pauses for approval and records who approved it.
3. Deploy a change and roll it back using a retained artefact, timing how long the rollback takes.
4. Let artefact retention expire, then attempt the same rollback and confirm it requires rebuilding from a branch that has since moved.
5. Deploy a change including a destructive database migration that drops a column, then attempt to roll back the application and confirm it fails against the new schema.
6. Redo it with expand-and-contract - add the column, deploy code writing both, backfill, deploy code reading the new, and only then remove the old - confirming every intermediate state is safely reversible.

### Validation

You have added approval and audit to a deployment path, and demonstrated concretely that a destructive migration breaks rollback while expand-and-contract preserves it.

## Operational automation

## Automating delivery control

**Declare environments rather than treating deployment as a script step.** They provide the place to attach protection rules, scope credentials per target, and produce deployment history that answers what is running where and who put it there as a by-product.

**Reserve approvals for consequential changes and give approvers real context.** An approval showing only a run identifier is rubber-stamping; showing the diff, the plan and the image provenance is a decision - and requiring approval for everything trains people to click through precisely when it matters.

**Invest in rollback rather than in restricting deployment timing.** A freeze creates a backlog that releases as one large batch, which is riskier than the continuous small releases it replaced - the honest measure of safety is how fast a bad change can be reversed.

**Make migrations backward compatible for at least one version.** Code can roll back and schema usually cannot, so expand-and-contract is what keeps every intermediate state reversible - and the rollback path should be rehearsed outside an incident.

## Troubleshooting

### Scenario 1: An application rollback failed because the database schema no longer matched

**Likely cause:** A migration dropped or renamed a column in the same release as the code change, so the previous application version cannot run against the current schema

**Resolution:** Use expand-and-contract - add the new structure, deploy code writing both, backfill, deploy code reading the new, and remove the old in a later release

### Scenario 2: Rolling back required rebuilding from source and produced a different artefact

**Likely cause:** Build artefacts were not retained, so the previous version had to be rebuilt from a branch that has since moved

**Resolution:** Retain artefacts long enough to cover the rollback window so the exact previously deployed artefact can be redeployed

### Scenario 3: Approval gates exist but never catch anything

**Likely cause:** Approvals are required for every deployment and show no meaningful context, so reviewers approve by reflex

**Resolution:** Reserve approvals for production and irreversible changes, and surface the actual diff, plan and artefact provenance in the approval request

### Scenario 4: Nobody can determine who deployed a specific version to production

**Likely cause:** Deployments run as ordinary pipeline steps with no declared environment, so there is no deployment record beyond transient logs

**Resolution:** Declare environments so deployment history, approvals and actors are recorded structurally rather than reconstructed from logs

## Interview questions

### 1. How do you add deployment control without recreating a change-advisory bottleneck?

By making the control proportional to the consequence, and by making approvals informative rather than ceremonial. The failure mode of heavyweight change management is that every change goes through the same process regardless of risk, so the process becomes a queue and people route around it - and the failure mode of naive approval gates in a pipeline is the same thing in miniature, where a required approval on every deployment trains reviewers to click approve without looking, which means the gate provides no protection at exactly the moment something genuinely dangerous comes through. The arrangement that works is tiered: automatic promotion to lower environments with no approval at all, approval required for production, and a stronger approval - a second reviewer, or a specific role - for anything touching data or that is irreversible. Alongside that, the approval has to show what is actually changing: the diff, the Terraform plan, the image digest and its provenance. An approver looking at a run identifier and a button cannot make a decision; an approver looking at the change can. That combination keeps the friction on the small number of changes that warrant it and keeps the fast path fast.

### 2. What is your view on deployment freezes?

That they are usually treating a symptom, and that the underlying problem is weak rollback capability. The reasoning behind a freeze is sound on its face - during a high-stakes period you do not want changes destabilising production. But a freeze does not remove the changes, it queues them, and when the freeze lifts they all release together. That is a much larger batch than the continuous stream of small changes it replaced, and larger batches are harder to reason about, harder to test in combination, and much harder to attribute when something breaks - so the freeze can increase risk overall while feeling safer. There is also the incident case: if a genuine problem occurs during a freeze, the fix has to go out anyway, which means either the freeze has a documented emergency path or it has an undocumented one, and the undocumented one is worse because it is exercised under pressure by people improvising. My view is that freezes are a reasonable interim control for an organisation whose rollback is slow or untested, and that the better investment is making rollback fast and rehearsed, at which point the argument for restricting when changes may happen largely disappears.

### 3. Why do database migrations break rollback, and what do you do about it?

Because code and schema roll back asymmetrically. Deploying a new application version is reversible - you redeploy the previous artefact and you are back where you were. A migration that drops a column, renames one, or changes a type is not reversible in the same way: the data is gone or transformed, so rolling the application back leaves the old code running against a schema it does not understand, and it fails. Teams discover this at the worst possible time, because the rollback is attempted during an incident and simply does not work. The pattern that solves it is expand-and-contract, which spreads a schema change across several releases so that every intermediate state is compatible with both the previous and the next version of the code. You add the new column without removing the old, deploy code that writes to both and reads from the old, backfill existing rows, deploy code that reads from the new column, and only in a later release - once you are confident you will not need to roll back past that point - remove the old column. It is more steps and more discipline, but at no point in the sequence is there a version of the code that cannot run against the current schema, which is precisely what preserves the ability to roll back.

## Certification alignment

- Azure AZ-400 - DevOps Engineer Expert
- AWS Certified DevOps Engineer - Professional
- ITIL 4 - change enablement practice
- Google Cloud Professional Cloud DevOps Engineer

## References

- GitHub documentation - Using environments for deployment and protection rules
- Accelerate and DORA research - deployment frequency and change failure rate
- Martin Fowler - ParallelChange (expand and contract) pattern
- Google SRE Workbook - canarying releases and safe rollout practice

## Suggested video search

CI/CD deployment environments approval gates change freeze rollback readiness expand contract migration deployment history audit tutorial

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
