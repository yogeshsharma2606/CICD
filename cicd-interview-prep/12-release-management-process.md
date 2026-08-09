[← 11 - Database Migrations](11-database-migrations.md) | [Index](README.md) | Next: [13 - Incident Response & Rollback →](13-incident-response-and-rollback.md)

# 12 - Release Management & Process

## Concept overview

This is the "how does your team actually decide what ships and when" layer - process and coordination on top of the technical pipeline. Principal-level interviews probe this because at scale, the hard problems shift from "can we automate a deploy" to "how do a dozen teams ship independently without stepping on each other."

### Release trains vs continuous deployment

- **Release train**: releases happen on a fixed schedule (e.g., every two weeks) regardless of how many changes are ready; anything not merged by the cutoff waits for the next train. Predictable, easier to coordinate cross-team testing/communication/marketing, but batches changes together so a single bad change can delay or force reverting the whole train, and it reintroduces the large-batch-size risk that continuous deployment is designed to avoid.
- **Continuous deployment**: every change that passes the pipeline ships independently, as soon as it's ready. Minimizes batch size and risk per change, but requires strong automated gating (since there's no scheduled human checkpoint) and doesn't map cleanly onto processes that inherently need coordinated timing (a coordinated multi-service breaking API change, a regulated/audited release, marketing-coordinated feature launches).

Most orgs actually run a hybrid: continuous deployment for routine changes, with an explicit, separate, lower-frequency process (feature flags timed to a marketing date, an "audited release" tag) for the subset of changes that genuinely need coordination - rather than forcing every change through the slower path "just in case."

### Versioning and changelog automation

Conventional Commits (`feat:`, `fix:`, `BREAKING CHANGE:`) let tools like `semantic-release` or `goreleaser` compute the next semver bump and generate a changelog automatically from commit messages, removing "someone manually writes release notes" as a step that gets skipped under time pressure. For internally-deployed services (see [04](04-golang-specific-cicd.md)), the "changelog" is often just "the list of merged PRs since the last deploy," auto-posted to a team channel on every prod deploy, rather than a formal semver-driven changelog.

### Approval gates and change management

- **Automated gates** (preferred where possible): required CI checks, canary health-check thresholds, SLO/error-budget checks - fast, consistent, don't depend on someone being available to click approve.
- **Human approval gates**: reserved for changes where a human genuinely needs to apply judgment a machine can't - e.g., a schema contraction step, a change affecting billing/compliance, a deploy during a known high-traffic event. Overusing human gates for routine changes is a classic bottleneck and a common thing to critique when asked "how would you speed up this team's delivery."
- **Change management / CAB (Change Advisory Board) processes**: common in more traditional/regulated orgs - a scheduled review of upcoming changes before they can deploy to prod. Worth being able to discuss even if your own experience is with lighter-weight processes, since interviewers assessing "can this person operate in a regulated environment" may probe it; the CI/CD-aligned answer is that automated, continuous gates (tests, canary metrics, SLOs) can satisfy the *intent* of change management (verify a change is safe before it reaches users) with far less lead time than a scheduled human board, and mature orgs increasingly automate CAB-equivalent checks rather than replacing them with a weekly meeting.

### Coordinating multi-service releases

When a change spans multiple services (e.g., a new field a producer service adds and a consumer service needs), sequence deploys to avoid a window of incompatibility: deploy the producer first with the new field being optional/additive, then the consumer once it's confirmed present, mirroring the same backward/forward-compatibility discipline covered for schema changes in [11](11-database-migrations.md). Contract tests ([05](05-testing-strategy.md)) are the automated guardrail that catches violations of this sequencing before they reach production.

## Likely Interview Questions + Model Answers

**Q: Your org currently ships on a two-week release train. How would you make the case for moving toward continuous deployment?**

> I'd frame it around batch size and risk, not just "continuous deployment is more modern." A two-week train means every release bundles up to two weeks of changes together, so when something breaks, the list of suspects is large and a fix has to wait for the next train or trigger an emergency off-cycle release - which is usually a worse, less-practiced process than the normal one. Shipping continuously, in small increments, means each change is individually low-risk and easy to attribute if something goes wrong, and a bad change can be rolled back or flagged off in minutes rather than becoming "we're now blocked from shipping anything until we sort this out." That said, I wouldn't force every single change through a fully automated path on day one - I'd start by identifying the routine, low-risk categories of change and move those to continuous deployment first, and keep an explicit, separate path for the genuinely coordinated changes, rather than trying to eliminate the release train outright before the automated gates (tests, canary analysis, rollback) are trustworthy enough to replace the judgment the train currently provides.

**Q: When would you use a human approval gate instead of a fully automated one?**

> When the judgment required genuinely isn't something I can express as a metric threshold or a test assertion - a schema-contraction step where I want a person confirming nothing still depends on the old shape, a change to something like billing logic where the blast radius of being wrong is disproportionate, or a deploy that happens to land during a known high-traffic event where the acceptable risk tolerance is temporarily lower than usual. For everything else - routine code changes, additive schema changes, anything with good test coverage and canary metrics - I'd rather have an automated gate, because it's faster, more consistent, and doesn't create a bottleneck around whoever the approver happens to be.

**Q: How do you coordinate a breaking change across two services that depend on each other?**

> I avoid deploying it as a single breaking change at all - the same backward/forward-compatibility discipline as a database migration applies here. I'd have the producer service add the new behavior in a purely additive way first - a new field alongside the old one, still populating both - and deploy that independently. Once that's confirmed live and stable, the consumer service can be updated to use the new field, ideally with a contract test in place beforehand that would have caught a violation of this sequencing automatically. Only once the consumer no longer depends on the old field would I go back and remove it from the producer. The point is the same as schema expand-contract: turn one risky coordinated change into several small, independently deployable and independently rollback-able steps.

**Q: How would you satisfy a compliance requirement for change review without reintroducing a slow, manual bottleneck?**

> I'd push to satisfy the *intent* of the requirement - verifying a change is safe before it reaches users, with an auditable record of that verification - through automated, continuous gates rather than a scheduled human review board. Required CI checks, canary health thresholds, and SLO checks all produce exactly that auditable evidence automatically, on every single change, with far shorter lead time than a weekly meeting. Where a human sign-off is a hard compliance requirement regardless, I'd try to make it as lightweight and fast as possible - review of a generated summary/diff rather than a full meeting - and reserve it for the narrow category of changes that actually need it, rather than applying it uniformly to every deploy.
