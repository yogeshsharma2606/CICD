[← 14 - Metrics & Culture](14-metrics-and-culture.md) | [Index](README.md) | Next: [16 - Behavioral STAR Answers →](16-behavioral-star-answers.md)

# 15 - System Design Mock Question

## The prompt

> "Design a CI/CD pipeline/platform for a set of Go microservices owned by multiple teams."

This is a synthesis question - it's really asking you to walk through files [01](01-cicd-fundamentals.md)-[14](14-metrics-and-culture.md) in a structured order under time pressure. Below is a framework for answering it live (whiteboard/verbal), followed by a worked example answer.

## A framework for answering any CI/CD system design question

1. **Clarify scope and constraints first** (30-60 seconds) - don't start drawing boxes immediately.
   - How many services/teams? One repo or many?
   - Deployment target - Kubernetes? Serverless? VMs?
   - Compliance/regulatory constraints (audit trail, change approval requirements)?
   - Current state - greenfield, or improving an existing pipeline? (Changes the answer a lot - greenfield lets you pick the ideal architecture; improving an existing system requires talking about migration path.)
2. **Source control & branching** - trunk-based with short-lived branches and PR gates; monorepo vs polyrepo decision and why (see [02](02-source-control-and-branching.md), [03](03-pipeline-stages-and-design.md)).
3. **CI pipeline** - stages, what's fast/blocking vs slow/async, Go-specific tooling (see [03](03-pipeline-stages-and-design.md), [04](04-golang-specific-cicd.md), [05](05-testing-strategy.md)).
4. **Artifact strategy** - build once, immutable SHA-tagged images, registry, scanning/SBOM (see [06](06-artifacts-and-containers.md)).
5. **Deployment mechanism** - GitOps vs push, environment promotion, deployment strategy (canary/rolling) and why (see [07](07-deployment-strategies.md), [08](08-infra-as-code-and-config.md)).
6. **Safety nets** - security gates, observability/verification, automated rollback, DB migration discipline (see [09](09-security-in-cicd.md), [10](10-observability-and-verification.md), [11](11-database-migrations.md), [13](13-incident-response-and-rollback.md)).
7. **Multi-team platform concerns** - shared paved-road templates vs per-team autonomy, how a team onboards a new service, ownership model (see [14](14-metrics-and-culture.md)).
8. **Trade-offs and what you'd measure** - name the trade-offs explicitly, and say how you'd know the design is working (DORA metrics).
9. **What you'd build first vs later** - shows pragmatism; nobody builds all of this on day one.

Interviewers are usually more interested in step 1 (do you ask before designing) and step 8-9 (do you understand trade-offs and sequencing) than in reciting tool names - the middle steps are "the how" but the framing at the edges is what signals seniority.

## A worked example answer

**Clarifying questions I'd ask (and reasonable assumptions if not answered):** "How many services and teams - a handful or dozens? Are they in one repo or many? What's the deployment target - I'll assume Kubernetes unless told otherwise. Is there a compliance requirement forcing a human approval step anywhere? I'll assume this is a fairly greenfield platform effort, not a rescue of an existing broken pipeline, unless told otherwise."

**Source control:** I'd default to polyrepo, one repo per service, since ownership is per-team and services should be independently releasable - unless the teams are actually small and tightly coupled, in which case a monorepo with path-scoped CI reduces cross-service coordination overhead. Trunk-based development in every repo: short-lived PR branches, required CI checks, no long-lived release branches, unfinished features behind flags.

**CI pipeline (per service, triggered on every PR):** checkout, `go vet` + `golangci-lint`, `go test ./... -race -coverprofile`, `govulncheck`, targeting under ~5 minutes total so it doesn't become a merge bottleneck. This is the same pipeline definition templated across every service - not reinvented per team - so it's a "paved road": a new service gets this by copying a template workflow file, not by a platform team hand-configuring it.

**CD pipeline (triggered on merge to main):** build the Docker image via a multi-stage Dockerfile producing a static, `CGO_ENABLED=0` binary on a distroless base, tag it with the git SHA, scan it with Trivy and gate on critical CVEs, generate and attach an SBOM, sign it with cosign, push to the registry. That's the one and only artifact-producing step - everything downstream promotes this same image.

**Deployment mechanism:** GitOps via ArgoCD - the CD pipeline's last step is updating a manifest repo (Helm values pointing at the new SHA) for the dev environment, not touching the cluster directly. ArgoCD auto-syncs dev, runs smoke tests, and on success, opens an automated PR to promote the same SHA to staging; after staging smoke tests and a short soak, promotion to prod happens via canary - 5% traffic, automated analysis (Argo Rollouts) comparing error rate/latency against baseline, ramping up on success or auto-rolling-back on regression. I'd deliberately not put a mandatory human approval gate between staging and prod for routine changes - the automated gates are the check - but I'd support an optional manual hold for the rare change a team flags as needing one.

**Safety nets:** database migrations run as a separate Job step before the app deploy, using expand-contract for anything non-additive; secrets come from Vault via an in-cluster operator, never touch the CI pipeline directly; every service exposes readiness/liveness probes and RED metrics tagged by version, feeding both the canary analysis and general dashboards; alerts are deploy-aware.

**Multi-team platform concerns:** the CI/CD templates (workflow files, Helm chart structure, ArgoCD Application definitions) live in a shared internal repo that individual service repos reference/import, so a security or process improvement - like adding a new scan step - can be rolled out centrally rather than requiring every team to remember to update their own copy. Each team still owns their service's actual deploy cadence and configuration; the platform provides the paved road, not a mandate.

**Trade-offs I'd flag explicitly:** GitOps adds reconciliation latency versus a direct push - acceptable here because deploy speed isn't usually the bottleneck, correctness and auditability are. No mandatory human prod gate is a deliberate bet that automated gates are trustworthy enough - if this were a regulated environment I'd revisit that. Canary requires traffic-splitting infrastructure (a service mesh or capable ingress) as a prerequisite - real cost, justified by how much it reduces blast radius.

**How I'd know it's working:** track DORA metrics per team - deployment frequency, lead time, change failure rate, MTTR - and pipeline health (CI duration, flake rate) as leading indicators. I'd expect to roll this out to one or two pilot teams first, measure the before/after, and use that data to drive adoption by the rest, rather than mandating it everywhere on day one.

## Common follow-up probes and how to handle them

- **"What would you build first if you only had one sprint?"** - Say what's cut, not just what's kept: probably the CI pipeline template (fast feedback is the highest-leverage, lowest-effort win) and basic immutable-artifact CD to one environment, deferring canary/GitOps/SBOM/signing to later phases. Shows sequencing judgment.
- **"What if a team refuses to adopt the shared template?"** - Talk about it as a trust/incentive problem, not a mandate problem: understand their specific concern (usually loss of control or an unsupported edge case their service has), fix the template to accommodate it or provide an escape hatch, rather than forcing adoption.
- **"How does this change for a CLI tool instead of a service?"** - Swap the deployment section for `goreleaser`-driven cross-compilation and GitHub Releases (see [04](04-golang-specific-cicd.md)) - shows you're not just pattern-matching "microservices = Kubernetes" reflexively.
