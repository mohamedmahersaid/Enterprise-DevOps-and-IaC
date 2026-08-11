---
id: 'dv-cicd-oidc-secrets'
title: 'CI/CD Secrets and OIDC Federation: Eliminating Long-Lived Cloud Credentials in GitHub Actions and GitLab'
level: 'Advanced'
forest: 'DevOps & IaC'
tree: 'CI/CD Engineering Depth'
branch: 'Runner Security and Software Supply Chain'
---

# CI/CD Secrets and OIDC Federation: Eliminating Long-Lived Cloud Credentials in GitHub Actions and GitLab

**Level:** Advanced
**Tree:** [CI/CD Engineering Depth](../README.md)
**Branch:** [Runner Security and Software Supply Chain](README.md)
**Forest:** [DevOps & IaC](../../../README.md)

## Explanation

# CI/CD Secrets and OIDC Federation: Eliminating Long-Lived Cloud Credentials in GitHub Actions and GitLab

The traditional way to let a pipeline deploy is to create a cloud access key and store it as a CI secret. That single decision creates a credential that never expires, works from anywhere on the internet, and sits in a system that executes code from pull requests.

## Why a stored cloud key is the wrong shape

A long-lived key has four properties that are each independently bad in this context. It **does not expire**, so a leak is permanent until someone notices and rotates. It is **valid from anywhere**, so an attacker does not need to be in your pipeline to use it. It **requires rotation** by a process that in practice usually does not exist. And it **propagates** - into logs when someone debugs, into forks, into local developer environments, into screenshots.

## OIDC federation removes the credential entirely

The CI provider acts as an **OIDC identity provider** and issues a short-lived, signed **token describing the workflow** - which repository, which branch or tag, which environment, which workflow file. The cloud provider is configured to **trust that issuer** and to exchange such a token for **short-lived cloud credentials**, provided the token claims match a trust policy.

Nothing is stored. There is no key to leak, nothing to rotate, and credentials expire in minutes. This is the same mechanism as Kubernetes workload identity, applied to pipelines.

## The trust policy is where the security actually lives

The cloud-side trust policy specifies which issuer to trust and, critically, **which subject claims are acceptable**. This is where mistakes are made and they are severe.

A policy that trusts the issuer but does not constrain the **repository** allows **any repository on that CI platform** - including one an attacker creates - to assume the role. A policy that constrains the repository but not the **branch or environment** allows any branch in that repository, so anyone who can push a branch or open a pull request can obtain production credentials.

The correct policy pins the full subject: organisation, repository, and the specific ref or environment. Wildcards in this field deserve the same scrutiny as a wildcard in an IAM policy, because that is effectively what they are.

## Environment protection is what makes branch claims meaningful

Binding a role to a deployment **environment** and then protecting that environment with **required reviewers** means obtaining production credentials requires a human approval, not merely a push. Without protection rules the environment claim is just a string the workflow chose.

## Secrets that genuinely cannot be federated

Some credentials have no federation path - a third-party API key, a legacy system password. For those, the controls are storing them in a **dedicated secret manager** rather than CI variables, scoping them to specific environments, and ensuring they are **masked in logs** while remembering that masking is best-effort and defeated by transformation such as base64 encoding.

A secret printed in a log is compromised. Logs are widely readable, retained, and exported.

## Detection matters because prevention is imperfect

**Secret scanning** on the repository and on history catches committed credentials, and **push protection** blocks them before they land. Because a secret committed and then removed remains in history, scanning history rather than only the current tree is what actually finds them.

## Architecture and flow

```mermaid
flowchart TD
    A[Stored cloud access key as a CI secret] --> B["Never expires - a leak is permanent"]
    A --> C["Valid from ANYWHERE on the internet"]
    A --> D["Needs rotation by a process that does not exist"]
    A --> E["Propagates: logs, forks, laptops, screenshots"]
    F[OIDC FEDERATION] --> G["CI provider acts as an OIDC issuer"]
    G --> H["Issues a short-lived signed token DESCRIBING the workflow"]
    H --> I["repo, branch/tag, environment, workflow file"]
    I --> J["Cloud trusts the issuer, exchanges token for SHORT-LIVED credentials"]
    J --> K["NOTHING STORED - no key to leak, nothing to rotate"]
    L[Trust policy is where security lives] --> M["Issuer trusted but repository NOT constrained"]
    M --> N["ANY repo on that platform can assume the role"]
    L --> O["Repository constrained but branch NOT"]
    O --> P["Anyone who can push a branch gets PRODUCTION credentials"]
    L --> Q["Correct: pin org + repo + specific ref or environment"]
    Q --> R["Wildcards here deserve IAM-policy-level scrutiny"]
    S[Environment protection] --> T["Bind role to a deployment environment"]
    T --> U["Protect it with REQUIRED REVIEWERS"]
    U --> V["Otherwise the environment claim is just a string the workflow chose"]
    W[Cannot be federated?] --> X["Dedicated secret manager, scoped per environment"]
    X --> Y["Masking is BEST-EFFORT - base64 defeats it"]
    Y --> Z["A secret printed in a log is compromised"]
```

## Commands

### Command 1

Repository secrets - each long-lived cloud key here is a candidate for federation

```text
gh api /repos/OWNER/REPO/actions/secrets --jq ".secrets[].name"
```

### Command 2

Deployment environments and whether protection rules actually require approval

```text
gh api /repos/OWNER/REPO/environments --jq ".environments[] | {name, protection_rules}"
```

### Command 3

Configured OIDC identity providers trusted by the AWS account

```text
aws iam list-open-id-connect-providers
```

### Command 4

The trust policy - inspect the subject condition for wildcards allowing any repo or branch

```text
aws iam get-role --role-name ROLE --query "Role.AssumeRolePolicyDocument"
```

### Command 5

Azure federated identity credentials and their subject constraints

```text
az ad app federated-credential list --id APP_ID
```

### Command 6

GCP workload identity provider configuration including attribute conditions

```text
gcloud iam workload-identity-pools providers describe PROVIDER --workload-identity-pool=POOL --location=global
```

### Command 7

Organisation-level secrets, which are reachable by many repositories and warrant tighter scoping

```text
gh secret list --org ORG
```

### Command 8

Secret scanning alerts, which find credentials committed to history rather than only the current tree

```text
gh api /repos/OWNER/REPO/secret-scanning/alerts --jq ".[] | {secret_type, state}"
```

## Automation scripts

### CI/CD credential federation and trust policy auditor

```bash
#!/usr/bin/env bash
# Finds long-lived cloud keys still stored as CI secrets, and - more importantly -
# OIDC trust policies whose subject condition is too permissive to be safe.
set -uo pipefail
rc=0
REPO="${1:-}"

echo "== stored cloud credentials (federation candidates) =="
if command -v gh >/dev/null 2>&1 && [ -n "${REPO:-}" ]; then
  gh api "/repos/${REPO}/actions/secrets" --jq ".secrets[].name" 2>/dev/null \
  | while read -r name; do
      case "$name" in
        *AWS*|*AZURE*|*GCP*|*ACCESS_KEY*|*SECRET_KEY*|*CLIENT_SECRET*)
          echo "  ${name}"
          echo "    long-lived cloud credential - OIDC federation would remove it entirely"
          rc=1
          ;;
      esac
    done
else
  echo "  (pass a repo as OWNER/REPO with gh installed to check)"
fi

echo
echo "== AWS OIDC trust policies =="
if command -v aws >/dev/null 2>&1; then
  providers=$(aws iam list-open-id-connect-providers \
    --query "OpenIDConnectProviderList[].Arn" --output text 2>/dev/null)
  echo "  OIDC providers: ${providers:-none}"

  aws iam list-roles --query "Roles[].RoleName" --output text 2>/dev/null | tr "\t" "\n" \
  | head -40 | while read -r role; do
      [ -n "${role:-}" ] || continue

      doc=$(aws iam get-role --role-name "$role" \
        --query "Role.AssumeRolePolicyDocument" --output json 2>/dev/null)

      # Only interested in roles federated to a CI provider.
      printf %s "$doc" | grep -qiE "token.actions.githubusercontent|gitlab" || continue
      echo "  role: ${role}"

      sub=$(printf %s "$doc" | grep -oE "\"sub\"[^}]*" | head -1)
      echo "    subject condition: ${sub:-NONE FOUND}"

      if [ -z "${sub:-}" ]; then
        echo "    CRITICAL: no subject condition - ANY repository on that CI platform can assume this role"
        rc=1
      else
        # A wildcard anywhere in the subject widens this far beyond one repo/branch.
        if printf %s "$sub" | grep -q "[*]"; then
          echo "    HIGH: wildcard in the subject - far broader than one repo and branch"
          rc=1
        fi

        # A subject pinning repo but not ref/environment still lets any branch in.
        if ! printf %s "$sub" | grep -qE "ref:|environment:"; then
          echo "    WARN: repository pinned but no ref or environment constraint"
          echo "          anyone who can push a branch can obtain these credentials"
          rc=1
        fi
      fi
    done
fi

echo
echo "== environment protection (makes the environment claim meaningful) =="
if command -v gh >/dev/null 2>&1 && [ -n "${REPO:-}" ]; then
  gh api "/repos/${REPO}/environments" 2>/dev/null \
    | grep -oE "\"name\":\"[^\"]+\"|\"protection_rules\":\[\]" | sed "s/^/  /" | head -12
  echo "  an environment with NO protection rules is just a string the workflow chose"
fi

echo
echo "== secrets echoed in workflow files =="
grep -rnE "echo .*secrets\.|printenv|env\b.*secrets\." .github/workflows/ 2>/dev/null \
  | head -8 | sed "s/^/  /"
echo "  masking is best-effort - base64 or other transformation defeats it"
exit $rc
```

## Lab

**Objective:** Replace a stored cloud key with OIDC federation, then prove a loose trust policy lets the wrong branch deploy.

### Steps

1. Configure a pipeline deploying with a long-lived cloud access key stored as a CI secret, and confirm it works.
2. Configure the cloud provider to trust the CI OIDC issuer and create a role with a trust policy pinned to the repository only.
3. Change the workflow to request an OIDC token and exchange it for short-lived credentials, then delete the stored key entirely.
4. From a non-production branch, run a workflow assuming the same role and confirm it succeeds, demonstrating that pinning only the repository is insufficient.
5. Tighten the trust policy to pin a specific environment, and confirm the non-production branch can no longer assume the role.
6. Add required reviewers to that environment and confirm obtaining production credentials now requires a human approval rather than a push.

### Validation

You have eliminated a stored cloud credential, demonstrated that a repository-only trust policy lets any branch deploy, and made production access require human approval.

## Operational automation

## Automating pipeline credentials

**Replace stored cloud keys with OIDC federation wherever the provider supports it.** A stored key never expires, works from anywhere, and needs a rotation process that usually does not exist - federation removes the credential from existence rather than protecting it better.

**Pin the trust policy subject to organisation, repository and a specific ref or environment.** A policy trusting only the issuer allows any repository on that platform, and one pinning only the repository allows any branch - meaning anyone who can push obtains production credentials.

**Protect the environments that trust policies reference with required reviewers.** Without protection rules, the environment claim is simply a string the workflow selected, so it constrains nothing.

**Enable secret scanning with push protection, and scan history rather than only the working tree.** A credential committed and later removed remains in history and is still valid, so removal from the current tree is not remediation - rotation is.

## Troubleshooting

### Scenario 1: A workflow on a feature branch was able to deploy to production

**Likely cause:** The OIDC trust policy pins the repository but places no constraint on the ref or environment, so any branch satisfies it

**Resolution:** Add a subject condition pinning the specific ref or deployment environment, and protect that environment with required reviewers

### Scenario 2: A repository unrelated to the organisation could assume a cloud role

**Likely cause:** The trust policy trusts the CI OIDC issuer without constraining the subject to a specific organisation and repository

**Resolution:** Add an explicit subject condition; a trust policy without one accepts any repository on that CI platform

### Scenario 3: A secret appeared in build logs despite masking being enabled

**Likely cause:** Masking matches the literal secret value, so any transformation such as base64 encoding or string manipulation defeats it

**Resolution:** Treat the secret as compromised and rotate it, and avoid steps that print or transform secret values

### Scenario 4: A credential was removed from the repository but continued to be exploited

**Likely cause:** The secret remains in Git history even after being deleted from the current tree, and history is readable

**Resolution:** Rotate the credential, since removal from the working tree is not remediation, and enable push protection to prevent recurrence

## Interview questions

### 1. Why is a stored cloud key in CI worse than the same key elsewhere?

Because of what CI is. A long-lived cloud key is already a poor credential - it never expires, it is valid from anywhere on the internet, and it needs a rotation process that in most organisations does not really exist. Putting it in CI adds two things that make it materially worse. First, CI executes code from the repository, including on pull requests, so the environment holding the credential is also an environment that runs code contributed by people who may not work for you - the credential and untrusted execution are in the same place. Second, CI credentials propagate unusually easily: they end up in build logs when someone adds debugging output, they are inherited by steps that call third-party actions, they get copied into local developer setups to reproduce a failure, and organisation-level secrets are reachable from many repositories at once. So the same key that would be merely bad on a server becomes a high-probability leak in a pipeline. That is the argument for OIDC federation - not that it protects the key better, but that it removes the key entirely, replacing it with a short-lived token exchanged at runtime for credentials that expire in minutes.

### 2. Where does OIDC federation actually go wrong in practice?

In the trust policy, essentially always, and specifically in the subject condition. The mechanism itself is sound: the CI provider issues a signed token describing the workflow - which organisation, repository, branch or tag, environment and workflow file - and the cloud provider exchanges that token for short-lived credentials if the claims match what the trust policy permits. The security lives entirely in how tightly that policy constrains the subject. The worst mistake is trusting the issuer without constraining the subject at all, which means any repository on that CI platform can assume the role, including one an attacker creates for the purpose - that is a wide-open role reachable from the public internet. The more common and subtler mistake is pinning the repository but not the branch or environment. That looks reasonable, because the repository is yours, but it means any branch in that repository satisfies the policy - so anyone who can push a branch, or in some configurations open a pull request, can obtain production deployment credentials. The correct policy pins organisation, repository and a specific ref or environment, and a wildcard in that field deserves exactly the scrutiny you would give a wildcard in an IAM policy, because functionally that is what it is.

### 3. What makes an environment claim meaningful?

Protection rules on the environment itself. Binding a cloud role to a deployment environment is a good pattern, because it lets the trust policy say that only workflows running in the production environment may assume the production role. But on its own, the environment is just a value the workflow declares - a workflow author can write that they are deploying to production, and the OIDC token will faithfully carry that claim. Nothing about the claim being present means anyone approved it. What makes it a real control is configuring protection rules on that environment, particularly required reviewers, so that a workflow run targeting production pauses and waits for a human to approve before it proceeds and before the token is issued. At that point the environment claim genuinely represents an approval decision rather than a self-assertion, and obtaining production credentials requires a person rather than a push. It is the same principle as branch protection: the label only means something if something enforces it. This combination - trust policy pinned to an environment, environment protected by reviewers - is what turns federation from a credential-hygiene improvement into an actual authorisation gate.

## Certification alignment

- Azure AZ-400 - DevOps Engineer Expert
- AWS Certified DevOps Engineer - Professional
- AWS Certified Security - Specialty
- Google Cloud Professional Cloud DevOps Engineer

## References

- GitHub documentation - About security hardening with OpenID Connect
- AWS documentation - Creating a role for web identity or OIDC federation
- GitLab documentation - Connect to cloud services with ID tokens
- GitHub documentation - Secret scanning and push protection

## Suggested video search

GitHub Actions OIDC federation AWS IAM role trust policy subject claim GitLab ID token secret scanning push protection tutorial

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
