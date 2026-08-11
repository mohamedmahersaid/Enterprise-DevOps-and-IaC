---
id: 'dv-preview-environments'
title: 'Ephemeral Preview Environments: Per-Branch Provisioning, Data Seeding and Teardown'
level: 'Advanced'
forest: 'DevOps & IaC'
tree: 'Delivery Performance and Environments'
branch: 'Delivery Metrics, Environments and Feature Control'
---

# Ephemeral Preview Environments: Per-Branch Provisioning, Data Seeding and Teardown

**Level:** Advanced
**Tree:** [Delivery Performance and Environments](../README.md)
**Branch:** [Delivery Metrics, Environments and Feature Control](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Ephemeral Preview Environments: Per-Branch Provisioning, Data Seeding and Teardown

A preview environment is a full running instance of an application created automatically for a branch or pull request and destroyed when it merges. Done well it removes the shared-staging bottleneck entirely; done carelessly it becomes an unbounded cost and security liability.

## The problem shared staging creates

A single shared staging environment serialises work. Two teams cannot validate conflicting changes simultaneously, so one waits. Its state drifts as people test against it, so a failure there is often unrelated to the change being tested. And because it is long-lived, it accumulates configuration nobody remembers applying, which is exactly why it stops resembling production.

Per-branch environments remove the contention: every change gets a clean instance built from declared configuration, so a failure is attributable to the change rather than to accumulated state.

## Provisioning has to be genuinely automatic

The environment must be created from **declared configuration** with no manual steps, which in practice means the application already had to be deployable by automation. Preview environments are therefore a forcing function - if creating one is hard, that reveals deployment was never really automated.

On Kubernetes the common pattern is a **namespace per pull request** with the manifests templated for that namespace, which is cheap because the cluster already exists. The heavier alternative is a full environment per branch including its own infrastructure, which is more isolated and much slower and more expensive.

## Data is the genuinely hard part

An application without data is not testable, and this is where most preview environment implementations fail.

**Copying production data is usually unacceptable** - it puts real personal data into a short-lived environment with weaker controls, accessible to anyone who can open a pull request. That is a serious data protection problem, not a technicality.

The workable options are **synthetic seed data** covering the cases that matter, which is effort to build and maintain but safe; **anonymised or masked production extracts**, which are more realistic but require the masking to be genuinely irreversible; or a **shared read-only dataset** with per-environment writes, which is cheap but means environments are not fully isolated.

Schema migrations must also run automatically against each new environment, which surfaces migration problems earlier than a shared environment would.

## Teardown is a cost control, not an afterthought

Environments that are not destroyed accumulate silently. Teardown must be triggered by **pull request closure** and backed by a **time-to-live** for the cases where the trigger does not fire - a closed pull request whose webhook was missed, or a branch abandoned without closing anything.

Without a TTL, the failure is invisible: nothing breaks, the bill simply grows. Tracking environment count and age is what makes it visible.

## They are not production-like, and pretending otherwise is a trap

A preview environment typically has smaller resources, less data, no real traffic and simplified networking. It is excellent for verifying functionality and catching integration problems early. It cannot validate performance under load, behaviour at production data volumes, or anything requiring realistic traffic - so treating a green preview environment as full pre-production assurance is a mistake that will eventually be paid for.

## Architecture and flow

```mermaid
flowchart TD
    A[Shared staging serialises work] --> B["Two teams cannot validate conflicting changes at once"]
    A --> C["State drifts as people test - failures unrelated to the change"]
    A --> D["Accumulates config nobody remembers applying"]
    D --> E["Which is why it stops resembling production"]
    F[Preview environment per branch] --> G["Clean instance from DECLARED configuration"]
    G --> H["Failure is attributable to the CHANGE"]
    F --> I["Forcing function: if this is hard, deployment was never automated"]
    J[Kubernetes pattern] --> K["Namespace per pull request, templated manifests"]
    K --> L["Cheap - the cluster already exists"]
    J --> M["Alternative: full infrastructure per branch"]
    M --> N["More isolated, much slower and more expensive"]
    O[DATA is the hard part] --> P["Copying production data is usually UNACCEPTABLE"]
    P --> Q["Real personal data, weaker controls, anyone who can open a PR"]
    O --> R["Synthetic seed data - safe, effort to maintain"]
    O --> S["Masked extracts - realistic, masking must be irreversible"]
    O --> T["Shared read-only set - cheap, not fully isolated"]
    U[Teardown] --> V["Triggered by PR closure"]
    V --> W["PLUS a TTL for when the trigger does not fire"]
    W --> X["Without a TTL nothing breaks - the bill just grows"]
    Y["NOT production-like"] --> Z["Cannot validate load, data volume or real traffic"]
```

## Commands

### Command 1

Create an isolated namespace for one pull request idempotently

```text
kubectl create namespace pr-123 --dry-run=client -o yaml | kubectl apply -f -
```

### Command 2

Preview namespaces oldest first - the direct input to TTL enforcement

```text
kubectl get namespaces -l preview=true --sort-by=.metadata.creationTimestamp
```

### Command 3

Live preview environment count, the metric that makes leaked environments visible

```text
kubectl get namespaces -l preview=true --no-headers | wc -l
```

### Command 4

Deploy the application into a preview namespace with a per-environment hostname

```text
helm upgrade --install pr-123 ./chart --namespace pr-123 --set ingress.host=pr-123.preview.example.com
```

### Command 5

Tear down an environment, normally triggered by pull request closure

```text
kubectl delete namespace pr-123 --wait=false
```

### Command 6

Everything running in one preview environment, useful for confirming a clean build

```text
kubectl get all -n pr-123
```

### Command 7

Closed pull requests, to reconcile against live preview environments and find leaks

```text
gh pr list --state closed --limit 50 --json number --jq ".[].number"
```

### Command 8

Migration output for a fresh environment, where schema problems surface early

```text
kubectl logs -n pr-123 -l app=migrations --tail=50
```

## Automation scripts

### Preview environment leak and TTL reconciler

```bash
#!/usr/bin/env bash
# Finds preview environments whose pull request has closed, and any exceeding TTL.
# Without this the failure is invisible - nothing breaks, the bill simply grows.
set -uo pipefail
rc=0
REPO="${1:-}"
TTL_HOURS="${TTL_HOURS:-72}"

command -v kubectl >/dev/null 2>&1 || { echo "kubectl not installed"; exit 2; }

echo "== live preview environments =="
count=$(kubectl get namespaces -l preview=true --no-headers 2>/dev/null | grep -c . || true)
echo "  count: ${count:-0}"

now=$(date +%s)

kubectl get namespaces -l preview=true --no-headers \
  -o custom-columns=NAME:.metadata.name,CREATED:.metadata.creationTimestamp 2>/dev/null \
| while read -r ns created; do
    [ -n "${ns:-}" ] || continue

    ts=$(date -d "$created" +%s 2>/dev/null || echo 0)
    age=0
    [ "${ts:-0}" -gt 0 ] && age=$(( (now - ts) / 3600 ))

    echo "  ${ns}: ${age}h old"

    # TTL is the backstop for when the closure trigger does not fire.
    if [ "${age:-0}" -gt "$TTL_HOURS" ]; then
      echo "    EXCEEDS TTL of ${TTL_HOURS}h - teardown trigger likely never fired"
      echo "    remedy: kubectl delete namespace ${ns}"
      rc=1
    fi

    # Reconcile against pull request state where we can.
    if [ -n "${REPO:-}" ] && command -v gh >/dev/null 2>&1; then
      prnum=$(printf %s "$ns" | grep -oE "[0-9]+$" || true)

      if [ -n "${prnum:-}" ]; then
        state=$(gh pr view "$prnum" -R "$REPO" --json state --jq ".state" 2>/dev/null || echo "UNKNOWN")

        if [ "${state}" = "CLOSED" ] || [ "${state}" = "MERGED" ]; then
          echo "    LEAKED: PR #${prnum} is ${state} but the environment still exists"
          rc=1
        fi
      fi
    fi
  done

echo
echo "== data safety check =="
# Real production data in a short-lived environment reachable by any PR author
# is a data protection problem, not a technicality.
kubectl get namespaces -l preview=true --no-headers \
  -o custom-columns=NAME:.metadata.name 2>/dev/null \
| while read -r ns; do
    [ -n "${ns:-}" ] || continue

    secrets=$(kubectl get secrets -n "$ns" --no-headers 2>/dev/null \
      | grep -ciE "prod|production" || true)

    [ "${secrets:-0}" -gt 0 ] && {
      echo "  ${ns}: ${secrets} secret(s) referencing production"
      echo "    preview environments must not hold production credentials or data"
      rc=1
    }
  done

echo
echo "REMINDER: a green preview environment does not validate load, data volume or"
echo "          real traffic - it is not production-like assurance."
exit $rc
```

## Lab

**Objective:** Build per-pull-request environments, then prove teardown failure leaks cost and that production data is the wrong seeding choice.

### Steps

1. Configure a pipeline that creates a namespace and deploys the application on pull request open, with a per-environment hostname.
2. Open two pull requests with conflicting changes and confirm both can be validated simultaneously, which shared staging would have serialised.
3. Run schema migrations automatically in each environment and confirm a migration problem surfaces per branch rather than in a shared environment.
4. Seed one environment with synthetic data and confirm the application is testable without any production data present.
5. Disable the teardown trigger, close several pull requests, and confirm the environments persist silently with nothing failing.
6. Add a TTL sweeper plus a reconciliation job comparing live environments against pull request state, and confirm leaked environments are now detected and removed.

### Validation

You have removed the staging bottleneck with per-branch environments, and demonstrated that teardown failure is silent until a TTL and reconciliation job make it visible.

## Operational automation

## Automating preview environments

**Back the closure trigger with a TTL sweeper.** Teardown driven only by pull request events fails silently when a webhook is missed or a branch is abandoned, and the symptom is a growing bill rather than an error.

**Never seed preview environments from production data.** It places real personal data in short-lived environments with weaker controls, reachable by anyone who can open a pull request - synthetic data or genuinely irreversible masking are the acceptable options.

**Reconcile live environments against pull request state on a schedule.** It catches the leaks the event-driven path misses, and environment count and age are the metrics that make the problem visible at all.

**Be explicit that preview environments are not production-like.** They verify functionality and catch integration problems early, and they cannot validate performance, data volume or real traffic - treating a green preview as full assurance defers a failure to production.

## Troubleshooting

### Scenario 1: Cloud costs are rising steadily with no obvious new workload

**Likely cause:** Preview environments are not being torn down, because teardown depends on a pull request event that sometimes does not fire

**Resolution:** Add a TTL sweeper deleting environments beyond a maximum age, plus a reconciliation job comparing live environments against pull request state

### Scenario 2: A preview environment contains real customer data

**Likely cause:** The seeding process copies from production, placing personal data in a short-lived environment with weaker access controls

**Resolution:** Replace with synthetic seed data, or with extracts where masking is irreversible, and treat the existing copies as a data protection incident

### Scenario 3: A change passed in its preview environment and failed under production load

**Likely cause:** Preview environments have smaller resources, less data and no realistic traffic, so they cannot validate performance characteristics

**Resolution:** Keep preview environments for functional and integration verification and run load and volume testing in a separately sized environment

### Scenario 4: Creating a preview environment requires manual steps and frequently fails

**Likely cause:** The application was never fully deployable by automation, which preview environments expose rather than cause

**Resolution:** Treat this as the underlying finding and complete deployment automation, since the same gaps affect production deployment

## Interview questions

### 1. What problem do preview environments actually solve?

Contention and attribution on a shared staging environment. With a single shared environment, work serialises - two teams with conflicting changes cannot both validate at once, so one waits, and that queue is often invisible in planning. Worse, the environment accumulates state as people test against it and apply one-off fixes, so it progressively stops resembling production, and a failure there frequently has nothing to do with the change being tested. That destroys the signal: people learn that staging failures are probably environmental, which means real failures get dismissed. A per-branch environment built automatically from declared configuration fixes both problems - every change gets a clean instance, so a failure is attributable to that change, and there is no queue because environments are created on demand. There is a useful side effect too: preview environments are a forcing function for deployment automation. If standing one up is difficult, that is not a preview environment problem, it is evidence that deployment was never genuinely automated - which is worth knowing because the same gaps apply to production.

### 2. What is the hardest part of implementing them?

Data, by a considerable margin. Provisioning is largely solved if the application is deployable by automation - on Kubernetes a namespace per pull request with templated manifests is cheap because the cluster already exists. But an application with no data is not meaningfully testable, and every option for supplying data has a real drawback. Copying production data is the obvious approach and is usually unacceptable: it places real personal data into a short-lived environment with weaker access controls, reachable by anyone who can open a pull request, which is a genuine data protection problem rather than a technicality to be waved through. Synthetic seed data is safe and is the right answer for most teams, but it is real ongoing effort to build and maintain coverage of the cases that matter, and it decays as the schema evolves. Masked or anonymised extracts are more realistic but the masking has to be genuinely irreversible, and partial masking that can be correlated back is worse than useless because it creates false confidence. A shared read-only dataset with per-environment writes is cheap but gives up full isolation. There is no free option, which is why this is where implementations stall.

### 3. Why do preview environments leak, and how do you prevent it?

Because teardown is usually driven by a pull request event, and events are not guaranteed. A webhook can be missed, a delivery can fail, a branch can be abandoned without anyone closing the pull request, or the teardown job itself can error and nobody notices because nothing downstream depends on it. The distinctive property of this failure is that it is completely silent - no request fails, no user is affected, no alert fires. The only symptom is that the cloud bill grows, and by the time someone investigates there may be dozens of environments that have been running for months. The prevention is defence in depth rather than making the trigger more reliable: keep the event-driven teardown because it is fast, but back it with a TTL sweeper that deletes any environment beyond a maximum age regardless of why it still exists, and add a reconciliation job that lists live environments and compares them against pull request state to catch anything the other two missed. Alongside that, tracking environment count and oldest environment age as visible metrics is what turns an invisible cost leak into something someone notices in the first week rather than the first quarter.

## Certification alignment

- Azure AZ-400 - DevOps Engineer Expert
- AWS Certified DevOps Engineer - Professional
- Certified Kubernetes Application Developer (CKAD)
- FinOps Certified Practitioner

## References

- GitLab documentation - Review Apps and dynamic environments
- Argo CD ApplicationSet - pull request generator for preview environments
- Kubernetes documentation - Namespaces for environment isolation
- GDPR and data protection guidance on use of personal data in test environments

## Suggested video search

ephemeral preview environments per pull request namespace provisioning synthetic seed data TTL teardown review apps tutorial

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
