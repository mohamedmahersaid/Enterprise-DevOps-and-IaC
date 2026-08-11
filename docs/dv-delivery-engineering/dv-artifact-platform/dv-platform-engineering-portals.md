---
id: 'dv-platform-engineering-portals'
title: 'Platform Engineering & Developer Portals'
level: 'Advanced'
forest: 'DevOps & IaC'
tree: 'Delivery Engineering'
branch: 'Artifact Management & Platform Engineering'
---

# Platform Engineering & Developer Portals

**Level:** Advanced
**Tree:** [Delivery Engineering](../README.md)
**Branch:** [Artifact Management & Platform Engineering](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Platform Engineering and Developer Portals

Platform engineering treats internal infrastructure and tooling as a product, with application developers as the customers, delivered through a **self-service Internal Developer Platform (IDP)** rather than developers filing tickets to a central ops team for every environment or resource.

The core mechanism is the **Golden Path**: a paved, opinionated, well-supported way to accomplish a common task (spin up a new service, provision a database, deploy to production) that is easy to follow and comes with security, observability, and compliance built in by default. Golden paths are not mandatory walls — teams can deviate for good reason — but the default path should be the easiest path, so most teams take it without being forced.

Developer portals (Backstage, Port, Cortex) provide the user-facing catalog: a searchable inventory of every service with ownership, documentation, dependencies, and health status, plus **software templates** that scaffold a new service already wired into CI/CD, observability, and security scanning. This directly reduces the time from 'I need a new service' to 'first deployment', a key platform engineering metric.

Critically, platform teams measure success via developer experience metrics (time-to-first-deploy, self-service adoption rate, ticket volume reduction) rather than infrastructure metrics alone. A platform that is technically sophisticated but ignored by developers in favor of tickets to the ops team has failed its purpose; the platform's API/UX quality is as important as its underlying automation.

## Architecture and flow

```mermaid
flowchart TD
  A[Developer] -->|self-service| B[Developer Portal: Backstage]
  B --> C[Software Template: New Service]
  C --> D[Scaffolds repo + CI/CD + observability + security scanning]
  D --> E[Golden Path Deployment]
  B --> F[Service Catalog: ownership, docs, health]
  E --> G[Production]
  A -.deviates for good reason.-> H[Custom path, still governed]
```

## Commands

### Command 1

Scaffold a new Backstage developer portal instance

```text
npx @backstage/create-app@latest
```

### Command 2

Instantiate a golden-path software template to scaffold a new service with CI/CD pre-wired

```text
backstage-cli create --template service-standard --name my-new-service
```

### Command 3

Provision infrastructure via a Crossplane composite resource exposed as a self-service platform API

```text
kubectl apply -f crossplane-composite-resource.yaml
```

## Automation scripts

### service-template.yaml

```yaml
apiVersion: scaffolder.backstage.io/v1beta3
kind: Template
metadata:
  name: golden-path-service
  title: Standard Microservice
spec:
  parameters:
    - title: Service details
      required: [name, owner]
      properties:
        name: { type: string }
        owner: { type: string }
  steps:
    - id: fetch
      name: Fetch base skeleton
      action: fetch:template
      input:
        url: ./skeleton
        values:
          name: ${{ parameters.name }}
    - id: publish
      name: Publish to Git
      action: publish:github
    - id: register
      name: Register in catalog
      action: catalog:register
```

## Lab

**Objective:** Stand up a developer portal with a service catalog and a golden-path template that scaffolds a new service pre-wired with CI/CD.

### Steps

1. Deploy a Backstage instance and connect it to the organization's git provider
2. Register two or three existing services in the software catalog with ownership metadata
3. Create a software template that scaffolds a new service with a working pipeline and health-check endpoint
4. Use the template to create a new service end-to-end through the portal UI
5. Measure and record the time from template invocation to first successful deployment

### Validation

New service is created with CI/CD, ownership, and catalog registration without manual ticket filing,Time-to-first-deploy is measured and materially lower than the prior manual process,Catalog correctly shows ownership and health status for all registered services

## Operational automation

Automate catalog registration via a discovery integration that scans repositories for a catalog-info.yaml and auto-registers services, keeping the catalog accurate without manual upkeep. Instrument the portal to emit adoption metrics (templates used, self-service actions vs. tickets filed) to a dashboard so the platform team can measure and iterate on developer experience like a product.

## Troubleshooting

### Scenario 1: Developers keep filing tickets instead of using the self-service portal

**Likely cause:** Golden path template is harder or slower to use than just asking a human, or lacks a capability developers actually need

**Resolution:** Interview developers to find the missing capability or friction point, and treat the portal as a product with a backlog driven by developer feedback

### Scenario 2: Service catalog is stale and shows incorrect ownership

**Likely cause:** Catalog entries are manually maintained and drift as teams reorganize

**Resolution:** Automate catalog registration and ownership sync from a source of truth (git repo metadata, org chart integration) instead of manual entry

### Scenario 3: Golden path template produces services that fail security scans

**Likely cause:** Template skeleton was not updated when security or compliance requirements changed

**Resolution:** Version templates, and add a scheduled job that re-validates existing template output against current security policy, updating the template centrally

## Interview questions

### 1. What is a 'golden path' in platform engineering and why should it be the easiest option rather than mandatory?

A golden path is an opinionated, well-supported default way to accomplish a common task with security and observability built in. Making it easiest rather than mandatory drives organic adoption, whereas forcing it invites workarounds and shadow processes when the path does not fit an edge case.

### 2. How do you measure whether a platform engineering initiative is succeeding?

Through developer experience metrics like time-to-first-deploy, self-service adoption rate, and reduction in tickets to central ops teams, treating the platform as a product with its own user satisfaction metrics rather than judging it purely on infrastructure sophistication.

### 3. What role does a service catalog like Backstage play beyond being a documentation wiki?

It provides a live, structured inventory tying every service to its ownership, dependencies, CI/CD status, and health, and integrates software templates so it becomes an actionable self-service entry point, not just static documentation.

## Certification alignment

- AZ-400 - Platform and developer experience practices

## References

- Backstage.io documentation and Software Templates
- Team Topologies (Skelton & Pais): platform team model
- CNCF Platforms White Paper

## Suggested video search

platform engineering internal developer platform backstage golden path

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
