[← 09 - Security](09-security-in-cicd.md) | [Index](README.md) | Next: [11 - Database Migrations →](11-database-migrations.md)

# 10 - Observability & Post-Deploy Verification

## Concept overview

### Why this belongs in a CI/CD conversation

A deploy that isn't verified is a guess. The pipeline's job doesn't end at "kubectl apply succeeded" - it ends at "and we confirmed the new version is actually healthy under real conditions," ideally automatically. This section is the connective tissue between deployment strategy ([07](07-deployment-strategies.md)) and incident response ([13](13-incident-response-and-rollback.md)): observability is what makes canary analysis, automated rollback, and fast incident detection possible at all.

### Health checks: readiness vs liveness

- **Liveness probe** - "is this process alive/not deadlocked?" Failing it gets the container restarted. Should only fail for genuinely unrecoverable-by-restart states; too aggressive a liveness probe causes restart storms.
- **Readiness probe** - "is this instance ready to receive traffic right now?" Failing it removes the pod from the Service's load-balancing pool *without* restarting it - correct for "I'm alive but temporarily can't serve" (e.g., still warming a cache, a downstream dependency is briefly unavailable). Conflating these two is a classic mistake: using a liveness probe for something that's actually a readiness concern causes unnecessary restarts instead of just a graceful, temporary traffic pause.
- Both matter directly to rolling updates: Kubernetes uses readiness to decide when a newly rolled-out pod is safe to receive traffic and when an old pod can be safely terminated.

### The three pillars, in a delivery context

- **Metrics** - RED (Rate, Errors, Duration) or the four golden signals (latency, traffic, errors, saturation) per service, tagged by version/deploy so you can compare the new version's metrics against the baseline during a canary or immediately after a rollout.
- **Logs** - structured (JSON) logging with a request/trace ID and the deployed version embedded, so a spike in error logs can be correlated to "did this start exactly when version X rolled out."
- **Traces** - distributed tracing (OpenTelemetry) across service calls, essential in a microservices context to find *which* downstream service in a call chain is actually responsible for a latency/error regression after a deploy, rather than just seeing the symptom at the edge.

### SLOs and error budgets

A **Service Level Objective** (e.g., "99.9% of requests succeed in under 300ms over a rolling 28 days") converts "is the service healthy" from a gut feeling into a number that can gate decisions: canary promotion can be tied directly to "does the canary's SLO-relevant metrics look at least as good as baseline," and an exhausted **error budget** (the allowed 0.1% of failure) is a legitimate, pre-agreed reason to freeze further risky deploys until the budget recovers - this turns "should we deploy today" from a political question into a data-driven one.

### Smoke tests and synthetic checks post-deploy

Immediately after any deploy (including to prod), run a small, fast synthetic check hitting the most critical 1-2 flows (e.g., "can I fetch a health endpoint," "can I complete a login") before considering the deploy successful - this is the automated equivalent of "did anyone actually check it worked" and is what should gate whether a rollout proceeds to the next stage/percentage or auto-rolls-back.

### Alerting tied to deploys

Alerts should be deploy-aware: a spike in error rate is far more actionable and faster to root-cause if the alert or dashboard explicitly annotates "a deploy of version X happened 4 minutes ago" - correlating cause and effect automatically instead of relying on someone manually checking "did we deploy recently?" during an incident.

## Likely Interview Questions + Model Answers

**Q: What's the difference between a liveness probe and a readiness probe, and why does mixing them up cause problems?**

> Liveness answers "should this process be restarted because it's stuck," and readiness answers "should this instance receive traffic right now." If you use a liveness probe to represent something that's actually a readiness concern - say, a temporary downstream dependency outage - the orchestrator restarts a perfectly healthy process that didn't need restarting at all, and you can get a restart storm across every replica simultaneously, right when you can least afford it. The correct behavior for "I'm fine but can't serve traffic momentarily" is to fail readiness only - get pulled out of the load-balancing pool, keep the process running, and rejoin automatically once the dependency recovers.

**Q: How does observability connect to your deployment strategy?**

> It's what makes progressive delivery actually work rather than just look like it works. A canary rollout is meaningless without per-version metrics to compare the canary against the baseline - you need error rate, latency, and saturation tagged by which version served each request, ideally fed into an automated analysis step that can promote or abort the rollout without a human staring at a dashboard. Post-deploy, I want logs and traces tagged with the deployed version too, so if something regresses, I can immediately correlate it to a specific deploy rather than spending the first twenty minutes of an incident just figuring out whether a recent change is even a suspect.

**Q: What's an SLO and how would you use it to decide whether it's safe to deploy?**

> An SLO is a target like "99.9% of requests succeed within 300ms over a rolling window," and the gap between that and 100% is the error budget - the amount of "badness" you're allowed before you're out of compliance. I'd use it as an objective gate rather than a gut check: if the error budget for a service is nearly exhausted, that's a legitimate, pre-agreed reason to pause further risky deploys to that service until it recovers, and it turns "can we ship today" into a number everyone already agreed on, rather than a judgment call made under pressure in the moment. It's also exactly the signal I'd wire into automated canary analysis - compare the canary's real-time error rate and latency against the SLO, not just against "did it error at all."

**Q: You just deployed a new version and error rates spiked five minutes later. Walk me through how you'd use your observability stack to diagnose it.**

> First, I'd confirm the correlation isn't a coincidence - dashboards annotated with deploy events make this immediate, otherwise I'd check the deploy timeline against the metric timeline manually. Then I'd look at whether the spike is isolated to the new version specifically - if metrics are tagged by version, I can see directly whether it's the new pods or all pods, which immediately tells me whether this is a code regression versus something environmental like a downstream dependency outage that would affect any version. From there I'd pull traces for a sample of the failing requests to see where in the call chain the error or latency is actually introduced, and structured logs filtered to that version and time window for the specific error detail. If the new version is clearly the cause and the automated rollback hasn't already triggered, that's the point where I'd manually trigger a rollback rather than continuing to debug live in production.
