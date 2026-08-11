---
id: 'dv-config-drift'
title: 'Configuration Drift Detection and Remediation Across Fleets'
level: 'Advanced'
forest: 'DevOps & IaC'
tree: 'Configuration Management at Fleet Scale'
branch: 'Ansible and Fleet Configuration'
---

# Configuration Drift Detection and Remediation Across Fleets

**Level:** Advanced
**Tree:** [Configuration Management at Fleet Scale](../README.md)
**Branch:** [Ansible and Fleet Configuration](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Configuration Drift Detection and Remediation Across Fleets

Drift is the gap between the configuration you declared and the configuration actually running. It is inevitable in any estate where humans have access, and how an organisation handles it separates a managed estate from a documented one.

## Drift has ordinary causes, not exotic ones

The usual sources are mundane: a manual change during an incident that was never fed back into code, a change made directly by someone without access to the pipeline, an application or agent modifying its own configuration, a package update altering a default, or a rebuild from an image that has since moved on.

None of these are malicious or unusual. That is precisely why drift accumulates continuously rather than occasionally.

## Detection is a different activity from remediation

**Check mode** in Ansible, **terraform plan**, and GitOps diff reporting all answer the same question: does reality match the declaration? Running that on a schedule and reporting the answer is drift **detection**.

**Remediation** is deciding what to do about it, and the two should not be automatically coupled. Automatically correcting drift the moment it is found sounds appealing and reverts the emergency fix someone applied at three in the morning to keep a system alive, potentially causing a second outage.

The workable pattern is **detect continuously, alert, and remediate deliberately** - with automatic remediation reserved for specific well-understood categories such as security settings that must never differ.

## Drift that keeps returning is a signal, not a nuisance

A resource that drifts once is an event. A resource that drifts back after every correction is telling you something: either a person is repeatedly making a change they need and the declared configuration is wrong, or another system is managing the same setting.

Two controllers writing the same field is a genuine configuration error that manifests as endless drift, and correcting it repeatedly is treating a symptom. The question worth asking about persistent drift is not how to stop it but why it keeps happening.

## What cannot be detected

Drift detection only covers what is declared. Anything created outside the configuration entirely is **invisible** - a security group nobody declared, a host nobody manages. That is a different problem requiring reconciliation between the estate and the inventory, rather than comparison against a declaration.

This is why drift reporting can show a perfectly clean estate that nonetheless contains substantial unmanaged infrastructure.

## Immutable infrastructure sidesteps rather than solves it

Replacing servers rather than modifying them removes long-lived drift, because instances live briefly and are rebuilt from a known image. Drift moves to the **image build** instead, which is a smaller, more controllable surface.

It is not universally applicable - stateful systems, appliances and legacy platforms cannot simply be replaced - so most estates run a mixture and need drift management for the part that persists.

## Making drift measurable

Tracking **percentage of hosts matching declared configuration**, **time since last successful convergence**, and **drift by category** turns an unbounded problem into a managed one. A host that has not converged in months is a much stronger signal than a single drifted setting, because it usually means automation has silently stopped reaching it.

## Architecture and flow

```mermaid
flowchart TD
    A[Drift = gap between DECLARED and RUNNING] --> B[Ordinary causes, not exotic ones]
    B --> C["Manual incident fix never fed back into code"]
    B --> D["Change by someone without pipeline access"]
    B --> E["Application or agent modifying its own config"]
    B --> F["Package update altering a default"]
    C --> G["This is why drift accumulates CONTINUOUSLY"]
    H[DETECTION] --> I["check mode, terraform plan, GitOps diff"]
    I --> J["Does reality match the declaration?"]
    K[REMEDIATION] --> L["Deciding what to DO about it"]
    J -.->|"should NOT be automatically coupled"| L
    L --> M["Auto-correcting reverts the 3am emergency fix"]
    M --> N["Potentially causing a SECOND outage"]
    L --> O["Detect continuously, alert, remediate DELIBERATELY"]
    O --> P["Auto-remediate only well-understood categories"]
    Q[Drift that KEEPS returning] --> R["Not a nuisance - a signal"]
    R --> S["Either the declared config is wrong"]
    R --> T["Or another system manages the same setting"]
    T --> U["Two controllers writing one field = endless drift"]
    U --> V["Ask WHY it recurs, not how to stop it"]
    W[What cannot be detected] --> X["Anything created OUTSIDE the configuration"]
    X --> Y["Invisible - needs estate reconciliation, not comparison"]
    Y --> Z["A clean drift report can hide unmanaged infrastructure"]
```

## Commands

### Command 1

Report what would change without changing it - drift detection for a configured fleet

```text
ansible-playbook site.yml --check --diff
```

### Command 2

Count drifted tasks, the basis for a drift percentage metric

```text
ansible-playbook site.yml --check --diff | grep -c "changed:"
```

### Command 3

Exit code 2 means drift exists, which makes scheduled drift detection scriptable

```text
terraform plan -detailed-exitcode
```

### Command 4

Show how real infrastructure has diverged from state without proposing configuration changes

```text
terraform plan -refresh-only
```

### Command 5

Difference between declared manifests and live cluster objects

```text
kubectl diff -f manifests/
```

### Command 6

Collect a specific fact across the fleet to compare against an expected baseline

```text
ansible all -m setup -a "filter=ansible_pkg_mgr" --tree /tmp/pkgstate
```

### Command 7

Recently installed packages per host, which often explains newly appeared drift

```text
ansible all -m command -a "rpm -qa --last | head -5" --become
```

### Command 8

Re-check only hosts that previously failed or drifted

```text
ansible-playbook site.yml --check --diff --limit @/tmp/retry_hosts
```

## Automation scripts

### Fleet drift measurement and convergence-age reporter

```bash
#!/usr/bin/env bash
# Turns drift from an unbounded problem into a measured one: percentage of hosts
# matching declaration, and - more importantly - hosts that have not converged at all.
set -uo pipefail
rc=0
PLAYBOOK="${1:-site.yml}"
STALE_DAYS="${STALE_DAYS:-14}"

command -v ansible-playbook >/dev/null 2>&1 || { echo "ansible not installed"; exit 2; }

echo "== drift detection run (check mode, no changes applied) =="
out=$(ansible-playbook "$PLAYBOOK" --check --diff 2>&1 || true)

# Parse the recap for per-host changed counts.
recap=$(printf %s "$out" | sed -n "/PLAY RECAP/,\$p")

total=0; drifted=0; unreachable=0
while read -r line; do
  case "$line" in
    *ok=*)
      host=$(printf %s "$line" | awk "{print \$1}")
      ch=$(printf %s "$line" | grep -oE "changed=[0-9]+" | cut -d= -f2)
      un=$(printf %s "$line" | grep -oE "unreachable=[0-9]+" | cut -d= -f2)

      total=$((total + 1))
      [ "${un:-0}" -gt 0 ] && { unreachable=$((unreachable + 1)); echo "  UNREACHABLE: ${host}"; continue; }

      if [ "${ch:-0}" -gt 0 ]; then
        drifted=$((drifted + 1))
        echo "  drifted: ${host} (${ch} task(s))"
      fi
      ;;
  esac
done < <(printf %s "$recap")

echo
echo "== drift summary =="
echo "  hosts checked:   ${total}"
echo "  drifted:         ${drifted}"
echo "  unreachable:     ${unreachable}"

if [ "${total:-0}" -gt 0 ]; then
  compliant=$(( total - drifted - unreachable ))
  pct=$(awk -v c="$compliant" -v t="$total" "BEGIN{printf \"%.1f\", (c/t)*100}")
  echo "  matching declaration: ${pct}%"
  [ "${drifted:-0}" -gt 0 ] && rc=1
fi

if [ "${unreachable:-0}" -gt 0 ]; then
  echo
  echo "  NOTE: an unreachable host is a STRONGER signal than a drifted one"
  echo "        it means automation has silently stopped reaching it entirely,"
  echo "        so its true configuration is unknown rather than merely different"
  rc=1
fi

echo
echo "== convergence age =="
if [ -d /var/log/ansible ]; then
  find /var/log/ansible -name "*.log" -mtime "+${STALE_DAYS}" 2>/dev/null \
    | head -10 | sed "s/^/  stale: /"
else
  echo "  (no convergence log directory - track last successful run per host)"
  echo "  a host not converged in months usually means automation stopped reaching it"
fi

echo
echo "REMINDER: detection and remediation are DIFFERENT decisions."
echo "          Auto-correcting drift can revert an emergency fix and cause a second outage."
echo "          Drift that RECURS after correction is a signal - ask why, not how to stop it."
exit $rc
```

## Lab

**Objective:** Create drift several ways, measure it, and experience automatic remediation reverting a legitimate emergency fix.

### Steps

1. Converge a small fleet with a playbook and confirm a second run reports zero changed.
2. Make a manual change on one host, run in check mode, and confirm the drift is detected and attributed to that host.
3. Apply a package update that alters a default, and confirm drift appears without anyone having edited anything.
4. Enable automatic remediation on a schedule, then simulate an emergency by making a manual fix that keeps a service running.
5. Confirm the automatic remediation reverts your fix and the service breaks again, demonstrating why detection and remediation should be separate decisions.
6. Switch to detect-and-alert, then deliberately correct the declared configuration to include the emergency fix and confirm drift resolves permanently.

### Validation

You have produced drift from three ordinary causes, measured it as a percentage, and shown automatic remediation causing a second outage by reverting a legitimate fix.

## Operational automation

## Automating drift management

**Detect continuously but remediate deliberately.** Automatically correcting drift the moment it appears will eventually revert an emergency fix someone applied to keep a system running, causing a second outage - reserve automatic remediation for narrow, well-understood categories such as security settings.

**Treat recurring drift as a signal rather than a nuisance.** A setting that drifts back after every correction means either the declared configuration is wrong or another system is managing the same field, and repeatedly correcting it treats the symptom.

**Alert on convergence age, not only on drift.** A host that has not converged in months is a far stronger signal than a single drifted setting, because it usually means automation has stopped reaching it and its real configuration is unknown rather than merely different.

**Remember that drift detection cannot see undeclared resources.** A clean drift report says everything declared matches, and says nothing about infrastructure created outside the configuration entirely - that requires reconciling the estate against an inventory.

## Troubleshooting

### Scenario 1: A setting reverts to an unwanted value shortly after every correction

**Likely cause:** Another system or controller is managing the same setting, so the two are continuously overwriting each other

**Resolution:** Identify the competing manager and decide which owns the setting, rather than continuing to correct the symptom

### Scenario 2: Automatic drift remediation caused an outage

**Likely cause:** It reverted a manual change that had been applied deliberately to keep a system working, because the declared configuration was never updated to match

**Resolution:** Decouple detection from remediation so drift raises an alert, and feed legitimate emergency changes back into the declared configuration

### Scenario 3: A drift report shows the estate is fully compliant but unmanaged resources exist

**Likely cause:** Drift detection compares reality against what is declared, so anything never declared is invisible to it

**Resolution:** Reconcile the actual estate against an inventory or CMDB separately, since this is a discovery problem rather than a comparison problem

### Scenario 4: Drift appeared across many hosts with no configuration change

**Likely cause:** A package or operating system update altered a default value that the configuration relies on implicitly

**Resolution:** Make the setting explicit in the declared configuration rather than depending on a default that a vendor can change

## Interview questions

### 1. Should drift be remediated automatically?

Usually not, and the reason is a specific and quite common failure. Automatic remediation sounds obviously correct - you have declared the desired state, reality differs, so correct it. The problem is that not all drift is accidental. Some of it is a change someone made deliberately at three in the morning to keep a system alive during an incident, in a situation where updating the declared configuration through the normal pipeline was not possible or not fast enough. If drift remediation runs on a schedule and reverts that change, the original outage returns, now at a time when nobody is expecting it and the person who made the fix may not be available. So the pattern that works is detecting continuously, alerting on what is found, and remediating as a deliberate decision - which also creates the natural moment to ask whether the declared configuration should be updated instead. Automatic remediation is reasonable for narrow, well-understood categories where any deviation is definitionally wrong, such as a security setting that must never differ, but applying it broadly trades one class of incident for another.

### 2. What does recurring drift tell you?

That something is wrong with the configuration model rather than with the host, and that correcting it repeatedly is treating a symptom. A resource that drifts once is an ordinary event - someone made a change, it got detected, it gets fixed. A resource that drifts back to the same value after every single correction is a different thing entirely, and there are really only two explanations. Either a person keeps making that change because they genuinely need it and the declared configuration is wrong - in which case the fix is to update the declaration, not to keep overwriting them - or another system is managing the same setting, so two controllers are continuously fighting over one field. That second case is a genuine configuration error that shows up as endless drift, and it is worth finding because it usually means an ownership boundary was never decided. In both cases the productive question about persistent drift is why it keeps happening rather than how to stop it happening, and a drift report that shows the same items week after week should prompt that question rather than another remediation run.

### 3. What is the limitation of drift detection?

It only sees what has been declared. Every drift detection mechanism - Ansible check mode, terraform plan, a GitOps diff - works by comparing the real state of declared resources against their declaration, so its entire scope is bounded by what is in the configuration. Anything created outside that configuration is completely invisible: a security group someone opened manually, a virtual machine provisioned through a portal, a host that was never added to inventory. Those do not appear as drift because there is nothing to compare them to. That produces a genuinely misleading situation where drift reporting shows a perfectly clean, fully compliant estate that nevertheless contains substantial unmanaged infrastructure, sometimes including the very things most likely to be misconfigured, because they bypassed the process that would have applied standards. Finding those requires a different activity - reconciling what actually exists in the environment against an inventory or CMDB - which is a discovery problem rather than a comparison problem. Mature estates run both, and the second one is the one more often missing.

## Certification alignment

- Red Hat Certified Specialist in Ansible Automation
- HashiCorp Certified: Terraform Associate
- Azure AZ-400 - DevOps Engineer Expert
- ITIL 4 - service configuration management practice

## References

- Ansible documentation - Check mode and diff mode as drift detection
- Terraform documentation - refresh-only plans and detecting drift
- ITIL 4 - service configuration management and CMDB reconciliation
- Immutable infrastructure patterns and image-based deployment practice

## Suggested video search

configuration drift detection remediation Ansible check mode terraform plan scheduled drift reporting immutable infrastructure tutorial

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
