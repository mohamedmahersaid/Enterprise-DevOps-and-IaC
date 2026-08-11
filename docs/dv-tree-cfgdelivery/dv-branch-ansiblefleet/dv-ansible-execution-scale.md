---
id: 'dv-ansible-execution-scale'
title: 'Ansible Execution Model and Fleet Performance: Fact Gathering, Forks and Strategies'
level: 'Advanced'
forest: 'DevOps & IaC'
tree: 'Configuration Management at Fleet Scale'
branch: 'Ansible and Fleet Configuration'
---

# Ansible Execution Model and Fleet Performance: Fact Gathering, Forks and Strategies

**Level:** Advanced
**Tree:** [Configuration Management at Fleet Scale](../README.md)
**Branch:** [Ansible and Fleet Configuration](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Ansible Execution Model and Fleet Performance: Fact Gathering, Forks and Strategies

Ansible is agentless, which is its great operational advantage and the source of its performance characteristics. Understanding what actually happens per host explains why a playbook that is fine on ten machines takes hours on a thousand.

## What happens for every task on every host

For each task, Ansible connects over SSH, transfers a module, executes it with the supplied arguments, collects JSON output, and cleans up. There is no agent holding state between tasks.

The consequence is that **round-trip latency multiplies by task count and host count**. A playbook with 100 tasks against 500 hosts is 50,000 connections worth of work, and per-connection overhead that seems negligible at small scale dominates completely at large scale.

## Fact gathering is usually the first thing to fix

By default Ansible gathers facts from every host before the first task - a substantial data collection that takes real time per host and is frequently unnecessary because the playbook uses few facts or none.

The controls are **gather_facts false** where facts are not needed, **gather_subset** to collect only what is required, and **fact caching** so facts are reused across runs rather than re-collected each time.

On a large fleet, disabling or narrowing fact gathering is often the single largest improvement available and requires no restructuring.

## Forks control parallelism and the default is low

**forks** determines how many hosts Ansible operates on simultaneously, and the default of 5 is conservative for a modern control node. Raising it is usually the second-largest win, bounded by control node CPU and memory and by what the target infrastructure tolerates.

The **strategy** governs task sequencing. **linear**, the default, runs each task across all hosts and waits for every host to finish before starting the next task - so the slowest host paces the entire run. **free** lets each host proceed through the playbook independently, which is much faster on heterogeneous fleets but gives up the ordering guarantee, so it is unsuitable where a task must complete everywhere before the next begins.

## SSH efficiency compounds across every task

**Pipelining** reduces the number of SSH operations per task by avoiding a separate file transfer, which is one of the highest-value settings available - though it requires that requiretty is not enforced on targets. **ControlPersist** keeps SSH connections open and reused rather than reconnecting per task.

Because both apply per task per host, their savings multiply across the whole run rather than adding.

## Targeting and batching limit blast radius

**serial** processes hosts in batches, which turns an all-at-once change into a rolling one and is what makes Ansible safe for live fleets. Combined with **max_fail_percentage**, a run aborts once failures exceed a threshold rather than continuing through the entire estate.

That combination is the practical difference between a bad playbook affecting one batch and it affecting everything.

## Delegation and run-once avoid redundant work

**run_once** executes a task a single time rather than per host, and **delegate_to** runs it somewhere else - a load balancer, a database node. Without these, a task that logically belongs to the fleet as a whole executes once per host, which is both slow and frequently wrong.

## Architecture and flow

```mermaid
flowchart TD
    A["Agentless: per TASK per HOST"] --> B["SSH connect, transfer module, execute, collect JSON, clean up"]
    B --> C["No agent holding state between tasks"]
    C --> D["Round-trip latency MULTIPLIES by tasks x hosts"]
    D --> E["100 tasks x 500 hosts = 50,000 connections of work"]
    F[Fact gathering] --> G["Collected from EVERY host before the first task"]
    G --> H["Often unnecessary - playbook uses few facts or none"]
    H --> I["gather_facts false / gather_subset / fact caching"]
    I --> J["Usually the single largest win on a large fleet"]
    K["forks (default 5)"] --> L["How many hosts operated on simultaneously"]
    L --> M["Conservative for a modern control node - raising it is win #2"]
    N[Strategy] --> O["linear (default): each task across ALL hosts, then next"]
    O --> P["The SLOWEST host paces the entire run"]
    N --> Q["free: each host proceeds independently"]
    Q --> R["Much faster on heterogeneous fleets"]
    R --> S["Gives up the ordering guarantee"]
    T[SSH efficiency] --> U["Pipelining - fewer SSH ops per task"]
    T --> V["ControlPersist - reuse connections"]
    U --> W["Applies per task per host, so savings MULTIPLY"]
    X[Blast radius] --> Y["serial - process in batches, rolling not all-at-once"]
    Y --> Z["max_fail_percentage - abort before the whole estate is affected"]
```

## Commands

### Command 1

Baseline timing, without which no tuning change can be evaluated

```text
time ansible-playbook site.yml --limit BATCH
```

### Command 2

Raise parallelism above the conservative default of 5 forks

```text
ansible-playbook site.yml -f 50
```

### Command 3

Collect facts explicitly to see how much data gathering actually involves per host

```text
ansible all -m setup --tree /tmp/facts
```

### Command 4

Resume from a specific task rather than repeating a long run from the beginning

```text
ansible-playbook site.yml --start-at-task="TASK NAME"
```

### Command 5

Enable pipelining, which reduces SSH operations per task and compounds across the run

```text
ANSIBLE_SSH_PIPELINING=True ansible-playbook site.yml
```

### Command 6

Operate on a slice of a group, useful for staged rollout and for measuring at scale

```text
ansible-playbook site.yml --limit "group[0:49]"
```

### Command 7

Configuration actually differing from defaults, which is where tuning settings live

```text
ansible-config dump --only-changed
```

### Command 8

Count SSH connections established, the direct measure of whether pipelining and ControlPersist are working

```text
ansible-playbook site.yml -vvv 2>&1 | grep -c "ESTABLISH SSH"
```

## Automation scripts

### Ansible fleet performance and safety configuration auditor

```bash
#!/usr/bin/env bash
# Reports the settings that determine whether a playbook scales to a fleet, and
# whether a bad run is limited to a batch or hits the whole estate.
set -uo pipefail
rc=0
DIR="${1:-.}"
CFG="${DIR}/ansible.cfg"

echo "== performance settings =="
if [ -f "$CFG" ]; then
  forks=$(grep -E "^ *forks *=" "$CFG" 2>/dev/null | head -1 | cut -d= -f2 | tr -d " ")
  pipe=$(grep -E "^ *pipelining *=" "$CFG" 2>/dev/null | head -1 | cut -d= -f2 | tr -d " ")
  cache=$(grep -E "^ *fact_caching *=" "$CFG" 2>/dev/null | head -1 | cut -d= -f2 | tr -d " ")
  persist=$(grep -E "ControlPersist" "$CFG" 2>/dev/null | head -1)

  echo "  forks: ${forks:-5 (default)}"
  [ "${forks:-5}" -le 5 ] 2>/dev/null && { echo "    LOW: default parallelism is conservative for a modern control node"; rc=1; }

  echo "  pipelining: ${pipe:-not set}"
  [ "${pipe:-False}" != "True" ] && {
    echo "    OFF: pipelining reduces SSH operations per task"
    echo "         savings MULTIPLY across tasks x hosts"
    rc=1
  }

  echo "  fact_caching: ${cache:-not set}"
  [ -z "${cache:-}" ] && echo "    facts are re-collected on every run rather than reused"

  echo "  ControlPersist: ${persist:-not configured}"
else
  echo "  no ansible.cfg - all defaults, including forks=5 and pipelining off"
  rc=1
fi

echo
echo "== fact gathering =="
total=0; nogather=0
for pb in $(find "$DIR" -maxdepth 2 -name "*.yml" -not -path "*/roles/*" 2>/dev/null); do
  grep -qE "^ *hosts:" "$pb" 2>/dev/null || continue
  total=$((total + 1))

  if grep -qE "gather_facts: *(false|no)" "$pb" 2>/dev/null; then
    nogather=$((nogather + 1))
  elif grep -qE "gather_subset:" "$pb" 2>/dev/null; then
    nogather=$((nogather + 1))
  else
    echo "  ${pb}: gathers ALL facts"

    # If the playbook barely uses facts, gathering them is pure cost.
    uses=$(grep -cE "ansible_[a-z_]+" "$pb" 2>/dev/null || true)
    [ "${uses:-0}" -lt 3 ] && {
      echo "    uses ~${uses} fact reference(s) - consider gather_facts false or gather_subset"
      rc=1
    }
  fi
done
echo "  ${nogather}/${total} play(s) limit fact gathering"

echo
echo "== blast radius controls =="
serial=$(grep -rlE "^ *serial:" "$DIR" --include="*.yml" 2>/dev/null | grep -c . || true)
maxfail=$(grep -rlE "max_fail_percentage" "$DIR" --include="*.yml" 2>/dev/null | grep -c . || true)
echo "  plays using serial (batching): ${serial:-0}"
echo "  plays using max_fail_percentage: ${maxfail:-0}"

if [ "${serial:-0}" -eq 0 ]; then
  echo "  RISK: no batching - a change applies to the ENTIRE fleet at once"
  echo "        serial turns an all-at-once change into a rolling one"
  rc=1
fi
if [ "${maxfail:-0}" -eq 0 ]; then
  echo "  RISK: no max_fail_percentage - a failing run continues through the whole estate"
  rc=1
fi

echo
echo "== redundant per-host work =="
runonce=$(grep -rc "run_once" "$DIR" --include="*.yml" 2>/dev/null | grep -v ":0" | wc -l || true)
echo "  tasks using run_once: ${runonce:-0}"
echo "  a fleet-wide task without run_once executes once PER HOST - slow and often wrong"
exit $rc
```

## Lab

**Objective:** Measure why a playbook is slow at fleet scale and reduce runtime with fact, fork and SSH settings.

### Steps

1. Run a playbook against a large host group with defaults and record total runtime and the number of SSH connections established.
2. Disable fact gathering where the playbook does not use facts, re-run, and measure the improvement.
3. Raise forks substantially, re-run, and measure again while watching control node CPU and memory.
4. Enable pipelining and ControlPersist, re-run, and confirm the SSH connection count drops sharply.
5. Switch strategy from linear to free on a deliberately heterogeneous fleet and compare runtime, noting the ordering guarantee you gave up.
6. Add serial batching and max_fail_percentage, introduce a task that fails on some hosts, and confirm the run aborts after a batch rather than proceeding across the whole fleet.

### Validation

You have attributed runtime to specific causes and reduced it measurably, and demonstrated that batching limits a bad change to one batch rather than the estate.

## Operational automation

## Automating fleet-scale execution

**Disable or narrow fact gathering wherever facts are not used.** It runs against every host before the first task, and on a large fleet removing unnecessary gathering is frequently the single largest improvement available with no restructuring.

**Raise forks well above the default of 5 and enable pipelining.** Both are per-task-per-host effects, so their savings multiply across the run rather than adding - which is why they dominate at scale and are invisible at small scale.

**Always use serial batching with max_fail_percentage on live fleets.** Without them a bad playbook applies to every host at once and keeps going through failures, which is the difference between one affected batch and an estate-wide incident.

**Use run_once and delegate_to for work that belongs to the fleet rather than the host.** A task that logically runs once but is written per host is both slow and frequently incorrect, such as updating a load balancer from every node in turn.

## Troubleshooting

### Scenario 1: A playbook that runs quickly against a few hosts takes hours against the fleet

**Likely cause:** Per-task per-host connection overhead multiplies by task count and host count, and default settings are conservative

**Resolution:** Reduce fact gathering, raise forks, enable pipelining and ControlPersist, and measure each change against a timed baseline

### Scenario 2: The run is much slower than the sum of per-host work suggests

**Likely cause:** The linear strategy waits for every host to finish each task before starting the next, so the slowest host paces the entire run

**Resolution:** Use the free strategy where task ordering across hosts is not required, accepting that hosts then progress independently

### Scenario 3: A faulty change was applied to every host before anyone noticed

**Likely cause:** The play has no serial batching and no max_fail_percentage, so it proceeded across the whole inventory in one pass

**Resolution:** Add serial to process hosts in batches and max_fail_percentage so the run aborts once failures exceed a threshold

### Scenario 4: A task intended to run once executed for every host

**Likely cause:** The task is defined per host without run_once, so it repeats across the whole group

**Resolution:** Add run_once, and delegate_to where the task should execute somewhere other than the target hosts

## Interview questions

### 1. Why does Ansible slow down disproportionately at fleet scale?

Because it is agentless, and the cost model is per task per host rather than per host. For every single task, Ansible opens an SSH connection, transfers the module code to the target, executes it, collects the JSON result and cleans up - there is no persistent agent holding state between tasks. At small scale that overhead is invisible: ten hosts and twenty tasks is two hundred round trips and finishes quickly. But the work multiplies rather than adds, so a hundred-task playbook against five hundred hosts is fifty thousand connection-and-transfer cycles, and per-connection overhead that was negligible now dominates the entire runtime. That is why the highest-value optimisations are the ones that reduce per-task-per-host cost - pipelining, which removes a file transfer step from each task, and ControlPersist, which reuses SSH connections instead of reconnecting - because their savings multiply across the same dimensions. It is also why fact gathering matters so much: it happens once per host before the first task and collects a substantial amount of data, so on a large fleet where the playbook barely uses facts, turning it off or narrowing it is often the single biggest improvement available.

### 2. What is the difference between the linear and free strategies?

Linear, which is the default, executes each task across all hosts and waits for every host to complete it before beginning the next task. That gives a strong ordering guarantee - when task five starts, you know task four finished everywhere - which matters when a later task depends on an earlier one having completed fleet-wide, such as configuring all nodes before enabling a cluster. The cost is that the slowest host paces the entire run: if one machine is loaded or on a poor network link, every other host waits at each task boundary, so total runtime is the sum of the worst case at each step rather than the worst case overall. The free strategy removes that synchronisation, letting each host proceed through the playbook as fast as it can independently. On a heterogeneous fleet that is dramatically faster, because a slow host no longer holds up hundreds of fast ones. What you give up is the ordering guarantee across hosts, so free is unsuitable whenever a task genuinely must be complete everywhere before the next begins. The practical approach is linear where ordering matters and free for independent per-host work like patching or agent deployment.

### 3. How do you make an Ansible change safe on a live fleet?

With serial batching and max_fail_percentage together, because each covers a different failure. Serial tells Ansible to process hosts in batches rather than all at once, which converts an all-at-once change into a rolling one - if the change is bad, it has affected one batch rather than the entire estate, and the remaining hosts are still running the previous configuration. That alone is the single most important safety control for fleet automation. max_fail_percentage complements it by aborting the run once failures exceed a threshold, which matters because without it Ansible will happily continue to the next batch even if the current one largely failed, so a broken change propagates through the whole inventory batch by batch while someone watches the failures scroll past. Together they mean a bad playbook stops early with a bounded blast radius. Beyond those two, running with check mode and diff first gives a preview of what would change, and limiting to a small group for a canary run before widening is the equivalent of a staged rollout. The general principle is the same as any deployment: make the change incrementally, observe, and have it stop by itself when something is wrong.

## Certification alignment

- Red Hat Certified Specialist in Ansible Automation
- Red Hat Certified Engineer (RHCE)
- Ansible Automation Platform administration
- Azure AZ-400 - DevOps Engineer Expert

## References

- Ansible documentation - Playbook execution strategies
- Ansible documentation - Connection methods, pipelining and performance tuning
- Ansible documentation - Rolling updates with serial and max_fail_percentage
- Ansible documentation - Caching facts and gather_subset

## Suggested video search

Ansible performance tuning forks pipelining ControlPersist gather_facts fact caching strategy free serial max_fail_percentage tutorial

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
