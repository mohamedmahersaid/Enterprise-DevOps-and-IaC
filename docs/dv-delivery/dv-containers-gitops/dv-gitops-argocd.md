---
id: 'dv-gitops-argocd'
title: 'GitOps with Argo CD & Flux'
level: 'Advanced'
forest: 'DevOps & IaC'
tree: 'CI/CD & GitOps'
branch: 'Containers & GitOps'
---

# GitOps with Argo CD & Flux

**Level:** Advanced
**Tree:** [CI/CD & GitOps](../README.md)
**Branch:** [Containers & GitOps](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# GitOps: Reconciliation-Driven Delivery

GitOps replaces push-based deployment with **continuous reconciliation**: desired state lives in Git; an in-cluster controller (Argo CD or Flux) continuously compares live state against Git and converges them. The four principles — declarative, versioned and immutable, pulled automatically, continuously reconciled — yield properties push pipelines cannot: drift is detected and repaired within minutes, cluster credentials never leave the cluster (CI has no kubeconfig), disaster recovery is re-pointing a controller at the repo, and the audit trail is git log.

**Argo CD** models each deployable as an Application CR (source repo/path/revision, destination cluster/namespace, sync policy); **ApplicationSets** generate Applications across clusters and teams from generators (cluster list, Git directories, pull requests). Sync waves and hooks order dependencies; automated sync with prune and self-heal closes the loop; the UI gives visual diff and history. **Flux** composes GitRepository/OCIRepository sources with Kustomization and HelmRelease controllers — more Kubernetes-native and headless, favored for platform plumbing; Argo's UI makes it popular with application teams. Both support Helm and Kustomize, SOPS/SealedSecrets for encrypted secrets in Git, and multi-tenancy via projects/namespaces.

The standard enterprise pattern separates **app repos** (source code; CI builds and pushes images) from **environment/config repos** (manifests per environment). CI's final act is a PR bumping the image digest in the config repo — promotion between environments is a Git merge, reviewable and revertible. Progressive delivery adds **Argo Rollouts or Flagger**: canary steps driven by live metrics with automated rollback, turning deployment risk into an SLO-measured, automated decision rather than a human watching dashboards.

## Architecture and flow

```mermaid
flowchart TD
  DEVREPO[App Repo] --> CI[CI: build + scan + sign image]
  CI -->|PR: bump digest| CFG[Config Repo env/prod]
  CFG -->|merge| GIT[(Git desired state)]
  ARGO[Argo CD Controller in cluster] -->|pull + diff| GIT
  ARGO -->|sync| K8S[Cluster live state]
  K8S -->|drift detected| ARGO
  ROLL[Argo Rollouts canary + metric analysis] --> K8S
  ROLL -->|SLO breach| REV[Auto rollback]
```

## Commands

### Command 1

Create an auto-syncing, self-healing Application

```text
argocd app create web-prod --repo https://git.corp.com/platform/config.git --path envs/prod/web --dest-server https://kubernetes.default.svc --dest-namespace web --sync-policy automated --auto-prune --self-heal
```

### Command 2

Show the diff between Git desired state and live cluster state

```text
argocd app diff web-prod
```

### Command 3

Flux equivalent: reconcile a path with pruning

```text
flux create kustomization apps --source=GitRepository/config --path='./envs/prod' --prune=true --interval=5m
```

### Command 4

Watch a canary rollout progress through its steps

```text
kubectl argo rollouts get rollout web --watch
```

## Automation scripts

### applicationset-clusters.yaml

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: web-all-clusters
  namespace: argocd
spec:
  goTemplate: true
  generators:
    - clusters:
        selector:
          matchLabels:
            env: prod
  template:
    metadata:
      name: 'web-{{.name}}'
    spec:
      project: web
      source:
        repoURL: https://git.corp.com/platform/config.git
        targetRevision: main
        path: 'envs/prod/web'
      destination:
        server: '{{.server}}'
        namespace: web
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
          - CreateNamespace=true
        retry:
          limit: 3
          backoff: { duration: 30s, factor: 2 }
```

## Lab

**Objective:** Operate a full GitOps loop: Git-driven deploy, drift self-heal, and a metric-gated canary with automatic rollback.

### Steps

1. Install Argo CD and register a config repo containing a Kustomize app with dev and prod overlays.
2. Create Applications for both overlays; enable automated sync with prune and self-heal on prod.
3. Promote a new image by PR-merging a digest bump into the prod overlay; watch Argo converge.
4. Manually kubectl scale the prod deployment to 10 and watch self-heal revert it.
5. Install Argo Rollouts; convert the Deployment to a Rollout with 20/50/100 canary steps and an AnalysisTemplate on error rate.
6. Ship a build returning 500s and observe automated abort and rollback.

### Validation

argocd app diff is empty after each successful sync.,Manual scale change reverts within the reconciliation interval and is logged as drift.,Rollout history shows the aborted canary with the failed analysis run attached.

## Operational automation

## Extending the GitOps platform

- **App-of-apps / ApplicationSets** bootstrap entire clusters from one root Application — DR becomes cluster rebuild plus one apply.
- **Renovate** watches registries and raises digest-bump PRs, making promotion queue-driven.
- Encrypt secrets in Git with **SOPS + age/KMS** decrypted by the controller, or reference external stores via External Secrets Operator.
- Alert on Argo sync-failed and degraded health conditions into the on-call channel; export sync events for DORA metrics.
- Enforce that clusters only run Git-sourced workloads by pairing GitOps with admission policies rejecting unknown images.

## Troubleshooting

### Scenario 1: Application stuck OutOfSync but diff appears empty

**Likely cause:** Mutating webhooks or controllers rewrite fields (defaults, injected sidecars) so live never matches Git

**Resolution:** Add ignoreDifferences for the mutated fields or use server-side apply; for injected sidecars ignore the template metadata paths concerned

### Scenario 2: Self-heal fights an HPA over replica count

**Likely cause:** replicas is declared in Git while the HPA also manages it

**Resolution:** Remove replicas from the manifest (or ignoreDifferences on spec.replicas) so the HPA owns scaling and Git owns everything else

### Scenario 3: Sync fails with pruning warnings about resources not in Git

**Likely cause:** Resources created out-of-band in the managed namespace, or CRDs/orphans from an old chart version

**Resolution:** Decide ownership: import them into Git, annotate to exclude from Argo management, or allow prune to remove them after review

## Interview questions

### 1. What does pull-based GitOps give you that a push pipeline cannot?

Continuous drift detection and self-healing (reconciliation runs forever, not just at deploy time), no cluster credentials in CI (the controller pulls), trivially auditable state (git log is the deployment history), and DR by re-pointing a fresh cluster at the repo. Push pipelines deploy then go blind.

### 2. Argo CD versus Flux — how do you choose?

Both are CNCF-graduated and capable. Argo CD offers a rich UI, SSO/RBAC projects, and ApplicationSets — strong for many app teams needing self-service visibility. Flux is headless, composable, and deeply Kustomize/Helm-controller native — strong for platform bootstrapping and minimal-footprint clusters. Large estates often run Flux for platform components and Argo for app teams.

### 3. How are secrets handled if everything must live in Git?

Never plaintext. Either encrypt in-repo (SOPS with KMS/age keys, SealedSecrets) so only the in-cluster controller can decrypt, or store references while External Secrets Operator pulls values from Key Vault/Secrets Manager at runtime. The second keeps rotation in the vault and Git free of ciphertext churn.

### 4. Describe environment promotion in GitOps without rebuilding artifacts.

CI publishes an immutable digest once. Promotion is a PR moving that digest from the dev overlay to staging to prod overlays — each merge is reviewed, the controller reconciles the target, and rollback is git revert. The artifact never changes; only declared intent moves.

## Certification alignment

- CKA - Application deployment: understand GitOps-managed workloads
- AZ-400 - Implement a deployment strategy including GitOps for AKS
- CKS - Admission control pairing with GitOps-sourced workloads

## References

- OpenGitOps principles (opengitops.dev)
- Argo CD documentation: ApplicationSets, sync policies, Rollouts
- Flux documentation: GitOps Toolkit architecture

## Suggested video search

Argo CD GitOps tutorial app of apps ApplicationSet progressive delivery

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
