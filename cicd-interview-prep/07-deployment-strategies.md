[← 06 - Artifacts & Containers](06-artifacts-and-containers.md) | [Index](README.md) | Next: [08 - Infra as Code & Config →](08-infra-as-code-and-config.md)

# 07 - Deployment Strategies

## Concept overview

### The core strategies compared

| Strategy | How it works | Rollback speed | Risk exposure | Cost |
|---|---|---|---|---|
| **Recreate** | Kill all old instances, start all new ones | Slow (redeploy old) | 100% of traffic hits new version at once; downtime during switch | Lowest infra cost |
| **Rolling update** | Replace instances gradually (e.g., Kubernetes default `RollingUpdate`), old and new versions coexist briefly | Moderate (roll back gradually) | Partial - some requests hit new version before full rollout, but no big-bang cutover | Low extra cost |
| **Blue-green** | Full second environment ("green") deployed alongside the live one ("blue"); traffic cut over all at once (load balancer/DNS switch) | Very fast (switch back to blue) | Binary - either 0% or 100% of traffic on new version | 2x infra during cutover |
| **Canary** | New version gets a small % of real traffic (e.g., 5%), gradually increased while monitoring error rate/latency | Fast (drop canary traffic to 0%) | Very low - bad version only affects a small traffic slice, and only briefly | Moderate (need traffic-splitting infra) |
| **Shadow / dark launch** | New version receives a *copy* of real traffic but its responses are discarded, not returned to users - used purely to compare behavior/performance | None needed (never serves real users) | Zero user-facing risk | Higher (double processing) |

### Canary in more depth (the one most likely to get follow-up questions)

Canary analysis needs: traffic-splitting capability (service mesh like Istio/Linkerd, an ingress controller supporting weighted routing, or a load balancer feature), a small set of key metrics to watch (error rate, p99 latency, saturation), and either automated analysis (tools like Flagger, Argo Rollouts compare canary vs baseline metrics and auto-promote or auto-abort) or a human watching a dashboard for a soak period before increasing the percentage. The key benefit over blue-green: blast radius is proportional to traffic percentage, so a bad deploy affects a small, bounded slice of real users for a short, bounded time, rather than either 0% or 100%.

### GitOps vs push-based CD

- **Push-based CD**: the CI pipeline itself runs `kubectl apply`/`helm upgrade` against the cluster, using credentials the pipeline holds.
- **GitOps** (ArgoCD, Flux): a Git repo holds the *desired state* of the cluster (manifests/Helm values), and an agent running *inside* the cluster continuously reconciles actual state to match the repo - CI's job stops at "update the manifest repo," it never touches the cluster directly.

GitOps advantages: the cluster credential never leaves the cluster (no CI job holds a kubeconfig with prod access - meaningfully reduces the blast radius of a compromised CI pipeline, see [09](09-security-in-cicd.md)); git history *is* deployment history/audit log for free; drift is auto-corrected (someone's manual `kubectl edit` gets reverted); and a full environment can be reconstructed by pointing a fresh agent at the repo. Trade-off: added latency between "merge" and "actually deployed" (reconciliation loop interval), and another moving part (the GitOps controller itself) to operate.

### Progressive delivery = canary/blue-green + automated analysis + feature flags, unified

The umbrella term for combining traffic-shifting deployment strategies with automated, metric-driven promotion/abort decisions and often feature-flag-level control, so that "deploying code" and "releasing a feature to users" are two independently controllable dimensions.

### Automated rollback triggers

A deploy should be watched by automation, not just a human clicking away from a dashboard: error-rate/latency SLO breach on the new version, failed readiness/liveness probes, or a failed post-deploy smoke test should automatically halt the rollout and revert traffic to the previous version - see [13](13-incident-response-and-rollback.md) for rollback mechanics in detail.

## Likely Interview Questions + Model Answers

**Q: Compare canary and blue-green deployments - when would you choose one over the other?**

> Blue-green gives you a fast, clean rollback and zero version-skew during the switch, but the switch itself is binary - the instant you cut over, 100% of traffic hits the new version, so if there's a bug that only shows up under real production load, you find out at full blast radius. Canary trades a bit of that simplicity for much better risk containment: you expose the new version to a small percentage of real traffic first, watch error rate and latency, and only ramp up if it looks healthy - so a bad deploy affects a bounded slice of users for a bounded time instead of everyone at once. I'd default to canary for anything with meaningful production traffic and good observability to actually watch during the ramp; blue-green is a good fit when the infra cost of a canary traffic-splitting setup isn't justified, or for changes where partial rollout doesn't make sense at all - like a backward-incompatible database migration cutover.

**Q: What is GitOps and how is it different from a CI pipeline just running `kubectl apply`?**

> With a plain push-based pipeline, the CI job itself holds credentials to the cluster and directly applies manifests - so the cluster's actual state is only as trustworthy as whatever that CI job did, and if someone manually patches something in between deploys, there's no automatic correction. GitOps flips the direction: a Git repo declares the desired state, and an agent running inside the cluster - ArgoCD or Flux - continuously reconciles the live state to match it. CI's job stops at merging a manifest change; it never touches the cluster directly, which means no CI job anywhere holds a credential that can mutate production, and any manual drift gets auto-reverted on the next reconciliation loop. It also gives you deployment history for free, since it's just git history on the manifest repo.

**Q: How would you design automated rollback for a canary deployment?**

> I'd define a small set of guardrail metrics up front - error rate and p99 latency relative to the baseline (non-canary) version, and pod-level signals like readiness probe failures or crash-loop counts. During the rollout, a tool like Argo Rollouts or Flagger continuously compares the canary's metrics against those thresholds at each traffic-percentage step, and if a threshold is breached, it automatically stops the ramp and shifts traffic back to the stable version - no human needs to be watching a dashboard in real time for the rollback itself to happen, though I'd still want an alert fired so someone investigates why it triggered. The key design point is that rollback has to be at least as automated as the rollout, or you've just added risk-monitoring machinery without actually reducing time-to-recovery.

**Q: Give an example of when a rolling update isn't safe enough on its own, and what you'd add.**

> A rolling update is fine for most stateless changes, but it means old and new versions of the service run side by side for the duration of the rollout - so if the change includes something like an API response schema change or a new required field that old and new code disagree on, you can get real request failures purely from that version skew, independent of whether the new code itself has a bug. In that case I'd add a compatibility requirement - the change has to be backward *and* forward compatible for at least one deploy cycle - and pair the rolling update with canary-style monitoring so a skew-related failure is caught and rolled back automatically rather than silently causing intermittent errors until the rollout finishes.
