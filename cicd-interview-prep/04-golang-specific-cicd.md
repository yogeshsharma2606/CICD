[← 03 - Pipeline Stages](03-pipeline-stages-and-design.md) | [Index](README.md) | Next: [05 - Testing Strategy →](05-testing-strategy.md)

# 04 - Go-Specific CI/CD Tooling

## Concept overview

This is where a Go-specialist candidate should visibly know more than a generalist. Go's toolchain is unusually well-suited to CI/CD: static binaries, fast compilation, built-in tooling, no runtime dependency hell.

### Core commands in the pipeline

| Command | Purpose | CI stage |
|---|---|---|
| `go build ./...` | Compile everything, catch build errors | build |
| `go vet ./...` | Catch suspicious constructs (printf format mismatches, unreachable code) | lint |
| `golangci-lint run` | Meta-linter running staticcheck, errcheck, gosimple, unused, revive, etc. in one fast pass | lint |
| `go test ./... -race -covermode=atomic -coverprofile=coverage.out` | Unit tests with the race detector and coverage | test |
| `go tool cover -func=coverage.out` | Print/enforce coverage percentage | test |
| `gosec ./...` | Static security scanner (SQL injection patterns, hardcoded creds, weak crypto) | security scan |
| `govulncheck ./...` | Checks dependencies (and even which vulnerable symbols are actually reachable) against the Go vulnerability database | security scan |
| `goreleaser release` | Builds cross-platform binaries, generates changelogs, creates GitHub releases, publishes Docker images - all from one config | release |

### Why the race detector matters specifically for services

Go services are concurrent by default (goroutines per request, channels, worker pools). `-race` instruments memory access and catches data races that unit tests without it will happily pass while corrupting state under real concurrent load. Running it in CI - not just locally - is what catches races introduced by a change before they reach production, where they manifest as rare, hard-to-reproduce corruption or panics. Trade-off: `-race` adds real CPU/memory overhead and roughly doubles test time, so it's worth it for CI but not always for a developer's quick local inner loop.

### Module & build caching in CI

- `go.sum` hash is the natural cache key for `$GOPATH/pkg/mod` (downloaded modules) and `$GOCACHE` (compiled package objects). Most hosted CI (GitHub Actions' `setup-go` with `cache: true`, GitLab's cache config) does this automatically if configured.
- For private modules (`GOPRIVATE`, `GONOSUMCHECK`), CI needs credentials to your module proxy or git host - typically via `GOPRIVATE=github.com/myorg/*` plus a `.netrc`/git credential helper injected from a CI secret, or a private module proxy (Athens, JFrog Artifactory) that CI is pre-authenticated against.
- A self-hosted Go module proxy in front of `proxy.golang.org` gives resilience against upstream outages and lets you vet/cache modules internally.

### Multi-stage Dockerfile producing a static binary

```dockerfile
# ---- build stage ----
FROM golang:1.22 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -ldflags="-s -w -X main.version=${VERSION}" -o /out/app ./cmd/app

# ---- runtime stage ----
FROM gcr.io/distroless/static-debian12
COPY --from=build /out/app /app
USER nonroot:nonroot
ENTRYPOINT ["/app"]
```

Key points to be able to explain:
- `CGO_ENABLED=0` + `GOOS`/`GOARCH` produce a statically linked binary with no libc dependency, which is what lets you run `FROM scratch` or `distroless` in the final stage - no shell, no package manager, minimal attack surface, tiny image (often single-digit MB vs hundreds of MB for a full OS base).
- `-ldflags="-s -w"` strips debug symbols to shrink the binary; `-X main.version=...` injects the build version/git SHA at compile time so `/app --version` or a `/healthz` endpoint can report exactly what's running - crucial for debugging "which build is actually deployed."
- Copying `go.mod`/`go.sum` and running `go mod download` *before* copying the rest of the source means Docker's layer cache is only invalidated when dependencies change, not on every source edit - this is the single biggest Docker build-speed win for Go.
- Multi-stage means the final image contains none of the Go toolchain, source code, or build cache - only the compiled binary.
- Running as a non-root `nonroot` user is a security best practice enforced at the image level.

### Cross-compilation

Because the Go toolchain cross-compiles trivially (`GOOS=linux GOARCH=arm64 go build`), the same CI job can produce artifacts for multiple platforms (e.g., publishing a CLI tool for `linux/amd64`, `linux/arm64`, `darwin/arm64`, `windows/amd64`) without needing separate build machines. `goreleaser` automates exactly this matrix plus packaging (tar.gz, deb, Homebrew formula) and changelog generation from conventional commits, and is the de facto standard for releasing Go CLIs/binaries.

### Reproducible builds

Given the same source and the same Go version, builds should be deterministic (Go has supported this well since 1.13+ with `-trimpath` to strip local filesystem paths from the binary). This matters for supply-chain verification - you can rebuild an artifact independently and confirm its hash matches what's running in prod.

## Likely Interview Questions + Model Answers

**Q: What Go-specific checks do you run in CI beyond just `go test`?**

> I run `go vet` and `golangci-lint` for static analysis - lint catches unused variables, ineffective error handling, style issues, and a lot of subtle bugs before they're even runtime issues. I run unit tests with `-race` because our services are concurrent by default, and races are exactly the kind of bug that passes a normal test run and then corrupts state under real production load. I also run `govulncheck` against our dependencies - it's smarter than a plain dependency-CVE scan because it checks whether the vulnerable code path is actually reachable from our code, which cuts a lot of noise compared to flagging every CVE in every transitive dependency regardless of whether we call the affected function.

**Q: Why do you use a multi-stage Dockerfile instead of just `FROM golang:1.22` for the runtime image?**

> The build stage needs the full Go toolchain, but the running service doesn't - it just needs the compiled binary. With `CGO_ENABLED=0` I get a statically linked binary with no libc dependency, so the final stage can be `scratch` or `distroless`: no shell, no package manager, no OS packages to patch or scan for CVEs, and the image is a few MB instead of several hundred. That's both a security win - drastically smaller attack surface, nothing an attacker could use to pivot even if they got code execution - and an operational win, since smaller images pull and start faster, which matters for fast rollouts and autoscaling.

**Q: How do you speed up Go build times in CI?**

> Two main levers. First, module and build caching: `GOPATH/pkg/mod` and `GOCACHE` keyed on the `go.sum` hash, so unchanged dependencies aren't re-downloaded or recompiled every run - most hosted CI providers support this natively for Go. Second, Docker layer caching structured so `go.mod`/`go.sum` are copied and `go mod download` runs before the rest of the source is copied in - that way editing application code doesn't invalidate the dependency-download layer, which is usually the slowest part of the build.

**Q: How would you version and release a Go CLI tool versus a Go backend service?**

> For a backend service deployed to Kubernetes, the "version" that matters operationally is the git SHA baked into the image tag and injected via `-ldflags -X main.version=...` - that's what I look at during an incident to know exactly what's running, and semver on the service itself is mostly cosmetic since nothing external depends on its "API version" the way a library's consumers would. For a CLI tool or a Go module meant to be imported by others, semver is load-bearing - consumers pin to it and expect the compatibility guarantees it implies - so I'd use `goreleaser` driven by conventional commits to automatically compute the next semver bump, cross-compile for the target platforms, generate a changelog, and cut a signed GitHub release.
