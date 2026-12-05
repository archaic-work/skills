---
name: archaic-documentation
description: Initialize, maintain, review, or consolidate an agent-first repository knowledge base using Archaic conventions. Use when creating or revising AGENTS.md, README, documentation indexes, architecture decision records (ADRs), contextual notes or runbooks; deciding whether implementation changes require documentation; migrating existing docs; or synthesizing architecture explanations, onboarding material, operational guides or transferable concepts from repository sources on demand. Preserve non-derivable knowledge and minimize the context read per task, independent of language, framework or infrastructure.
---

# Archaic documentation

Preserve knowledge, not descriptions. Retrieve facts from authoritative sources. Generate audience-specific documentation when needed. Respect project-specific rules, required deliverables and existing external contracts.

## Source ownership

- Code, configuration, schemas and tests: implementation, desired state and executable contracts. Inspect the owning source instead of repeating values, versions, inventories, dependency graphs, commands already exposed by scripts or test assertions.
- Live systems: actual deployed state; use authorized read-only observation. Desired state and passing tests are not live evidence.
- Maintained knowledge: decision rationale, intent, invariants, trade-offs, trust boundaries, external dependencies, observations, validity conditions and safe procedures that cannot reliably be recovered from implementation at reasonable cost.
- Issues, CI and Git history: plans, progress, dated evidence and retired implementation/migration steps. Preserve precise links, including immutable historical revisions when useful. Never turn old instructions or a one-time destructive authorization into current policy.

## Minimal knowledge structure

Use compact English Markdown for maintained knowledge, agent rules, code-adjacent prose and new issue/PR descriptions. Preserve explicitly required user-facing languages and documentation contracts. Keep one authoritative location per fact; use stable paths and direct source links.

| Path | Responsibility |
| --- | --- |
| README.md | Purpose and entry points; essential human usage where needed |
| AGENTS.md | Task-invariant project rules, safety, validation and skill/index references |
| docs/INDEX.md | Route task to relevant knowledge, implementation and optional runbook |
| docs/adr/ | Dated decisions, context, rationale, rejected alternatives, consequences and scope/supersession |
| docs/context/ | Non-derivable intent, boundaries, constraints, external facts and limitations |
| docs/runbooks/ | Repeatable operational, validation and recovery steps: selection, prerequisites, ordering, approvals, failure handling and verification |

Create files only when they have useful content; no mandatory empty sections or directories. Preserve required external docs and useful compatibility pointers; do not duplicate them. Prefer existing executable scripts to parallel command recipes. Keep recovery instructions accessible during the failure they address; never include secret values.

## Workflows

- **Initialize:** Inspect project rules and composition roots. Establish a minimal README, AGENTS and task index when useful; add ADRs, context and runbooks as knowledge emerges. Do not invent decisions or create speculative manuals.
- **Maintain:** Read AGENTS and matching index entries, then relevant implementation. On each change ask: can an agent reliably recover this fact from an authoritative source at reasonable cost? If yes, link or leave docs unchanged. Otherwise update the owning knowledge file. Record changed rationale, not just changed behavior. Supersede stale guidance rather than accumulating corrections. Do not rewrite unrelated documentation.
- **Consolidate:** Inventory existing docs, including nested instructions and cross-repository links. Read the relevant old content and reconcile with implementation and available evidence. Classify each retained fact by source ownership. Preserve rationale, uncertainty, non-derivable observations and recovery/safety details; mark historical dates unknown rather than inventing them. Move retired material out of active instructions, preserve history links and necessary compatibility entry points. Remove duplication only after mapping the knowledge to its new owner or source. Do not change implementation or runtime just to match prose.
- **Synthesize:** Use the task index, relevant ADRs, context, runbooks, code and evidence to produce the requested explanation or transferable design. Distinguish current desired state, observed state, historical choices and generalizable principles; cite sources and state gaps. Do not add generated material to maintained docs unless there is an explicit ongoing need.

## Verification knowledge

Use `archaic-testing` for deciding what evidence to acquire, what to retain and when to revalidate. Preserve consequential findings as they emerge, including relevant conditions, negative results, unresolved questions and dated evidence. Route from the affected topic to the executable check or historical reproduction recipe. Keep `AGENTS.md` focused on default validation and routing; use the index, owning context or ADR, and a validation runbook or executable target for non-obvious conditional execution, including which changes or observations require it. Keep commands and enforced selection in their owning executable source. Distinguish routine regression, conditional checks and investigation-only probes without a duplicate register or mandatory per-test documentation. When consolidating, preserve both the finding and its route to revalidation.

## Context and review

Optimize tokens read per task, not total file size at the expense of knowledge. Aim for 300-500 tokens of global project rules and 200-600 tokens per context topic; treat these as guidance, not limits. Load only relevant index rows and files; split by task or ownership rather than arbitrary length. Avoid mandatory all-doc reads, speculative abstractions, generators and duplicate project maintenance skills.

For documentation changes, verify paths, commands, anchors and cross-repository links against the relevant revision; check representative retrieval routes, preserved safety/decision knowledge and scoped diffs. For consolidation report measured before/after size (distinguish bytes from tokens), remaining gaps and unperformed checks. Distinguish validation from live acceptance. Do not claim evidence unavailable to you or discard knowledge merely because its source cannot be accessed. Respect repository visibility; never publish private details as generic examples.
