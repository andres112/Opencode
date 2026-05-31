---
name: helm-safe
description: Security-first Helm chart scaffolding for Kubernetes applications. Use when creating, reviewing, or improving Helm charts with safe values design, reusable templates, validation, secrets boundaries, resource defaults, and environment-specific configuration.
compatibility: opencode
metadata:
  domain: kubernetes
  tool: helm
  safety: strict
---

# Helm Safe

## Purpose

Create or review Helm charts with production-safe defaults.

Use this skill for:

- creating a new chart structure
- converting Kubernetes manifests to Helm templates
- designing `values.yaml`
- adding helpers, labels, resources, probes, ingress, service accounts, and tests
- reviewing chart safety and maintainability
- preparing multi-environment values files

## Mandatory safety rules

Never generate or recommend:

- plaintext secrets in `values.yaml`
- database passwords in chart defaults
- image tag `latest`
- privileged containers unless explicitly justified
- hostPath volumes unless explicitly required
- wildcard RBAC permissions
- production installs without review
- `helm upgrade --install` against production without manual approval
- hooks that mutate databases unless explicitly requested
- service accounts with unnecessary permissions

Prefer:

- external secret managers or pre-existing Kubernetes Secrets
- image digests or immutable version tags
- restrictive security contexts
- resource requests and limits
- readiness and liveness probes
- Helm lint and template validation before install
- environment-specific values files
- `helm upgrade --install --atomic --timeout`
- minimal RBAC
- standard Kubernetes labels

## Recommended chart structure

```text
chart/
├── Chart.yaml
├── values.yaml
├── values-dev.yaml
├── values-stg.yaml
├── values-prod.yaml
├── templates/
│   ├── _helpers.tpl
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── serviceaccount.yaml
│   ├── configmap.yaml
│   ├── hpa.yaml
│   ├── pdb.yaml
│   ├── networkpolicy.yaml
│   ├── NOTES.txt
│   └── tests/
│       └── test-connection.yaml
└── .helmignore
```

Do not create files outside the current project directory.

## Chart.yaml baseline

```yaml
apiVersion: v2
name: my-app
description: A Helm chart for my-app
type: application
version: 0.1.0
appVersion: "1.0.0"

keywords:
  - web
  - api

maintainers:
  - name: Team Name
    email: team@example.com
```

Guidelines:

- `version` is the chart version.
- `appVersion` is the application version.
- Pin dependencies explicitly.
- Do not add dependencies unless needed.

## values.yaml baseline

```yaml
replicaCount: 2

image:
  repository: registry.example.com/group/my-app
  tag: "1.0.0"
  pullPolicy: IfNotPresent

imagePullSecrets: []

nameOverride: ""
fullnameOverride: ""

serviceAccount:
  create: true
  automount: false
  annotations: {}
  name: ""

podAnnotations: {}
podLabels: {}

podSecurityContext:
  runAsNonRoot: true
  seccompProfile:
    type: RuntimeDefault

securityContext:
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL
  readOnlyRootFilesystem: true
  runAsNonRoot: true
  runAsUser: 10001

service:
  type: ClusterIP
  port: 80
  targetPort: 8080

ingress:
  enabled: false
  className: ""
  annotations: {}
  hosts:
    - host: app.example.com
      paths:
        - path: /
          pathType: Prefix
  tls: []

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 512Mi

probes:
  liveness:
    enabled: true
    path: /healthz
    initialDelaySeconds: 30
    periodSeconds: 10
  readiness:
    enabled: true
    path: /readyz
    initialDelaySeconds: 5
    periodSeconds: 10

autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 5
  targetCPUUtilizationPercentage: 80

podDisruptionBudget:
  enabled: true
  minAvailable: 1

networkPolicy:
  enabled: false

config:
  APP_ENV: production

env: []

secretRefs: []
```

## Secrets pattern

Do not place secret values in `values.yaml`.

Use references to existing secrets:

```yaml
secretRefs:
  - name: my-app-secrets
```

Template pattern:

```yaml
envFrom:
  {{- range .Values.secretRefs }}
  - secretRef:
      name: {{ .name | quote }}
  {{- end }}
```

Acceptable values:

```yaml
secretRefs:
  - name: existing-database-secret
```

Avoid:

```yaml
database:
  password: changeme
```

## Template helper baseline

Use helpers for names and labels.

```yaml
{{- define "my-app.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}

{{- define "my-app.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- $name := default .Chart.Name .Values.nameOverride }}
{{- if contains $name .Release.Name }}
{{- .Release.Name | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}
{{- end }}

{{- define "my-app.selectorLabels" -}}
app.kubernetes.io/name: {{ include "my-app.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}

{{- define "my-app.labels" -}}
helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version | replace "+" "_" }}
{{ include "my-app.selectorLabels" . }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- if .Chart.AppVersion }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
{{- end }}
{{- end }}
```

## Deployment template pattern

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "my-app.fullname" . }}
  labels:
    {{- include "my-app.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "my-app.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "my-app.selectorLabels" . | nindent 8 }}
        {{- with .Values.podLabels }}
        {{- toYaml . | nindent 8 }}
        {{- end }}
      annotations:
        {{- with .Values.podAnnotations }}
        {{- toYaml . | nindent 8 }}
        {{- end }}
    spec:
      serviceAccountName: {{ include "my-app.fullname" . }}
      automountServiceAccountToken: {{ .Values.serviceAccount.automount }}
      securityContext:
        {{- toYaml .Values.podSecurityContext | nindent 8 }}
      containers:
        - name: {{ .Chart.Name }}
          securityContext:
            {{- toYaml .Values.securityContext | nindent 12 }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - name: http
              containerPort: {{ .Values.service.targetPort }}
              protocol: TCP
          env:
            {{- range $key, $value := .Values.config }}
            - name: {{ $key }}
              value: {{ $value | quote }}
            {{- end }}
            {{- with .Values.env }}
            {{- toYaml . | nindent 12 }}
            {{- end }}
          envFrom:
            {{- range .Values.secretRefs }}
            - secretRef:
                name: {{ .name | quote }}
            {{- end }}
          {{- if .Values.probes.liveness.enabled }}
          livenessProbe:
            httpGet:
              path: {{ .Values.probes.liveness.path | quote }}
              port: http
            initialDelaySeconds: {{ .Values.probes.liveness.initialDelaySeconds }}
            periodSeconds: {{ .Values.probes.liveness.periodSeconds }}
          {{- end }}
          {{- if .Values.probes.readiness.enabled }}
          readinessProbe:
            httpGet:
              path: {{ .Values.probes.readiness.path | quote }}
              port: http
            initialDelaySeconds: {{ .Values.probes.readiness.initialDelaySeconds }}
            periodSeconds: {{ .Values.probes.readiness.periodSeconds }}
          {{- end }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

## Validation commands

Use these only after user approval if the agent is allowed to run commands.

```bash
helm lint chart/
helm template my-app chart/
helm template my-app chart/ -f chart/values-staging.yaml
helm template my-app chart/ -f chart/values-prod.yaml
```

For install or upgrade, prefer:

```bash
helm upgrade --install my-app chart/ \
  --namespace my-namespace \
  --create-namespace \
  --atomic \
  --timeout 5m
```

For production, always require manual human approval first.

## Multi-environment values

Use default `values.yaml` for safe common defaults.

Use environment files only for differences:

```text
values-dev.yaml
values-staging.yaml
values-prod.yaml
```

Production values should normally override:

- replica count
- resources
- autoscaling
- ingress host
- TLS config
- persistence size
- external secret references

Do not store production secrets in production values files.

## Review checklist

Before accepting a chart:

- Is `image.tag` immutable and not `latest`?
- Are secrets referenced, not stored?
- Are resources defined?
- Are probes enabled?
- Is `runAsNonRoot` enabled?
- Is privilege escalation disabled?
- Are Linux capabilities dropped?
- Is the service account token disabled unless required?
- Is RBAC minimal or absent?
- Is ingress disabled by default?
- Are dependencies pinned?
- Are production values free of secrets?
- Does `helm lint` pass?
- Does `helm template` render valid manifests?
- Is the diff minimal and related to the request?

## Agent behavior

When using this skill:

- Start by inspecting existing manifests, chart files, or deployment conventions.
- Propose the chart structure before creating many files.
- Prefer minimal templates over generic full chart scaffolds.
- Do not add databases, Redis, ingress, persistence, RBAC, or hooks unless requested.
- Do not run Helm or kubectl commands without approval.
- Do not modify files until the proposed diff is accepted.
