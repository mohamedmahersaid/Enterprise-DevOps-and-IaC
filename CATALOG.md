# DevOps & IaC catalog

Infrastructure as Code and delivery engineering: Terraform state and module design, Bicep for Azure-native IaC, Git branching and CI/CD pipeline architecture, and GitOps with containers for progressive, auditable deployment.

## Infrastructure as Code

Terraform and Bicep from state fundamentals to enterprise module registries and policy-gated pipelines.

### Terraform

- **Advanced:** [Terraform State & Backends](docs/dv-iac/dv-terraform/dv-tf-state.md)
- **Enterprise:** [Terraform Modules & Enterprise Patterns](docs/dv-iac/dv-terraform/dv-tf-modules.md)

### Bicep & Azure-Native IaC

- **Intermediate:** [Bicep Language & Deployment Model](docs/dv-iac/dv-bicep/dv-bicep-fundamentals.md)
- **Advanced:** [Pipeline-Driven Azure Deployments](docs/dv-iac/dv-bicep/dv-bicep-cicd.md)

## CI/CD & GitOps

Source-control strategy, pipeline architecture, container delivery, and GitOps reconciliation with Argo CD / Flux.

### Git Strategy & Pipeline Architecture

- **Intermediate:** [Branching Strategies & Trunk-Based Development](docs/dv-delivery/dv-git-cicd/dv-git-branching.md)
- **Enterprise:** [CI/CD Pipeline Architecture & Supply-Chain Security](docs/dv-delivery/dv-git-cicd/dv-pipeline-design.md)

### Containers & GitOps

- **Intermediate:** [Docker & Kubernetes Deployment Fundamentals](docs/dv-delivery/dv-containers-gitops/dv-docker-k8s.md)
- **Advanced:** [GitOps with Argo CD & Flux](docs/dv-delivery/dv-containers-gitops/dv-gitops-argocd.md)

## Delivery Engineering

Release strategy, pipeline testing gates, artifact/registry management, and the platform engineering practices that let large organizations ship safely at speed.

### Release Strategies & Pipeline Testing

- **Advanced:** [Release Strategies: Blue/Green, Canary, Feature Flags](docs/dv-delivery-engineering/dv-release-testing/dv-release-strategies.md)
- **Intermediate:** [Testing in Pipelines: Unit, Integration, Security Gates](docs/dv-delivery-engineering/dv-release-testing/dv-pipeline-testing-gates.md)

### Artifact Management & Platform Engineering

- **Intermediate:** [Artifact Registry Management: Container Images, Helm Charts and Packages](docs/dv-delivery-engineering/dv-artifact-platform/dv-artifact-registry-mgmt.md)
- **Advanced:** [Platform Engineering & Developer Portals](docs/dv-delivery-engineering/dv-artifact-platform/dv-platform-engineering-portals.md)

## Infrastructure as Code Engineering



### Module Design and State Evolution

- **Advanced:** [Terraform Module Design, Composition and Versioning](docs/dv-tree-iacengineering/dv-branch-modulestate/dv-tf-module-design.md)
- **Expert:** [Terraform State Refactoring and Import: moved Blocks, import and State Surgery](docs/dv-tree-iacengineering/dv-branch-modulestate/dv-tf-refactor-import.md)
- **Advanced:** [Terraform Provider Versioning, Lock Files and Upgrade Strategy](docs/dv-tree-iacengineering/dv-branch-modulestate/dv-tf-provider-versioning.md)

### IaC Testing, Policy and Blast Radius

- **Advanced:** [Infrastructure as Code Testing and Policy as Code: Validation, Plan Gates and Compliance](docs/dv-tree-iacengineering/dv-branch-iacquality/dv-iac-testing-policy.md)
- **Advanced:** [Infrastructure as Code Blast Radius: State Splitting, Environments and Run Isolation](docs/dv-tree-iacengineering/dv-branch-iacquality/dv-iac-blast-radius.md)

## CI/CD Engineering Depth



### Runner Security and Software Supply Chain

- **Expert:** [CI/CD Runner Architecture: Ephemeral GitHub Actions Runners, Isolation and Compromise Paths](docs/dv-tree-cicddepth/dv-branch-runnersupply/dv-cicd-runner-architecture.md)
- **Advanced:** [CI/CD Secrets and OIDC Federation: Eliminating Long-Lived Cloud Credentials in GitHub Actions and GitLab](docs/dv-tree-cicddepth/dv-branch-runnersupply/dv-cicd-oidc-secrets.md)
- **Expert:** [Software Supply Chain Integrity in CI/CD: Provenance, SLSA, SBOM and Dependency Confusion](docs/dv-tree-cicddepth/dv-branch-runnersupply/dv-cicd-supply-chain.md)

### Build Efficiency and Delivery Control

- **Advanced:** [CI/CD Build Caching and Monorepo Delivery: Path Filtering, Artifact Reuse and Reproducibility](docs/dv-tree-cicddepth/dv-branch-deliverycontrol/dv-cicd-build-caching.md)
- **Advanced:** [CI/CD Deployment Gates and Environments: Approvals, Auditability and Rollback Readiness](docs/dv-tree-cicddepth/dv-branch-deliverycontrol/dv-cicd-deployment-gates.md)

## Configuration Management at Fleet Scale



### Ansible and Fleet Configuration

- **Advanced:** [Ansible Playbook Architecture at Scale: Roles, Collections and Inventory Design](docs/dv-tree-cfgdelivery/dv-branch-ansiblefleet/dv-ansible-playbook-architecture.md)
- **Advanced:** [Ansible Execution Model and Fleet Performance: Fact Gathering, Forks and Strategies](docs/dv-tree-cfgdelivery/dv-branch-ansiblefleet/dv-ansible-execution-scale.md)
- **Advanced:** [Configuration Drift Detection and Remediation Across Fleets](docs/dv-tree-cfgdelivery/dv-branch-ansiblefleet/dv-config-drift.md)

## Delivery Performance and Environments



### Delivery Metrics, Environments and Feature Control

- **Advanced:** [DORA Delivery Metrics: Lead Time, Deployment Frequency, MTTR and Change Failure Rate](docs/dv-tree-deliveryperf/dv-branch-metricsenv/dv-dora-metrics.md)
- **Advanced:** [Ephemeral Preview Environments: Per-Branch Provisioning, Data Seeding and Teardown](docs/dv-tree-deliveryperf/dv-branch-metricsenv/dv-preview-environments.md)
- **Advanced:** [Feature Flag Engineering: Decoupling Release from Deploy, Flag Debt and Kill Switches](docs/dv-tree-deliveryperf/dv-branch-metricsenv/dv-feature-flags.md)

## Internal Developer Platform Engineering



### Golden Paths, Catalogue and Operating Model

- **Advanced:** [Developer Golden Paths: Self-Service Provisioning and Paved Roads](docs/dv-tree-idpdepth/dv-branch-goldenpaths/dv-idp-golden-paths.md)
- **Advanced:** [Backstage Software Catalogue and Service Ownership: Components, Metadata and Decay](docs/dv-tree-idpdepth/dv-branch-goldenpaths/dv-backstage-catalog.md)
