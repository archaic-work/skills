---
name: archaic-testing
description: >-
  Reduce technical uncertainty and preserve architectural properties at sustainable verification cost. Use when planning, implementing, reviewing or consolidating software tests; investigating unfamiliar technologies or dependency behavior; designing experiments, spikes, proofs of concept, regression tests, contract tests, integration tests or acceptance checks; changing dependencies or runtime environments; or deciding what to validate, when to stop investigating, which checks to retain or rerun, and how to make their execution conditions discoverable in the project. Apply across languages and infrastructure. Complement archaic-documentation and technology-specific engineering skills without replacing project validation requirements.
---

# Archaic Testing

Reduce decision-relevant uncertainty, preserve the resulting knowledge across sessions, and protect required system properties at the lowest sustainable verification cost. Use risk-driven architecture to guide effort and evolutionary architecture to guide ongoing protection.

Apply the relevant activities below as needed, not as mandatory sequential phases. Respect project requirements, safety boundaries, permissions and required checks. Do not introduce a maturity model, mandatory test taxonomy, assumption registry or separate fitness-function framework.

## Retrieve

- Identify the property, decision or failure class at stake. Read relevant project rules, knowledge, owning implementation, existing tests and available evidence before designing another investigation or check.
- Reuse existing findings only within their validity conditions: relevant versions, configuration, interfaces, environment and scope. Distinguish documented contracts, empirical observations, design decisions and unresolved assumptions. Do not treat absence of evidence as disproof or an earlier PASS as a universal guarantee.
- Investigate again when the earlier evidence is insufficient, inaccessible or plausibly invalidated. Prefer targeted retrieval over reconstructing the entire history. Use `archaic-documentation` for knowledge discovery and ownership; follow local conventions if unavailable.

## Explore

- Before a substantial experiment, identify the decision it informs, the consequences of a wrong assumption and the evidence sufficient to proceed. Prefer authoritative specifications and existing evidence where sufficient; use focused experiments for remaining uncertainty.
- Exercise the actual dependency or environment when the question concerns behavior a substitute cannot establish. Isolate the relevant variables and failure conditions. Use reproducible, disposable environments and synthetic data; obtain required authorization before disruptive or live-system experiments.
- Design evidence capture before expensive execution. Decide whether PASS/FAIL suffices or actual responses, transitions, timings, diagnostics or artifacts are needed. Arrange durable, retrievable output with sufficient context to interpret it, even on failure. Keep diagnostics bounded and exclude secrets and sensitive data.
- Do not require a separate plan or experiment report for routine, low-risk implementation work.

## Conclude and preserve

- Stop exploring when sufficient evidence exists for the decision and remaining risk is acceptable, or when the question is deferred or no longer relevant. Reassess the requirement before expanding an investigation. Do not silently accept unresolved material correctness or security risks; identify blockers or obtain the required decision.
- Distinguish a supported finding, a refuted assumption, a deferred question and a property no longer required. A failed harness or inconclusive result does not establish that a technology is unsuitable. Report residual uncertainty and the actual limits of the observations.
- Preserve decision-relevant, non-derivable knowledge as it emerges, before removing experiments or losing session context. Record findings (including consequential negative results), rationale, relevant versions and conditions, evidence references, limitations and what would justify re-evaluation. Use the existing authoritative knowledge and evidence locations under `archaic-documentation`; do not duplicate assertions or create parallel documentation.
- Decide retention separately from execution. Retain experiment code only when it has continuing value, such as reproducibility or future investigation; do not automatically promote it to regression. Convert useful discoveries into focused executable checks where warranted. Retire experiments without a continuing executable purpose after preserving their knowledge and any required reproducibility. Distinguish a maintained, runnable probe from historical code preserved at a specific revision.

## Protect

- Start from the property to preserve, not a desired test count or pyramid. Distinguish what the system assumes from its environment, what it guarantees under those assumptions, and what must hold across the actual composition. Treat guarantees as obligations, not as proven merely because a test exists.
- Protect own behavior with regression tests, relied-upon external behavior with contract or compatibility checks where needed, and emergent properties with real composition or acceptance checks. One test may serve several purposes. Do not re-prove general dependency behavior without a relevant risk, but test the correctness of its use, configuration, enforcement and integration.
- Choose the smallest sufficiently representative environment for the relevant failure class. Prefer fast deterministic checks for routine feedback; retain real integration, packaged runtime or live acceptance checks when substitutes cannot establish the required property. Keep fixtures faithful to the external contract; validate them against real behavior when needed.
- For important boundaries, exercise relevant negative cases and failure/recovery paths, not only successful flows. Ensure checks reject the violation they claim to detect. Use existing tools and language-specific skills; do not introduce a framework merely for consistency.

## Maintain

- Select checks by the property and evidence required for the current task. Run routine regressions and mandatory project checks; select additional checks when their execution conditions apply. If impact is unclear, broaden validation. Do not weaken release or security gates merely to save time.
- For dependency evolution, validate the actual candidate and relevant configuration; a changed pin, passing substitute or upstream claim alone is not compatibility evidence. Isolate candidate changes where practical. Consider periodic or continuous checks when external behavior can change independently of local commits.
- Reopen a characterization when a current decision depends on it and existing evidence no longer suffices: relevant assumption, version, configuration or requirement changes; contradictory observations; insufficient evidence scope; or credible doubt about continued validity. Reuse an existing probe if it can answer the question; adapt it only as needed. Do not rerun it simply because a session starts, a commit exists or time has passed without a relevant freshness requirement.
- Optimize total verification cost: execution, maintenance, context retrieval and repeated investigation. Prefer focused selection, early feedback and reuse of proven fixtures before permanent removal. Remove tests only when their purpose is obsolete or their relevant failure classes, integration boundaries and evidence needs remain adequately covered. Compare the retained protection, not just assertion similarity or runtime. Preserve useful diagnostic isolation.
- Report what was actually checked, against which revision, dependency set and environment, with outcome and material limitations. Distinguish fresh execution, cached results, historical evidence, unexecuted tests and live acceptance. Do not claim validation from unavailable evidence; retrieve existing run artifacts before rerunning solely to obtain a result.

## Make execution conditions discoverable

- Separate routine validation from conditional compatibility, composition, acceptance and investigation checks when their execution conditions differ. Keep retained exploratory probes outside default test discovery and routine CI unless they also serve a required regression or other recurring purpose. Use explicit targets, suites, tags or separate locations suited to the project. Opt-in execution means deliberately selected when relevant, not optional when a required condition applies.
- Select development checks for own behavior changes, compatibility checks for affected external contracts, composition/acceptance checks for changed integration or deployment boundaries, investigation probes for credible doubt or new decisions, and periodic/continuous checks for relevant independent changes. These are execution contexts, not exclusive test types; a check may serve several.
- For each distinct conditional check or group, make its purpose, triggering changes or observations, relevant scope, and executable entry point discoverable from the owning project knowledge or validation policy. Include non-obvious prerequisites, validity limits and evidence links where needed. Link the finding or contract to its revalidation procedure so an agent investigating that topic can find the check without searching every test or the entire history.
- Use existing project structure: `AGENTS.md` for default validation and routing, `docs/INDEX.md` for topic discovery, relevant context/ADRs for findings and their invalidation conditions, and an existing validation runbook or executable target for selection and execution. Keep one authoritative location for each fact. Prefer enforceable default/conditional separation over comments alone. Do not require these exact paths where equivalent conventions exist, a new registry, or per-test metadata for ordinary tests.
- When adding, retaining, moving or retiring a conditional check, update its retrieval route and selection mechanism together. Verify that default validation does not inadvertently execute investigation-only code, the selected check can be invoked deliberately, and required gates remain intact. Distinguish a currently supported probe from a historical reproduction recipe; preserve the original revision or environment when needed. If a necessary conditional check cannot run, report the unmet validation explicitly rather than treating non-execution as success.

## References and boundaries

- Use [practice examples](references/practice.md) when planning a substantial investigation, reviewing test overlap, designing execution conditions or resolving ambiguous verification scope.
- Use [methodological foundations](references/literature.md) when assessing or revising these conventions, or when the reasoning behind them is needed.
- Use `archaic-documentation` for maintained knowledge and technology-specific skills (e.g. `archaic-go` or `archaic-go-visualtest`) for implementation, execution and specialized evidence retrieval. Do not duplicate their rules or require their technologies.
