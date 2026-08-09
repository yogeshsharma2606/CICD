[← 04 - Go-Specific Tooling](04-golang-specific-cicd.md) | [Index](README.md) | Next: [06 - Artifacts & Containers →](06-artifacts-and-containers.md)

# 05 - Testing Strategy in the Pipeline

## Concept overview

### The testing pyramid, mapped to CI stages

```mermaid
flowchart TB
    E2E["E2E / manual exploratory - few, slow, run late (staging)"]
    Contract["Contract tests - moderate count, run on PR + pre-deploy"]
    Integration["Integration tests - real DB/deps via testcontainers, run on PR"]
    Unit["Unit tests - many, fast, run on every save/PR"]
    Unit --> Integration --> Contract --> E2E
```

The pyramid shape is a statement about *cost vs confidence*: unit tests are cheap and fast so you write many of them; end-to-end tests give the most confidence about real user-facing behavior but are slow, flaky-prone, and expensive to maintain, so you write few. A common interview red flag is a team that inverted this (an "ice cream cone" - mostly manual/E2E tests, few unit tests) - being able to diagnose that anti-pattern is a strong signal.

### Test types in a Go service, concretely

- **Unit tests** - test a single function/type in isolation, dependencies mocked via interfaces. Go's idiom: define small interfaces at the consumer, generate mocks (`mockgen`, `moq`) or hand-write them, use table-driven tests (`for _, tc := range cases { t.Run(tc.name, ...) }`) to cover many input/output combinations concisely.
- **Integration tests** - test against a real dependency (Postgres, Kafka, Redis) spun up via **testcontainers-go**, so you're validating actual SQL/driver behavior instead of a mock's assumptions about it. Slower than unit tests, so typically run in a separate CI job/stage, still on every PR but allowed to take longer.
- **Contract tests** - verify that a service's API matches what its consumers expect, without either side needing the other running. Tools like Pact let a consumer publish expectations that the provider's CI then verifies against. Essential once you have multiple teams/services depending on each other's APIs - it moves "did I break my consumer" detection from *the consumer's runtime* to *my own CI pipeline*.
- **End-to-end (E2E) tests** - exercise a real deployed environment through its actual API/UI, spanning multiple services. High confidence, high cost - slow, environment-dependent, and the most prone to flakiness. Usually run against staging after deploy, not on every PR.
- **Smoke tests** - a tiny subset of E2E-style checks ("can I hit `/healthz`, can I complete the most critical one or two flows") run immediately after every deploy to any environment, including prod, as the first line of automated verification.

### Mocking and Go interfaces

Go's implicit interface satisfaction makes dependency injection for testability cheap: a `type UserStore interface { GetUser(ctx, id) (User, error) }` lets production code depend on the interface while tests inject an in-memory fake or a generated mock, with no framework magic required. This is worth mentioning because it's a genuine Go-specific testability advantage over languages needing heavier DI frameworks.

### Coverage gates

`go test -coverprofile` + `go tool cover -func` gives a percentage; CI can enforce a minimum (e.g., "fail the build if total coverage drops below 75%" or, better, "fail if *this PR's diff* introduces uncovered lines," via tools like `diff-cover`). Caution as an interview talking point: coverage percentage is a lagging, gameable proxy for test quality, not a goal in itself - 100% coverage with weak assertions is worse than 80% coverage of the paths that actually matter (error handling, edge cases, concurrency). Good candidates say this explicitly rather than treating coverage % as the be-all metric.

### Flaky test management

A test that intermittently fails for reasons unrelated to the code under test (timing assumptions, shared state, external network calls, test-order dependence) is worse than no test at all, because it trains engineers to re-run CI and ignore red builds - "flaky test blindness" - which erodes trust in the whole pipeline and eventually hides real failures. Handling it: quarantine (mark and exclude, but track and fix, don't just delete), track flake rate per test in CI dashboards, treat a spike in flakiness as an incident-worthy signal, and root-cause common culprits (shared test DB state, `time.Sleep`-based synchronization instead of proper wait/poll, real network calls that should be faked).

### Shift-left testing

Move testing activities as early as possible in the lifecycle: static analysis and unit tests on every keystroke/PR rather than a QA pass after "feature complete"; security scanning at commit time rather than a pre-release audit; contract tests at PR time rather than discovering breakage in a shared staging environment. The principle: the cost of finding and fixing a bug grows the further right it's found (dev machine < PR < staging < prod incident), so push detection as far left as the mechanism allows.

## Likely Interview Questions + Model Answers

**Q: How do you decide what to unit test vs integration test vs E2E test?**

> I use the pyramid as a cost/confidence trade-off, not a rule to follow blindly. Pure logic - validation, business rules, error handling - gets unit tested with dependencies mocked behind interfaces, because that's fast and cheap and I want dozens of edge cases covered. Anything where the actual behavior of a dependency matters - a tricky SQL query, how a Kafka consumer handles a malformed message - gets an integration test against a real instance via testcontainers, because a mock would just encode my own assumptions about that dependency's behavior, which is exactly what I'm trying to verify. E2E tests are reserved for the handful of critical user journeys that span multiple services, because they're slow and comparatively fragile - I want just enough of them to catch "the whole system is broken" without making the pipeline slow or flaky.

**Q: What do you do about flaky tests in CI?**

> I treat flakiness as a first-class bug, not noise to re-run past. A flaky test trains the team to hit "re-run" and stop reading CI output, and once that habit sets in, real failures start getting re-run and ignored too - the whole safety net degrades. Practically: I quarantine the specific flaky test (mark it, exclude it from blocking merge, but keep it running and tracked, not delete it), root-cause it - usually it's shared mutable test state, a `time.Sleep` standing in for a real synchronization primitive, or a test silently depending on execution order - and fix or rewrite it. I also like to track flake rate per test over time so a sudden spike is visible as a signal rather than discovered anecdotally.

**Q: Do you enforce a code coverage threshold? What are the risks of doing that?**

> I do use a coverage gate, but on the diff rather than the whole codebase - failing a PR that introduces uncovered new logic, rather than requiring some arbitrary global percentage. The risk with a blunt global threshold is that it's gameable: you can hit 90% coverage with tests that call every function but assert nothing meaningful, which gives false confidence and can perversely encourage low-value tests written just to move the number. So I use coverage as a floor to catch obviously-untested new code, and rely on code review and testing critical paths (error handling, concurrency, edge cases) for the actual quality signal - not the percentage itself.

**Q: How does contract testing fit into a CI/CD pipeline with multiple Go microservices?**

> Once you have several services calling each other's APIs, the risk isn't just "did my service's own tests pass" - it's "did I just break a consumer I don't own and won't find out until their pipeline or, worse, production breaks." Contract testing closes that gap: the consumer team publishes their expectations (a Pact contract, for example) against the provider's API, and the provider's CI pipeline verifies those expectations on every change before it can merge or deploy. That moves the "did I break a consumer" check from runtime discovery to a fast, automated check inside my own pipeline, without needing to spin up the consumer's entire service to test against.
