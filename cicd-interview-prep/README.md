# CI/CD Interview Prep (Go Services Focus)

Systematic study material for senior developer / principal engineer interviews on CI/CD, DevOps practice, and delivery process. Written from the perspective of an engineer who builds and ships Go microservices.

## How to use this

1. Read the **concept overview** in each file first - these are the reference notes.
2. Then work through the **Likely Interview Questions + Model Answers** section at the bottom of each file. Read the model answer once, then close the file and say it out loud in your own words. If you can't, re-read the overview.
3. Do a second pass focused only on files [15](15-system-design-mock-question.md) and [16](16-behavioral-star-answers.md) the night before an interview - they synthesize everything else.
4. Swap in your own real project's tool names (Jenkins vs GitHub Actions vs GitLab CI, ArgoCD vs Flux, etc.) wherever the notes say "generic" - interviewers want to hear your actual experience, not textbook definitions.

## Suggested study order

### Part 1 - Pipeline mechanics (the "how")
1. [01 - CI/CD Fundamentals](01-cicd-fundamentals.md)
2. [02 - Source Control & Branching Strategy](02-source-control-and-branching.md)
3. [03 - Pipeline Stages & Design](03-pipeline-stages-and-design.md)
4. [04 - Go-Specific CI/CD Tooling](04-golang-specific-cicd.md)
5. [05 - Testing Strategy](05-testing-strategy.md)
6. [06 - Artifacts & Containers](06-artifacts-and-containers.md)

### Part 2 - Deployment & platform (the "where it runs")
7. [07 - Deployment Strategies](07-deployment-strategies.md)
8. [08 - Infrastructure as Code & Config](08-infra-as-code-and-config.md)
9. [09 - Security in CI/CD](09-security-in-cicd.md)
10. [10 - Observability & Post-Deploy Verification](10-observability-and-verification.md)
11. [11 - Database Migrations in CD](11-database-migrations.md)

### Part 3 - Process, ownership, and leadership (the "why" and "how we run it as a team")
12. [12 - Release Management & Process](12-release-management-process.md)
13. [13 - Incident Response & Rollback](13-incident-response-and-rollback.md)
14. [14 - Metrics & Engineering Culture (DORA)](14-metrics-and-culture.md)

### Part 4 - Synthesis (do these last)
15. [15 - System Design Mock Question](15-system-design-mock-question.md)
16. [16 - Behavioral STAR Answers](16-behavioral-star-answers.md)

## Quick cheat sheet (30-second answer if asked cold)

> "CI/CD is the automated path a code change takes from a developer's commit to running safely in production. **Continuous Integration** means every commit is automatically built, linted, and tested against the main branch so integration problems surface in minutes, not weeks. **Continuous Delivery** means every change that passes CI produces a versioned, deployable artifact (for us, a container image) that *could* be released at any time. **Continuous Deployment** goes one step further and actually promotes that artifact through environments automatically, using health checks, canary/rolling strategies, and automated rollback as the safety net instead of a human gate. For Go services specifically, the pipeline is: `go vet` + `golangci-lint` -> `go test -race -cover` -> build a static binary in a multi-stage Docker image -> scan the image -> push to a registry with an immutable tag (git SHA) -> deploy that exact artifact to dev, then staging, then prod via GitOps or a CD tool, with the same artifact promoted at every stage - never rebuilt."

Keep that paragraph in your back pocket; almost every file below is a deeper drill-down on one clause of it.
