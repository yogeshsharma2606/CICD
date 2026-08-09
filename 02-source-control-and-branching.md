[← 01 - Fundamentals](01-cicd-fundamentals.md) | [Index](README.md) | Next: [03 - Pipeline Stages →](03-pipeline-stages-and-design.md)

# 02 - Source Control & Branching Strategy

## Concept overview

CI/CD design is downstream of your branching model - the branching model decides *when* CI runs, *what* gets built, and *how* releases are cut. This is a very common senior-level question because the "right" answer depends on team size and deployment frequency, and interviewers want to see you reason about trade-offs, not recite one strategy.

### Trunk-based development

Everyone commits (via short-lived feature branches, typically < 1-2 days) directly to `main`/`trunk`. No long-lived `develop` or `release` branches. Unfinished work is hidden behind **feature flags** rather than a branch.

- Pros: minimizes merge conflicts, keeps `main` always close to production-ready, is the branching model that enables true continuous deployment, forces small PRs.
- Cons: requires discipline (feature flags, good test coverage) and strong CI gating on `main`, since everyone is exposed to everyone else's work immediately.
- This is what Google, and most "elite" DORA performers, use.

### GitFlow

Long-lived `develop` branch, feature branches off `develop`, `release/*` branches cut from `develop` for hardening, `hotfix/*` branches off `main` for emergency prod fixes, merged back into both `main` and `develop`.

- Pros: very explicit structure, works well for products with scheduled/versioned releases (e.g. installed software, mobile apps with app-store review lag).
- Cons: heavy merge overhead, `develop` and `main` diverge, encourages large batch releases, actively fights continuous deployment. Rarely a good fit for backend services deployed continuously.

### GitHub-flow / trunk-with-PRs (the common middle ground)

Short-lived feature branches off `main`, opened as a PR, CI runs on the PR, merge to `main` triggers deployment (often first to a staging/dev environment, then promoted). No `develop` branch. This is trunk-based development in practice for most SaaS/backend teams and is what I'd default to for a Go microservice.

### Feature flags vs long-lived branches

The core trade-off: a long-lived branch defers integration risk to merge time (bad - "merge hell"); a feature flag defers *exposure* risk to toggle time, but the code is integrated and tested continuously. Flags let you:
- Merge incomplete work safely (guarded by `if flagEnabled(ctx, "new-checkout-flow")`)
- Do trunk-based dev without exposing half-built features to users
- Do progressive rollout/canary at the *feature* level, independent of deployment
- Kill a bad feature instantly without a redeploy/rollback

Cost: flag debt - stale flags need to be cleaned up, and flag combinations multiply testing surface area.

### PR / code review gates that plug into CI

- Required status checks (lint, unit tests, build) must pass before merge is allowed.
- Required reviewers / CODEOWNERS for sensitive paths.
- Merge queues (GitHub Merge Queue, GitLab Merge Trains) - re-run CI against the *post-merge* state before actually merging, preventing "two PRs individually pass CI but conflict semantically when combined."
- Branch protection: no direct pushes to `main`, no force-push, require linear history or squash merges for a clean bisectable history.

### Commit/versioning conventions

- **Conventional Commits** (`feat:`, `fix:`, `chore:`) let tooling auto-generate changelogs and bump semver automatically (e.g. via `semantic-release` or `goreleaser`'s changelog mode).
- **SemVer** (`MAJOR.MINOR.PATCH`) for anything consumed by others (a Go module, a public API). Internal services often just use the git SHA or a monotonic build number as the deployable version instead of semver, since "breaking change" doesn't mean the same thing for an internally-deployed service as for a library.

## Likely Interview Questions + Model Answers

**Q: What branching strategy do you use, and why?**

> I default to trunk-based development with short-lived feature branches - branches live a day or two at most, go through a PR with required CI checks, and merge to `main`. Anything not ready for users goes behind a feature flag rather than a long-lived branch. I avoid GitFlow for services we deploy continuously, because `develop`/`release` branches defer integration pain to merge time and actively work against deploying multiple times a day. GitFlow makes more sense for something like a mobile app or on-prem installed software where releases really are discrete, versioned events gated by an app store or a customer's upgrade cycle.

**Q: How do feature flags change your branching strategy?**

> They let me decouple "merged to main" from "visible to users." Instead of keeping a half-built feature on a long-lived branch - which just delays and concentrates merge conflicts - I merge small increments behind a flag continuously, so the code is integrated and tested against everyone else's changes from day one. When the feature's done, flipping the flag is a config change, not a deploy, and if it misbehaves I can kill it instantly without rolling back a release. The trade-off is flag hygiene: stale flags accumulate as tech debt and increase the combinatorial testing surface, so I treat "remove the flag" as part of the definition of done for the feature, not an optional cleanup.

**Q: What CI gates would you put on a PR before allowing merge to main?**

> At minimum: build succeeds, `go vet` and `golangci-lint` pass, unit tests pass with a coverage threshold, and for services with contracts, a fast integration/contract test suite. I'd make these required status checks in branch protection so merge is physically blocked if they fail, and I'd use a merge queue if the team is large enough that "my PR passed CI in isolation but conflicts with three others merged since" becomes a real problem - the merge queue re-validates against the true post-merge state before landing.

**Q: A teammate wants to cut a long-lived `release/2.4` branch for hardening before a big release. What's your take?**

> I'd push back gently and ask what "hardening" is protecting against - usually it's fear that untested code will hit prod. If the real fear is a specific risky feature, I'd rather gate that feature behind a flag and keep shipping everything else continuously, than freeze the whole codebase on a branch. Long-lived release branches mean bug fixes have to be cherry-picked to both the branch and main, which is exactly the kind of manual, error-prone process CI/CD is supposed to eliminate. If there's a hard external constraint - like a compliance freeze window - that's a valid reason, but I'd time-box it and treat it as an exception, not the default workflow.
