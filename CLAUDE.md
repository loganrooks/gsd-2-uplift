# CLAUDE.md

This file is auto-loaded as runtime context for agents working in this repository under the current Claude Code runtime. It defines project identity, accepted decisions, and routing pointers — not behavioral discipline (see `AGENTS.md`).

## What This Project Is

**gsd-2-uplift is an identity-preserving, pressure-respecting uplift of gsd-2** — a question, not a product. The question: can gsd-2 (the standalone agent runtime at `~/workspace/projects/gsd-2-explore/`) be uplifted to handle complex experimental-AI work — work where precedent is thin, experimental design itself is load-bearing, and the work necessarily produces new knowledge?

The 5-property project-shape (per `.planning/EXTERNAL-VISION-CONTEXT.md` §1):

1. **Identity-preserving** — gsd-2's identity preserved as patch-system; sweeping ontological replacements are out.
2. **Pressure-respecting** — anti-foreclosure constraints from harness-studio's vision; harness-studio is pressure, not destination.
3. **Pushes limits in reasonable ways** — gsd-2-uplift can do work that gsd-2 alone cannot, without distorting gsd-2's identity.
4. **Reasonable objectives, exploration-discovered** — burden-of-proof on exclusion; default candidate-in-scope.
5. **Anchored against concrete test cases** — currently arxiv-sanity-mcp; eventually prix-guesser-shape.

**Test-case anchor:** arxiv-sanity-mcp at `~/workspace/projects/arxiv-sanity-mcp/`. The substrate-evidence relationship is preserved via cross-references (per `.planning/RELATIONSHIP-TO-PARENT.md`). gsd-2-uplift cites arxiv-sanity-mcp's spike program + foundation-audit + deliberation arcs + audit arcs as substrate-behavior evidence; arxiv-sanity-mcp's product trajectory remains its own.

**Pressure-not-destination relationship to harness-studio:** see `.planning/EXTERNAL-VISION-CONTEXT.md` §2. The harness-studio master-consultant operating-model vision shapes gsd-2-uplift's design via anti-foreclosure constraints; gsd-2-uplift does not commit to convergence on harness-studio's full vision.

## Accepted Decisions (Settled)

- **Connection-by-question framing (2026-05-08):** gsd-2-uplift and arxiv-sanity-mcp connect through the question of substrate-fit, not through co-location. Substrate-evidence flows in via cross-references, not co-location.
- **Pressure-not-destination relationship to harness-studio (2026-05-01):** the harness-studio vision is a pressure that shapes gsd-2-uplift's design; gsd-2-uplift does not commit to convergence.
- **Five-property project-shape (2026-05-01):** identity-preserving / pressure-respecting / pushes-limits-in-reasonable-ways / reasonable-objectives-discovered-through-exploration / anchored-against-concrete-test-cases.
- **Burden-of-proof rests on exclusion (2026-05-01):** scope items default candidate-in-scope; exclusion requires demonstrated grounds (architectural blocker, identity-distortion shown concretely, harness-studio-pressure foreclosure-risk with named risk).
- **Identity-distortion is genuinely narrow (2026-05-01):** applies to sweeping ontological replacements, not most feature-additions (per `.planning/EXTERNAL-VISION-CONTEXT.md` §4.3).
- **Mapping-shape Phase D as the next phase of substrate-shape work (2026-04-30):** spike-shape methodology was a mismatch with the substrate-shape question; the trajectory plan's (V'.a) replan made mapping-shape the methodology going forward.
- **Logan-disposition discipline scope (2026-04-30):** Logan-disposition is for user-intent capture + framing-pressure auditing where Logan has standing as user. NOT audit-of-last-resort for substrate-design soundness. Agent-side reasoning produces strong recommendations under its own grounds; Logan can override but the audit-load stays agent-side.

## Key Architectural Constraints

- **gsd-2's identity is preserved as patch-system.** Modifications maintainable as patches; sweeping ontological replacements (replacing milestone/phase/task ontology, removing artifact-discipline, replacing standalone-agent-runtime model, forcing single-shape additions) are out.
- **Vendor-portable.** Workflows + artifacts + disciplines work across model families (Anthropic / OpenAI) + runtime environments (Claude Code / Codex). Single-vendor optimization is a foreclosed direction.
- **Cross-project workflow primitives.** Substrate supports portfolio-level state across projects (per `.planning/EXTERNAL-VISION-CONTEXT.md` §3 Property 12).
- **No premature commit to mapping-shape outputs.** The four-axis substrate-shape map (gsd-2 surfaces × arxiv-sanity-mcp practice × intervention-intents × joint accommodation-evidence) is the next phase; do not pre-decide intervention-shape before mapping evidence accumulates.

## Doctrine load-points

Read the listed document before editing or proposing changes that match the trigger.

- **Editing or proposing changes to substrate-shape mapping work** → `.planning/EXTERNAL-VISION-CONTEXT.md` §3-§5, `.planning/RELATIONSHIP-TO-PARENT.md`, `.planning/trajectory/cheerful-forging-galaxy.md` §0.3 + §0.8 (historical context).
- **Touching audit-discipline / audit-of-audit infrastructure** → `.planning/audits/2026-05-01-trajectory-replan-audit/README.md` (historical context: audit-of-audit was Logan-disposed-as-not-dispatched 2026-05-01), `.planning/LONG-ARC.md` (closure-pressure-recurrence anti-pattern).
- **Reasoning about whether arxiv-sanity-mcp's spike-program / foundation-audit / deliberation outputs constitute substrate-behavior evidence (vs. project-specific decisions)** → `.planning/RELATIONSHIP-TO-PARENT.md` (test-case-vs-substrate clarification; standing context for the diagnostic loop).
- **Proposing changes to vision content (12 substrate-vision properties)** → `.planning/EXTERNAL-VISION-CONTEXT.md` §3, `VISION.md`, `.planning/LONG-ARC.md` (anti-vision section).
- **Proposing changes that affect the test-case-vs-substrate framing** → `.planning/RELATIONSHIP-TO-PARENT.md` (DUPLICATE artifact; the arxiv-sanity-mcp side at `~/workspace/projects/arxiv-sanity-mcp/.planning/gsd-2-uplift/RELATIONSHIP-TO-PARENT.md` should be kept in sync).

## Status Markers

Use these labels (per arxiv-sanity-mcp pattern) when proposing changes:

- **Settled** — accepted decision
- **Chosen for now** — pragmatic temporary choice
- **Hypothesis** — promising but unevaluated
- **Open** — intentionally unresolved

## Document Structure

- `AGENTS.md` — Agent behavior rules and working posture
- `PROJECT.md` — What gsd-2-uplift specifically is + decisions index
- `VISION.md` — 12 substrate-vision properties + anti-vision
- `.planning/STATE.md` — current position
- `.planning/LONG-ARC.md` — substrate-design anti-patterns + protected seams + methodology doctrine summary
- `.planning/INITIATIVE.md` — initiative-scoping (migrated from arxiv-sanity-mcp)
- `.planning/DECISION-SPACE.md` — load-bearing decision reference (migrated)
- `.planning/RELATIONSHIP-TO-PARENT.md` — test-case-vs-substrate framing (DUPLICATE; both repos hold a copy)
- `.planning/EXTERNAL-VISION-CONTEXT.md` — substrate-vision standing-context (DUPLICATE)
- `.planning/trajectory/cheerful-forging-galaxy.md` — historical trajectory plan
- `.planning/audits/` — audit arcs (Phases A-D)
- `.planning/exploration/` — first-wave + W2 + W3 outputs
- `.planning/orchestration/` — slice dispatches
- `.planning/wave-2/` — Phase D interim corpus + pre-D probes
- `.planning/deliberations/` — substantive deliberation logs
- `.planning/handoffs/` — session-continuity records
- `.planning/research/` — external research inputs
- `.planning/extraction/EXTRACTION-LOG.md` — cross-repo identity ledger

## Governance Read-Order Map

**New contributor / fresh-context Claude:** This file → `.planning/STATE.md` → `PROJECT.md` → `VISION.md` → `AGENTS.md` → `.planning/RELATIONSHIP-TO-PARENT.md` → `.planning/EXTERNAL-VISION-CONTEXT.md` → `.planning/INITIATIVE.md` → `.planning/DECISION-SPACE.md` → `.planning/trajectory/cheerful-forging-galaxy.md` (historical context).

**Substrate-evidence / arxiv-sanity-mcp cross-references:**

- `~/workspace/projects/arxiv-sanity-mcp/.planning/spikes/METHODOLOGY.md` — six interpretive lenses + paired-review practice disciplines (M1)
- `~/workspace/projects/arxiv-sanity-mcp/.planning/foundation-audit/METHODOLOGY.md` — decision-review epistemic discipline
- `~/workspace/projects/arxiv-sanity-mcp/.planning/LONG-ARC.md` — arxiv-sanity-mcp-side anti-patterns + spike-program-internal context
- `~/workspace/projects/arxiv-sanity-mcp/.planning/audits/2026-05-01-orchestrator-audit/SYNTHESIS-FINAL.md` — closure-pressure-recurrence-at-meta-level evidence
- `~/workspace/projects/arxiv-sanity-mcp/.planning/deliberations/2026-04-26-uplift-initiative-genesis-and-dispatch-deferral.md` — genesis record (the session that genesised this initiative)

**External pressure / portfolio context:**

- `~/workspace/projects/harness-studio/docs/vision/problem-statement.md` — harness-studio's vision (pressure source)
- `~/workspace/projects/harness-studio/docs/deliberations/2026-05-01-gsd-2-substrate-transfer-and-pressure-clarification.md` — sibling artifact for EXTERNAL-VISION-CONTEXT.md
- `~/workspace/projects/paddock/PARKED.md` — paddock parked-canon (offshoot precedent)
- `~/workspace/projects/gsd-2-explore/` — substrate under investigation (NOT modified by this work)

## Current Phase

Mapping-shape Phase D under (V'.a) replan (see `.planning/STATE.md` for active position). Pre-Phase-D state at extraction completion (2026-05-08): trajectory plan is historical; methodology-mismatch finding lives in `.planning/deliberations/2026-04-30-phase-d-methodology-mismatch-and-trajectory-replan.md` + `.planning/EXTERNAL-VISION-CONTEXT.md` §7. Audit-of-audit infrastructure at `.planning/audits/2026-05-01-trajectory-replan-audit/` did not dispatch (Logan-disposed; substrate-shape evidence preserved).

## Substrate Under Investigation

**gsd-2** at `~/workspace/projects/gsd-2-explore/` (branch `phase-d-decision-trace-spike` interim state). Standalone agent application/runtime built around vendored Pi-derived packages. NOT the v1-GSD pattern (workflow-markdown + skills + hooks layered onto a host runtime); the premise-bleed audit-arc at `.planning/audits/2026-04-28-v1-gsd-mental-model-premise-bleed-audit/` corrected this misidentification.

## Repo posture

Local-only at extraction (2026-05-08). No GitHub remote. No roadmap structure. Both deferred until mapping evidence accumulates and warrants. See `.planning/STATE.md` "Pending todos" for re-open conditions.
