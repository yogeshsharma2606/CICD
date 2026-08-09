[← 08 - Infra as Code](08-infra-as-code-and-config.md) | [Index](README.md) | Next: [10 - Observability & Verification →](10-observability-and-verification.md)

# 09 - Security in CI/CD (DevSecOps)

## Concept overview

### Where security checks plug into the pipeline

```mermaid
flowchart LR
    Code[Code / PR] --> Secrets[Secret scanning]
    Code --> SAST["SAST: gosec, staticcheck"]
    Code --> DepScan["Dependency scan: govulncheck"]
    SAST --> Build[Build image]
    Build --> ImgScan["Image scan: Trivy/Grype"]
    ImgScan --> Sign["Sign artifact: cosign"]
    Sign --> Deploy[Deploy to staging]
    Deploy --> DAST[DAST against running staging env]
    DAST --> Prod[Deploy to prod]
```

### SAST vs DAST

- **SAST (Static Application Security Testing)** - analyzes source code without running it. `gosec` for Go-specific patterns (hardcoded credentials, SQL built via string concatenation, weak crypto primitives, unsafe file permissions), `staticcheck`/`golangci-lint` catch some overlapping issues. Runs fast, on every PR, shifts detection left.
- **DAST (Dynamic Application Security Testing)** - probes a *running* application from the outside (fuzzing endpoints, SQLi/XSS probing, checking for missing security headers) - catches issues SAST can't see because they only manifest at runtime (misconfiguration, auth bypass in an actual request flow). Runs against a deployed staging environment, later in the pipeline, slower.

### Dependency & secret scanning

- **Dependency scanning**: `govulncheck` (Go-aware, reachability-based - see [04](04-golang-specific-cicd.md)) plus a general SCA tool (Snyk, Dependabot, Renovate for automated update PRs) watching `go.mod`/`go.sum` against vulnerability databases.
- **Secret scanning**: tools like `gitleaks` or `trufflehog` scan every commit/PR diff for patterns matching API keys, private keys, connection strings - critical because a secret committed even briefly is compromised forever (git history) unless the credential itself is rotated. Should run as a pre-commit hook *and* a CI check (defense in depth - don't rely solely on developers remembering to install a hook).

### Supply-chain security / SLSA

**SLSA (Supply-chain Levels for Software Artifacts)** is a framework of increasing maturity levels for guaranteeing that an artifact was built from the source it claims to be built from, by the build system it claims, without tampering. Practically, achieving higher SLSA levels means: build provenance is generated and attached to the artifact (attestation - "this exact image was built by this exact CI job from this exact commit"), builds happen in an isolated/ephemeral, non-user-controlled environment (not a developer's laptop), and the artifact is signed.

**Artifact signing (cosign / Sigstore)**: after building and pushing an image, sign it cryptographically; the deployment step (or an admission controller like Kyverno/OPA Gatekeeper in the cluster) verifies the signature before allowing it to run, so an attacker who compromises the registry (but not the signing key/CI identity) can't get an unsigned/tampered image deployed.

### Least-privilege pipeline credentials

The CI pipeline itself is a high-value attack target - it has push access to your registry and often direct or indirect access to prod. Principles: scope credentials per-job/per-environment (the job that builds shouldn't hold prod deploy credentials; the job that deploys to staging shouldn't hold prod credentials), prefer short-lived, OIDC-federated credentials (GitHub Actions/GitLab CI can assume a cloud IAM role via OIDC for the duration of a single job, no long-lived static cloud keys stored as CI secrets at all) over long-lived static secrets, and (as covered in [07](07-deployment-strategies.md)) prefer GitOps so the CI pipeline never directly holds a credential capable of mutating the production cluster at all - it only needs write access to a git repo.

### Secrets in CI specifically

Mask secret values in logs (CI platforms do this automatically for registered secrets, but a naive `echo $SECRET` or a script that prints an env dump can still leak them), scope secrets to the minimum branch/environment that needs them (a PR from a fork shouldn't have access to prod deploy credentials - this is exactly the vector behind several real supply-chain incidents), and rotate regularly / on any suspected exposure.

## Likely Interview Questions + Model Answers

**Q: What's the difference between SAST and DAST, and where do they fit in your pipeline?**

> SAST analyzes source code statically, without executing it - for Go I run `gosec` and `golangci-lint`'s security-relevant checks on every PR, which catches things like hardcoded credentials or SQL built by string concatenation before the code is even merged. DAST instead probes an actual running instance of the app from the outside - looking for things like missing security headers, auth bypasses in a real request flow, or injection vulnerabilities that only manifest at runtime. Because it needs something running, I run DAST later, against a deployed staging environment, not on every PR - it's slower and needs a live target, so it trades earlier feedback for catching a different class of issue that static analysis structurally can't see.

**Q: How do you prevent secrets from leaking into your git history?**

> Defense in depth rather than relying on any single control. I'd want a pre-commit hook using something like `gitleaks` so a developer gets immediate feedback before a secret ever leaves their machine, but I never rely on that alone since hooks can be skipped or not installed - so the same scan also runs as a required CI check on every PR, scanning the actual diff. If something does leak, the fix isn't just removing it from the latest commit - the secret is compromised the moment it hits any commit in the history, so the actual remediation is rotating the credential immediately, and only then cleaning history if needed for other reasons.

**Q: What does "least privilege for pipeline credentials" mean in practice, and why does it matter?**

> It means no CI job holds more access than the specific thing it does that run requires - the job that builds and tests a PR from an untrusted fork shouldn't have any credential at all, and the job that deploys to staging shouldn't hold prod credentials. Practically, I prefer short-lived, OIDC-federated cloud credentials scoped to a single job's lifetime over long-lived static keys sitting in CI secret storage indefinitely - if a job's credential leaks, it's already expired or scoped to something low-value. It matters because the CI/CD system is itself a high-value target: it has push access to your registry and often a path to production, so a compromised pipeline is functionally equivalent to a compromised prod credential if you haven't constrained what any single job can actually do.

**Q: What is SLSA and how would you explain artifact signing to someone unfamiliar with supply-chain security?**

> SLSA is a framework for reasoning about how much you can trust that an artifact is really what it claims to be - built from the source it says, by the build system it says, unmodified since. In practice, getting to a meaningful level means your CI generates a signed attestation for every artifact - "this image, this SHA, was built from this commit by this specific pipeline run" - and that build happens in an ephemeral, isolated environment rather than anyone's laptop. Signing with something like cosign means that even if an attacker gets write access to your registry, they can't get a tampered or unsigned image deployed, because the deploy step - or an admission controller in the cluster - verifies the signature first and refuses anything that doesn't check out.
