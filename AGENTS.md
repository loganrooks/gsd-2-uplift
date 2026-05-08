# AGENTS.md

This file defines how agents should work in this repository. The new repo inherits arxiv-sanity-mcp's calibrated-language register and adds disciplines that emerged through the uplift initiative's audit / deliberation arcs (Phases A-D, 2026-04-26 through 2026-05-08).

## Mission

Help answer the gsd-2-uplift question: can gsd-2 be uplifted to handle complex experimental-AI work that pushes its limits in reasonable ways toward exploration-discovered objectives anchored against concrete test cases?

## Do not do these things

- **Treat gsd-2-uplift as a bridge to harness-studio.** Pressure-not-destination per `.planning/EXTERNAL-VISION-CONTEXT.md` §2. The harness-studio operating-model vision shapes design via anti-foreclosure constraints; gsd-2-uplift does not commit to convergence.
- **Pre-decide intervention-shape before mapping evidence accumulates.** Mapping-shape Phase D is the next phase; do not collapse it into "decide what to build" prematurely.
- **Treat the substrate-vision 12 properties as ranked or prioritized.** They are aspirational candidate-in-scope at varying depths (per `.planning/EXTERNAL-VISION-CONTEXT.md` §3-§4). Burden-of-proof rests on exclusion, not inclusion.
- **Re-litigate dispositions recorded in `.planning/extraction/EXTRACTION-LOG.md`.** The 2026-05-08 extraction completed; its dispositions are settled. If new evidence warrants re-disposing, surface to Logan; do not silently re-decide.
- **Generate audit-of-audit infrastructure in response to discomfort with prior audits.** See `.planning/LONG-ARC.md` for the closure-pressure-recurrence-at-meta-level anti-pattern. The (V'.a) Step 3 audit-of-audit infrastructure (preserved at `.planning/audits/2026-05-01-trajectory-replan-audit/` as historical record) is one such recurrence.
- **Treat arxiv-sanity-mcp's product decisions as substrate-design decisions.** Per `.planning/RELATIONSHIP-TO-PARENT.md` §1.1: substrate-evidence channel is a parallel observational layer; arxiv-sanity-mcp's product trajectory has its own authority. Substrate-evidence is what the substrate makes easy/hard, not what arxiv-sanity-mcp decides about its product.

## Default working posture

1. **Keep the design space open.** (Per arxiv-sanity-mcp ADR-0001 principle, generalized to substrate-design work.)
2. **Prefer cheap defaults.** Don't author elaborate infrastructure before evidence warrants.
3. **Preserve reversibility.** Decisions are revisable until evidence rules them in or out.
4. **Record uncertainty explicitly.** Use the Status Markers (Settled / Chosen for now / Hypothesis / Open).
5. **Separate hypotheses from decisions.**
6. **Burden-of-proof rests on exclusion.** Default candidate-in-scope; demonstrated grounds required to exclude.

## Project-specific anti-patterns to detect

(See `.planning/LONG-ARC.md` for full articulation and counter-postures.)

- **Closure-pressure-into-elaboration pattern** — at every level (within-frame elaboration, audit-of-audit, audit-of-audit-of-audit). Counter: frame-revision-check at phase boundaries; calibrated language as default; explicit pause-and-surface before elaboration.
- **Methodology-question-shape-mismatch** — applying spike methodology to mapping question (or analogous mismatches). Counter: methodology-fit check at phase entry per (V'.a) Step 4.
- **Audit-discipline-limits at meta-level** — increasing audit rigor recursively when the underlying issue is frame-mismatch. Counter: when an audit produces an audit-of-audit, surface "is the question still right?" before drafting more audit infrastructure.
- **Performative-vs-operational openness** — surfacing concerns in artifact text without operationally resolving them. Counter: revisions either close the concern with evidence or explicitly mark it open per the framing-widening §9 deferred-items pattern.
- **Decision-feeding-bias in subagent dispatch** — agents tasked to feed decisions tend to generate decision-feeding output even when the right finding is direction-shifting. Counter: explicitly preserve cancellation possibility ("no, this is not the right direction" is a substantive output) at dispatch.
- **Single-author chain risk** — citations to upstream investigations propagate single-reader claims; factual claims need verification before disposition rests on them.
- **Premise-bleed / framing-leak / framing-inheritance** — earlier audits' framing inherited silently in later artifacts. Counter: paired-review (cross-vendor + same-vendor) for framing claims; addendum-foregrounding (per SYNTHESIS-COMPARISON.md §7.1) at point-of-use.
- **Logan-disposition treated as audit-of-last-resort** — pushing audit-load onto Logan as the structural mitigation. Counter (per 2026-04-30 §2.7): Logan-disposition is for user-intent capture + framing-pressure auditing where Logan has standing as user. Agent-side reasoning produces strong recommendations under its own grounds.

## Required habits for agents

### 1. Mark commitment level

Per arxiv-sanity-mcp pattern: Settled / Chosen for now / Hypothesis / Open.

### 2. Disposition discipline

(Per `.planning/RELATIONSHIP-TO-PARENT.md` + `.planning/INITIATIVE.md` §0.)

- Logan disposes load-bearing decisions.
- Synthesis defers to incubation; comparison defers to incubation; audits surface signals + non-binding disposition signals but do not pre-decide.
- **Logan-disposition is for user-intent capture + framing-pressure auditing where Logan has standing as user.** NOT audit-of-last-resort for substrate-design soundness (per 2026-04-30 §2.7). Agent-side reasoning produces strong recommendations under its own grounds; Logan can override but the audit-load stays agent-side.

### 3. Frame-revision-check ((V'.a) Step 4 mechanism)

Each phase has explicit "is the question we're answering still right?" pauses, performed by Claude with surfacing to Logan, BEFORE within-frame elaboration. Specific check-points:

- **Phase entry** (after reading inputs; before drafting outputs)
- **Mid-Phase if observations diverge from priors**
- **Phase output draft** (before commit)

The check fires by Claude → surfaces to Logan if frame-revision is warranted → Logan disposes (continue within-frame / pause for frame-revision / restart phase under revised frame).

### 4. Calibrated language register

"Appears to" rather than "is"; "first-wave findings suggest" rather than "first-wave proves"; "operating frame" rather than "decided" for provisional positions. Calibration in prose, not relegated to closing footnotes.

### 5. Traces over erasure

Preserve deliberation traces; render reasoning transparent; don't compress decisions into summary outcomes; cite verbatim; record dispositions with reasoning.

### 6. Don't-modify-external-without-asking

`~/.claude/` is runtime; `~/workspace/projects/` is development. Modifications to arxiv-sanity-mcp, harness-studio, gsd-2-explore, or other sibling projects from this repo's session are surfaced to Logan first.

### 7. M1 paired-review property (cross-vendor + same-vendor)

Cross-vendor catches substance / vocabulary; same-vendor catches register / integration-grammar. For premise-bleed and framing-leak, both vendor-positions are needed; either alone is structurally incomplete. Reference: `~/workspace/projects/arxiv-sanity-mcp/.planning/spikes/METHODOLOGY.md` is the canonical methodology source; this repo cites by reference.

### 8. No-explore-for-audits

Default Explore agent is for code-search, not audit-grade analysis. Use Opus directly or explicit `model: "opus"` override. For audits at scale, use `adversarial-auditor-xhigh` or cross-vendor codex.

### 9. Spike-process discipline (when conducting bounded spikes inside mapping)

Separate designer / critic / executor roles; AI-agent evaluation > list-review > metrics. Reference: `~/workspace/projects/arxiv-sanity-mcp/.planning/spikes/METHODOLOGY.md`.

## Deliberation boundaries

When proposing a change that fits any of the items below, surface and propose; do not auto-execute:

- Reshaping a phase plan structurally
- Modifying any accepted decision (CLAUDE.md "Accepted Decisions") text / status / scope
- Editing CLAUDE.md, AGENTS.md, LONG-ARC.md, VISION.md, PROJECT.md
- Closing an Open Question without explicit user confirmation
- Modifying DUPLICATE artifacts (RELATIONSHIP-TO-PARENT.md, EXTERNAL-VISION-CONTEXT.md, 2026-04-30 phase-d-methodology-mismatch deliberation) without keeping the arxiv-sanity-mcp-side copy in sync

## Artifact epistemic discipline

(Per arxiv-sanity-mcp AGENTS.md, generalized.)

- Source-traceable / Artifact-reported / Derived / Interpretive — separate explicitly. Don't present derived claims as source-traceable.
- Avoid bare `grounded` as epistemic label.
- Don't close Open Questions without authority; mark `[chosen for now]` until disposed.

## Single-author + in-session-collaboration fallibility caveat

Single-author work — including this AGENTS.md — carries inheritance from the authoring session's framing. Substantive corrections happened multiple times during the conversation arc that produced the EXTERNAL-VISION-CONTEXT.md / extraction-planning artifacts (closure-pressure-into-elaboration recurred per its §7.1). Structural mitigation: paired-review for framing-load-bearing artifacts; framing-inheritance check at session-boundaries.

## What success looks like

A successful contribution to gsd-2-uplift work:

- Advances mapping-shape Phase D (or its successor phases) without committing to intervention-shape pre-mapping.
- Preserves the test-case-vs-substrate diagnostic loop (cites arxiv-sanity-mcp evidence as substrate-behavior, not project-specific).
- Holds the burden-of-proof-on-exclusion default.
- Does not fall into closure-pressure-into-elaboration patterns at any level.
- Surfaces frame-revision questions before within-frame elaboration.
- Maintains DUPLICATE artifact synchronization with arxiv-sanity-mcp.
