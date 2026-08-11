---
id: 'dv-cicd-build-caching'
title: 'CI/CD Build Caching and Monorepo Delivery: Path Filtering, Artifact Reuse and Reproducibility'
level: 'Advanced'
forest: 'DevOps & IaC'
tree: 'CI/CD Engineering Depth'
branch: 'Build Efficiency and Delivery Control'
---

# CI/CD Build Caching and Monorepo Delivery: Path Filtering, Artifact Reuse and Reproducibility

**Level:** Advanced
**Tree:** [CI/CD Engineering Depth](../README.md)
**Branch:** [Build Efficiency and Delivery Control](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# CI/CD Build Caching and Monorepo Delivery: Path Filtering, Artifact Reuse and Reproducibility

Build duration is not merely an inconvenience. It determines how often people integrate, how quickly a bad change is detected, and whether developers wait for feedback or context-switch away from it - so it is a correctness concern as much as a comfort one.

## Caching correctly is about the key, not the storage

A cache is only as good as its **key**. A key that is **too broad** returns a stale cache and the build uses wrong dependencies - which produces failures that are extremely hard to diagnose because the source is correct and the build is not. A key that is **too narrow** never hits, and the cache costs storage while saving nothing.

The correct key is a hash of the **inputs that determine the output** - typically the lock file for dependencies, since that is exactly what defines the resolved tree. Adding a **restore key** prefix allows a partial hit, restoring a近 recent cache and updating it, which is usually much better than starting cold.

**Docker layer caching** follows the same logic through instruction ordering: copy dependency manifests and install dependencies **before** copying application source, so that a source change does not invalidate the dependency layer. Getting that order wrong is the single most common reason container builds are slow.

## Monorepos need the build graph, not full rebuilds

A monorepo where every change triggers every build does not scale - the pipeline time becomes the time of the slowest component regardless of what changed.

**Path filtering** runs jobs only when relevant paths change, which is simple and effective for loosely coupled components. It breaks down with shared libraries, because a change to a shared package must rebuild everything depending on it, and a path filter does not know that.

That requires a **dependency graph** - tools like Nx, Turborepo and Bazel compute what is actually affected by a change and build only that, using **content-addressed caching** so an unchanged component is not rebuilt at all. This is where **remote caching** compounds: if CI has already built a component from identical inputs, another machine can fetch the result rather than rebuilding it.

## Reproducibility is what makes caching safe

Caching aggressively is only sound if identical inputs genuinely produce identical outputs. Where builds embed timestamps, absolute paths, or resolve dependencies loosely, a cached result may differ from a fresh build in ways nobody notices until it matters.

Committed **lock files**, base images pinned by **digest**, and avoiding embedded build timestamps are what make cache hits trustworthy. Reproducibility is also what makes provenance meaningful - a build that cannot be reproduced cannot be independently verified.

## Test selection and the parallelism trade

Running every test on every change is the safe default and eventually the slow one. **Test splitting** across parallel runners reduces wall-clock at proportional cost, while **test impact analysis** runs only tests affected by the change - faster and more expensive to get right, with a real risk of missing a regression if the mapping is wrong.

A reasonable middle position is impact-based selection on pull requests for fast feedback, with the full suite on merge to the main branch, so nothing reaches the mainline without having been fully tested.

## Cache poisoning is a real risk

A cache shared between untrusted and trusted contexts is an attack path: a job from a fork populating a cache that a trusted job later restores is arbitrary code injection. Caches should be **scoped so untrusted builds cannot write** to anything a trusted build reads.

## Architecture and flow

```mermaid
flowchart TD
    A["Build duration is a CORRECTNESS concern"] --> B["Determines integration frequency and detection speed"]
    C[Caching is about the KEY] --> D["Key TOO BROAD = stale cache, wrong dependencies"]
    D --> E["Failures that are very hard to diagnose - source is correct"]
    C --> F["Key TOO NARROW = never hits, costs storage, saves nothing"]
    C --> G["Correct: hash of the inputs determining the output"]
    G --> H["Usually the LOCK FILE - it defines the resolved tree"]
    G --> I["Restore-key prefix allows a partial hit, then update"]
    J[Docker layer caching] --> K["Copy manifests and install deps BEFORE copying source"]
    K --> L["Otherwise a source change invalidates the dependency layer"]
    L --> M["Most common reason container builds are slow"]
    N[Monorepo] --> O["Every change triggers everything = does not scale"]
    O --> P[Path filtering]
    P --> Q["Simple, effective for loosely coupled components"]
    P --> R["BREAKS on shared libraries - filter cannot know dependents"]
    R --> S["Needs a DEPENDENCY GRAPH: Nx, Turborepo, Bazel"]
    S --> T["Content-addressed caching - unchanged component not rebuilt"]
    T --> U["Remote cache: fetch a result another machine already built"]
    V[Reproducibility makes caching SAFE] --> W["Identical inputs must give identical outputs"]
    W --> X["Lock files, digest-pinned base images, no build timestamps"]
    X --> Y["Also what makes provenance meaningful"]
    Z[Cache poisoning] --> AA["Untrusted fork job writes a cache a trusted job restores"]
```

## Commands

### Command 1

Which layers hit cache and which rebuilt - the direct diagnosis for a slow container build

```text
docker build --progress=plain -t app . 2>&1 | grep -iE "CACHED|RUN"
```

### Command 2

Layer sizes and instructions, which reveals ordering that defeats caching

```text
docker history IMAGE --no-trunc --format "{{.Size}}\t{{.CreatedBy}}" | head -15
```

### Command 3

Recent run durations, the baseline for measuring any caching improvement

```text
gh run list --limit 20 --json databaseId,conclusion,startedAt,updatedAt
```

### Command 4

Stored caches with sizes and keys, useful for spotting keys that never hit

```text
gh cache list --limit 20
```

### Command 5

Top-level paths changed by a commit, the input to path filtering decisions

```text
git diff --name-only HEAD~1 HEAD | cut -d/ -f1 | sort -u
```

### Command 6

Which projects a change actually affects according to the dependency graph

```text
npx nx affected:graph --base=main
```

### Command 7

What Turborepo would execute and which tasks it expects to restore from cache

```text
npx turbo run build --dry-run=json | head -c 600
```

### Command 8

The hash typically used as a cache key, since the lock file determines the resolved dependency tree

```text
sha256sum package-lock.json
```

## Automation scripts

### Build cache effectiveness and Dockerfile ordering auditor

```bash
#!/usr/bin/env bash
# Finds the two highest-impact build performance problems: Dockerfile instruction
# ordering that defeats layer caching, and cache keys that cannot hit.
set -uo pipefail
rc=0
DIR="${1:-.}"

echo "== Dockerfile layer ordering =="
find "$DIR" -maxdepth 2 -name "Dockerfile*" 2>/dev/null | while read -r df; do
  echo "  ${df}"

  copy_all=$(grep -nE "^COPY +\. " "$df" 2>/dev/null | head -1 | cut -d: -f1)
  install=$(grep -nE "^RUN .*(npm (ci|install)|pip install|go mod download|mvn|bundle install)" "$df" 2>/dev/null | head -1 | cut -d: -f1)

  if [ -n "${copy_all:-}" ] && [ -n "${install:-}" ]; then
    if [ "${copy_all}" -lt "${install}" ]; then
      echo "    PROBLEM: COPY . (line ${copy_all}) comes BEFORE dependency install (line ${install})"
      echo "      every source change invalidates the dependency layer"
      echo "      copy the lock file and install FIRST, then copy source"
      rc=1
    else
      echo "    ordering looks correct: deps installed before full source copy"
    fi
  fi

  # Unpinned base images make cache hits and reproducibility unreliable.
  grep -nE "^FROM .*:latest" "$df" 2>/dev/null | while IFS=: read -r ln rest; do
    echo "    line ${ln}: base image on :latest - reproducibility is impossible"
    rc=1
  done
done

echo
echo "== CI cache key quality =="
for wf in "${DIR}"/.github/workflows/*.y*ml; do
  [ -f "$wf" ] || continue

  if grep -q "actions/cache" "$wf" 2>/dev/null; then
    echo "  ${wf}"
    keys=$(grep -A3 "actions/cache" "$wf" 2>/dev/null | grep -E "key:|restore-keys:" | head -6)
    printf %s "$keys" | sed "s/^/    /"

    # A key with no hash of a lock file cannot invalidate correctly.
    if ! printf %s "$keys" | grep -qE "hashFiles"; then
      echo "    WARN: cache key does not hash a lock file"
      echo "      too broad returns a STALE cache and the build uses wrong dependencies"
      rc=1
    fi

    if ! printf %s "$keys" | grep -q "restore-keys"; then
      echo "    NOTE: no restore-keys - a miss means a completely cold build"
    fi
  fi
done

echo
echo "== monorepo strategy =="
if [ -f "${DIR}/nx.json" ] || [ -f "${DIR}/turbo.json" ] || [ -f "${DIR}/WORKSPACE" ]; then
  echo "  dependency-graph tooling present (nx/turbo/bazel)"
  echo "  this handles shared-library changes that path filters cannot"
else
  pathfilter=$(grep -rl "paths:" "${DIR}/.github/workflows" 2>/dev/null | grep -c . || true)
  echo "  path filters in ${pathfilter:-0} workflow(s), no dependency-graph tooling"
  [ "${pathfilter:-0}" -gt 0 ] && {
    echo "    path filtering cannot know which components depend on a shared library"
    echo "    a shared change may skip builds that should have run"
  }
fi

echo
echo "== cache scope and poisoning risk =="
grep -rln "pull_request" "${DIR}/.github/workflows" 2>/dev/null | while read -r f; do
  if grep -q "actions/cache" "$f" 2>/dev/null; then
    echo "  ${f}: caches in a pull_request workflow"
    echo "    ensure untrusted fork builds cannot WRITE a cache trusted builds RESTORE"
  fi
done
exit $rc
```

## Lab

**Objective:** Measure the cost of bad Dockerfile ordering and a broad cache key, then fix both and quantify the gain.

### Steps

1. Write a Dockerfile that copies all source before installing dependencies, build it, then change one source file and rebuild, timing both.
2. Reorder so the lock file is copied and dependencies installed before the source copy, then repeat the same change and compare build time.
3. Configure a CI cache with a key that does not hash the lock file, change a dependency, and confirm the build restores a stale cache and uses wrong dependencies.
4. Change the key to hash the lock file, add a restore-key prefix, and confirm correct invalidation with partial hits on unrelated changes.
5. In a monorepo, add path filtering and confirm unrelated components are skipped.
6. Change a shared library that other components depend on, confirm path filtering incorrectly skips dependent builds, then introduce dependency-graph tooling and confirm the affected set is now correct.

### Validation

You have measured the build-time impact of layer ordering, reproduced a stale-cache failure and fixed the key, and shown where path filtering breaks on shared dependencies.

## Operational automation

## Automating build efficiency

**Key caches on a hash of the lock file.** A key too broad returns a stale cache and the build silently uses the wrong dependencies, producing failures that are very hard to diagnose because the source is correct - and a key too narrow never hits at all.

**Order Dockerfile instructions so dependencies install before source is copied.** This single ordering decision is the most common reason container builds are slow, because copying source first invalidates the dependency layer on every commit.

**Use dependency-graph tooling rather than path filters once shared libraries exist.** A path filter cannot know which components depend on a changed shared package, so it will skip builds that should have run - which is a correctness problem, not just an efficiency one.

**Scope caches so untrusted builds cannot write what trusted builds read.** A fork job populating a cache that a trusted job later restores is arbitrary code injection through a path nobody thinks of as executable.

## Troubleshooting

### Scenario 1: A build fails with dependency errors although the source and lock file are correct

**Likely cause:** The cache key is too broad, so a stale cache was restored and the build is using previously resolved dependencies

**Resolution:** Key the cache on a hash of the lock file so any dependency change produces a new key and correct invalidation

### Scenario 2: Container builds take almost as long after a one-line source change as from scratch

**Likely cause:** The Dockerfile copies all source before installing dependencies, so any source change invalidates the dependency layer and everything after it

**Resolution:** Copy the dependency manifest and lock file first, install dependencies, and copy application source afterwards

### Scenario 3: A change to a shared library did not trigger builds of components that depend on it

**Likely cause:** Path filtering only matches changed paths and has no knowledge of the dependency graph between components

**Resolution:** Adopt dependency-graph tooling that computes the affected set from actual dependencies rather than from changed paths

### Scenario 4: Two builds of the same commit produced different artefacts despite cache hits

**Likely cause:** The build is not reproducible - it embeds timestamps, resolves dependencies loosely, or uses a mutable base image tag

**Resolution:** Commit lock files, pin base images by digest and remove embedded build timestamps so cached results are trustworthy

## Interview questions

### 1. What makes a good cache key?

A hash of exactly the inputs that determine the cached output, which for dependency caches means the lock file. The failure modes sit on either side of that. A key that is too broad - something like the branch name or a fixed string - keeps returning the same cache entry even after dependencies have changed, so the build restores a stale set of dependencies and either fails or, worse, succeeds against the wrong versions. That produces genuinely difficult debugging, because the source is correct, the lock file is correct, and the build is nevertheless wrong, with nothing in the logs pointing at the cache. A key that is too narrow - hashing every source file, say - changes on every commit, so the cache never hits and you pay storage costs for something that saves nothing. Hashing the lock file is right because the lock file is precisely the thing that defines the resolved dependency tree: if it has not changed, the dependencies have not changed. The refinement worth adding is a restore-key prefix, which allows a partial hit when the exact key misses, so a dependency change restores a recent cache and updates it rather than starting completely cold.

### 2. Why does Dockerfile instruction order matter so much?

Because Docker caches layers, and any instruction invalidates the cache for itself and everything after it once its inputs change. The common mistake is copying the entire source tree into the image and then running the dependency install. Since the source changes on essentially every commit, the copy layer is invalidated every time, which means the dependency install layer after it is also invalidated - so every build reinstalls all dependencies from scratch even though the dependency manifest has not changed at all. That is usually the single largest contributor to slow container builds. The fix is to order instructions by how frequently their inputs change: copy just the dependency manifest and lock file, run the install, and only then copy the application source. Now a source-only change invalidates only the final copy layer and whatever follows it, while the expensive dependency layer is restored from cache. It is a small reordering with a very large effect, and it generalises to a useful principle - put the things that rarely change early in the file and the things that change constantly at the end.

### 3. When does path filtering stop being sufficient in a monorepo?

As soon as components share libraries, which is usually quite quickly. Path filtering says run this job only when files under this directory changed, and that works well for genuinely independent components - changing the billing service does not need to rebuild the marketing site. The problem arrives with a shared package that several components depend on. A change to that shared library only touches its own directory, so path filters for the dependent components do not match, and their builds are skipped - even though they have effectively changed, because they consume the modified code. That is not merely an efficiency issue, it is a correctness one: you have skipped tests for components whose behaviour may have changed, and a regression can reach the mainline unnoticed. What is needed is a dependency graph, which is what tools like Nx, Turborepo and Bazel provide - they understand which components depend on which, compute the set genuinely affected by a change, and build exactly that. They typically pair it with content-addressed caching so a component whose inputs are unchanged is not rebuilt at all, and with remote caching so a result already built on another machine can be fetched rather than recomputed.

## Certification alignment

- Azure AZ-400 - DevOps Engineer Expert
- AWS Certified DevOps Engineer - Professional
- Google Cloud Professional Cloud DevOps Engineer
- CNCF continuous delivery and platform engineering practice

## References

- Docker documentation - Best practices for writing Dockerfiles and build cache
- GitHub Actions documentation - Caching dependencies to speed up workflows
- Nx and Turborepo documentation - affected projects and remote caching
- Reproducible Builds project - deterministic build practices

## Suggested video search

CI build caching cache key lock file hash Docker layer order monorepo path filtering Nx Turborepo remote cache test impact analysis tutorial

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
