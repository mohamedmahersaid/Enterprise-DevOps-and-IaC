---
id: 'dv-git-branching'
title: 'Branching Strategies & Trunk-Based Development'
level: 'Intermediate'
forest: 'DevOps & IaC'
tree: 'CI/CD & GitOps'
branch: 'Git Strategy & Pipeline Architecture'
---

# Branching Strategies & Trunk-Based Development

**Level:** Intermediate
**Tree:** [CI/CD & GitOps](../README.md)
**Branch:** [Git Strategy & Pipeline Architecture](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Branching Strategy as Delivery Architecture

A branching strategy is not a Git preference — it determines integration frequency, and integration frequency determines delivery performance. DORA research consistently links **trunk-based development** (short-lived branches merged to main within a day or two, main always releasable) with elite delivery outcomes.

**GitFlow** (develop, release, hotfix, feature branches) suits products with long-lived parallel release versions — packaged software, firmware — but its long-lived branches breed merge conflicts and delayed integration; it is an anti-pattern for continuously delivered services. **GitHub Flow** (branch, PR, merge to main, deploy) is trunk-based in spirit and fits most service teams. **Release branches** cut from trunk remain legitimate for stabilization windows or supporting version N-1, with fixes cherry-picked from trunk, never developed on the release branch first.

The enabling practices matter more than the diagram: small PRs (reviewable in minutes), **feature flags** to decouple deploy from release so incomplete work merges safely, fast CI (under ten minutes) as a merge gate, branch protection with required checks and CODEOWNERS, and merge queues at scale to keep main green under high PR volume.

Commit discipline: conventional commits (feat:, fix:, chore:) enable automated changelog and SemVer release tooling. History strategy — squash-merge for tidy linear history per PR is the common enterprise default; rebase-heavy workflows demand more Git skill and careful force-push hygiene (--force-with-lease only, never on shared branches).

For regulated environments, branch protection plus PR review plus signed commits forms the technical control implementing segregation of duties that auditors map to change-management requirements.

## Architecture and flow

```mermaid
flowchart TD
  M[main - always releasable] --> F1[feature/short-lived <2 days]
  F1 -->|small PR + CI + review| M
  M -->|tag v2.3.0| REL[release/2.3 stabilization]
  M --> FF[Feature Flags decouple deploy from release]
  M -->|CD pipeline| PRODENV[Production]
  HOT[fix on main] -->|cherry-pick| REL
```

## Commands

### Command 1

Create a short-lived feature branch

```text
git switch -c feature/order-validation
```

### Command 2

Update a feature branch on latest main safely

```text
git rebase origin/main && git push --force-with-lease
```

### Command 3

Port a trunk fix to a release branch with source reference

```text
git cherry-pick -x 4f9d21c
```

### Command 4

Open a PR and auto-squash-merge once checks pass

```text
gh pr create --fill --base main && gh pr merge --squash --auto
```

## Automation scripts

### check_branch_hygiene.sh

```bash
#!/usr/bin/env bash
# Reports stale branches (no commits in N days) and unmerged branch count
set -euo pipefail
DAYS="\${1:-14}"
NOW=\$(date +%s)
LIMIT=\$(( DAYS * 86400 ))
git fetch --prune --quiet
STALE=0
while read -r TS BRANCH; do
  [[ "\$BRANCH" == "origin/main" || "\$BRANCH" == "origin/HEAD" ]] && continue
  AGE=\$(( NOW - TS ))
  if (( AGE > LIMIT )); then
    echo "STALE (\$(( AGE / 86400 ))d): \$BRANCH"
    STALE=\$(( STALE + 1 ))
  fi
done < <(git for-each-ref --format='%(committerdate:unix) %(refname:short)' refs/remotes/origin)
echo "---"
echo "Stale branches over \$DAYS days: \$STALE"
(( STALE == 0 )) || exit 2
```

## Lab

**Objective:** Configure a protected trunk workflow with enforced review, CI gate, and a flagged incomplete feature merged safely.

### Steps

1. Create a repo with a main branch and a CI workflow running tests on every PR.
2. Enable branch protection: require PR, one review, passing CI, and forbid force pushes.
3. Add a CODEOWNERS file routing infra/ changes to a platform team.
4. Implement a feature behind a boolean flag defaulting to off; merge it while incomplete.
5. Verify production behavior is unchanged, then enable the flag via configuration and verify the feature.
6. Simulate a hotfix: branch from main, fix, PR, squash-merge, tag a patch release.

### Validation

Direct push to main is rejected by protection rules.,PR without CODEOWNERS review cannot merge for infra/ paths.,Flag off/on toggles the feature with no redeploy.

## Operational automation

## Automating source-control governance

- Manage repo settings, protections, and CODEOWNERS as code with Terraform's GitHub/Azure DevOps providers.
- **Merge queue** (GitHub) serializes merges against fresh CI, keeping main green at high PR volume.
- **semantic-release/release-please** turn conventional commits into automated versioning and changelogs.
- Scheduled stale-branch reports and auto-deletion of merged branches keep the repo navigable.
- Enforce commit signing and DCO via required checks for supply-chain integrity.

## Troubleshooting

### Scenario 1: Constant painful merge conflicts across the team

**Likely cause:** Long-lived branches integrating infrequently; large PRs touching shared files

**Resolution:** Shrink branch lifetime to under two days, split PRs, rebase branches daily on main, and refactor hotspot files that everyone edits

### Scenario 2: main is frequently broken despite required CI

**Likely cause:** CI runs on the branch head, not the merge result; semantic conflicts between concurrently merged PRs

**Resolution:** Require branches to be up to date before merge or enable a merge queue that tests the actual merge commit

### Scenario 3: Feature flag debt: dozens of stale flags nobody removes

**Likely cause:** No lifecycle ownership for flags after release

**Resolution:** Track flags with owners and expiry dates, alert on flags past expiry, and make flag removal part of the definition of done for each feature

## Interview questions

### 1. Why does trunk-based development correlate with better delivery performance?

Small, frequent merges shrink integration risk and review latency; main stays releasable so lead time drops; conflicts surface within hours not weeks; and always-releasable trunk enables continuous delivery and fast rollback. The practices it forces — small batches, fast CI, flags — are themselves the performance drivers.

### 2. When is GitFlow still the right choice?

When you genuinely ship and support multiple long-lived versions simultaneously — packaged/on-prem software, mobile apps with slow release trains, firmware. The develop/release/hotfix structure models parallel version maintenance; for a single continuously deployed service it only adds integration delay.

### 3. How do feature flags change branching?

They decouple code integration from feature release: incomplete work merges to trunk dark, eliminating long-lived feature branches. Release becomes a runtime configuration decision with instant kill-switch rollback. The cost is flag lifecycle management and testing both flag states.

### 4. Squash, merge commit, or rebase for PR integration?

Squash gives one atomic, revertable commit per PR and a linear history — the pragmatic enterprise default. Merge commits preserve full branch context at the cost of noisy history. Rebase-fast-forward gives linearity while preserving individual commits but requires disciplined, well-crafted commits. Consistency across the org matters more than the choice.

## Certification alignment

- AZ-400 - Design a source control strategy and branching model
- GitHub Actions certification - workflow triggers and protections
- AZ-305 - DevOps and operational design considerations

## References

- trunkbaseddevelopment.com - canonical patterns and trade-offs
- DORA / Accelerate State of DevOps research on integration practices
- GitHub documentation: branch protection rules and merge queue

## Suggested video search

trunk based development vs gitflow feature flags DORA delivery performance

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
