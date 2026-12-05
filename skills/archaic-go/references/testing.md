# Go test layout and execution

Use `archaic-testing` to decide why a check exists, what evidence it supplies and when to execute it. Implement that decision with Go's standard testing and explicit project entry points. Keep the routine edit-test loop independent of disposable platform or browser environments.

## Layout for new projects

Use these locations when the corresponding code exists; do not scaffold empty directories or relocate established tests merely for consistency.

| Location | Responsibility |
| --- | --- |
| Package-local `*_test.go` | Fast deterministic unit, persistence and lightweight integration regressions; ordinary Go test discovery. |
| Package-local `testdata/` | Synthetic fixtures and static input data. |
| `tests/<purpose>/<topic>/` | Separately selectable checks requiring a distinct environment or execution condition, e.g. `compatibility`, `integration`, `e2e` or `acceptance`. |
| `experiments/<topic>/` | Retained, explicitly invoked investigations and characterization probes, not routine regression. |
| `tests/scenarios/` | Browser scenario definitions, only for applicable UI projects; use `archaic-go-visualtest`. |

These are execution boundaries, not a mandatory classification of all tests. Keep routine tests near the code. A conditional test may also live near its package when access to private behavior warrants it; enforce its selection the same way. Use a separate Go module only when dependency or toolchain isolation actually requires it.

## Selection

- Keep `go test ./...` the ordinary development and CI default, along with formatting and vet. Do not silently include expensive platform or investigation-only execution in that command. Keep required release and security gates separately enforced where necessary.
- For conditional Go tests, prefer explicit build tags for different execution groups (e.g. `compatibility`, `integration`, `e2e`, `investigation`), or existing explicit suite/target selection. A separate directory alone does **not** prevent `go test ./...` from discovering Go tests. In a fully conditional package, apply the build constraint to all Go source files that must not compile or run by default.
- Example: put `//go:build investigation` followed by a blank line at the top of a retained probe's Go test source. Run only the relevant package with `go test -tags=investigation ./experiments/<topic>`. For a compatibility test using `//go:build compatibility`, select `go test -tags=compatibility ./tests/compatibility/<topic>`. Adapt these illustrative paths/tags to the actual project. Prefer targeted invocations to blanket all-tags execution. Avoid hidden skip-on-missing-service behavior in explicitly requested checks; report missing prerequisites as unmet validation.
- For real platform tests, use reproducible disposable environments with the project toolchain; use named Nix checks or apps if they provide genuinely useful execution entry points. Do not force Nix builds into ordinary Go development. Leave actual live acceptance to authorized operators and project-specific controls.
- Select compatibility checks against changed dependencies/configuration, integration or runtime checks for affected boundaries, and retained investigations when a decision requires re-evaluating a finding. Do not run every experiment for every dependency upgrade. A probe that also protects a required contract must execute when that contract's validation is required.

## Discoverability and verification

In `AGENTS.md`, identify the default checks and route to conditional validation; use `archaic-documentation` to link affected topics and findings to the actual executable targets, relevant triggers, scope and prerequisites. Record non-derivable evidence and validity conditions in the owning context or ADR, not a separate test registry.

After establishing or changing selection, verify the default suite (`go test ./...`, and `go test -list . ./...` when useful), the explicit target and required gates. Demonstrate that investigation-only cases are excluded by default and actually selected on request. Report conditional checks not executed, including unavailable environments. Do not infer success from a skipped test or a stale result.
