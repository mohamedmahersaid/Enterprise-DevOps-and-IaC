---
id: 'dv-cicd-runner-architecture'
title: 'CI/CD Runner Architecture: Ephemeral GitHub Actions Runners, Isolation and Compromise Paths'
level: 'Expert'
forest: 'DevOps & IaC'
tree: 'CI/CD Engineering Depth'
branch: 'Runner Security and Software Supply Chain'
---

# CI/CD Runner Architecture: Ephemeral GitHub Actions Runners, Isolation and Compromise Paths

**Level:** Expert
**Tree:** [CI/CD Engineering Depth](../README.md)
**Branch:** [Runner Security and Software Supply Chain](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# CI/CD Runner Architecture: Ephemeral GitHub Actions Runners, Isolation and Compromise Paths

A CI runner executes arbitrary code from a repository with whatever credentials it holds. That single sentence explains why runners are among the highest-value targets in an organisation and why their architecture deserves more thought than it usually gets.

## Hosted versus self-hosted changes the threat model

**Provider-hosted runners** are created fresh for each job and destroyed afterwards, so there is no persistence between jobs by construction. The trade is limited control over image contents, network position and performance.

**Self-hosted runners** give access to private networks, custom hardware and cached dependencies - and introduce the problem that matters: unless deliberately made ephemeral, **state persists between jobs**. Anything one job leaves behind on disk, in the Docker daemon, in environment variables, or in a credential cache is available to the next job, which may belong to an entirely different team or an untrusted pull request.

## The persistent runner compromise path

The realistic attack is straightforward. A job runs and writes a malicious file, modifies a tool on the PATH, or poisons a build cache. A later job on the same runner executes it, and that job may have production deployment credentials the first job did not.

This is not exotic - it is the natural consequence of shared mutable state. **Ephemeral runners**, destroyed after a single job, eliminate the entire class. Kubernetes-based runner controllers and equivalent autoscaling setups make this practical at scale.

## Untrusted pull requests are the sharpest edge

Running CI on pull requests from forks means **executing code written by someone outside the organisation**. If those jobs run on a self-hosted runner inside the corporate network with access to secrets, an attacker simply opens a pull request containing whatever they want executed.

The controls are: never run fork pull requests on self-hosted runners without explicit approval; use the workflow trigger that runs against the **base repository without secrets** for untrusted contributions; and require approval before any workflow runs for first-time contributors.

A related trap in GitHub Actions specifically is the **pull_request_target** trigger, which runs with repository secrets available. Combined with checking out the pull request head, it executes untrusted code with full secret access - a well-documented and repeatedly exploited pattern.

## Third-party actions are dependencies with commit access

An action referenced by a mutable tag can change without notice. Pinning to a **full commit SHA** rather than a tag makes the dependency immutable, which is the same argument as pinning module versions or provider versions - and here the consequence of a compromised dependency is arbitrary code execution with your pipeline credentials.

## Least privilege for the job token

Default workflow token permissions are usually broader than any single job needs. Setting a **read-only default and granting write permissions per job** limits what a compromised step can do. Similarly, a runner should hold **no standing cloud credentials** - which is what OIDC federation exists to solve.

## Network position is part of the design

A self-hosted runner inside a production network can reach everything that network can. Placing runners in an isolated network segment with explicit egress rules, rather than alongside production workloads, limits lateral movement from a compromised job - and is frequently the difference between a contained incident and a serious one.

## Architecture and flow

```mermaid
flowchart TD
    A["A runner executes ARBITRARY REPO CODE with its credentials"] --> B[Highest-value target]
    C[Provider-hosted] --> D["Fresh per job, destroyed after - no persistence by construction"]
    C --> E["Trade: less control over image, network, performance"]
    F[Self-hosted] --> G["Private network access, custom hardware, warm caches"]
    F --> H["Unless EPHEMERAL, state PERSISTS between jobs"]
    H --> I["Disk, Docker daemon, env vars, credential caches"]
    I --> J["Available to the NEXT job - possibly another team"]
    K[Compromise path] --> L["Job A writes a malicious file or poisons a cache"]
    L --> M["Job B on the same runner executes it"]
    M --> N["Job B may hold PRODUCTION credentials Job A did not"]
    N --> O["Fix: EPHEMERAL runners destroyed after one job"]
    P[Untrusted fork pull requests] --> Q["Executing code written OUTSIDE the organisation"]
    Q --> R["On a self-hosted runner with secrets = open a PR, run anything"]
    R --> S["Require approval; run without secrets for untrusted contributions"]
    Q --> T["pull_request_target runs WITH repository secrets"]
    T --> U["Plus checking out PR head = untrusted code + full secrets"]
    V[Third-party actions] --> W["Mutable tag can change without notice"]
    W --> X["Pin to a full commit SHA - immutable"]
    Y[Least privilege] --> Z["Read-only default token, write granted per job"]
```

## Commands

### Command 1

Self-hosted runners registered to a repository, with their labels and status

```text
gh api /repos/OWNER/REPO/actions/runners --jq ".runners[] | {name, status, labels: [.labels[].name]}"
```

### Command 2

Organisation-level runners, which are reachable by many repositories

```text
gh api /orgs/ORG/actions/runners --jq ".runners[] | {name, status}"
```

### Command 3

Which actions are allowed to run, the control point for third-party action policy

```text
gh api /repos/OWNER/REPO/actions/permissions --jq "."
```

### Command 4

Default workflow token permissions - read-only is the safe default

```text
gh api /repos/OWNER/REPO/actions/permissions/workflow --jq "."
```

### Command 5

The trigger that runs with repository secrets available - review every occurrence carefully

```text
grep -rn "pull_request_target" .github/workflows/
```

### Command 6

Actions pinned to a mutable tag or branch rather than an immutable commit SHA

```text
grep -rnE "uses: +[^@]+@(v[0-9]+|main|master)" .github/workflows/
```

### Command 7

Workflows targeting self-hosted runners, which need the ephemeral and fork checks applied

```text
grep -rn "runs-on: self-hosted" .github/workflows/
```

### Command 8

Secret names available to workflows in this repository

```text
gh api /repos/OWNER/REPO/actions/secrets --jq ".secrets[].name"
```

## Automation scripts

### CI/CD workflow security auditor

```bash
#!/usr/bin/env bash
# Audits workflow definitions for the patterns that lead to runner compromise:
# untrusted-code triggers with secrets, unpinned actions, and self-hosted + fork.
set -uo pipefail
rc=0
DIR="${1:-.github/workflows}"

[ -d "$DIR" ] || { echo "no workflow directory at $DIR"; exit 2; }

echo "== pull_request_target (runs WITH repository secrets) =="
grep -rln "pull_request_target" "$DIR" 2>/dev/null | while read -r f; do
    echo "  $f"

    # The dangerous combination is pull_request_target plus checking out PR head.
    if grep -qE "ref: *.*(head\.sha|head\.ref|pull_request\.head)" "$f" 2>/dev/null; then
      echo "    CRITICAL: also checks out the PULL REQUEST HEAD"
      echo "              this executes untrusted code with full secret access"
      rc=1
    else
      echo "    review: ensure untrusted code is never executed in this workflow"
    fi
  done

echo
echo "== self-hosted runners handling fork pull requests =="
grep -rln "self-hosted" "$DIR" 2>/dev/null | while read -r f; do
    if grep -qE "^ *(on|\"on\"):|pull_request" "$f" 2>/dev/null; then
      echo "  $f: self-hosted runner in a pull_request workflow"
      echo "    fork PRs would execute contributor code inside your network"
      echo "    require approval for outside contributors, or use hosted runners here"
      rc=1
    fi
  done

echo
echo "== third-party actions not pinned to a commit SHA =="
unpinned=0
grep -rhnE "uses: +[a-zA-Z0-9_.-]+/[a-zA-Z0-9_.-]+@" "$DIR" 2>/dev/null \
| grep -vE "@[0-9a-f]{40}" | while read -r line; do
    case "$line" in
      *actions/checkout*|*actions/setup*) ;;  # first-party, still worth pinning
    esac
    echo "  ${line}"
    unpinned=$((unpinned + 1))
  done

count=$(grep -rhoE "uses: +[a-zA-Z0-9_.-]+/[a-zA-Z0-9_.-]+@[^ ]*" "$DIR" 2>/dev/null \
  | grep -vcE "@[0-9a-f]{40}" || true)
if [ "${count:-0}" -gt 0 ]; then
  echo "  ${count} action reference(s) on a mutable tag"
  echo "    a mutable tag can be repointed - pin to a full commit SHA for immutability"
  rc=1
fi

echo
echo "== workflow token permissions =="
if grep -rq "permissions:" "$DIR" 2>/dev/null; then
  grep -rhA2 "permissions:" "$DIR" 2>/dev/null | head -12 | sed "s/^/  /"
else
  echo "  no explicit permissions block found"
  echo "    default token scope is usually broader than any job needs"
  echo "    set a read-only default and grant write per job"
  rc=1
fi

echo
echo "== long-lived cloud credentials in secrets (prefer OIDC federation) =="
grep -rhoE "secrets\.[A-Z_]*(AWS|AZURE|GCP|ACCESS_KEY|SECRET_KEY)[A-Z_]*" "$DIR" 2>/dev/null \
  | sort -u | head -10 | sed "s/^/  /"
exit $rc
```

## Lab

**Objective:** Persist an artefact between jobs on a shared runner, then eliminate the class with ephemeral runners.

### Steps

1. Register a persistent self-hosted runner and run a job that writes a file to disk and modifies a tool on the PATH.
2. Run a second, unrelated job on the same runner and confirm it observes both the file and the modified tool.
3. Give the second job a credential the first did not have, and confirm a malicious first job could have captured it.
4. Reconfigure the runner as ephemeral so it is destroyed after each job, then repeat and confirm no state carries over.
5. Create a workflow using pull_request_target that checks out the pull request head, and confirm secrets are available to that untrusted code.
6. Replace it with a trigger that runs without secrets for fork contributions, and pin every third-party action to a commit SHA.

### Validation

You have demonstrated cross-job contamination on a persistent runner, removed it with ephemeral runners, and closed the untrusted-code-with-secrets path.

## Operational automation

## Automating runner security

**Make self-hosted runners ephemeral.** A runner reused across jobs shares disk, daemon and cache state, so anything one job leaves behind is available to the next - which may belong to another team and hold production credentials the first job did not.

**Never execute untrusted fork code on a runner with secrets or network access.** Require approval for outside contributors, and treat pull_request_target combined with checking out the pull request head as a critical finding rather than a style issue.

**Pin third-party actions to full commit SHAs.** A mutable tag can be repointed at any time, and the consequence of a compromised action is arbitrary code execution holding your pipeline credentials.

**Default the workflow token to read-only and grant write per job.** It costs almost nothing and directly limits what a compromised step can reach, which is the difference between a contained incident and a broad one.

## Troubleshooting

### Scenario 1: A build behaves differently depending on which runner picks it up

**Likely cause:** Persistent self-hosted runners have accumulated divergent state - cached dependencies, installed tools, leftover files

**Resolution:** Move to ephemeral runners destroyed after each job, so every run starts from an identical known state

### Scenario 2: A security review flagged that an external contributor could execute code with production credentials

**Likely cause:** Fork pull requests run on a self-hosted runner with secrets available, so opening a pull request is sufficient to run arbitrary code

**Resolution:** Require approval before workflows run for outside contributors, and run untrusted contributions without secrets on hosted runners

### Scenario 3: A third-party action started behaving differently with no change to the workflow

**Likely cause:** The action is referenced by a mutable tag which was repointed to different code

**Resolution:** Pin all action references to full commit SHAs so the dependency is immutable and changes require a reviewed commit

### Scenario 4: A compromised build step was able to modify repository contents unexpectedly

**Likely cause:** The default workflow token carried write permissions broader than the job required

**Resolution:** Set the default token permission to read-only at the repository or organisation level and grant specific write scopes per job

## Interview questions

### 1. Why are CI runners such a high-value target?

Because a runner does two things simultaneously that are individually risky and jointly dangerous: it executes arbitrary code from a repository, and it holds credentials to deploy. Whatever is in the repository - including, on a pull request, code written by someone who does not work for you - runs on that machine, and that machine typically has cloud deployment credentials, registry push access, and often network access to internal systems because it needs to reach them to do its job. So compromising CI does not just get you the build, it gets you the ability to deploy, and frequently a position inside a network that would otherwise be hard to reach. It is also a very attractive target because the compromise can be subtle - an attacker who modifies build output rather than stealing credentials can inject something into an artefact that is then deployed everywhere with full organisational trust, which is precisely the supply chain attack pattern. This is why runner architecture matters more than teams usually assume, and why the single most valuable control is making self-hosted runners ephemeral so nothing persists between jobs.

### 2. What is the specific danger of pull_request_target?

It runs the workflow in the context of the base repository, which means repository secrets are available to it - unlike the normal pull_request trigger, which deliberately withholds secrets from fork contributions precisely because that code is untrusted. The trigger exists for legitimate reasons, such as labelling pull requests or posting comments, where you need a token with write access and the workflow itself does not execute contributor code. The danger arises from a specific combination: using pull_request_target and then explicitly checking out the pull request head. At that point you have fetched untrusted code from a fork and are executing it in a context where all repository secrets are exposed to it - so anyone who can open a pull request can read every secret in the repository. It has been exploited repeatedly in the wild, and it is genuinely easy to write by accident because checking out the pull request head feels like the obvious thing to do when your workflow is about a pull request. The rule is that pull_request_target workflows must never check out or execute contributor code, and any occurrence of both together should be treated as a critical finding.

### 3. Why pin actions to a commit SHA rather than a version tag?

Because a tag is a mutable pointer and a commit SHA is not. When you reference an action by a tag, the maintainer - or anyone who compromises the maintainer account - can repoint that tag at entirely different code, and your next workflow run executes it with no change to your repository and nothing to review. Given that an action runs with your pipeline credentials and can read your secrets and modify your build output, that is arbitrary code execution granted on the basis of trusting a tag to stay put. Pinning to a full commit SHA makes the reference immutable: that SHA is that exact tree, permanently, and moving to a new version becomes a commit in your repository that appears in a pull request and can be reviewed. It is the same reasoning as pinning Terraform module versions or committing a provider lock file, and the consequence of getting it wrong is more severe here because the payload runs with credentials rather than just producing infrastructure. The practical cost is that updates become explicit work, which is why tooling that raises automated pull requests to bump pinned SHAs is worth having alongside.

## Certification alignment

- Azure AZ-400 - DevOps Engineer Expert
- AWS Certified DevOps Engineer - Professional
- Certified Kubernetes Security Specialist (CKS)
- GitHub Actions and CI/CD security best-practice guidance

## References

- GitHub documentation - Security hardening for GitHub Actions
- GitHub documentation - Self-hosted runner security and ephemeral runners
- GitLab documentation - Runner security and isolation models
- OWASP CI/CD Security Top 10

## Suggested video search

GitHub Actions self-hosted runner security ephemeral runners pull_request_target fork secrets pin action SHA tutorial

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
