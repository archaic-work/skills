# Scenario-driven browser UI testing

Use this convention for browser-facing Archaic Go applications where screenshots help develop features and review pull requests. Do not impose browser tooling on API-only or CLI projects. A scenario defines reproducible behavior and state; a screenshot is evidence produced from that scenario, not its definition.

## Identity and definition

- Give each scenario a stable, descriptive ID with exactly three dot-separated lowercase ASCII segments: `<area>.<capability>.<case>`, e.g. `chat.reply.streaming`, `auth.login.required`, `chat.history.populated`. Within a segment, use letters, digits and internal hyphens. Describe observable behavior, not DOM selectors, implementation functions, issues, or branch names.
- Name an observable checkpoint with `#<checkpoint>` when one scenario has multiple meaningful states, e.g. `chat.reply.streaming#waiting` or `#partial`. Keep viewport, theme, browser and revision outside the scenario ID.
- Keep IDs stable through implementation or styling changes. Create or explicitly retire IDs when their behavioral meaning changes; do not silently reuse one for a different state.
- Store small, reviewable definitions in `tests/scenarios/<id>.json` (or the existing project's equivalent), one file per scenario. Prefer JSON; use the external Go module's `visualtest.Load` for validation when adopting the shared library. Definitions specify intent, fixture and selected checkpoints/variants; keep browser actions and assertions in test code rather than creating a JSON testing DSL.
- Require at least one automated browser test to reference every scenario ID. Validate IDs, duplicate definitions, fixture references and declared checkpoints before capture. Do not require a screenshot for every assertion or test case.

Example `tests/scenarios/chat.reply.streaming.json`:

```json
{
  "id": "chat.reply.streaming",
  "description": "An assistant response is in progress",
  "fixture": "streaming-reply",
  "checkpoints": ["waiting", "partial"],
  "viewports": ["desktop", "mobile"],
  "themes": ["light", "dark"]
}
```

Resolve viewport names to explicitly sized, project-owned configurations. A screenshot can be named `chat.reply.streaming--waiting--mobile--dark.png`. Store the full Git revision, actual viewport dimensions, browser version and scenario/fixture revision in a capture manifest rather than embedding them in the stable ID.

## Execution and authenticity

- Use `archaic-testing` to select browser checks based on protected properties and changed dependencies. Keep maintained visual regressions selectable by affected scenario and variant; keep investigation-only probes out of the default scenario inventory and execution. Follow the Go test layout and execution guidance in `archaic-go` when that companion skill is installed; otherwise use the project's explicit targets. Preserve required gates and broaden selection when the impact is unclear.

- Run UI code from the checked-out revision through a **real headless Chromium browser**. Prefer the optional `visualtest/rod` Go adapter for new Archaic Go projects and preserve Playwright when it is already serving the project well. Keep browser automation in development/CI only; do not add a frontend build or production JavaScript dependency just to take screenshots.
- Serve the actual HTML/CSS/JS assets over local HTTP. Use explicit, deterministic HTTP fixtures for remote services, including identity providers and model APIs; do not fabricate screenshots from HTML templates or add a production authentication bypass. Keep separate full-stack or live acceptance tests for integration boundaries that fixtures cannot establish.
- Test visible behavior and interactions before capture. Wait for an explicit ready state and fonts; use event/state-based waits instead of arbitrary sleeps. Make scenario setup independent and provide cleanup or fresh browser contexts so order does not affect results.
- Pin Chromium/Playwright versions together, operating system and fonts. Fix locale, timezone, viewport, device scale, theme, dates, test data and any relevant randomness. Freeze/hide the caret and disable incidental animations for still-image comparison. Capture animations in controlled, separately named checkpoints when motion itself matters.
- On NixOS, use a browser executable and libraries that match the development environment; do not assume a downloaded Linux Chromium runs unmodified. Reuse the project's pinned Nix toolchain where possible.
- Keep fixtures synthetic and safe for publication. Never put real user data, sessions, cookies, credentials or secrets into public CI screenshots or traces.

## Pull-request baseline and comparison

- Use the project's documented visual baseline policy; default to the exact PR base commit if no other policy is defined. A project may instead compare feature PRs against a pinned stable-branch revision (for example `main` for PRs targeting `develop`). Resolve and record both the baseline SHA and the candidate SHA (prefer the proposed merge result when available) before capture. Render both in the same environment with identical browser/toolchain pins and capture configuration. For a toolchain compatibility investigation, intentionally vary the relevant dependency while holding other inputs constant; label the result as compatibility evidence, not an ordinary like-for-like PR diff. Do not maintain a second, independently edited collection of golden PNGs by default.
- Match images by scenario ID, checkpoint and variant. Classify each as unchanged, changed, added or removed. If an existing scenario's definition or fixture changes across revisions, flag **scenario-contract changed** for explicit review; do not present its image difference as a like-for-like UI regression.
- Distinguish functional assertion failures, capture failures, missing images and unexecuted scenarios from ordinary visual changes. Fail required checks on test/capture errors; visual changes may be informational pending review. Never report a missing or failed capture as unchanged.
- Make a change-scoped report available through the project's approved review channel, containing only changed, added, removed and contract-changed views, with before/after/diff images where comparisons are valid. Retain raw captures and manifests as short-lived, synthetic artifacts; record baseline/candidate SHA and capture environment. In externally operated CI, the application produces reports and the infrastructure owner manages retrieval, access, retention, and any PR integration. Do not assume GitHub Actions, GitHub artifact uploads, or hosted status checks. Do not claim a status or artifact was published without evidence, and do not commit generated screenshots on every PR.
- Optimize after measuring: reuse a Chromium process with isolated contexts, select only required scenario/variant combinations, and cache identical base captures by SHA and environment version only if re-rendering the baseline becomes expensive. Real browser rendering remains non-negotiable.
- Keep untrusted PR execution read-only and free of secrets; do not run PR-supplied code in a privileged `pull_request_target` context.

## Developing and maintaining scenarios

- For a feature request naming `chat.reply.streaming#waiting`, locate the scenario definition, fixture, browser test and expected captures first; implement and test that behavior before comparing its image with the selected baseline.
- Introduce or update scenario definitions and assertions in the same change as the behavior they describe. Report changed/added/retired scenarios and which checks were actually run.
- Follow `archaic-documentation`: route from the project's task index to scenario definitions, test commands, fixtures and CI comparison/evidence entry points. Preserve non-derivable fixture boundaries, baseline policy, capture constraints, report retrieval requirements, and the changes or observations that require conditional browser checks; link executable configuration rather than copying it. The [external Go library](https://github.com/archaic-work/visual-test) provides Rod capture, manifest validation and PNG comparison; see [the API guide](visualtest-api.md) for usage. Keep application fixtures and assertions in the application, and adapt existing test infrastructure incrementally rather than deleting proven coverage.
