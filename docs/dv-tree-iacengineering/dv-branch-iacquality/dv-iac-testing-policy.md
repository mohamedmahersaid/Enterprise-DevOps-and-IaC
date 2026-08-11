---
id: 'dv-iac-testing-policy'
title: 'Infrastructure as Code Testing and Policy as Code: Validation, Plan Gates and Compliance'
level: 'Advanced'
forest: 'DevOps & IaC'
tree: 'Infrastructure as Code Engineering'
branch: 'IaC Testing, Policy and Blast Radius'
---

# Infrastructure as Code Testing and Policy as Code: Validation, Plan Gates and Compliance

**Level:** Advanced
**Tree:** [Infrastructure as Code Engineering](../README.md)
**Branch:** [IaC Testing, Policy and Blast Radius](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# Infrastructure as Code Testing and Policy as Code: Validation, Plan Gates and Compliance

Infrastructure code has a property application code does not: **the cost of a bug is provisioned resources and sometimes destroyed data**. That justifies a testing pyramid, but one shaped differently from application testing because the feedback loops are slower and more expensive.

## The layers, cheapest first

**terraform fmt and validate** catch syntax and internal consistency in under a second. **Static analysis** - tfsec, Checkov, Trivy - inspects configuration for insecure patterns without any cloud credentials, which makes it the fastest meaningful security feedback available and ideal for a pre-commit hook.

**Plan-based policy** evaluates the actual planned changes rather than the source, which is a genuinely different question. Source analysis asks whether the code looks safe; plan analysis asks what will actually happen to this environment - including the resources being destroyed, which source analysis cannot see at all.

**terraform test** runs real applies against real infrastructure in a disposable environment and asserts on outputs. It gives the highest confidence and is by far the slowest and most expensive, so it belongs on modules and critical paths rather than everything.

## Plan analysis is where the highest-value gates live

The plan is machine-readable JSON, which makes it straightforward to gate on the things that actually matter. **Any destroy in a production plan** is worth a hard stop requiring explicit approval, because most destructive incidents are visible in the plan and simply were not read. **Resource count thresholds** catch a refactor accidentally recreating half an environment. **Specific resource types** - databases, storage with data - can require a stronger approval than a security group rule.

This is far more valuable than it sounds, because the failure mode in practice is not that nobody could have seen the destroy - it is that the plan was long and someone scrolled past it.

## Policy as code applies the Kubernetes lesson

**OPA/Conftest**, **Sentinel** and native provider policy all evaluate rules against plan JSON. The same discipline that applies to Kubernetes admission policy applies here: run in **warn mode first**, because a policy is invariably stricter in practice than intended and will block something legitimate on its first day.

Policies worth having early are unglamorous: **required tags** for cost allocation and ownership, **no public storage or wide-open security groups**, **approved regions** for data residency, and **encryption required** on anything holding data.

## What a plan cannot tell you

A clean plan is not proof of a correct outcome, and being honest about the gap matters. A plan **cannot detect a change that is valid but wrong** - resizing a database to something too small is a perfectly legal plan. It **cannot see runtime behaviour** or whether the application actually works afterwards. And it can be **invalidated by drift** between plan and apply, which is why applying a saved plan file rather than re-planning at apply time is the safer pattern.

## Where to put each gate

The practical arrangement: fmt, validate and static analysis in **pre-commit**; static analysis and plan-policy on **pull request**, with the plan posted as a comment for review; destroy and threshold gates requiring **explicit approval before apply**; and terraform test for modules on **release** rather than every commit, because the cost only makes sense at that frequency.

## Architecture and flow

```mermaid
flowchart TD
    A["IaC bug cost = provisioned resources, sometimes DESTROYED DATA"] --> B[Testing layers, cheapest first]
    B --> C["fmt + validate - under a second"]
    B --> D["Static analysis: tfsec, Checkov, Trivy"]
    D --> E["No cloud credentials needed - ideal pre-commit"]
    D --> F["Asks: does the CODE look safe?"]
    B --> G["PLAN-based policy"]
    G --> H["Asks: what will actually HAPPEN to this environment?"]
    H --> I["Includes resources being DESTROYED - invisible to source analysis"]
    B --> J["terraform test - real apply, disposable env"]
    J --> K["Highest confidence, slowest and most expensive"]
    L[Highest-value plan gates] --> M["ANY destroy in production = hard stop"]
    M --> N["Most destructive incidents WERE in the plan - nobody read it"]
    L --> O["Resource count thresholds catch a refactor recreating an environment"]
    L --> P["Stronger approval for databases and data stores"]
    Q[Policy as code] --> R["OPA/Conftest, Sentinel, native provider policy"]
    R --> S["WARN MODE FIRST - same lesson as K8s admission policy"]
    S --> T["A policy is always stricter than intended on day one"]
    U["What a plan CANNOT tell you"] --> V["A change that is valid but WRONG - undersized DB is a legal plan"]
    U --> W["Runtime behaviour, or whether the app works after"]
    U --> X["Drift between plan and apply - apply the SAVED PLAN"]
```

## Commands

### Command 1

Fastest possible feedback on formatting and internal consistency

```text
terraform fmt -check -recursive && terraform validate
```

### Command 2

Produce machine-readable plan JSON, the input to every meaningful policy gate

```text
terraform plan -out=tfplan.bin && terraform show -json tfplan.bin > plan.json
```

### Command 3

Apply the exact reviewed plan rather than re-planning, which eliminates the drift window

```text
terraform apply tfplan.bin
```

### Command 4

Evaluate OPA policies against the planned changes rather than against source

```text
conftest test plan.json --policy policies/
```

### Command 5

Static security analysis with warnings only - the correct first mode for a new policy set

```text
tfsec . --soft-fail
```

### Command 6

Static analysis across many IaC formats with mapped compliance controls

```text
checkov -d . --compact --quiet
```

### Command 7

Run real applies in a disposable environment and assert on outputs - highest confidence, highest cost

```text
terraform test
```

### Command 8

Exit 0 no changes, 1 error, 2 changes pending - the basis for automated drift detection

```text
terraform plan -detailed-exitcode
```

## Automation scripts

### Terraform plan safety gate

```bash
#!/usr/bin/env bash
# The gate that prevents most destructive IaC incidents: read the plan JSON and
# block on destroys, mass replacement, or changes to protected resource types.
set -uo pipefail
rc=0
DIR="${1:-.}"
MAX_DESTROY="${MAX_DESTROY:-0}"
PROTECTED="${PROTECTED:-database|rds|sql|storage_account|s3_bucket|disk}"

command -v terraform >/dev/null 2>&1 || { echo "terraform not installed"; exit 2; }
cd "$DIR" || exit 2

echo "== generating plan =="
if ! terraform plan -out=tfplan.bin >/dev/null 2>&1; then
  echo "  plan failed"
  exit 1
fi
terraform show -json tfplan.bin > plan.json 2>/dev/null

create=$(grep -o "\"actions\":\[\"create\"\]" plan.json 2>/dev/null | grep -c . || true)
destroy=$(grep -o "\"actions\":\[\"delete\"\]" plan.json 2>/dev/null | grep -c . || true)
replace=$(grep -o "\"actions\":\[\"delete\",\"create\"\]" plan.json 2>/dev/null | grep -c . || true)
update=$(grep -o "\"actions\":\[\"update\"\]" plan.json 2>/dev/null | grep -c . || true)

echo
echo "== plan summary =="
echo "  create=${create:-0}  update=${update:-0}  destroy=${destroy:-0}  replace=${replace:-0}"

total_destructive=$(( ${destroy:-0} + ${replace:-0} ))

if [ "${total_destructive}" -gt "${MAX_DESTROY}" ]; then
  echo
  echo "  BLOCKED: ${total_destructive} destructive action(s), limit is ${MAX_DESTROY}"
  echo "  most destructive incidents WERE visible in the plan - they were just not read"
  rc=1
fi

echo
echo "== protected resource types being destroyed or replaced =="
hits=0
grep -oE "\"address\":\"[^\"]+\"" plan.json 2>/dev/null | sed "s/.*:\"//;s/\"$//" \
| grep -iE "$PROTECTED" | while read -r addr; do
    echo "  $addr"
    hits=$((hits + 1))
  done

protected_count=$(grep -oE "\"address\":\"[^\"]+\"" plan.json 2>/dev/null \
  | grep -icE "$PROTECTED" || true)

if [ "${protected_count:-0}" -gt 0 ] && [ "${total_destructive}" -gt 0 ]; then
  echo "  REQUIRES EXPLICIT APPROVAL: data-bearing resources are in a destructive plan"
  rc=1
fi

echo
echo "== static analysis =="
if command -v tfsec >/dev/null 2>&1; then
  tfsec . --soft-fail --no-colour 2>/dev/null | tail -15 | sed "s/^/  /"
else
  echo "  tfsec not installed - static analysis needs no cloud credentials and is the"
  echo "  fastest meaningful security feedback available"
fi

echo
echo "NOTE: a clean plan is NOT proof of a correct outcome. It cannot detect a change"
echo "      that is valid but wrong, and it says nothing about runtime behaviour."
rm -f tfplan.bin plan.json 2>/dev/null || true
exit $rc
```

## Lab

**Objective:** Build a layered gate set and prove that plan-based policy catches what source analysis cannot.

### Steps

1. Write a configuration with a deliberately insecure pattern such as a public storage bucket, and confirm static analysis flags it without any cloud credentials.
2. Fix the code, then make a change that destroys a database, and confirm static analysis does not flag it because the source looks entirely reasonable.
3. Generate plan JSON and write a policy that blocks any destroy of a data-bearing resource, confirming plan analysis catches what source analysis missed.
4. Run the policy in warn mode first, observe a legitimate change it blocks unexpectedly, and adjust the rule before enforcing.
5. Apply a saved plan file rather than re-planning, and explain why that eliminates the drift window between review and apply.
6. Write a terraform test asserting a module output, run it against a disposable environment, and compare its cost and runtime against the earlier layers.

### Validation

You have demonstrated that source and plan analysis answer different questions, tuned a policy in warn mode, and measured the cost gradient across the testing layers.

## Operational automation

## Automating IaC quality gates

**Gate on the plan, not only on the source.** Static analysis asks whether the code looks safe; plan analysis asks what will actually happen to this specific environment - including which resources will be destroyed, which source analysis cannot see at all.

**Block any destroy in production behind explicit approval.** Most destructive infrastructure incidents were visible in the plan and simply were not read, because the plan was long and the destroy was somewhere in the middle.

**Introduce every new policy in warn mode.** Exactly as with Kubernetes admission policy, an IaC policy is invariably stricter in practice than its author intended and will block something legitimate on day one.

**Apply the saved plan file rather than re-planning at apply time.** Re-planning opens a window where reality can have changed since the review, so what gets applied is not what was approved.

## Troubleshooting

### Scenario 1: A production database was destroyed by an apply that had been reviewed

**Likely cause:** The destroy was present in the plan but the plan was long and it was not noticed during review

**Resolution:** Add an automated gate that parses plan JSON and blocks any destructive action on data-bearing resources, requiring explicit approval rather than relying on human reading

### Scenario 2: Static analysis passes but a change still causes a serious incident

**Likely cause:** Static analysis inspects source for insecure patterns and cannot see what a change does to an existing environment, such as destroying resources

**Resolution:** Add plan-based policy evaluation on the plan JSON, which sees actual planned actions including deletions

### Scenario 3: A new IaC policy blocked many legitimate changes immediately after being enabled

**Likely cause:** The policy was enforced directly rather than being run in warn mode first, and it is stricter in practice than intended

**Resolution:** Switch to warn mode, collect the violations it would produce, tune the rule, and only then enforce

### Scenario 4: What was applied did not match what was reviewed

**Likely cause:** Apply re-planned at execution time rather than applying the saved plan, so changes in the environment between review and apply were picked up

**Resolution:** Save the plan to a file, review that artefact, and apply the file directly so the approved change is exactly what executes

## Interview questions

### 1. Why is plan-based policy more valuable than static analysis alone?

Because they answer fundamentally different questions. Static analysis reads the configuration source and asks whether the code contains insecure or non-compliant patterns - a public storage bucket, an unencrypted database, a security group open to the world. That is genuinely useful, it needs no cloud credentials at all, and it is fast enough to run in a pre-commit hook, so it is the cheapest meaningful security feedback available. But it is blind to context. It cannot tell you what a change will do to a specific existing environment, and critically it cannot see deletions, because a configuration that removes a resource simply does not contain that resource any more - there is nothing in the source for a scanner to flag. Plan analysis operates on the machine-readable plan, which enumerates exactly what Terraform intends to create, update, replace and destroy in this particular environment. That means you can gate on the things that actually cause incidents: any destroy in production, a replacement of a data-bearing resource, or a resource count change large enough to suggest a refactor has gone wrong. The reason this matters so much in practice is that most destructive infrastructure incidents were visible in the plan and simply were not read, because the plan was hundreds of lines and the destroy was in the middle of it.

### 2. What can a clean Terraform plan not tell you?

Three things worth being explicit about, because a clean plan creates a lot of false confidence. First, it cannot distinguish a change that is valid from one that is correct - resizing a database instance down to something far too small for production load produces a perfectly clean, entirely legal plan, and Terraform has no opinion about whether that is a good idea. The plan validates syntax and provider acceptance, not judgement. Second, it says nothing at all about runtime behaviour: the plan can apply successfully, every resource can reach the intended state, and the application on top can still be completely broken because of a configuration value that is syntactically fine and semantically wrong. Third, a plan is a point-in-time statement about an environment that can change underneath it - if someone modifies infrastructure between when the plan was generated and when it is applied, re-planning at apply time means what executes is not what was reviewed. That last one is directly actionable: save the plan to a file, review that artefact, and apply the file rather than re-planning, which closes the window entirely. The broader point is that plan review is a strong control against destructive change and a weak control against wrong change, and knowing which is which stops teams over-trusting a green pipeline.

### 3. How would you structure IaC testing gates across a pipeline?

By cost and feedback speed, putting the cheapest checks where they run most often. At pre-commit, terraform fmt and validate plus static analysis with a tool like tfsec or Checkov - none of these need cloud credentials, they run in seconds, and catching an insecure pattern before it is even pushed is the cheapest possible fix. On pull request, run static analysis again in CI so it cannot be skipped locally, generate the plan, and post it as a comment so review happens against the actual planned changes rather than only the diff - then run plan-based policy in warn mode initially and enforce once tuned. Before apply, gate on destructive actions: any destroy or replace in production requires explicit approval, and data-bearing resource types warrant a stronger approval than a tag change. And terraform test, which does real applies against disposable infrastructure, belongs on module releases rather than every commit, because it is slow and genuinely costs money to run - the value is high but the frequency has to match the cost. The principle underneath is that each layer catches something the cheaper layer cannot, so you want the expensive layers to be the last line rather than the first.

## Certification alignment

- HashiCorp Certified: Terraform Associate
- Azure AZ-400 - DevOps Engineer Expert
- AWS Certified DevOps Engineer - Professional
- CIS Benchmarks and cloud compliance-as-code practice

## References

- Terraform documentation - terraform test and testing modules
- Open Policy Agent and Conftest - testing structured plan output
- tfsec and Checkov documentation - static analysis for infrastructure as code
- Terraform documentation - machine-readable plan JSON format

## Suggested video search

Terraform testing tfsec Checkov Conftest OPA plan json policy as code terraform test validation gates tutorial

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
