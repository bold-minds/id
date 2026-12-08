# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.2] — 2026-12-08

### Fixed
- `AnalyzeIDs` returned the wrong `FirstTime`, `LastTime` and `LastID`,
  and could return a negative `TimeSpan`, when the IDs were not already
  in time order. It sorted the IDs without their timestamps.

### Changed
- README rewritten to match the code: described as a thin convenience
  layer over oklog/ulid v1.3.1; the claim of per-generator entropy with
  no global mutex removed (all generators share one mutex); the API
  section shows `Provider` and the interfaces it embeds exactly as
  declared; `ToUUID` described as UUID-formatted output (no version
  bits); benchmarks re-measured with the CPU and Go version named; the
  "100% coverage" claim and a stray "# Test badge automation" line
  removed; the quick start compiles and shows its real output.
- Package doc comment added; interface and `ToUUID` doc comments say
  what they do.
- CI is the shared bold-minds workflow: lint (gofmt, go vet, go mod tidy,
  golangci-lint v2.15.0), tests on Linux, macOS and Windows with Go 1.24
  and stable Go, a coverage floor, govulncheck, and CodeQL. Removed
  `scripts/validate.sh` and `.vscode/`.

## [1.0.1] — 2026-12-08

### Changed
- Runnable examples moved from `examples/basic` and `examples/advanced`
  (`package main`) to `Example` functions in `examples/example_test.go`,
  which `go test` runs and pkg.go.dev shows.
- Coverage badge from a gist instead of badge files committed to the
  repository; workflows, Dependabot, security policy and contributing
  guide brought in line with the other bold-minds repositories.
- Dependencies: testify v1.12.0; GitHub Actions updated.

### Removed
- `.golangci.reference.v2.yml` (a 4,464-line copy of the upstream
  reference configuration).

## [1.0.0] — 2025-08-09

### Added
- ULID generation (default, crypto/rand and custom entropy), batch and
  time-range generation, validation and normalization, timestamp
  helpers, comparison and sorting, byte and UUID-formatted conversion,
  and statistics over a set of IDs.
- Interfaces `Generator`, `Batcher`, `Validator`, `Timestamper`,
  `Comparator`, `Converter` and the composite `Provider`.
- Multi-platform CI.
