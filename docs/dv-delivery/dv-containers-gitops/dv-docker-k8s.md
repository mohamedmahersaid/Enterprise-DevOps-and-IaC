---
id: 'dv-docker-k8s'
title: 'Docker & Kubernetes Deployment Fundamentals'
level: 'Intermediate'
forest: 'DevOps & IaC'
tree: 'CI/CD & GitOps'
branch: 'Containers & GitOps'
---

# Docker & Kubernetes Deployment Fundamentals

**Level:** Intermediate
**Tree:** [CI/CD & GitOps](../README.md)
**Branch:** [Containers & GitOps](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Containers and Kubernetes Delivery

A container image is an immutable, layered filesystem plus metadata; the Dockerfile defines it. Production image discipline: **multi-stage builds** separate the build toolchain from the runtime image; base images are minimal (distroless, alpine, or chiseled/UBI-micro variants); the process runs as a **non-root user**; and images are referenced by digest with vulnerability scanning in CI. Layer ordering matters — copy dependency manifests and install before copying source, so code changes do not invalidate the dependency cache.

Kubernetes runs these images declaratively. A **Deployment** manages ReplicaSets, which manage Pods; a **Service** gives a stable virtual IP and DNS name over ephemeral pods; **Ingress** (or the newer Gateway API) routes external HTTP traffic. Configuration separates from images via **ConfigMaps** and **Secrets** (backed, in enterprises, by an external store through CSI Secret Store or External Secrets Operator).

Workload reliability hinges on three probe types — startup, liveness, readiness — and correct **resource requests/limits**: requests drive scheduling and HPA math; memory limits cause OOMKills when exceeded; CPU limits cause throttling. Rolling updates with maxSurge/maxUnavailable, PodDisruptionBudgets for voluntary disruption, and topology spread constraints across zones complete the availability picture.

Managed control planes (AKS, EKS, GKE) shift undifferentiated ops to the provider; the enterprise-relevant AKS specifics are Entra-integrated RBAC, workload identity for pod-to-Azure auth, and node pool architecture (system vs user pools, spot pools for batch). Helm packages applications for reuse; Kustomize overlays adapt raw manifests per environment — both feed the GitOps layer covered in the next leaf.

## Architecture and flow

```mermaid
flowchart TD
  ING[Ingress / Gateway API] --> SVC[Service ClusterIP]
  SVC --> P1[Pod a]
  SVC --> P2[Pod b]
  DEP[Deployment] --> RS[ReplicaSet] --> P1
  RS --> P2
  CM[ConfigMap] -. env/volume .-> P1
  SEC[External Secrets -> K8s Secret] -. mounted .-> P1
  HPA[HorizontalPodAutoscaler] -->|scales| DEP
  PDB[PodDisruptionBudget] -. protects .-> RS
```

## Commands

### Command 1

Build a multi-stage image and run it as non-root

```text
docker build -t app:1.0 --target runtime . && docker run --rm -u 1001 app:1.0
```

### Command 2

Apply manifests and wait for the rollout to complete

```text
kubectl apply -f deploy/ && kubectl rollout status deployment/app --timeout=120s
```

### Command 3

Inspect why containers restarted (OOMKilled, probe failures)

```text
kubectl describe pod -l app=web | grep -A5 'Last State'
```

### Command 4

Roll back to a known-good revision

```text
kubectl rollout undo deployment/app --to-revision=3
```

## Automation scripts

### Dockerfile

```yaml
# Multi-stage, non-root production image for a Node.js service
FROM node:20-slim AS build
WORKDIR /src
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
RUN npm run build

FROM gcr.io/distroless/nodejs20-debian12 AS runtime
WORKDIR /app
COPY --from=build /src/node_modules ./node_modules
COPY --from=build /src/dist ./dist
USER 65532
EXPOSE 8080
CMD ["dist/server.js"]
```

### deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels: { app: web }
spec:
  replicas: 3
  strategy:
    rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }
  selector:
    matchLabels: { app: web }
  template:
    metadata:
      labels: { app: web }
    spec:
      securityContext:
        runAsNonRoot: true
        seccompProfile: { type: RuntimeDefault }
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels: { app: web }
      containers:
        - name: web
          image: registry.corp.com/web@sha256:0d2cba2d5de0c9a13f6b46e0e8e7a15a4bfe3a4b3c2d1e0f9a8b7c6d5e4f3a2b
          ports: [{ containerPort: 8080 }]
          resources:
            requests: { cpu: 100m, memory: 256Mi }
            limits: { memory: 256Mi }
          readinessProbe:
            httpGet: { path: /healthz/ready, port: 8080 }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /healthz/live, port: 8080 }
            initialDelaySeconds: 10
            periodSeconds: 10
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
```

## Lab

**Objective:** Ship a hardened container through a rolling update with zero downtime and demonstrate probe-driven self-healing.

### Steps

1. Build the multi-stage image and scan it with trivy; confirm it runs as non-root.
2. Deploy 3 replicas with readiness/liveness probes, requests/limits, and zone topology spread.
3. Expose via Service and Ingress; verify steady traffic with a curl loop.
4. Release v2 by changing the image digest; watch the surge-1/unavailable-0 rollout under the curl loop.
5. Break the liveness endpoint in one pod (exec a toggle) and watch Kubernetes restart it.
6. Deploy a bad v3 whose readiness never passes; observe the stalled rollout and undo it.

### Validation

curl loop records zero failed requests across the v2 rollout.,kubectl get events shows the liveness-failed container restart.,Bad v3 never receives traffic (endpoints exclude unready pods) and rollout undo restores v2.

## Operational automation

## Automating container delivery

- CI builds, scans, signs, and pushes digest-pinned images; manifests updated by automation, not humans.
- **HPA** on CPU/custom metrics plus **cluster autoscaler / Karpenter-style node provisioning** align capacity with load.
- Enforce baseline security with **Pod Security Admission** (restricted) and Kyverno policies: no latest tags, required probes, required resource requests.
- Use kubectl diff / server-side apply dry-runs in pipelines as manifest what-if.

## Troubleshooting

### Scenario 1: Pod restarts repeatedly with OOMKilled

**Likely cause:** Memory usage exceeds the limit — undersized limit or a leak

**Resolution:** Check kubectl top and container Last State; right-size requests/limits from actual usage percentiles, and set memory request equal to limit for predictable scheduling

### Scenario 2: Rollout stuck with new pods never Ready

**Likely cause:** Readiness probe misconfigured (wrong port/path) or the app cannot reach a dependency from the new version

**Resolution:** kubectl describe pod for probe failures, test the endpoint via kubectl exec, fix probe or dependency, and rely on maxUnavailable: 0 having protected traffic

### Scenario 3: Intermittent 502s through the Ingress during deploys

**Likely cause:** Pods terminate before the ingress controller drains them; missing preStop delay

**Resolution:** Add a preStop sleep of a few seconds and a terminationGracePeriod covering it so endpoints propagate removal before the process exits

## Interview questions

### 1. Requests versus limits — what does each actually control?

Requests are the scheduler's reservation and the basis of HPA utilization math and QoS class; a pod is placed only where requests fit. Limits are runtime ceilings: exceeding memory limit is an OOMKill, exceeding CPU limit is throttling. Common practice: always set requests; set memory limit equal to request; be cautious with CPU limits because throttling harms latency.

### 2. Difference between liveness and readiness probes and the risk of misusing them?

Readiness gates traffic — failing removes the pod from endpoints without killing it. Liveness triggers restarts — failing kills the container. Putting dependency checks in liveness turns a database blip into a cluster-wide restart storm; dependencies belong in readiness, liveness should test only local process health.

### 3. Why deploy images by digest rather than tag?

Tags are mutable pointers: registry-side retagging or race conditions can silently change what runs, breaking the audit chain from build to runtime and defeating signature verification. Digests are content-addressed and immutable, guaranteeing the tested artifact is the running artifact.

### 4. How do you achieve zero-downtime deployments in Kubernetes?

Rolling update with maxUnavailable 0, accurate readiness probes so new pods take traffic only when truly ready, preStop hooks plus grace periods for connection draining, PodDisruptionBudgets against voluntary evictions, and topology spread so a zone loss does not drop all replicas.

## Certification alignment

- CKA - Workloads and scheduling: deployments, probes, resources
- CKS - Minimize microservice vulnerabilities: securityContext, PSA
- AZ-104 / AZ-305 - Azure Kubernetes Service deployment design

## References

- Kubernetes documentation: Deployments, probes, and resource management
- Google/distroless and Docker docs: multi-stage build best practices
- AKS baseline architecture (Azure Architecture Center)

## Suggested video search

Kubernetes deployment service ingress probes resources explained

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
