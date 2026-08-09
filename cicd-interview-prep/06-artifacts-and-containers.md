[← 05 - Testing Strategy](05-testing-strategy.md) | [Index](README.md) | Next: [07 - Deployment Strategies →](07-deployment-strategies.md)

# 06 - Artifacts & Containers

## Concept overview

### What "the artifact" is for a Go service

Almost always a **container image** (Docker/OCI), since that's what a Kubernetes cluster or ECS/Cloud Run actually runs. The image wraps the statically-linked Go binary (see [04](04-golang-specific-cicd.md)) plus a minimal runtime layer. For CLI tools, the artifact is instead a set of cross-compiled binaries/packages (via `goreleaser`).

### Image tagging strategy - this is a frequent, very concrete interview question

| Tag style | Example | Good for | Problem |
|---|---|---|---|
| `latest` | `myservice:latest` | Never, for anything you care about | Mutable - "latest" today isn't "latest" tomorrow; can't tell what's actually deployed; breaks rollback |
| Git SHA | `myservice:a1b2c3d` | The canonical deploy tag | Not human-friendly on its own, so usually paired with a semver tag |
| Semver | `myservice:1.4.2` | Anything with external consumers / release notes | Needs a versioning policy decision for internal services where "breaking change" is fuzzy |
| Branch + build number | `myservice:main-482` | CI-internal traceability | Still ties back to a commit only via CI logs, less durable than embedding the SHA |

Best practice: tag with the **immutable git SHA** as the source of truth for what's deployed (this is what gets referenced in Kubernetes manifests / Helm values), and *additionally* tag with semver/`latest` purely for human discoverability in the registry - never mutate or re-push a SHA tag once pushed.

### Container registries

Store and serve images (Docker Hub, Amazon ECR, Google Artifact Registry, GitHub/GitLab Container Registry, Harbor for self-hosted). Considerations: geographic proximity to your clusters (pull latency), retention/lifecycle policies (don't keep every SHA-tagged image forever - prune by age/unused, but keep enough history to support rollback), and access control (who/what can push - should be CI only, never a developer's laptop).

### SBOM (Software Bill of Materials)

A machine-readable manifest of every package/library/version inside an image (tools: `syft`, `docker buildx bake` with SBOM attestation, `cyclonedx-gomod` for Go specifically). Generated at build time and attached to the image as an attestation. Purpose: when a new CVE is announced, you can query "which of our running images contain the vulnerable package/version" in seconds instead of manually auditing - this is now a compliance requirement in many regulated industries and part of the SLSA supply-chain framework (see [09](09-security-in-cicd.md)).

### Image vulnerability scanning

Tools like **Trivy** or **Grype** scan an image's OS packages and language dependencies against CVE databases. Run in CI right after the image is built, before it's pushed/deployed, gating on severity (e.g., fail the build on any CRITICAL with a fix available, warn-only on MEDIUM/LOW). For Go specifically, `govulncheck` (see [04](04-golang-specific-cicd.md)) is more precise than a generic scanner because it checks reachability of the vulnerable code, not just presence of the dependency.

### Artifact promotion ("build once, promote everywhere" in practice)

The registry itself is often the promotion mechanism: CI builds and pushes one image per commit to a `dev`/staging area of the registry (or just relies on immutable SHA tags in one repo), and "promoting to prod" means updating the deployment manifest/Helm values to reference that same SHA in the production environment - no rebuild, sometimes literally `docker tag`+push to a prod-scoped registry if registries are environment-isolated for security reasons, but the underlying image layers are identical either way.

## Likely Interview Questions + Model Answers

**Q: How do you tag your Docker images, and why not just use `latest`?**

> I tag every image with the immutable git SHA of the commit it was built from, and that's the tag that actually gets referenced in the Kubernetes manifest or Helm values for whatever's deployed. `latest` is mutable by definition - it points to whatever was pushed most recently - so it breaks two things I care about: I can't tell from a running pod exactly what code is running, and I can't roll back to "the previous latest" because by the time I need to, "previous" has no name anymore. I'll also push a semver or branch-based tag alongside the SHA purely for human browsing of the registry, but the SHA tag is the source of truth the deployment pipeline actually uses.

**Q: What's an SBOM and why would you generate one?**

> It's a manifest of every package and version bundled into an artifact - all the OS packages and Go module dependencies baked into the image. I generate it at build time, typically with something like `syft`, and attach it to the image. The payoff shows up later: when a new CVE drops for some library, instead of manually checking which of our dozens of services might be affected, I can query the SBOMs and get an exact list of images containing that library and version in seconds. It's also increasingly a compliance/supply-chain requirement - SLSA and similar frameworks expect you to be able to produce one.

**Q: Where in the pipeline do you scan for vulnerabilities, and what do you do when a scan finds something?**

> Right after the image is built, before it's pushed to the registry or deployed anywhere - I want to catch it before it exists as a deployable artifact, not after. I gate the build on severity: a CRITICAL CVE with an available fix fails the pipeline outright, lower severities or ones without a fix yet get logged and tracked but don't block, since blocking on every low-severity finding with no remediation available just trains people to ignore the scanner. For Go dependencies specifically, I also run `govulncheck`, which is more useful than a generic CVE scanner because it tells me whether the vulnerable function is actually reachable from our code, cutting a lot of the noise generic scanners produce.

**Q: Explain "build once, promote everywhere" in terms of what actually happens to the artifact.**

> The image is built and pushed to the registry exactly once, at merge time, tagged with the commit SHA. "Deploying to staging" and "deploying to prod" both mean updating a deployment manifest to point at that same SHA tag - the bytes of the image never change between environments, only the configuration around it (env vars, secret refs, resource limits, replica counts) does. If I ever caught myself rebuilding the image separately for each environment, that would break the whole guarantee - I'd no longer know that what passed staging tests is bit-for-bit what's running in prod.
