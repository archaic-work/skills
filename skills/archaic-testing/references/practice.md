# Practice examples

Use these generalized examples to reason about scope and evidence. They are illustrative, not mandatory test categories, test plans or claims about a particular dependency version.

## 1. Explore a dependency without making every experiment permanent

A workflow engine admits a submitted execution specification and returns a resolved representation. The application must reject executions that differ from an authorized plan. An early real-system check fails because the engine supplies defaults not present in the submitted plan.

- Inspect the documented API contract, existing observations and actual submitted/admitted/resolved data. Characterize only transformations relevant to the authorization boundary. Capture the precise version, configuration, representations and outcome.
- Once the required equivalences are understood, implement narrow normalization and targeted regression checks with both allowed equivalent representations and rejected meaningful changes. Do not use blanket normalization to make a positive test pass.
- Keep a real contract or composition check to confirm relied-upon behavior on relevant upgrades. A fixture regression checks the application's response to known behavior; it does not prove that the real engine still behaves that way.

If the engine changes only in an unrelated property, assess the impact rather than repeating every characterization. If the application changes its own interpretation of the execution plan, verify the affected product guarantees even with the same engine version.

## 2. Stop an investigation based on the actual requirement

An authentication proxy caches remote signing keys. The product needs correct key rotation, rejection of unauthorized requests and recovery after transient failures. It does not need to operate for hours without the control plane because other required operations already depend on that plane.

- Establish and confirm the availability boundary with the responsible decision-maker or current architecture. Test required security and recovery properties with realistic fault conditions.
- Avoid extending the experiment indefinitely to discover an exact maximum cache-only availability duration if the product does not depend on it. Do not infer a maximum from one observed run or declare the unresolved behavior guaranteed.
- Preserve the accepted availability boundary, measured observations, version and remaining uncertainty. Reopen the question if availability requirements or the relevant implementation change.

If the required output includes timing and fault-state observations, an exit code alone is insufficient. Verify that phase output and metrics are captured and retrievable before running a lengthy test. Reuse earlier run evidence only when it answers the present question.

## 3. Retire a deferred spike without implying success

An experiment establishes that an identity service can be configured for a proposed client but fails to complete login because the harness cannot provision a test user. The feature is deferred.

- Distinguish established configuration behavior from the unresolved login path and the harness blocker. Do not generalize a harness failure into an unsupported assertion about the service.
- Preserve the useful observations, version and context, unverified steps, reason for deferral and references to evidence or historical code. If there is no continuing executable purpose, retire the spike rather than adding it to routine regression.
- A later integration with a different client, identity flow or authorization boundary may need new evidence. Shared technology does not imply identical contracts.

## 4. Do not remove independent composition evidence

A release service must deploy exactly the accepted artifact identity. It already has local tests that reject mismatched digests, and a real delivery test exercising Git, the registry, a reconciler and the running workload.

- Treat exact artifact identity as the property to preserve. Local checks isolate state transitions and negative cases; the real test checks propagation and observation across the composition.
- A packaged runtime test may additionally expose packaging, credentials, networking, restart or process-lifecycle defects. Do not equate it with a test that calls worker functions directly.
- Share provider-owned provisioning fixtures where their contracts match. Remove duplicated setup without assuming that similar assertions are redundant. If considering removal, identify the distinct failure classes, boundaries and diagnostic value and establish how they remain protected.

## 5. Separate validation triggers and evidence claims

A product uses a pinned platform and has fast local regression, a real dependency contract test and a slower runtime scenario. Changes arrive to product logic, a platform dependency and deployment configuration.

| Change | Consider |
| --- | --- |
| Own logic | Affected regressions, contract use and integration risks; required CI. |
| Dependency revision | Assess affected documented contracts and integrations; exercise the actual candidate when residual uncertainty or required gates warrant it. |
| Packaging or configuration | Affected real runtime and enforcement boundaries. |
| Live environment | Authorized acceptance checks appropriate to the actual deployment. |
| Independent upstream change | Triggered, periodic or continuous verification as risk warrants. |

This is not an exclusion matrix. A single change may require several checks. Keep mandated gates and expand scope when impact is unclear. State whether a result was fresh, cached, historical or unavailable. A local fixture PASS does not establish live acceptance.

## 6. Preserve a reusable experiment without running it on every change

An authentication proxy's key refresh and cache behavior was characterized against a pinned version. The product needs normal rotation and fail-closed recovery. The detailed timing and fault characterization may be useful for diagnosing future changes, but is not a routine product regression.

Separate three independent decisions:

| Question | Appropriate treatment |
| --- | --- |
| Does product code still use the authentication boundary correctly? | Routine product regression; real enforcement checks when the affected integration warrants them. |
| Does a changed proxy or configuration still satisfy the required external contract? | Assess the affected contract and select real candidate checks for material uncertainty or required validation. |
| Are the earlier empirical timing or fault findings still adequate for a current decision? | Retrieve the evidence; run the retained characterization probe if it is insufficient or plausibly invalidated. |

A probe may be useful even when it has no recurring PASS/FAIL obligation. Keep its original environment reproducible when needed, but distinguish that reproduction from a new run against the current candidate. Do not assume an archived probe still builds or that its old observations apply to a new version. Promote only the necessary assertions to durable protection. If characterization is also a required compatibility check, select it whenever that requirement applies; do not exempt it merely because it originated as an experiment.

Illustrative project layout (adapt to existing conventions and executable tooling):

```text
AGENTS.md                     # routine validation; route to conditional checks
docs/INDEX.md                 # authentication -> owning context
docs/context/authentication.md # findings, boundaries, invalidation conditions
docs/runbooks/validation.md    # conditional targets and prerequisites
tests/                        # routine and explicitly selected contract checks
experiments/jwks-refresh/      # retained, opt-in characterization
```

In the authentication context, link the prior findings and evidence to the conditional target (for example `characterize-jwks-refresh`). Record when it becomes relevant: changed cache or refresh configuration, relevant proxy upgrade, conflicting observations, or a new decision about outage tolerance. The validation runbook or task runner owns the actual invocation and environment prerequisites. Routine CI selects the ordinary regression suite; relevant changes select required compatibility/enforcement checks; a renewed investigation explicitly selects the probe. Do not invent an execution target or directory merely to mirror this example. If using a shared test runner, ensure the default invocation excludes investigation-only cases and the explicit invocation actually selects them.

For a new Go project, use package-local routine tests and explicitly selected conditional tests or probes (see the companion `archaic-go` skill's Go test layout reference). Merely placing a Go test in an experiments directory does not exclude it from `go test ./...`.

No new registry is required. An agent starting from the authentication topic must be able to reach the prior evidence, decide whether it still answers the question, and locate the appropriate check. An agent changing unrelated product logic should not need to load that context or execute its probe.

## 7. Trust the dependency contract; verify its use and the deployed boundary

A service relies on a trusted network-policy implementation to isolate backends. Assume the applicable documented policy semantics; do not add a generic packet-filtering conformance suite to the product. Distinguish three responsibilities:

| Responsibility | Appropriate evidence |
| --- | --- |
| Dependency: implement documented policy semantics | Applicable upstream contract and existing assurance; investigate a concrete defect, contract change or other material doubt, not the mere absence of a local test. |
| Product: express intended isolation | Verify generated selectors, ports, resource lifecycle and product-specific integration paths; test changes that could permit unintended access. |
| Platform: enforce isolation in the actual deployment | Check enabled policy enforcement, actual labels, additive or conflicting rules, alternate paths and relevant permissions; use targeted positive and negative reachability checks when required by the trust boundary or acceptance policy. |

An unrelated product change does not reopen platform characterization. A changed selector warrants product checks; a new deployment or material network configuration change warrants the applicable acceptance checks. An upgrade preserving the relevant documented contract is not by itself a reason to re-prove packet filtering; a relevant known regression may be. Keep required acceptance checks and prior evidence. A review must not label lack of generic network-policy tests a product compliance gap; distinguish a missing product assertion from genuinely pending platform acceptance.

## Review the skill through representative tasks

Use the examples above as prompts for later evaluation in fresh sessions, preferably with repository evidence available. Compare behavior with and without the skill under comparable conditions. Look for correct retrieval, justified investigation scope, sufficient evidence capture, accurate conclusion and validity conditions, appropriate continued protection, justified reliance on documented dependency contracts, correct ownership of pending acceptance and no invented compliance gaps, correct selection or non-selection of retained probes, discoverable conditional checks, and no needless process artifacts. Track actual execution, maintenance, context and repeated-investigation costs where available; do not infer savings from test count alone. Treat an isolated successful application as preliminary evidence, not general validation.
