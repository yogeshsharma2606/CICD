[← 12 - Release Management](12-release-management-process.md) | [Index](README.md) | Next: [14 - Metrics & Culture →](14-metrics-and-culture.md)

# 13 - Incident Response & Rollback

## Concept overview

### Rollback mechanisms, from fastest/safest to slowest/riskiest

1. **Feature flag kill switch** - instant, no deploy required, zero risk of introducing a *new* problem via the rollback action itself. Only available if the risky behavior was actually flagged - a strong argument for flagging anything non-trivial (see [02](02-source-control-and-branching.md)).
2. **Traffic shift back to previous version** (canary/blue-green) - fast, since the previous version's pods are often still running; just repoint traffic/weights. No redeploy needed if the old version wasn't scaled down yet.
3. **Redeploy the previous immutable artifact** - the general-purpose fallback: point the deployment at the previous known-good image SHA and let the normal rolling-update mechanism run in reverse. Requires the previous artifact to genuinely still be available (registry retention policy matters here - see [06](06-artifacts-and-containers.md)) and requires the previous version to still be schema-compatible with the current database state (see [11](11-database-migrations.md) - this is exactly why forward-compatibility during migrations matters).
4. **Revert commit + full pipeline re-run** - slowest, because it goes through CI/build/scan again; use only when the previous artifact truly isn't redeployable (e.g., the bug is in infrastructure/config that a plain image rollback wouldn't fix).

The general principle for an interview answer: **always prefer the fastest mechanism that's actually available for the specific failure**, and design systems (flags, immutable artifacts, compatible migrations) specifically to keep the fast options available as often as possible, rather than defaulting to "revert and redeploy" as the only tool.

### Blameless postmortems

The standard practice after any significant incident: a written retrospective focused on *what conditions allowed this to happen and how do we change them*, explicitly not on *who made the mistake*. Rationale: individuals rarely cause incidents through malice or unique incompetence - they trip on a gap (missing test, misleading dashboard, a runbook nobody updated, a review process that didn't catch it) that would eventually have caught someone else too. A blame-focused culture actively makes systems less reliable over time, because people hide near-misses and mistakes instead of surfacing them, and the same gap goes unfixed. A good postmortem: precise timeline, root cause(s) - usually plural, rarely a single root cause - contributing factors, what went well (was the alert fast? did rollback work?), and concrete, owned, tracked action items - not just "be more careful."

### MTTR (Mean Time To Recovery/Restore)

The average time from "an incident starts impacting users" to "it's resolved." CI/CD design directly drives this: fast, reliable rollback mechanisms, good observability to detect and diagnose quickly (see [10](10-observability-and-verification.md)), and small-batch deploys that narrow the suspect list when something breaks, are the biggest levers. MTTR is one of the four DORA metrics (detailed in [14](14-metrics-and-culture.md)) and is explicitly a *delivery pipeline* quality metric, not just an on-call/ops one - a big part of why CI/CD comes up at all in reliability-focused interview questions.

### On-call / paging basics

Alerts should be actionable (if an alert fires and there's nothing a human can/should do about it right now, it's either not an alert or the threshold is wrong) and, per [10](10-observability-and-verification.md), ideally deploy-aware so the on-call engineer's first hypothesis is informed rather than a blind guess. A good incident response flow: detect (ideally automated) -> mitigate (rollback/flag-off - restore service first) -> diagnose root cause (can happen after mitigation, doesn't need to block it) -> fix properly -> postmortem.

## Likely Interview Questions + Model Answers

**Q: A new deploy is causing errors in production. Walk me through what you'd actually do, in order.**

> First priority is mitigating user impact, not diagnosing root cause - those are separable and mitigation should never wait on a full explanation. So the very first thing is: is this behind a feature flag? If so, flip it off - that's instant and carries essentially no risk of making things worse. If it's not flagged but we're mid-canary or have the previous version still running, shift traffic back to it. If neither of those is available, redeploy the last known-good image tag - since artifacts are immutable and versioned, that's a known, tested rollback target, not something I'm improvising under pressure. Only once service is restored do I move to root-causing what actually went wrong, using deploy-tagged metrics, logs, and traces to narrow down what changed. Diagnosis and a proper fix happen calmly afterward, not while users are still affected.

**Q: What makes rollback fast or slow in a system you've worked on, and how would you improve it if it were too slow?**

> The biggest factor is whether the previous version is actually a redeploy away or whether "rollback" really means "revert a commit and wait for the full pipeline to run again." That comes down to design decisions made well before any incident: are artifacts immutable and kept around long enough in the registry, is risky new behavior behind a feature flag so I don't need a deploy at all, and - easy to overlook - is the previous version still schema-compatible with the current database state, since a rollback that hits a schema mismatch just creates a second incident. If I found rollback was slow in practice, I'd look at exactly which of those was missing - usually it's either "nothing was flagged so there's no instant kill switch" or "the previous artifact was already pruned by an overly aggressive registry retention policy" - and fix that specific gap rather than treating "rollback is slow" as one problem.

**Q: What's a blameless postmortem, and why does the "blameless" part actually matter operationally, not just culturally?**

> It's a postmortem focused on the conditions that allowed an incident to happen, rather than on who made the mistake. The operational reason it matters: if postmortems assign blame, people rationally start hiding near-misses and honest mistakes to avoid it, which means the organization loses visibility into the exact signals that would have let it catch and fix the underlying gap before it caused a bigger incident. Almost no incident has a single root cause anyway - it's usually a chain of a few things that each individually seemed fine (a test that didn't cover that case, a dashboard that didn't surface the right signal, a review that didn't catch it) - and blaming one person for tripping on that chain doesn't fix any of the actual gaps, so the same failure mode is still sitting there waiting for the next person.

**Q: How does the design of your CI/CD pipeline affect MTTR?**

> Almost every lever for MTTR is a pipeline design decision made ahead of time, not something you can improvise well during an actual incident. Small, frequent deploys narrow the suspect list dramatically - if you deploy fifty times a day, an incident starting right after a deploy points at a small, specific change; if you deploy monthly, it points at weeks of accumulated change. Fast, low-risk rollback mechanisms - flags, traffic-shift, immutable redeployable artifacts - directly determine how quickly you can restore service once you've identified the cause. And observability tagged by deploy version is what determines how quickly you can even confirm a deploy is the cause in the first place, rather than chasing a red herring. So when I'm asked to improve MTTR, I look at the pipeline and deployment design first, not just the on-call process.
