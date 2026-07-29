# brand-voice-gen — system design v2 (post adversarial review)

> **Build errata (v1.1, post implementation review):** the build supersedes this doc on
> four details. (1) Instability trigger is disagreement rate > 20%, not a σ cutoff — σ
> cutoffs barely fire on anchor-snapped scores. (2) Reconciliation compares the median of
> n canon afters at max(2σ/√n, 10) — the design's bare 2σ was the wrong standard error.
> (3) Phase 5 ends with validating AND installing the emitted skill. (4) The edit-depth
> ratio is pinned: (insertions+deletions) ÷ longer text's word count, via difflib.
>
> Project renamed voice-forge → brand-voice-gen at publication.
>
> **v1.3:** canary drafts REMOVED (user decision from live client use: planted errors
> read as a gotcha, even disclosed). Replaced with an open self-scan — after each
> review round the builder runs the kill-list/we-are-not checks on its own drafts and
> discloses hits as its own misses. Rubber-stamping remains structurally defended by
> the edit-depth gate + ship gate: approve-everything cannot ship.
>
> **v1.2:** plain-language conversation layer (jargon and statistics stay in files;
> chat speaks anchor labels + high/medium/low confidence). Two-beat kickoff with
> loved/hated homework gathered during research; maintenance owner/cadence moved to
> Phase 5; canary mechanism disclosed at kickoff (drafts stay secret); kill list
> reviewed bulk-with-exceptions; 2–4 example channels natively (3 drafts/channel in
> round 1 when only 2).

## Goal
A system that builds structured, AI-appropriate brand-voice skills for a company through interaction with a user. End state: an emitted, installable brand-voice skill folder. Pitch: **measured diagnosis + repeatability across clients** — examples are co-produced with the user, not manufactured for them.

## The shape (unchanged)
- A **skill** (`brand-voice-gen`) orchestrating in the main loop (calibration + approval are interactive; subagents can't talk to the user).
- **One subagent: footprint researcher** (fan-out reading, returns evidence pack).
- Versioned scoring rubric as a reference file + emission templates.
- **File discipline:** every phase writes its output to disk on completion; Phase 5 assembles from files only, never from conversation memory.

## Amended ground rules (explicit carve-outs to the session standards)
1. **Contamination rule, amended:** AI text may never be *silent* source material. It may appear in an example pair only as the "before", or as an "after" that clears an edit-depth gate — because a model-draft→human-correction *diff* is dense human signal targeting exactly the residual the skill corrects. The diff is the payload; unedited AI text is never canon.
2. **"Deterministic" renamed:** the spine is **rubric-constrained, versioned scoring**. All thresholds derive from a measured noise floor, not asserted numbers.

## Pipeline

### Phase 0 — Kickoff (~5 min, interactive)
- Whose voice: company vs founder register (two skills, never blended).
- **Does the current public footprint represent the voice you want?** If no ("disowned footprint": mid-rebrand, agency-written site), the footprint feeds only negative evidence (kill list, we-are-not) and the positive spine comes from user-pasted exemplars + unanchored calibration.
- **Regulated?** If yes: emit `references/compliance.md` stub with named owner; self-check consults it; named in exclusions.
- Competitor set (feeds overlap-phrase detection).
- **Paste 3–5 pieces you love and 1–2 you hate** (any format). Cheapest input in the system; loved pieces are human-selected positive canon, hated pieces seed the kill list. Required, not optional.

### Phase 1 — Footprint sweep (autonomous)
Domain in → evidence pack out: 25–40 passages tagged by surface (homepage/product, blog, docs/help, PR, careers; LinkedIn only if reachable — it's auth-walled and the most-likely-AI surface). Degrade gracefully per surface; detect language, score primary language only.
**Authorship gate:** per-passage AI-tell score + date heuristic (pre-2023 / Wayback = presumed clean) + 2-minute user attestation ("which surfaces are human-written?"). Contaminated surfaces → negative evidence only; never seed lexicon, pairs, or the positive spine.
**Thin-footprint gate:** below minimum corpus (~15 passages / 3 surfaces), skip or low-confidence-flag the numeric spine and weight calibration + pasted exemplars instead. Print n next to every number, always.

### Phase 2 — Rubric-constrained scoring
Six bipolar dimensions, 0–100, five written behavioral anchors each (formality, gravity↔playfulness, warmth, directness, technical depth, energy). Anchor-matching with required evidence quote; median aggregation.
- **Within-surface spread only.** Between-surface deltas are reported as tone-flex (that's what they are), never as "inconsistency." Inconsistency = high spread *within* one surface.
- **Home register:** calibration runs against a declared primary surface (usually blog or product pages) with per-surface offsets — no corpus-wide phantom blend. Wire-service PR and ATS careers boilerplate are tagged and excluded from the spine.
- **Noise floor:** score the corpus twice at build time; record test–retest σ per dimension in profile.yaml. Every downstream threshold = ~2σ, not a made-up constant. Pin the scorer model version in profile.yaml.

### Phase 3 — Calibration (interactive; honest budget 30–40 min)
Observed vs target per dimension, targets moved with a one-line reason each. We-are/we-are-not pairs and kill list arrive pre-seeded from evidence (loved/hated pieces + clean footprint + observed tells) with recommendations. Per-company **trigger exclusions** captured here (2 min). Warn when a target combo sits far off the observed manifold (dimensions correlate; an unreachable combo → systematic Phase 4 misses).

### Phase 4 — Co-produced examples (red-line capture)
For 3 channels the user cares about: generate a draft at target profile → user approves/edits/rejects.
- **Stored as before + diff + why.** The "after" becomes canon only above an edit-distance floor; below it, the pair doesn't count toward the ship gate.
- **Canary drafts:** ~1/3 of drafts carry a deliberate profile violation. Approving one untouched triggers a pause ("this one broke rule X — look again"), which defends against approval fatigue.
- **Rejections are data:** each rejection captures a why and, on repeat, triggers targeted re-calibration of the offending dimension.
- **Reconciliation pass:** after approval, score the user's *edited* texts with the Phase 2 scorer. Where edited-pair scores diverge >2σ from a target: "your edits say 80, your slider says 65 — which is right?" Update the profile accordingly. Sliders and examples must agree before emission.
- Ship gate: ≥6 pairs total, of which ≥2–3 from genuine shipped human copy (the loved pieces).

### Phase 5 — Emission
Assembly from phase files. Honest about generation: tone-by-channel prose and lexicon reasons are constrained generation from scored data, reviewed by the user — numbers render mechanically via inlined anchor text.
```
<company>-voice/
  SKILL.md                  # we-are/we-are-not, kill list, self-check, triggers + exclusions
  profile.yaml              # spine + test-retest σ + rubric & scorer-model versions + n per number
  references/
    rubric-vX.md            # the anchors — shipped, so the skill can actually run its checks
    tone-by-channel.md      # home register + per-surface offsets + calibration deltas
    lexicon.md
    examples.md             # before + diff + why; canon-flagged afters only
    compliance.md           # only if regulated; named owner
```
**Acceptance = the ship checklist verbatim:** baseline-vs-skill diff on five real requests, tested on more than one model tier.

## The emitted self-check (revised)
- **Always-on (every draft, cheap):** kill-list scan + we-are-not scan.
- **Qualitative anchor-matching (not numeric self-scoring):** nearest anchor per dimension; if ≥2 dimensions land off-quartile from target → revise once, then surface to the user. No per-draft 0–100 self-grading — single-run self-scoring noise (±10–15 pts) makes a 15-point flag a coin flip.
- Numeric thresholds, where used, are calibrated at install time by scoring examples.md on the runtime model (absorbs cross-model offset).

## Drift detection (demoted from headline to diagnostic)
Quarterly re-run is a **paired comparison**: re-score the *original* corpus alongside the new one in the same run with the pinned rubric — model and corpus effects cancel; report deltas against recorded σ. Never per-surface drift claims at n≈5. Named owner and cadence set at emission (operator service vs client-run).

## Positioning (revised, fair)
The existing brand-voice plugin's `generate-guidelines` accepts pasted documents with zero MCP auth and, with `enforce-voice`, already covers on-brand generation. brand-voice-gen's genuinely novel surface: **portable installable skill artifact + numeric diagnosis with a measured noise floor + calibration-first interaction + red-line capture with edit-depth enforcement.** Where internal platforms are connected, the plugin's discover-brand agent slots in as a Phase 1b feeder rather than being rebuilt.

## Time budget (honest)
~60–75 min of user time: kickoff 5–10, calibration 30–40, examples 20–25. Research runs unattended. Still a fraction of hand-curating a skill file; the pitch is the diagnosis and the repeatability, not "45 minutes."
