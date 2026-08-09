[← 10 - Observability](10-observability-and-verification.md) | [Index](README.md) | Next: [12 - Release Management →](12-release-management-process.md)

# 11 - Database Migrations in CD

## Concept overview

### Why this is the trickiest part of continuous deployment

Application code can be rolled back instantly by redeploying a previous image. A database schema change generally cannot be "rolled back" the same way once it's applied and real traffic has written data under the new schema - dropping a column or reverting a migration can lose data. This asymmetry is exactly why database changes need their own discipline, separate from application deploy strategy, and it's a favorite senior-level question because it reveals whether someone has actually operated a stateful system in production versus only ever shipped stateless code.

### The expand-contract pattern (a.k.a. parallel change)

The core technique for making a breaking-looking schema change safely under continuous deployment, done in independent, separately-deployable steps:

1. **Expand** - add the new column/table/index *without* removing or renaming anything old. Old code keeps working unmodified.
2. **Migrate the code (dual-write/dual-read)** - deploy application code that writes to *both* old and new structures (or reads from new with fallback to old), rolled out via the normal rolling/canary process. Because both schema shapes exist simultaneously, this deploy can be rolled back with zero data-loss risk if something's wrong - the old schema is still intact.
3. **Backfill** - migrate/copy existing data from the old shape into the new shape, typically as a separate batch job, not inline in the app deploy.
4. **Cut over** - deploy application code that reads/writes only the new structure.
5. **Contract** - only once you're confident (days/weeks later, after confirming nothing still depends on the old shape) drop the old column/table. This step is often deliberately delayed and treated as its own low-risk, easily-postponed cleanup task.

This turns one risky "big bang" migration into several small, independently reversible deploys - directly applying the "small batch size reduces risk" principle from [01](01-cicd-fundamentals.md) to the one place naive CI/CD advice usually glosses over.

### Backward/forward compatibility during rollout

Because a rolling/canary deploy means **old and new application code run concurrently against the same database** for some window of time, every migration must be compatible with both: the new schema must not break the old code still running (backward compatible), and, since you might need to roll the app back after the migration already applied, the old code must still function against the new schema too (forward compatible from the migration's perspective). Purely additive changes (new nullable column, new table) are naturally both; renames, type changes, and `NOT NULL` additions are not, and need the expand-contract treatment.

### Migration tooling for Go

- **`golang-migrate`** and **`goose`** - the two most common Go migration tools; both support versioned, ordered SQL (or Go-function) migrations with up/down, tracked in a migrations table in the DB itself.
- Migrations should run as an explicit, separate pipeline step (often a Kubernetes Job or an init container) *before* the new application version starts receiving traffic - never triggered ad hoc by the application binary itself on every boot, which risks concurrent migration attempts from multiple replicas starting simultaneously during a rolling deploy.
- Migrations should be idempotent/safely re-runnable and each migration tracked so a partial failure mid-migration is recoverable rather than leaving the schema in an undocumented in-between state.

### Coordinating app and DB rollout order

General rule: **migrate before deploying code that depends on the new schema, and only after the previous app version no longer depends on the old schema being contracted.** Concretely for expand-contract: run the "expand" migration, then deploy app code; only run the "contract" migration after the app code no longer references the old shape at all *and* you're confident you won't need to roll back to older code.

## Likely Interview Questions + Model Answers

**Q: How do you safely change a database schema for a service that deploys continuously with zero downtime?**

> I use the expand-contract pattern rather than a single migration that renames or drops something in place. First I add the new column or table without touching anything old - that's purely additive, so it's automatically compatible with the currently-running code. Then I deploy application code that writes to both the old and new shape, or reads from the new one with a fallback - since the old schema is still fully intact at this point, that deploy is safely rollback-able with zero data loss if anything's wrong. Once that's stable, I backfill historical data into the new shape as a separate batch job, then deploy code that only uses the new shape, and only after that's been running safely for a while - days or weeks, not minutes - do I actually drop the old column. It's more steps than a single migration, but every individual step is small and independently reversible, which is the same small-batch-size principle that makes the rest of continuous deployment safe.

**Q: Why can't you just roll back a database migration the same way you roll back application code?**

> Application rollback just means "run the previous immutable artifact again" - nothing about that loses information. A schema rollback is fundamentally different once real traffic has written data under the new schema: reverting a migration that dropped a column doesn't bring the data in that column back, and reverting one that changed a column's type or constraints can conflict with rows already written under the new rules. So I treat "can I safely undo this" as a design question for the migration itself, upfront - which is exactly what expand-contract solves, by never actually removing anything until there's no live dependency on it and no realistic chance I'd need to roll back past that point.

**Q: During a rolling deployment, old and new versions of your service run at the same time. How does that affect how you write migrations?**

> It means every migration has to work correctly against both the old and new application code simultaneously, for whatever window the rollout takes - so a migration that the new code needs but the still-running old code can't tolerate will cause real request failures purely from that overlap, independent of any bug in the new code itself. Practically that rules out in-place renames or type changes as a single step; I need the new schema element to be additive and ignorable by old code, which is exactly the backward/forward compatibility requirement expand-contract is built around. It also means I run the migration as its own explicit pipeline step before the new version starts receiving traffic, rather than letting the application trigger it on startup, since a rolling deploy would otherwise have multiple replica startups racing to run the same migration concurrently.

**Q: Where in the CI/CD pipeline do database migrations run, and who/what runs them?**

> As a distinct step, typically a Kubernetes Job or an init container, that runs before the new application version is allowed to start receiving traffic - not embedded in the application's own boot sequence, because a rolling deploy would otherwise spin up several replicas that could all try to apply the same migration at once. I use a tool like `golang-migrate` or `goose` that tracks applied migrations in a table in the database itself, so it's idempotent - safe to run repeatedly - and if it fails partway through, the state is recoverable rather than leaving the schema in an ambiguous, undocumented condition.
