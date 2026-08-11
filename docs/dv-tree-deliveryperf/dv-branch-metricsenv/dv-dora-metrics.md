---
id: 'dv-dora-metrics'
title: 'DORA Delivery Metrics: Lead Time, Deployment Frequency, MTTR and Change Failure Rate'
level: 'Advanced'
forest: 'DevOps & IaC'
tree: 'Delivery Performance and Environments'
branch: 'Delivery Metrics, Environments and Feature Control'
---

# DORA Delivery Metrics: Lead Time, Deployment Frequency, MTTR and Change Failure Rate

**Level:** Advanced
**Tree:** [Delivery Performance and Environments](../README.md)
**Branch:** [Delivery Metrics, Environments and Feature Control](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# DORA Delivery Metrics: Lead Time, Deployment Frequency, MTTR and Change Failure Rate

The four DORA metrics are widely quoted and frequently misused. Their value is that they resist the usual speed-versus-safety argument; their danger is that they become targets.

## The four, and why they work as a set

**Deployment frequency** - how often you release to production. **Lead time for changes** - from commit to running in production. **Change failure rate** - what proportion of deployments cause a degradation requiring remediation. **Time to restore service** - how long recovery takes when something fails.

The first two measure **throughput**; the last two measure **stability**. The important research finding is that these do **not** trade off - high performers are better at all four simultaneously. That contradicts the intuition that moving faster necessarily breaks more, and it reframes the conversation: if going faster is making things less stable, the delivery system is the problem, not the speed.

## They resist gaming better than most engineering metrics

Lines of code, story points and ticket counts are trivially gamed. These are harder because they pull against each other. Deploying more often to improve frequency worsens change failure rate unless the changes are genuinely safer. Reducing failure rate by deploying rarely destroys frequency and lead time.

They are not ungameable. Splitting one deployment into five inflates frequency without improving anything, and classifying incidents as planned maintenance suppresses failure rate. **Measure them, do not target them** - the moment a team is judged on the number, the definition starts moving.

## Measuring honestly is harder than it sounds

Each has a definitional trap. **Lead time** should start at commit, not at ticket creation - measuring from ticket start conflates delivery performance with backlog age and prioritisation, which are different problems with different owners. **Change failure rate** needs an agreed definition of failure, and the boundary between a degradation and an incident is exactly where the number quietly moves. **Time to restore** should start when impact began, not when someone noticed - otherwise poor detection makes recovery look fast.

The data should come from **systems rather than self-reporting**: deployment records for frequency, commit and deploy timestamps for lead time, incident records for the stability pair.

## What the numbers point at

They are diagnostic rather than prescriptive. Long lead time with reasonable frequency means changes queue somewhere - review, testing, an approval bottleneck. High change failure rate points at inadequate pre-production verification, or batches too large to review meaningfully. Slow restore points at rollback capability and detection speed rather than at prevention.

**Batch size is the most common underlying cause of poor numbers across all four.** Large infrequent releases produce long lead times, higher failure rates because more changed at once, and slower recovery because attributing a failure among many changes is harder. Reducing batch size improves all four, which is why deployment frequency is often the most useful single lever.

## Where they do not apply cleanly

They assume software delivered continuously to a system you operate. For embedded software, regulated releases with mandated validation windows, or vendor products you configure rather than build, the definitions strain badly. Reporting them anyway to fill a dashboard produces numbers that mean nothing and erode trust in measurement generally.

## Architecture and flow

```mermaid
flowchart TD
    A[Four DORA metrics] --> B[THROUGHPUT]
    A --> C[STABILITY]
    B --> D["Deployment frequency - how often to production"]
    B --> E["Lead time - commit to running in production"]
    C --> F["Change failure rate - deploys causing degradation"]
    C --> G["Time to restore - recovery duration"]
    H["Key finding: these do NOT trade off"] --> I["High performers are better at ALL FOUR"]
    I --> J["If speed hurts stability, the DELIVERY SYSTEM is the problem"]
    K[Resist gaming, but not immune] --> L["Deploy more often = failure rate worsens unless changes are safer"]
    K --> M["Splitting one deploy into five inflates frequency"]
    M --> N["MEASURE them, do not TARGET them"]
    O[Definitional traps] --> P["Lead time from COMMIT, not ticket creation"]
    P --> Q["Otherwise it measures backlog age, not delivery"]
    O --> R["Restore from IMPACT START, not detection"]
    R --> S["Otherwise poor detection looks like fast recovery"]
    O --> T["Data from SYSTEMS, not self-reporting"]
    U[Most common underlying cause] --> V[BATCH SIZE]
    V --> W["Large releases: long lead time"]
    V --> X["More changed at once: higher failure rate"]
    V --> Y["Harder attribution: slower restore"]
    Y --> Z["Reducing batch size improves ALL FOUR"]
```

## Commands

### Command 1

Production deployment count from records rather than self-reporting

```text
gh api /repos/OWNER/REPO/deployments --jq "[.[] | select(.environment==\"production\")] | length"
```

### Command 2

Deployment run timings and outcomes, the basis for frequency and failure rate

```text
gh run list --workflow=deploy.yml --limit 50 --json createdAt,updatedAt,conclusion
```

### Command 3

Open and merge times, which reveal where lead time is actually spent

```text
gh pr list --state merged --limit 50 --json createdAt,mergedAt
```

### Command 4

Commit timestamps, the correct start point for lead time

```text
git log --pretty=format:"%H %ct" -50
```

### Command 5

Incident count from records, feeding change failure rate and restore time

```text
gh api /repos/OWNER/REPO/issues --jq "[.[] | select(.labels[].name==\"incident\")] | length"
```

### Command 6

Rollback events, a practical proxy for change failures that reached production

```text
kubectl rollout history deployment/APP
```

### Command 7

Failed deployment runs - note this counts pipeline failures, not production degradations

```text
gh run list --workflow=deploy.yml --limit 100 --json conclusion --jq "[.[] | select(.conclusion==\"failure\")] | length"
```

### Command 8

Commit volume over a window, useful context alongside deployment frequency

```text
git log --since="30 days ago" --oneline | wc -l
```

## Automation scripts

### DORA metrics reporter from delivery system data

```bash
#!/usr/bin/env bash
# Computes DORA metrics from SYSTEM data rather than self-reporting, with the
# definitional choices stated explicitly so the numbers mean something.
set -uo pipefail
REPO="${1:-}"
DAYS="${2:-30}"

command -v gh >/dev/null 2>&1 || { echo "gh not installed"; exit 2; }
[ -n "${REPO:-}" ] || { echo "usage: $0 OWNER/REPO [days]"; exit 2; }

echo "== DORA metrics for ${REPO}, last ${DAYS} days =="
echo "   lead time measured from COMMIT; restore from IMPACT START"
echo

echo "1. DEPLOYMENT FREQUENCY"
deploys=$(gh api "/repos/${REPO}/deployments" --paginate 2>/dev/null \
  | grep -c "production" || true)
rate=$(awk -v d="${deploys:-0}" -v n="$DAYS" "BEGIN{printf \"%.2f\", d/n}")
echo "   production deployments: ${deploys:-0}   rate: ${rate}/day"

if [ "${deploys:-0}" -lt "$DAYS" ]; then
  echo "   below daily - large batch size is the usual cause, and it degrades"
  echo "   lead time, failure rate and restore time at the same time"
fi

echo
echo "2. LEAD TIME (PR open to merge, as an available proxy)"
total=0; count=0
while read -r merged created; do
  [ -n "${merged:-}" ] || continue
  [ "${merged}" = "null" ] && continue

  m=$(date -d "$merged" +%s 2>/dev/null || echo 0)
  c=$(date -d "$created" +%s 2>/dev/null || echo 0)
  [ "${m:-0}" -gt 0 ] && [ "${c:-0}" -gt 0 ] || continue

  total=$(( total + m - c ))
  count=$(( count + 1 ))
done < <(gh pr list -R "$REPO" --state merged --limit 50 \
  --json mergedAt,createdAt --jq ".[] | (.mergedAt // \"null\") + \" \" + .createdAt" 2>/dev/null)

if [ "${count:-0}" -gt 0 ]; then
  hours=$(( total / count / 3600 ))
  echo "   average across ${count} merged PRs: ~${hours}h"
  [ "${hours:-0}" -gt 168 ] && echo "   over a week - changes are queueing in review, testing or approval"
else
  echo "   insufficient data"
fi

echo
echo "3. CHANGE FAILURE RATE"
runs=$(gh run list -R "$REPO" --workflow=deploy.yml --limit 100 \
  --json conclusion --jq "length" 2>/dev/null || echo 0)
failed=$(gh run list -R "$REPO" --workflow=deploy.yml --limit 100 \
  --json conclusion --jq "[.[] | select(.conclusion==\"failure\")] | length" 2>/dev/null || echo 0)

if [ "${runs:-0}" -gt 0 ]; then
  pct=$(awk -v f="${failed:-0}" -v r="$runs" "BEGIN{printf \"%.1f\", (f/r)*100}")
  echo "   failed deploy runs: ${failed}/${runs} (${pct}%)"
  echo "   CAVEAT: pipeline failures, NOT production degradations - a real CFR needs"
  echo "           an agreed definition of failure taken from incident records"
fi

echo
echo "4. TIME TO RESTORE"
echo "   needs incident records with impact-start and resolution timestamps"
echo "   measuring from detection instead makes poor detection look like fast recovery"

echo
echo "Measure these, do not target them. Judged as targets, definitions move."
exit 0
```

## Lab

**Objective:** Compute the four metrics from real system data and demonstrate how a definitional choice changes the answer.

### Steps

1. Collect production deployment records over a 30-day window and calculate deployment frequency.
2. Calculate lead time from commit timestamp to deployment timestamp, then recalculate from ticket creation instead, and compare the two figures.
3. Explain which of those two numbers reflects delivery performance and which reflects backlog age.
4. Define change failure rate explicitly, agree what counts as a failure, and calculate it from incident records rather than pipeline outcomes.
5. Calculate time to restore from impact start, then from detection time, and quantify how much better poor detection makes recovery appear.
6. Split one release into five smaller ones, recalculate all four metrics, and identify which improved genuinely and which only improved on paper.

### Validation

You have computed all four metrics from system data and shown concretely how definitional choices and batch splitting change the numbers without changing delivery.

## Operational automation

## Automating delivery measurement

**Take the data from systems, never from self-reporting.** Deployment records, commit and deploy timestamps, and incident records are objective; asking teams to report their own figures produces numbers shaped by what they think is expected.

**Measure lead time from commit and restore time from impact start.** Measuring lead time from ticket creation conflates delivery with prioritisation, and measuring restore from detection means poor monitoring flatters the number.

**Report these metrics without attaching them to individual or team performance.** The moment they become a target, the definitions move - one release becomes five, and incidents become planned maintenance.

**Treat batch size as the first thing to investigate when the numbers are poor.** It is the common cause behind long lead times, high failure rates and slow recovery simultaneously, which is why raising deployment frequency often improves all four.

## Troubleshooting

### Scenario 1: Lead time is reported as weeks but the team merges and deploys daily

**Likely cause:** Lead time is being measured from ticket creation rather than from commit, so it includes backlog waiting time

**Resolution:** Measure from commit to production deployment, and track backlog age separately as its own metric with its own owner

### Scenario 2: Deployment frequency improved substantially with no change in delivered value

**Likely cause:** Releases were split into smaller pipeline runs without reducing actual change batch size, inflating the count

**Resolution:** Pair frequency with lead time and change failure rate, since genuine improvement moves all of them rather than one

### Scenario 3: Time to restore looks excellent but customers report long outages

**Likely cause:** Restore time is measured from when the team detected the problem rather than from when impact began

**Resolution:** Measure from impact start using monitoring data, which also surfaces detection delay as a separate improvable gap

### Scenario 4: Change failure rate is near zero but incidents are frequent

**Likely cause:** Failures are being classified as planned maintenance or excluded by an unclear definition of what counts as a failure

**Resolution:** Agree an explicit definition of a change failure and take the count from incident records rather than from deployment tooling

## Interview questions

### 1. Why are the four DORA metrics considered useful when most engineering metrics are not?

Because they measure outcomes rather than activity, and because they constrain each other. Most engineering metrics - lines of code, story points, ticket throughput - measure how busy people look and are trivially gamed without anyone even intending to game them. The DORA four are harder to distort because improving one by the wrong means visibly damages another: deploying more frequently to raise deployment frequency will increase change failure rate unless the changes are genuinely safer, and reducing failure rate by shipping rarely destroys both frequency and lead time. The other genuinely valuable thing is the research finding that throughput and stability do not trade off - high performers are better at all four at once, which contradicts the widespread intuition that speed and safety are opposed. That reframes the conversation usefully: if going faster is making a system less stable, the answer is not to slow down, it is that the delivery system lacks the verification and rollback capability to support that speed. They are not immune to gaming though - splitting one deployment into five inflates frequency for free - which is why they should be measured rather than targeted.

### 2. What is the most common mistake in measuring lead time?

Starting the clock at ticket creation rather than at commit. It sounds like a more complete measure - surely the customer cares from the moment the work was requested - but it conflates two very different things with different owners and different fixes. Time from ticket creation to commit is dominated by prioritisation and backlog depth: a ticket may sit for months because it was correctly deprioritised, and that says nothing at all about how good the delivery system is. Time from commit to running in production is delivery performance: how long code takes to get through review, testing, approval and deployment once someone has actually written it. Mixing them produces a number that is mostly noise from backlog decisions, so it cannot be used to diagnose anything about the pipeline, and it tends to look terrible in a way that demoralises rather than informs. Measuring from commit gives a figure that is actionable - if it is long, the queue is in review, testing or approval, and each of those has a specific remedy. Backlog age is worth measuring too, just as a separate metric owned by whoever sets priorities.

### 3. When do these metrics not apply?

When the underlying assumption breaks - that you are delivering software continuously to a system you operate. Several common situations violate that. Embedded software shipped in hardware has release cycles measured in months and a physical distribution step, so deployment frequency is not a meaningful lever. Regulated releases with mandated validation windows have a floor on lead time imposed externally, and driving it down is not within the team gift. Vendor products that you configure rather than build have deployment characteristics set by the vendor. In all of those cases the definitions can be forced to produce a number, and the temptation to do so is strong because someone wants the dashboard filled in - but the resulting figures do not measure anything the team controls, so they cannot guide improvement and they teach people that measurement is theatre. That is a real cost, because it erodes willingness to engage with metrics that would be useful. The honest response is to say the metrics do not fit, and to identify what does measure delivery health in that context - which might be validation cycle time, or defect escape rate, or configuration drift.

## Certification alignment

- Azure AZ-400 - DevOps Engineer Expert
- AWS Certified DevOps Engineer - Professional
- Google Cloud Professional Cloud DevOps Engineer
- DevOps Institute and DORA research practice

## References

- Accelerate - Forsgren, Humble and Kim, on the four key metrics
- DORA State of DevOps research reports
- Google Cloud - Four keys project for measuring DORA metrics
- Martin Fowler - on measuring delivery performance

## Suggested video search

DORA metrics deployment frequency lead time change failure rate MTTR batch size Accelerate delivery performance tutorial

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
