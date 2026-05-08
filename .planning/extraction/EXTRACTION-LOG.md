---
type: cross-repo-identity-ledger
date: 2026-05-08
extraction_event: gsd-2-uplift initiative migrated from arxiv-sanity-mcp to dedicated repo
plan_authoritative: /home/rookslog/.claude/plans/sorry-i-also-meant-rippling-kettle.md
plan_authored: 2026-05-08 (Claude Opus 4.7, /effort max, fresh-context session)
plan_disposed: 2026-05-08 via ExitPlanMode (Logan)
extraction_executed: 2026-05-08
---

# Extraction Log — gsd-2-uplift extraction from arxiv-sanity-mcp

This file is the cross-repo identity ledger for the 2026-05-08 extraction. It records:

- Extraction event metadata
- Cross-repo commit identity (source ↔ destination hashes)
- Per-artifact disposition (MOVE / DUPLICATE / STAY) with reasoning
- Path-rewrite map applied
- Verification posture

The arxiv-sanity-mcp side maintains an identical file at `~/workspace/projects/arxiv-sanity-mcp/.planning/extraction/EXTRACTION-LOG.md` (perspective-adjusted but content-equivalent).

---

## §1. Cross-repo commit identity

| Side | Commit | Description |
|---|---|---|
| arxiv-sanity-mcp source | `4457c30` | Pre-extraction HEAD (post-§1 untracked items committed; clean tree) |
| gsd-2-uplift initial | `bb0650e` | This repo's initial commit (full population + bootstrap governance; this file is part of it) |
| arxiv-sanity-mcp post-extraction | `753f67a` | Cleanup + pointer-stubs + DUPLICATE updates; lands after `bb0650e` |

Pre-extraction `<ARXIV_HEAD>` is the §1 post-clean commit (`4457c30`); the post-extraction commit on arxiv-sanity-mcp side (`753f67a`) records the cleanup + pointer-stubs + DUPLICATE updates in that repo. The `4457c30 ↔ bb0650e ↔ 753f67a` triple forms the cross-repo identity record (this commit's own hash is the new-repo follow-up that records `bb0650e` and `753f67a` here).

---

## §2. Extraction-event context

The gsd-2-uplift initiative had accumulated weight inside `arxiv-sanity-mcp/.planning/` (~25 deliberations, ~15 audit folders, an 842-line trajectory plan, a 5.6 MB uplift subtree). The 2026-05-01 turn-cluster reproduced the closure-pressure-into-elaboration pattern at a meta-level (6 commits + ~250K codex tokens producing audit-of-audit infrastructure to verify a plan revision to do mapping work that hadn't started). Logan signaled "this is ridiculous" + "this is messing everything up." The disposition: extract gsd-2-uplift to its own repo + clean arxiv-sanity-mcp.

The corrected framing landed 2026-05-08: **connection-by-question, not co-location**. gsd-2-uplift exists to ask whether gsd-2 can be uplifted to handle the kind of complex experimental-AI work that arxiv-sanity-mcp does. arxiv-sanity-mcp is a **test case** for that question; the substrate-evidence channel is preserved post-extraction via cross-repo references, not via co-location.

---

## §3. Artifact dispositions

Disposition shorthand:

- **MOVE** — copy to new repo + delete from arxiv-sanity-mcp + place pointer-stub at moved-from path
- **MOVE (no stub)** — copy + delete; no pointer-stub (artifact-class is not externally referenced)
- **DUPLICATE** — copy to new repo; arxiv-sanity-mcp keeps a copy with bidirectional cross-reference
- **STAY** — remains in arxiv-sanity-mcp; new repo cites by reference if needed
- **STAY (cleanup-edit)** — remains in arxiv-sanity-mcp with cleanup edits applied

### §3.1 `.planning/gsd-2-uplift/` subtree (whole-tree migration target; ~5.6 MB)

| Artifact | Disposition | Notes |
|---|---|---|
| `INITIATIVE.md` | MOVE | Initiative-scoping. New-repo home: `.planning/INITIATIVE.md`. Pointer-stub left in arxiv-sanity-mcp. The §7 migration-trigger language is inert post-extraction (see `post_extraction_note` frontmatter on the moved copy). |
| `DECISION-SPACE.md` | MOVE (overrides INITIATIVE.md §7 per plan §2.4) | Live decision-trail for uplift. New-repo home: `.planning/DECISION-SPACE.md`. Original §7 said STAY; corrected framing supersedes. Genesis-deliberation (2026-04-26) is the authoritative session-genesis record at arxiv-sanity-mcp. |
| `RELATIONSHIP-TO-PARENT.md` | DUPLICATE | Per its own frontmatter. Both copies hold bidirectional cross-references. |
| `EXTERNAL-VISION-CONTEXT.md` | DUPLICATE | Per its own frontmatter. Both copies updated bidirectionally. References to harness-studio's sibling artifact preserved. |
| `trajectory/cheerful-forging-galaxy.md` | MOVE | Plan governs the extraction it just executed; lives in new repo as historical record. |
| `audits/2026-04-28-cross-vendor-codebase-understanding-audit/` | MOVE | Uplift codebase-understanding audit (Phase A). |
| `audits/2026-04-28-v1-gsd-mental-model-premise-bleed-audit/` | MOVE | Premise-bleed audit-arc on SYNTHESIS-COMPARISON.md (Phase A). |
| `audits/2026-04-29-incubation-checkpoint-audit/` | MOVE | Incubation-checkpoint audit (Phase C). |
| `audits/2026-04-29-relationship-to-parent-audit/` | MOVE | Audit on RELATIONSHIP-TO-PARENT.md (Phase B output). |
| `audits/2026-04-29-trajectory-plan-audit/` | MOVE | Plan-self-audit (Phase A). Includes `.logs/dispatch-brief.md`. |
| `audits/2026-04-30-phase-d-entry-audit/` | MOVE | Phase D entry audit. |
| `audits/2026-05-01-trajectory-replan-audit/` | MOVE | (V'.a) Step 3 audit-of-audit infrastructure. Did NOT dispatch (Logan-disposed 2026-05-01). README.md added at extraction flagging the don't-dispatch + closure-pressure-recurrence-at-meta-level evidence framing. |
| `exploration/01-mental-model-output.md` through `05-release-cadence-output.md` | MOVE | W1 slice outputs. |
| `exploration/02-architecture-audit.md` / `04-artifact-lifecycle-audit.md` / `05-release-cadence-audit.md` | MOVE | W2 audit pairs. |
| `exploration/SYNTHESIS.md` / `SYNTHESIS-CROSS.md` / `SYNTHESIS-COMPARISON.md` / `INCUBATION-CHECKPOINT.md` | MOVE | W3 same-vendor + cross-vendor synthesis + comparison + Phase C incubation-checkpoint. |
| `exploration/capabilities-production-fit-findings.md` / `w2-markdown-phase-engine-findings.md` | MOVE | Wave-2 findings. |
| `orchestration/OVERVIEW.md` / `preamble.md` / `slice-01..05-*.md` / `audit-spec.md` / `cross-vendor-audit.md` / `cross-vendor-reaudit.md` / `synthesis-spec.md` | MOVE | Orchestration package. |
| `wave-2/decision-trace/EXECUTION-LOG.md` / `MINI-SPEC.md` / `TRAIL-2026-04-25-multi-lens-redirection.md` | MOVE | Phase D interim corpus per 2026-04-30 §2.8. |
| `wave-2/pre-D-probes/*` | MOVE | Phase D pre-probes (M2, P5, STEP1-4). |

### §3.2 Deliberations subset (uplift-substantive)

| Artifact | Disposition |
|---|---|
| `2026-04-26-uplift-initiative-genesis-and-dispatch-deferral.md` | STAY (session-genesis record at arxiv-sanity-mcp) |
| `2026-04-27-dispatch-readiness-deliberation.md` | MOVE |
| `2026-04-28-framing-widening.md` | MOVE |
| `2026-04-28-w2-audit-dispositions-and-synthesis-readiness.md` | MOVE |
| `2026-04-28-comparison-drafting-decisions.md` | MOVE |
| `2026-04-28-audit-spec-review-deliberation.md` | MOVE |
| `2026-04-28-tier-comparison-preliminary.md` | MOVE |
| `2026-04-30-phase-d-methodology-mismatch-and-trajectory-replan.md` | DUPLICATE |
| `INDEX.md` | STAY (cleanup-edit) |
| Other deliberations (2026-04-25-*, comparative-characterization-*, deployment-portability, etc.) | STAY (project-side / pre-uplift) |

### §3.3 Handoffs subset

| Artifact | Disposition |
|---|---|
| `2026-04-25-arxiv-mcp-multi-lens-redirection.md` | STAY (project-side) |
| `2026-04-25-v0.2-plan-handoff.md` | STAY (project-side) |
| `2026-04-26-post-wave-2-handoff.md` | STAY (predominantly project-side; minor uplift mentions) |
| `2026-04-26-post-wave-4-handoff.md` | MOVE |
| `2026-04-26-post-wave-5-disposition-handoff.md` | MOVE |
| `2026-04-27-post-stage-1-uplift-genesis-handoff.md` | MOVE |
| `2026-04-28-post-W1-and-framing-widening-handoff.md` | MOVE |
| `2026-04-28-post-W2-and-paired-synthesis-handoff.md` | MOVE |
| `2026-05-01-extraction-planning-handoff.md` | STAY → archive after Phase H verification |

### §3.4 Audits subset (project-side audits folder)

| Artifact | Disposition |
|---|---|
| `2026-04-25-*` (v0.2 plan + property audits) | STAY (project-side) |
| `2026-04-26-*` (governance audits + Wave 5) | STAY (project-side; uplift mentioned in §10.14 forward-reference but content is project-side) |
| `2026-04-27-stage-1-artifacts-audit-report.md` / `audit-spec.md` | MOVE |
| `2026-05-01-orchestrator-audit/` | STAY (cross-cutting; arxiv-sanity-mcp-anchored; new repo cites by reference; substrate-shape evidence preserved) |
| `archive/*` | STAY |

### §3.5 Research subset

| Artifact | Disposition |
|---|---|
| `gemini-deep-research/READING-NOTES.md` | MOVE |
| `gemini-deep-research/automating-long-term-planning-with-gsd-2.md` | STAY (external research input; cite by reference) |
| `gemini-deep-research/agent-configuration-best-practices-research.md` | STAY (project-side; both projects can cite) |
| `gemini-deep-research/claude-code-and-agent-configuration-guide.md` | STAY (project-side; both projects can cite) |
| Other `research/*` files | STAY (project-side unless explicitly uplift-substantive) |

### §3.6 Project-side artifacts (top-level governance)

All STAY in arxiv-sanity-mcp with cleanup-edits applied per Part C of the extraction plan:

- `CLAUDE.md` (project root) — cleanup-edit at line 36 doctrine load-point
- `AGENTS.md` — verify-only (no uplift mentions expected)
- `.planning/STATE.md` — restoration to v0.2 state
- `.planning/PROJECT.md` — cleanup-edit lines 15 + 133
- `.planning/LONG-ARC.md` — cleanup-edit line 103
- `.planning/ROADMAP.md` / `REQUIREMENTS.md` / `ECOSYSTEM-COMMENTARY.md` — verify
- `.planning/deliberations/INDEX.md` — remove migrated entries; add note pointing at new-repo's INDEX.md
- `.planning/spikes/` / `.planning/foundation-audit/` — STAY (substrate-evidence channels)
- `.planning/measurement/` / `.planning/milestones/` / `.planning/phases/` / `.planning/quick/` / `.planning/v1-MILESTONE-AUDIT.md` / `.planning/VISION.md` / `.planning/config.json` / `.planning/knowledge/` — STAY (project-side)
- `docs/adrs/` (all 4 ADRs) — STAY
- `docs/` (numbered design docs 01-11) / `docs/templates/` — STAY
- `src/` / `tests/` / `alembic/` / `pyproject.toml` etc. — STAY (project code; untouched)

---

## §4. Path-rewrite map (applied during extraction)

### Group A — In moved artifacts (now in new repo)

Self-references (strip the `gsd-2-uplift/` segment):

- `.planning/gsd-2-uplift/<X>` → `.planning/<X>`

STAY-side references (rewrite to absolute arxiv-sanity-mcp paths):

- `.planning/spikes/` → `~/workspace/projects/arxiv-sanity-mcp/.planning/spikes/`
- `.planning/foundation-audit/` → `~/workspace/projects/arxiv-sanity-mcp/.planning/foundation-audit/`
- `.planning/STATE.md` / `PROJECT.md` / `VISION.md` / `LONG-ARC.md` / `REQUIREMENTS.md` / `ROADMAP.md` / `ECOSYSTEM-COMMENTARY.md` / `v1-MILESTONE-AUDIT.md` → arxiv-sanity-mcp absolute (these refer to arxiv-sanity-mcp's governance docs in their original context)
- `.planning/measurement/` / `milestones/` / `phases/` / `quick/` / `knowledge/` → arxiv-sanity-mcp absolute
- `.planning/audits/2026-04-25-*` / `2026-04-26-*` / `2026-05-01-orchestrator-audit/` / `archive/` → arxiv-sanity-mcp absolute (STAYs)
- `.planning/deliberations/2026-04-25-*` / `2026-04-26-uplift-initiative-genesis-...` / `comparative-characterization-*` / `deployment-portability.md` / `local-gap-propagation-*` / `sequential-narrowing-*` / `spike-epistemic-*` / `v2-literature-review-features.md` → arxiv-sanity-mcp absolute (STAYs)
- `.planning/handoffs/2026-04-25-*` / `2026-04-26-post-wave-2-handoff.md` / `2026-05-01-extraction-planning-handoff.md` → arxiv-sanity-mcp absolute (STAYs at extraction; archive after Phase H)
- `docs/adrs/` / `docs/templates/` / `docs/01-` through `docs/11-` → arxiv-sanity-mcp absolute (entire `docs/` tree STAYs)

Pass mechanics: applied via sed (Pass 2a, backtick-prefixed) + perl (Pass 2b, bare; with negative lookbehind to avoid re-rewriting absolute paths).

### Group B — In arxiv-sanity-mcp artifacts that STAY

References to MOVEd artifacts → rewrite to new-repo absolute paths:

- `.planning/gsd-2-uplift/INITIATIVE.md` → `~/workspace/projects/gsd-2-uplift/.planning/INITIATIVE.md` (also pointer-stub left at moved-from path)
- Same pattern for `DECISION-SPACE.md` / `trajectory/cheerful-forging-galaxy.md` / `audits/2026-04-28-*` / `audits/2026-04-29-*` / `audits/2026-04-30-*` / `audits/2026-05-01-trajectory-replan-audit/` / `exploration/*` / `orchestration/*` / `wave-2/*`
- `.planning/deliberations/2026-04-27-*` / `2026-04-28-*` (MOVEd) → `~/workspace/projects/gsd-2-uplift/.planning/deliberations/...`
- `.planning/handoffs/2026-04-26-post-wave-4-handoff.md` / `post-wave-5-disposition-handoff.md` / `2026-04-27-post-stage-1-uplift-genesis-handoff.md` / `2026-04-28-*` (MOVEd) → `~/workspace/projects/gsd-2-uplift/.planning/handoffs/...`
- `.planning/audits/2026-04-27-stage-1-artifacts-audit-*` (MOVEd) → `~/workspace/projects/gsd-2-uplift/.planning/audits/...`
- `.planning/research/gemini-deep-research/READING-NOTES.md` → `~/workspace/projects/gsd-2-uplift/.planning/research/gemini-deep-research/READING-NOTES.md`

DUPLICATE artifacts: leave path unchanged; add bidirectional cross-reference.

---

## §5. DUPLICATE artifacts and bidirectional cross-references

Three artifacts are DUPLICATE (per their own frontmatter or per the extraction plan):

1. `.planning/RELATIONSHIP-TO-PARENT.md` (this repo) ↔ `~/workspace/projects/arxiv-sanity-mcp/.planning/gsd-2-uplift/RELATIONSHIP-TO-PARENT.md` (arxiv-sanity-mcp)
2. `.planning/EXTERNAL-VISION-CONTEXT.md` (this repo) ↔ `~/workspace/projects/arxiv-sanity-mcp/.planning/gsd-2-uplift/EXTERNAL-VISION-CONTEXT.md` (arxiv-sanity-mcp)
3. `.planning/deliberations/2026-04-30-phase-d-methodology-mismatch-and-trajectory-replan.md` (this repo) ↔ `~/workspace/projects/arxiv-sanity-mcp/.planning/deliberations/2026-04-30-phase-d-methodology-mismatch-and-trajectory-replan.md` (arxiv-sanity-mcp)

Sync-discipline: substantive edits should land on both copies; use bidirectional cross-reference to verify pair-coherence.

---

## §6. Audit-folder don't-dispatch flags

- `.planning/audits/2026-05-01-trajectory-replan-audit/` — Did NOT dispatch (Logan-disposed 2026-05-01). README.md flags this in the folder. The audit-of-audit infrastructure is preserved as substrate-shape evidence of closure-pressure-recurrence-at-meta-level.

---

## §7. Verification protocol applied

Per extraction plan §6.3:

- §6.3.1 Bidirectional grep for orphan paths — applied at extraction (Step 4 verification).
- §6.3.2 Fresh-context test — manual verification at Step 4.
- §6.3.3 Cross-reference resolution — bidirectional ls checks for DUPLICATE artifact pairs.
- §6.3.4 v0.2 resumption-readiness — verifies arxiv-sanity-mcp can resume Phase 12 plan-1 authoring without confusion.

---

## §8. Plan reference

The authoritative extraction plan is at `/home/rookslog/.claude/plans/sorry-i-also-meant-rippling-kettle.md`. It was authored 2026-05-08 by Claude Opus 4.7 at /effort max in fresh-context session executing the 2026-05-01 extraction-planning handoff (`~/workspace/projects/arxiv-sanity-mcp/.planning/handoffs/2026-05-01-extraction-planning-handoff.md`). Logan disposed via ExitPlanMode.

The plan accepts the handoff's stance discipline: no audit-of-the-plan; no recursion; operational mechanics. Single-author + in-session-collaboration fallibility caveat applies.
