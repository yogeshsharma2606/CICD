[← 07 - Deployment Strategies](07-deployment-strategies.md) | [Index](README.md) | Next: [09 - Security in CI/CD →](09-security-in-cicd.md)

# 08 - Infrastructure as Code & Configuration Management

## Concept overview

### Why IaC matters to a CI/CD conversation

CI/CD isn't just "deploy the app" - the environments the app deploys into (clusters, databases, networking, IAM roles) need to be reproducible and version-controlled too, or you get "works in staging because someone manually clicked a setting six months ago that nobody remembers." IaC applies the same discipline (code review, versioning, automated apply) to infrastructure that CI/CD applies to application code.

### The three layers, and typical tools

| Layer | Tool examples | What it manages |
|---|---|---|
| Cloud infra (networks, clusters, DBs, IAM) | Terraform, Pulumi, CloudFormation | Provisioning the substrate everything runs on |
| Kubernetes application manifests | Helm, Kustomize, raw YAML | Deployments, Services, ConfigMaps for a specific app |
| Cluster-state reconciliation | ArgoCD, Flux | Continuously applying the above declaratively (see [07](07-deployment-strategies.md)) |

Terraform provisions the cluster itself and its surrounding cloud resources (VPC, RDS instance, IAM role for the service account); Helm/Kustomize describe how a specific app is deployed *onto* that already-existing cluster. Conflating these two layers in an answer is a common tell that a candidate hasn't actually operated infra - keep them distinct.

### Environment promotion

Same manifest/chart, different values per environment (`values-dev.yaml`, `values-staging.yaml`, `values-prod.yaml`, or environment-specific Kustomize overlays) - replica count, resource limits, feature flags, which secrets to mount. The *application* artifact is identical across environments (build once, promote everywhere); the *configuration* is what legitimately differs, and that differencing should itself be explicit and reviewed, not implicit.

### Secrets management

Never commit secrets to git, even encrypted, if avoidable to have any excuse to. Options:
- **External secret managers** (HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager) - app or an operator fetches secrets at runtime/deploy time; CI/CD only ever handles a *reference* to a secret, never the value itself.
- **Sealed Secrets / SOPS** - lets you commit an *encrypted* secret to git (so GitOps can still reconcile it), decryptable only by a controller in the cluster holding the private key. Solves "GitOps wants everything in git" vs "secrets shouldn't be in git in plaintext."
- **Kubernetes Secrets** - base64-encoded, not encrypted at rest by default (etcd encryption at rest is a separate, necessary hardening step) - by itself not sufficient for anything sensitive.
- CI pipeline secrets themselves (cloud credentials, registry push tokens) live in the CI platform's own secret store (GitHub Actions secrets, GitLab CI/CD variables masked+protected) - scoped to the minimum branches/environments that need them, never printed in logs.

### Drift detection

"Drift" = actual infrastructure/cluster state diverges from what's declared in code (someone ran a manual `kubectl edit`, clicked a console change). Terraform `plan` run on a schedule (not just on apply) surfaces drift for cloud infra; GitOps controllers (ArgoCD/Flux) continuously detect *and auto-correct* drift for cluster state, which is a meaningful advantage over "we'll notice drift next time someone runs `terraform plan`."

## Likely Interview Questions + Model Answers

**Q: How do you manage configuration differences between dev, staging, and prod without duplicating your deployment manifests?**

> I keep one base chart/manifest set and layer environment-specific values on top - Helm `values-{env}.yaml` files or Kustomize overlays - covering things like replica count, resource requests/limits, which feature flags are on, and which secret references to mount. The actual container image tag is identical across environments; only that configuration layer differs, and because it's still code, it goes through the same PR review as anything else - so a prod-specific config change is visible and reviewable, not a manual step someone does after the "real" deploy.

**Q: How do you handle secrets in a GitOps setup, given that GitOps wants everything declared in git?**

> I don't put plaintext secrets in git under any circumstances. For a GitOps flow I'd use something like Sealed Secrets or SOPS - the secret is encrypted before it's committed, and only a controller running inside the target cluster, holding the corresponding private key, can decrypt it during reconciliation. That satisfies GitOps's "everything the cluster needs is declared in git" property without ever exposing the plaintext value to anyone with repo read access, including the CI pipeline itself. For anything more dynamic - credentials that rotate - I'd prefer an external secret manager like Vault with an in-cluster operator that syncs the current value into a Kubernetes Secret, rather than round-tripping through git at all.

**Q: What's the difference between what Terraform manages and what Helm manages in your stack, and why not use one tool for both?**

> Terraform provisions the substrate - the Kubernetes cluster itself, the VPC and networking around it, a managed database instance, the IAM role the service's pods assume - things that change rarely and that other teams' resources might also depend on. Helm (or Kustomize) describes how a specific application is deployed onto a cluster that already exists - its Deployment, Service, ConfigMap, replica count. They operate at different lifecycles and blast radii: I don't want an application deploy's automation anywhere near the ability to modify a VPC or delete a database, and I don't want provisioning a new cluster to be a manual step a team has to remember when Terraform could just declare it.

**Q: How would you detect and handle configuration drift in a cluster managed via GitOps?**

> That's actually one of GitOps's built-in advantages over a push-based pipeline - the controller (ArgoCD or Flux) continuously compares live cluster state against the git-declared state on a reconciliation loop, not just when someone happens to run a diff. If someone manually patches a Deployment via `kubectl edit`, the next reconciliation detects the divergence and, depending on configuration, either auto-reverts it or flags it as "out of sync" for review. For the cloud-infra layer under Terraform, which doesn't have that continuous reconciliation model, I'd schedule a periodic `terraform plan` in CI purely to surface drift as a report or alert, even outside of any actual apply.
