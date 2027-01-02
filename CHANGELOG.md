# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.8] - 2027-01-02

### Changed

- Go modules refreshed, with `licenses-exporter-core` v1.1.5.
- README: drop the outdated `v0.1.0` label from the field mapping note, document `--web.listen-address`, and correct
  what `make tools` installs and what `make ci` runs.

## [0.3.7] - 2026-12-25

### Security

- Move Go toolchain to 1.27.2 to fix the standard-library vulnerabilities GO-2026-6603, GO-2026-6605, GO-2026-6607, GO-2026-6608, GO-2026-6610, GO-2026-6611, GO-2026-6613 and GO-2026-6617 (`net/http`, `net/http/internal/http2`, `crypto/tls`, `mime/multipart`).
- Update dependencies with `go get -u ./...`, including `golang.org/x/net` v0.59.0 -> v0.60.0 and `licenses-exporter-core` v1.1.2 -> v1.1.3.
- Pin `golangci-lint` v2.13.2 -> v2.14.0, which can type-check against the Go 1.27.2 standard library.

## [0.3.4] - 2026-10-03

### Changed

- Go toolchain moved to 1.27.1.
- `golangci-lint` pin bumped v2.12.2 -> v2.13.2 and `goreleaser` v2.16.0 -> v2.18.0.
- Dependency refresh (`go get -u ./...`).

## [0.3.3] - 2026-09-13

### Security

- `google.golang.org/grpc` (transitive, via `licenses-exporter-core`) 1.83.0 -> 1.83.2,
  fixing **GHSA-vp52-pcj8-j9qc** and **GHSA-2v4p-qf9q-27wj** (HIGH).

### Changed

- `github.com/fjacquet/licenses-exporter-core` 1.1.1 -> 1.1.2, also carrying an `otel`
  1.45.0 -> 1.46.0 refresh and a `logrus` 1.10.0 -> 1.10.2 bump.
- Docker base image `golang` 1.26.6 -> 1.27.1.
- Dependabot auto-merge enabled for this repo, then hardened: the bot-actor guard now
  reads `github.event.pull_request.user.login` instead of the spoofable
  `github.actor`.

## [0.2.0] - 2026-08-01

### Breaking
- The published container image runs as uid **10001** (named user `licenses`),
  not `65532`. `Dockerfile.goreleaser` moves from `gcr.io/distroless/static:nonroot`
  to `alpine:latest`, matching the local `./Dockerfile` and the rest of the
  exporter family. Anyone pinning the container uid — a `securityContext.runAsUser`,
  ownership on a mounted secret or log volume — must update it. See ADR-0002.

### Security
- Bump `licenses-exporter-core` to v1.1.1, carrying the upstream `grpc`
  v1.82.0 → v1.83.0 fix for **GO-2026-6061**, a reachable vulnerability.
  Documentation-only release vs v1.1.0; no code changes in this repo.

### Added
- **`/livez` and `/readyz`**, both always 200 and reading no state, via
  `licenses-exporter-core` v1.1.1. Point Kubernetes probes and container
  healthchecks at these, never at `/metrics`.
- **`HEALTHCHECK`** against `http://127.0.0.1:9107/livez` in both `Dockerfile` and
  `Dockerfile.goreleaser`, and a matching `healthcheck:` in `docker-compose.yml`
  and `docker-compose.ghcr.yml`. The ghcr healthcheck needs an image from this
  release or later — earlier published images are distroless and carry no `wget`.

### Changed
- **`/health` now always returns 200**, with `starting`/`ok` as the body rather
  than the status code. It previously returned 503 until the first collection
  cycle completed, which restarted healthy pods under a `livenessProbe` and
  reported containers unhealthy for the whole start-up window. Anything asserting
  a 503 from `/health` must be updated.
- **`/metrics` now accepts `name[]` query parameters** for metric filtering, via
  the `prometheus/client_golang` v1.23.2 → v1.24.1 bump pulled in by
  `licenses-exporter-core` v1.1.1. Requests with no `name[]` parameter are
  unaffected. Note for operators: `client_golang` 1.24 also always enforces
  UTF-8 metric-name validation rather than the legacy scheme; neither this repo
  nor `licenses-exporter-core` sets `model.NameValidationScheme`, so there is no
  observable behavior change here.

## [0.1.2] - 2026-07-10

### Security
- Bump Go toolchain to `go 1.26.5` to patch **GO-2026-5856** (`crypto/tls`), reported by
  `govulncheck` / `make ci`.

### Added
- First multi-arch (`linux/amd64`, `linux/arm64`) GHCR container image publishing via
  GoReleaser `dockers_v2` — `ghcr.io/fjacquet/veeam_licenses_exporter` (tags `{version}`,
  `{major}.{minor}`, and `latest` on non-prerelease), with per-image CycloneDX SBOM.

## [0.1.0] - 2026-07-03

### Added
- Initial release: a Veeam license exporter reading the Veeam Backup Enterprise Manager
  REST API (`:9398`, session auth → `GET /api/licensing`) via a hand-rolled resty client,
  built on `github.com/fjacquet/licenses-exporter-core`. Emits the shared `license_` schema
  (`vendor="veeam"`, `unit="instances"`). Default metrics port `9107`. Requires Enterprise
  Manager. See ADR-0001. Released as **v0.1.0**: the EM `/api/licensing` field mapping is
  isolated (`internal/veeam/model.go`) and pending verification against a live Enterprise
  Manager; the parser is tolerant (absent-not-zero) until then.
