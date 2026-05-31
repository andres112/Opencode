---
name: ci-safe
description: Security-first GitLab CI/CD patterns for build, test, image publishing, scanning, and controlled Kubernetes or Helm deployments. Use when designing or reviewing .gitlab-ci.yml with least privilege, protected variables, manual production gates, safe registry auth, and no secret leakage.
compatibility: opencode
metadata:
  domain: cicd
  platform: gitlab
  safety: strict
---

# CI Safe

## Purpose

Design and review GitLab CI/CD pipelines with security-first defaults.

Use this skill for:

- `.gitlab-ci.yml` design or review
- multi-stage pipelines
- Docker or container image build workflows
- GitLab registry publishing
- CI caching and artifacts
- security scanning
- controlled Kubernetes or Helm deployments
- protected production releases

## Mandatory safety rules

Never generate or recommend:

- secrets directly in `.gitlab-ci.yml`
- `docker login -p`
- `--insecure-skip-tls-verify=true`
- admin Kubernetes credentials for CI
- unprotected production deployments
- production deploys without `when: manual`
- `terraform apply -auto-approve`
- broad destructive commands
- deployment tokens with cluster-admin privileges

Prefer:

- masked and protected GitLab CI/CD variables
- protected environments
- least-privilege deploy service accounts
- pinned container image versions
- `--password-stdin` for registry login
- manual gates for production
- review apps or staging before production
- short-lived or scoped credentials when available
- GitLab OIDC or deploy tokens where supported

## Secure baseline pipeline

```yaml
stages:
  - validate
  - build
  - test
  - scan
  - package
  - deploy

default:
  interruptible: true
  retry:
    max: 1
    when:
      - runner_system_failure
      - stuck_or_timeout_failure

variables:
  NODE_ENV: test
  CI_DEBUG_TRACE: "false"

workflow:
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
    - if: '$CI_COMMIT_TAG'
    - when: never

cache:
  key:
    files:
      - package-lock.json
  paths:
    - .npm/
  policy: pull-push

validate:
  stage: validate
  image: node:20.18.1
  script:
    - npm ci --cache .npm --prefer-offline
    - npm run lint
    - npm run typecheck
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

test:
  stage: test
  image: node:20.18.1
  script:
    - npm ci --cache .npm --prefer-offline
    - npm test
  artifacts:
    when: always
    reports:
      junit: junit.xml
    expire_in: 7 days
```

## Safe registry login

Use `--password-stdin`.

```yaml
.container-login:
  before_script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login \
        -u "$CI_REGISTRY_USER" \
        --password-stdin "$CI_REGISTRY"
```

Never use:

```yaml
# Do not use
- docker login -u "$CI_REGISTRY_USER" -p "$CI_REGISTRY_PASSWORD" "$CI_REGISTRY"
```

## Safer image build pattern

Prefer Kaniko, BuildKit, Buildah, or GitLab-supported builders over privileged Docker-in-Docker when possible.

```yaml
build:image:
  stage: package
  image:
    name: gcr.io/kaniko-project/executor:v1.23.2-debug
    entrypoint: [""]
  script:
    - |
      cat > /kaniko/.docker/config.json <<JSON
      {
        "auths": {
          "$CI_REGISTRY": {
            "username": "$CI_REGISTRY_USER",
            "password": "$CI_REGISTRY_PASSWORD"
          }
        }
      }
      JSON
    - /kaniko/executor
      --context "$CI_PROJECT_DIR"
      --dockerfile "$CI_PROJECT_DIR/Dockerfile"
      --destination "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA"
      --destination "$CI_REGISTRY_IMAGE:$CI_COMMIT_REF_SLUG"
      --cache=true
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
    - if: '$CI_COMMIT_TAG'
```

Security notes:

- Keep registry credentials in masked CI/CD variables.
- Avoid privileged runners unless strictly required.
- Use immutable image tags based on commit SHA.
- Avoid relying only on `latest`.

## Kubernetes deploy guardrails

Deployment jobs must use:

- least-privilege service account
- masked and protected variables
- namespace-specific RBAC
- TLS verification with a CA
- manual approval for production
- protected GitLab environments for production

Required variables:

```text
KUBE_URL
KUBE_CA_PEM
KUBE_DEPLOY_TOKEN
KUBE_NAMESPACE
```

Safe kubeconfig setup:

```yaml
.kubeconfig:
  before_script:
    - test -n "$KUBE_URL"
    - test -n "$KUBE_CA_PEM"
    - test -n "$KUBE_DEPLOY_TOKEN"
    - test -n "$KUBE_NAMESPACE"
    - umask 077
    - printf "%s" "$KUBE_CA_PEM" > kube-ca.pem
    - kubectl config set-cluster target
        --server="$KUBE_URL"
        --certificate-authority=kube-ca.pem
    - kubectl config set-credentials gitlab-deployer
        --token="$KUBE_DEPLOY_TOKEN"
    - kubectl config set-context target
        --cluster=target
        --user=gitlab-deployer
        --namespace="$KUBE_NAMESPACE"
    - kubectl config use-context target
```

Never use:

```yaml
# Do not use
- kubectl config set-cluster k8s --server="$KUBE_URL" --insecure-skip-tls-verify=true
- kubectl config set-credentials admin --token="$KUBE_TOKEN"
```

## Controlled Kubernetes deploy

```yaml
deploy:staging:
  stage: deploy
  image: bitnami/kubectl:1.31
  extends: .kubeconfig
  script:
    - kubectl diff -f k8s/ -n "$KUBE_NAMESPACE" || true
    - kubectl apply -f k8s/ -n "$KUBE_NAMESPACE"
    - kubectl rollout status deployment/my-app -n "$KUBE_NAMESPACE" --timeout=180s
  environment:
    name: staging
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'

deploy:production:
  stage: deploy
  image: bitnami/kubectl:1.31
  extends: .kubeconfig
  script:
    - kubectl diff -f k8s/ -n "$KUBE_NAMESPACE" || true
    - kubectl apply -f k8s/ -n "$KUBE_NAMESPACE"
    - kubectl rollout status deployment/my-app -n "$KUBE_NAMESPACE" --timeout=180s
  environment:
    name: production
  when: manual
  allow_failure: false
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
```

Production must be protected in GitLab environment settings.

## Helm deploy pattern

Prefer Helm template review before upgrade.

```yaml
deploy:helm:staging:
  stage: deploy
  image: alpine/helm:3.16.2
  script:
    - helm lint chart/
    - helm template my-app chart/ -f chart/values-staging.yaml
    - helm upgrade --install my-app chart/
        --namespace "$KUBE_NAMESPACE"
        --create-namespace
        -f chart/values-staging.yaml
        --atomic
        --timeout 5m
  environment:
    name: staging
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'

deploy:helm:production:
  stage: deploy
  image: alpine/helm:3.16.2
  script:
    - helm lint chart/
    - helm template my-app chart/ -f chart/values-prod.yaml
    - helm upgrade --install my-app chart/
        --namespace "$KUBE_NAMESPACE"
        -f chart/values-prod.yaml
        --atomic
        --timeout 5m
  environment:
    name: production
  when: manual
  allow_failure: false
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
```

## Terraform safety pattern

Use manual apply and a saved plan.

```yaml
terraform:plan:
  stage: validate
  image: hashicorp/terraform:1.9.8
  script:
    - terraform init
    - terraform fmt -check
    - terraform validate
    - terraform plan -out=tfplan
  artifacts:
    paths:
      - tfplan
    expire_in: 1 day

terraform:apply:
  stage: deploy
  image: hashicorp/terraform:1.9.8
  script:
    - terraform init
    - terraform apply tfplan
  dependencies:
    - terraform:plan
  when: manual
  allow_failure: false
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
```

Never use:

```yaml
# Do not use
- terraform apply -auto-approve
```

## Security scanning

```yaml
include:
  - template: Security/SAST.gitlab-ci.yml
  - template: Security/Dependency-Scanning.gitlab-ci.yml
  - template: Security/Container-Scanning.gitlab-ci.yml
  - template: Security/Secret-Detection.gitlab-ci.yml
```

For custom image scanning:

```yaml
container:scan:
  stage: scan
  image: aquasec/trivy:0.56.2
  script:
    - trivy image
        --exit-code 1
        --severity HIGH,CRITICAL
        "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA"
  allow_failure: false
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
```

## Review checklist

Before accepting a pipeline:

- Are all images pinned to stable versions?
- Are secrets stored only in masked/protected variables?
- Are production jobs manual?
- Are production environments protected?
- Are deploy credentials least-privilege?
- Is TLS verification enabled?
- Are destructive commands avoided?
- Are generated artifacts short-lived?
- Are caches scoped and non-sensitive?
- Is `CI_DEBUG_TRACE` disabled?
- Is there a rollback or recovery plan?
- Are tests and scans before deploy?

## Agent behavior

When using this skill:

- Prefer review and proposed diffs before editing.
- Do not add deployment jobs unless explicitly requested.
- Do not generate production deployment without manual gates.
- Do not introduce new secrets or secret files.
- If an existing pipeline uses unsafe patterns, report them first and propose a minimal safe migration.
