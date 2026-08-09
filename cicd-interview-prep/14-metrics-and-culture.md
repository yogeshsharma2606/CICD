[← 13 - Incident Response](13-incident-response-and-rollback.md) | [Index](README.md) | Next: [15 - System Design Mock Question →](15-system-design-mock-question.md)

# 14 - Metrics & Engineering Culture (DORA)

## Concept overview

### The four DORA metrics

From Google's DORA (DevOps Research and Assessment) research program, correlated across years of industry data with both organizational performance *and* team well-being (it's not a trade-off between speed and stability - the research's central finding is that elite performers are better at both simultaneously):

| Metric | What it measures | Elite performer benchmark (directional) |
|---|---|---|
| **Deployment frequency** | How often code is deployed to production | Multiple times per day |
| **Lead time for changes** | Time from commit to running in production | Under an hour |
| **Change failure rate** | % of deploys causing a failure requiring remediation (rollback, hotfix, patch) | 0-15% |
| **Mean time to recovery (MTTR)** | Time from an incident starting to service being restored | Under an hour |

A fifth metric, **reliability** (are you meeting your own SLOs), was added in later DORA research to make explicit that throughput metrics alone don't capture whether the system is actually reliable for users.

### Why elite performers are better at both speed AND stability - the core insight

The naive assumption is that deploying faster/more often trades off against stability - "move fast and break things." DORA's finding is the opposite: the practices that increase deployment frequency (small batches, strong automated testing, trunk-based development, fast rollback) are *the same practices* that reduce change failure rate and MTTR. Small batches are individually lower-risk and easier to root-cause; strong automated testing that enables frequent deploys is inherently also what prevents bad deploys; fast, practiced rollback mechanisms that support frequent deploys are exactly what shortens MTTR when something does go wrong. Being able to explain *why* this correlation exists, not just cite the metrics, is what separates a senior answer from a "I read a blog post" answer.

### Using these metrics without gaming them

- Metrics should diagnose systemic issues, not evaluate individual engineers - "team lead time went up" points at a process bottleneck (slow CI, review latency, too many approval gates) to investigate, not at a specific person to pressure.
- Watch for metric gaming: optimizing deployment frequency by splitting one meaningful change into many trivial no-op deploys, or minimizing change failure rate by defining "failure" so narrowly that real user-facing issues don't count. Pair throughput metrics with the reliability/SLO metric so gaming one dimension shows up as a cost on the other.
- Use trends over absolute numbers early on - a team going from monthly to weekly deploys is a big, real improvement even if it's nowhere near "elite" yet.

### Measuring pipeline health itself (a level below DORA)

CI duration (p50/p95, is it trending up as the codebase grows), CI flakiness rate ([05](05-testing-strategy.md)), pipeline success rate (what fraction of pipeline runs are red, and for what reason - real failures vs infra flakiness), and time-to-first-feedback on a PR - these are the leading indicators that predict DORA's lagging indicators; if CI takes 40 minutes and is 10% flaky, deployment frequency and lead time are structurally capped no matter how good the deployment strategy is.

### "You build it, you run it" ownership culture

The team that writes a service also deploys it and carries its pager - as opposed to a separate ops/release team deploying on behalf of developers. Rationale: it collapses the feedback loop between "I wrote this code" and "I feel the consequences of it in production," which is a strong forcing function for writing more operable, better-tested, better-observed code, and it removes the handoff/queue between dev and ops that's a classic source of delay and miscommunication (the "throw it over the wall" problem). This is the cultural underpinning that makes an engineer, not just a platform, responsible for CI/CD quality - relevant to bring up when asked about your role vs a dedicated DevOps/platform team's role.

### Driving CI/CD adoption/improvement across a team or org (principal-scope)

At senior/staff+ level, the interesting question often isn't "do you know what a canary deploy is" but "how did you get a team or org to actually adopt one." A credible answer usually involves: picking a low-risk, visible pilot (one service, not a big-bang org rewrite of the pipeline), measuring before/after with the metrics above to make the improvement's value legible to non-engineers/leadership, building it as a reusable template/paved road so other teams can adopt it with low marginal effort rather than each re-deriving it, and treating pushback (usually fear of unfamiliar risk, or "we don't have time to change this right now") as a signal to address directly - e.g., pairing the new deployment strategy with visibly better rollback/observability so the *fear* driving the resistance is actually addressed, not just overruled.

## Likely Interview Questions + Model Answers

**Q: What are the DORA metrics and why do they matter?**

> Deployment frequency, lead time for changes, change failure rate, and mean time to recovery - four metrics that, across a large body of research, correlate with both organizational performance and team well-being. The interesting part isn't the metrics themselves, it's the finding that they aren't in tension with each other: teams that deploy more frequently also tend to have lower change failure rates and faster recovery, because the practices that enable frequent deployment - small batches, strong automated testing, fast rollback - are the same practices that make each individual deploy safer and any failure faster to fix. So "move fast" and "be stable" aren't actually competing goals once you have the right pipeline practices in place; the data suggests they're the same goal.

**Q: If you wanted to improve your team's deployment frequency, what would you actually look at first?**

> I'd look one level below deployment frequency itself, at the pipeline health metrics that structurally cap it - CI duration and flakiness rate specifically. If CI takes forty minutes and fails 10% of the time for reasons unrelated to the actual code change, nobody's going to want to deploy multiple times a day even if nothing else is stopping them; the pipeline itself is the bottleneck. So I'd start there - speeding up CI, killing flaky tests - before touching anything about the deployment strategy itself, because a faster deployment mechanism on top of a slow, unreliable CI pipeline doesn't actually move the metric that matters.

**Q: How would you use these metrics without turning them into something the team games or resents?**

> I'd be explicit that they're diagnostic for the system, not a scorecard for individuals - if lead time creeps up, that's a signal to look at where time is actually going, whether that's slow CI, review latency, or too many approval gates, not a cue to lean on whoever's PRs happen to be in that data. I'd also always look at change failure rate and reliability alongside deployment frequency, specifically because optimizing frequency alone is easy to game - splitting one real change into ten trivial deploys - and pairing it with a failure-rate metric makes that kind of gaming visible rather than rewarded.

**Q: Tell me about a time you drove a CI/CD improvement across more than just your own team.**

> [Adapt this to a real project, but the shape of a strong answer:] I picked one service as a pilot rather than trying to change the whole org's pipeline at once, specifically choosing one with decent existing test coverage so the risk of the pilot itself was low. I measured lead time and change failure rate before and after, so the improvement was a concrete number I could show, not just "this feels better." Once it worked, I packaged the pipeline config as a reusable template other teams could adopt with minimal changes, rather than asking each team to re-derive it, and treated the teams that were reluctant to adopt it as having a legitimate underlying concern - usually fear of losing control over their deploy timing or rollback confidence - which I addressed directly, often by making sure the rollback and observability story was visibly solid before asking them to give up their manual gate.
