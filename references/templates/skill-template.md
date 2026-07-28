---
name: {{slug}}-voice
description: >
  Applies the {{company}} brand voice to any customer-facing words — web copy, emails,
  social posts, blog drafts, sales collateral, press language, product microcopy. Also
  applies when reviewing or editing existing copy. Triggers on "write", "draft",
  "rewrite", "make this sound like us", "is this on-brand", "this reads too AI", "too
  jargony", "clean up this copy", or any mention of {{company}}'s brand voice or tone.
  Not for {{exclusions_short_list}}.
metadata:
  owner: {{owner}}
  compliance-owner: {{compliance_owner_or_none}}
  version: v1
  last-verified: {{date}}
  built-by: brand-voice-gen v1 · rubric-v1 · scorer {{scorer_model_id}}
  sources: {{source_urls}}
---

# {{company}} voice

{{two_sentences: what this brand sounds like, and the one rule that governs everything else}}

Voice is constant. Tone flexes by channel — see
[references/tone-by-channel.md](references/tone-by-channel.md).

## We are / we are not

| We are | We are not |
|---|---|
{{4-7 rows from Phase 3. Format per row:}}
| **{{attribute}}** — {{how it shows up}} | **{{guard}}** — {{the line never crossed}} |

Two or three attributes lead in any given piece. Never all of them at maximum.

## Hard filters

Words and patterns that never appear, even in a first draft:

{{kill_list — literal words/phrases from Phase 3, comma-separated or listed}}

Pattern kills (the first three are universal AI-tell hygiene, kept regardless of
footprint; the rest are this company's own observed patterns):
- Compound verb chains of three or more
- Preamble verbs before the actual content ("Established…", "Leveraged X to…")
- The same idea restated in different words
{{additional pattern kills from Phase 3/4 evidence}}

## Voice profile

The numeric spine lives in [profile.yaml](profile.yaml); the scoring anchors in
[references/rubric-v1.md](references/rubric-v1.md). Targets (home register:
{{home_register}}):

{{one line per dimension: formality {{target}} · playfulness {{target}} · warmth {{target}}
· directness {{target}} · tech_depth {{target}} · energy {{target}}}}

## Lexicon

→ [references/lexicon.md](references/lexicon.md)

## Examples

→ [references/examples.md](references/examples.md) — before/diff/why pairs from real
red-lines. The annotations carry the lesson; the samples are illustrations, not templates.

{{if regulated:}}
## Regulated claims

Hard constraints, not style preferences. Read before drafting any public copy:
[references/compliance.md](references/compliance.md). When a request touches a
constrained claim area, draft nothing — route to {{compliance_owner}}.

## Does not apply to

{{exclusions from Phase 3, one line each with destination:}}
- {{content_type}} → {{owner/destination}}

## Self-check before returning copy

Always, on every draft:
1. Scan for every hard-filter word and pattern. None survive.
2. Scan against each "we are not" guard. None crossed.
{{if regulated:}}3. Nothing touches a constrained claim area without routing.

Anchor check (qualitative — no numeric self-grading):
4. For each of the six dimensions, find the nearest anchor in
   [references/rubric-v1.md](references/rubric-v1.md) for this draft. Judge against
   target + `runtime_offsets` from [profile.yaml](profile.yaml). If TWO or more
   dimensions sit a full anchor step (≥25) off: revise once, then surface the tension to
   the user instead of silently revising again.
   *(Running on a new model or environment for the first time? Re-derive
   `runtime_offsets`: score examples.md's canon entries once, offset = median − target
   per dimension, update profile.yaml.)*
5. Numbers where numbers exist; a stated gap where they don't.
6. Read it aloud: person, not press release.
