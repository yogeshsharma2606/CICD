[← Back to index](README.md) | Next: [02 - Source Control & Branching →](02-source-control-and-branching.md)

# 01 - CI/CD Fundamentals

## Concept overview

### The three terms, precisely

| Term | What it guarantees | Human gate? |
|---|---|---|
| **Continuous Integration (CI)** | Every commit/PR is automatically built, linted, and tested against the shared main branch. Catches integration bugs within minutes. | No gate on merging, but PR checks must pass. |
| **Continuous Delivery (CD)** | Every change that passes CI produces a versioned, deployable artifact and *could* be released to production at any time (deploy is a business decision). | Yes - a human/process clicks "deploy" or approves a release. |
| **Continuous Deployment** | Same as delivery, but the pipeline itself promotes the artifact all the way to production automatically if all automated gates pass. | No - automation is the gate (health checks, canary analysis, automated rollback). |

A common trap in interviews: conflating "continuous delivery" and "continuous deployment." Delivery = *always releasable*. Deployment = *always released*.

### Why it matters (the "why" an interviewer wants to hear)

- **Fast feedback loops** - a broken build/test is caught in minutes while the change is fresh in the author's head, not weeks later during a release branch merge.
- **Small batch size** - smaller, frequent changes are easier to review, test, and roll back than big-bang releases. This is the single biggest lever on both velocity and stability (see DORA research in [14](14-metrics-and-culture.md)).
- **Reduced deployment risk** - if you deploy 50 times a day, each deploy is small and boring. If you deploy once a month, each deploy is a terrifying "release event." Frequency and risk are inversely correlated once the pipeline is trustworthy.
- **Repeatability / eliminates "it worked on my machine"** - the pipeline is the only path to production; nobody hand-builds or hand-copies binaries.

### Pipeline as code

The pipeline definition (e.g. `.github/workflows/ci.yml`, `.gitlab-ci.yml`, `Jenkinsfile`) lives in the same repo as the application code, is versioned, reviewed via PR like any other code, and can be branched/tested. This avoids "the pipeline is a snowflake configured by clicking around in a UI" and lets pipeline changes go through the same review rigor as application changes.

### Maturity levels (useful mental model for "how would you improve our CI/CD" questions)

1. **Manual** - build/test/deploy done by hand or via ad hoc scripts on someone's laptop.
2. **CI only** - automated build + test on PR, but deployment is manual (ssh + copy binary, manual `kubectl apply`, etc.).
3. **CD to non-prod** - automated deploy to dev/staging on merge; prod deploy is a manual button click of a known-good artifact.
4. **Full continuous deployment** - automated promotion through all environments gated by automated tests, health checks, and progressive delivery (canary/rollback), with prod deploys many times a day.
5. **Platform/self-service** - the above, but abstracted into a paved-road platform (internal CI/CD templates, golden pipelines) that any team can adopt without hand-rolling YAML, plus org-wide metrics/guardrails.

Most real teams sit at level 2-4. Naming this scale in an interview signals you think about CI/CD as an evolving capability, not a binary "we have it or we don't."

### The feedback loop diagram

```mermaid
flowchart LR
    Dev[Developer commits code] --> PR[Pull Request]
    PR --> CI[CI: lint, build, unit tests]
    CI -->|fail| Dev
    CI -->|pass| Merge[Merge to main]
    Merge --> Package[Build versioned artifact / image]
    Package --> Delivery["Continuous Delivery: artifact is releasable"]
    Delivery --> Deploy["Continuous Deployment: auto-promote through envs"]
    Deploy --> Verify[Automated verification / health checks]
    Verify -->|fail| Rollback[Automatic rollback]
    Verify -->|pass| Prod[Running in production]
```

## Likely Interview Questions + Model Answers

**Q: What's the difference between continuous delivery and continuous deployment?**

> Continuous delivery means every change that passes the pipeline produces an artifact that's *always in a releasable state* - deploying it to production is a decision, usually a button click, but there's no technical reason it couldn't go out right now. Continuous deployment removes that human decision point entirely: if the artifact passes all automated gates - tests, security scans, canary health checks - it's promoted straight to production. The distinction matters because a lot of teams say "we do CD" but really mean delivery; whether there's a human approval step in front of production is the differentiator.

**Q: Why is CI/CD important beyond "it automates things"?**

> The real value is shrinking batch size and feedback loop time. When every commit is built and tested automatically, a bug is caught in minutes while it's still fresh in the author's head, instead of being discovered during a release branch merge three weeks later when nobody remembers the change. Smaller, more frequent deployments are also individually lower-risk - if something goes wrong, you know it was one of the last few commits, and rollback is cheap. It's the same principle as reducing WIP in any manufacturing process: smaller batches, faster feedback, less risk per unit of change.

**Q: What does "pipeline as code" mean and why does it matter?**

> The CI/CD pipeline definition - stages, jobs, scripts - is committed to the repo alongside the application code, instead of being configured by clicking around in a CI server's UI. That means pipeline changes go through code review, are versioned with the app, can be branched and tested, and are reproducible if you need to spin up the project elsewhere. It also means the pipeline isn't tribal knowledge locked in one person's head or a UI only they know how to navigate.

**Q: How would you assess how mature a team's CI/CD practice is?**

> I'd look at a few axes: is deployment fully automated end-to-end, or does someone SSH in or click a button at some stage? How often do they actually deploy - daily, weekly, monthly? Is the pipeline itself version-controlled and testable, or a hand-configured job in a UI? Do they have automated rollback, or is rollback "call someone at 2am"? And are they measuring anything - deployment frequency, lead time, change failure rate? A team that deploys manually once a month with no metrics is at a very different maturity level than one deploying 50 times a day with automated canary analysis and DORA dashboards, even if both technically "have a CI/CD pipeline."
