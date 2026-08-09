[← 02 - Branching](02-source-control-and-branching.md) | [Index](README.md) | Next: [04 - Go-Specific Tooling →](04-golang-specific-cicd.md)

# 03 - Pipeline Stages & Design

## Concept overview

### Anatomy of a typical Go service pipeline

```mermaid
flowchart LR
    Checkout[Checkout code] --> Lint["Lint: golangci-lint, go vet"]
    Lint --> UnitTest["Unit tests: go test -race -cover"]
    UnitTest --> SecScan["Static security scan: gosec, dependency scan"]
    SecScan --> Build["Build binary + Docker image"]
    Build --> ImgScan[Scan image for CVEs]
    ImgScan --> Push["Push image to registry, tag = git SHA"]
    Push --> IntTest["Integration tests against ephemeral env"]
    IntTest --> DeployDev[Deploy to dev]
    DeployDev --> DeployStage[Deploy to staging]
    DeployStage --> E2E[E2E / smoke tests]
    E2E --> DeployProd["Deploy to prod: canary/rolling"]
    DeployProd --> Verify[Post-deploy verification]
```

Two logically separate pipelines usually exist:
- **CI pipeline** - triggered on every push/PR. Lint, unit test, build, static/dependency scan. Fast (target: under ~5-10 minutes) since it blocks every PR.
- **CD pipeline** - triggered on merge to `main` (or on a tag). Builds the release artifact once, then promotes that *same* artifact through environments.

### Key design principles

- **Build once, promote everywhere.** The exact binary/image tested in staging is the one deployed to prod - never rebuilt per environment. Rebuilding per environment reintroduces "works in staging, broke in prod because a dependency resolved differently."
- **Fail fast, cheap stages first.** Lint and unit tests (seconds/minutes) run before integration tests and image builds (minutes). No point spinning up a database container if the code doesn't even compile.
- **Parallelize independent stages.** Lint and unit tests for different packages can run concurrently; a monorepo with multiple services should only rebuild/retest the services actually affected by the change (path-based triggers / affected-graph).
- **Cache aggressively but safely.** Go module cache (`GOPATH/pkg/mod`) and build cache (`GOCACHE`) keyed by `go.sum` hash; Docker layer caching keyed by dependency-manifest layers before copying source. Cache poisoning/staleness is the main risk - always have a "clear cache and rerun" escape hatch.
- **Idempotent, declarative deploy steps.** `kubectl apply` / `helm upgrade --install` / GitOps reconciliation, not a sequence of imperative "if not exists create, else patch" scripts.
- **Immutable artifacts.** Once an image is tagged and pushed, it is never overwritten - a new commit produces a new tag. This is what makes rollback trivial (redeploy the previous tag) and what makes an incident reproducible (you know exactly which bits ran).

### Example: GitHub Actions CI workflow (Go)

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]

jobs:
  lint-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
          cache: true
      - run: go vet ./...
      - uses: golangci/golangci-lint-action@v6
      - run: go test ./... -race -covermode=atomic -coverprofile=coverage.out
      - run: go tool cover -func=coverage.out | tail -1

  build-image:
    needs: lint-test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/build-push-action@v6
        with:
          push: true
          tags: registry.example.com/my-service:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

### Example: GitLab CI equivalent (stages)

```yaml
stages: [lint, test, build, deploy]

lint:
  stage: lint
  script: golangci-lint run ./...

unit-test:
  stage: test
  script: go test ./... -race -coverprofile=coverage.out

build-image:
  stage: build
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'

deploy-staging:
  stage: deploy
  script: helm upgrade --install my-service ./chart --set image.tag=$CI_COMMIT_SHORT_SHA
  environment: staging
```

### Monorepo vs polyrepo pipeline concerns

- **Polyrepo** (one repo per Go service): pipelines are simple and isolated, but cross-service changes (e.g. a shared proto/contract change) require coordinating multiple PRs/releases, and you need a separate mechanism (contract testing, versioned shared libraries) to avoid breaking consumers.
- **Monorepo** (many Go services in one repo): shared tooling/CI config, atomic cross-service changes, but pipelines must be scoped to only build/test/deploy the services affected by a given change (via path filters or a build graph tool) or CI time explodes as the repo grows. Also need per-service versioning/tagging even though history is shared.

## Likely Interview Questions + Model Answers

**Q: Walk me through the stages of a CI/CD pipeline you've built for a Go service.**

> On every PR, CI runs `go vet`, `golangci-lint`, and `go test -race` with a coverage report - that's the fast feedback loop, usually a few minutes. On merge to main, the CD pipeline builds a versioned artifact: a multi-stage Docker image tagged with the git SHA, scans it for CVEs, pushes it to the registry, then deploys that exact image to dev, runs integration/smoke tests there, promotes to staging, runs a broader test suite, and finally promotes to production behind a canary or rolling deploy with automated health-check verification and rollback if the new version's error rate spikes. The important property is that the artifact built once at merge time is the same bits that eventually run in prod - nothing is rebuilt per environment.

**Q: How do you keep CI fast as the codebase grows?**

> A few levers: run cheap checks first so failures short-circuit before expensive ones; parallelize independent jobs like lint and unit tests across packages; cache the Go module and build cache keyed on `go.sum`, and cache Docker layers so unchanged dependency layers aren't rebuilt; and in a monorepo, only build/test the services actually affected by the diff rather than the whole repo. I also keep an eye on flaky tests - a single flaky test that fails 1-in-50 runs becomes a huge tax on velocity once you're merging dozens of times a day, so I treat flaky test fixes as high priority, not background noise.

**Q: What does "build once, promote everywhere" mean and why do you insist on it?**

> It means the artifact - for us, a container image - is built exactly once per commit and that identical artifact is what gets deployed to dev, staging, and production; only the configuration (env vars, secrets, replica count) changes between environments, never the binary. If you rebuild per environment, you can get subtly different results - a dependency resolves to a different version, a build flag differs - so "it passed in staging" no longer guarantees anything about what actually runs in prod. Immutable, promoted artifacts are also what make rollback simple: to roll back, you just redeploy the previous image tag, you don't have to rebuild anything under pressure during an incident.

**Q: How would you structure CI/CD for a monorepo with 10 Go microservices vs 10 separate repos?**

> With separate repos, each service's pipeline is simple and isolated, but I need another mechanism - contract tests or a shared client library with semver - to catch breaking changes to shared interfaces before they hit a consumer at deploy time instead of at PR time. With a monorepo, I get atomic commits across services plus shared CI tooling, but I have to scope the pipeline with path-based triggers or a build-graph tool so a change to one service doesn't rebuild and redeploy all ten - otherwise CI time and blast radius both grow unboundedly with the repo. Given a choice for a set of services that share a lot of contracts and are usually changed together, I lean monorepo with strict path-scoped CI; for services owned by very different teams with independent release cadences, polyrepo is usually less friction.
