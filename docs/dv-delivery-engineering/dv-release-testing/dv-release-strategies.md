---
id: 'dv-release-strategies'
title: 'Release Strategies: Blue/Green, Canary, Feature Flags'
level: 'Advanced'
forest: 'DevOps & IaC'
tree: 'Delivery Engineering'
branch: 'Release Strategies & Pipeline Testing'
---

# Release Strategies: Blue/Green, Canary, Feature Flags

**Level:** Advanced
**Tree:** [Delivery Engineering](../README.md)
**Branch:** [Release Strategies & Pipeline Testing](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Blue/Green, Canary, and Feature Flags

Modern release strategies decouple **deployment** (getting new code onto infrastructure) from **release** (exposing it to users), reducing the blast radius of failures.

**Blue/Green** maintains two identical production environments; traffic is switched atomically from blue (current) to green (new) via a load balancer or DNS change. Rollback is just switching traffic back, making it near-instant, but it doubles infrastructure cost during the transition and does not catch issues that only surface under real production load distribution.

**Canary** releases route a small percentage of real traffic (e.g. 5%) to the new version, monitor golden signals (error rate, latency, saturation), and progressively increase traffic if metrics stay healthy, aborting and rolling back automatically if they degrade. This catches real-world issues with much smaller blast radius than blue/green, but requires robust automated metrics analysis to be safe — manual canary monitoring does not scale.

**Feature flags** decouple release from deployment entirely: code ships dark (disabled) to all production instances, then is enabled progressively per user segment, percentage rollout, or ring, independent of any deployment. This enables instant kill-switches without a rollback/redeploy cycle, and supports A/B testing and targeted rollouts, but requires disciplined flag lifecycle management — stale flags accumulate as technical debt and complexity if not retired after full rollout.

Enterprise practice combines all three: canary or blue/green for infrastructure-level rollout safety, and feature flags for business-logic-level control, with a defined flag-retirement policy in the Definition of Done for any flagged feature.

## Architecture and flow

```mermaid
flowchart TD
  A[New Version Deployed Dark] --> B{Feature Flag Off}
  B -->|Canary 5% traffic| C[Monitor Golden Signals]
  C -->|Healthy| D[Increase to 25%, 50%, 100%]
  C -->|Degraded| E[Auto-rollback traffic]
  D --> F[Enable Feature Flag per segment]
  F --> G[Full rollout]
  G --> H[Retire flag]
```

## Commands

### Command 1

Trigger a canary rollout update for a workload managed by Argo Rollouts

```text
kubectl argo rollouts set image myapp myapp=myapp:v2
```

### Command 2

Manually promote a canary/blue-green rollout to the next traffic step

```text
kubectl argo rollouts promote myapp
```

### Command 3

Enable a feature flag for 10% of users via Azure App Configuration

```text
az appconfig feature enable --name myAppConfig --feature BetaCheckout --filters '{"name":"Percentage","parameters":{"Value":"10"}}'
```

## Automation scripts

### canary-analysis.yaml

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
spec:
  metrics:
  - name: error-rate
    interval: 1m
    successCondition: result[0] < 0.05
    provider:
      prometheus:
        address: http://prometheus.monitoring:9090
        query: |
          sum(rate(http_requests_total{status=~"5..",app="myapp"}[2m]))
          /
          sum(rate(http_requests_total{app="myapp"}[2m]))
```

## Lab

**Objective:** Configure a canary rollout with an automated analysis gate that aborts on elevated error rate.

### Steps

1. Deploy Argo Rollouts to a test cluster with a sample application
2. Convert the application's Deployment to a Rollout resource with canary steps (20%, 50%, 100%)
3. Attach an AnalysisTemplate querying error rate from Prometheus at each step
4. Deploy a broken version and observe the rollout pause and auto-abort
5. Deploy a healthy version and observe full promotion to 100%

### Validation

Rollout pauses automatically when error rate exceeds threshold,Traffic is reverted to the stable version on abort without manual intervention,Healthy version promotes through all canary steps to 100% automatically

## Operational automation

Wire canary analysis directly into the CI/CD pipeline so promotion between steps requires the automated analysis gate to pass, never a manual click, for production releases. Maintain a feature-flag inventory dashboard and an automated job that flags any feature flag at 100% rollout for more than 30 days as a candidate for code cleanup.

## Troubleshooting

### Scenario 1: Canary looks healthy on aggregate metrics but a specific user segment is broken

**Likely cause:** Aggregate error rate dilutes a localized failure affecting only a small traffic slice or region

**Resolution:** Add segmented analysis (by region, device type, or customer tier) rather than relying solely on global aggregate metrics

### Scenario 2: Blue/green switch causes a spike in errors right after cutover

**Likely cause:** Green environment was not pre-warmed (cold caches, JIT compilation, connection pools not established)

**Resolution:** Send synthetic warm-up traffic to green before switching real traffic, and validate readiness probes are meaningful

### Scenario 3: Feature flag left enabled for one customer causes confusion months later

**Likely cause:** No flag-retirement process; flag was never removed after full rollout

**Resolution:** Add flag cleanup as a mandatory follow-up task in the Definition of Done, with automated stale-flag reports

## Interview questions

### 1. What is the core difference between deployment and release, and why does it matter?

Deployment is putting new code on infrastructure; release is exposing it to users. Decoupling them lets teams deploy continuously with low risk while controlling exposure independently via canary traffic shifting or feature flags, rather than every deployment being an all-or-nothing user-facing event.

### 2. Why is automated canary analysis necessary rather than manual monitoring?

Canary windows are short and traffic percentages change quickly; manual monitoring cannot reliably catch a regression and roll back before it scales to full traffic, whereas automated analysis against golden signals can abort within minutes without human latency.

### 3. What is the main risk of feature flags if not managed well?

Stale flags accumulate as unmanaged technical debt and combinatorial complexity in the codebase, increasing bug risk and cognitive load unless there is a disciplined process to retire flags after full rollout.

## Certification alignment

- AZ-400 - Design and implement release strategies
- AWS DOP - Deployment strategies

## References

- Argo Rollouts documentation: canary and blue-green strategies
- Martin Fowler: Feature Toggles (Feature Flags)
- Google SRE Workbook: progressive delivery

## Suggested video search

blue green deployment canary release feature flags progressive delivery

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
