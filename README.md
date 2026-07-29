# brand-voice-gen

Builds an installable brand-voice skill for a company. Researches the public footprint,
scores it on a versioned six-dimension rubric, calibrates targets with you, captures your
red-line edits on co-produced examples, and emits a complete `<company>-voice/` skill
folder.

The pitch is diagnosis + repeatability. You get: where the company's writing actually
sits (with sample sizes and a measured noise floor), an empirical kill list from its own
tells, and a skill whose examples came from your corrections, not from a model's
imagination.

Your time: 60–75 minutes per company. Research runs unattended.

## Install

From wherever this repo lives:

```bash
ln -s "$(pwd)" ~/.claude/skills/brand-voice-gen
```

New sessions pick it up automatically. No agent install needed — the researcher runs as a
general-purpose subagent from `agents/footprint-researcher.md`.

### Where it loads

- **Local Claude Code sessions** (CLI or desktop, any project) read `~/.claude/skills/`;
  symlinked skill directories are supported.
- **Cowork and cloud sessions (including routines) do NOT read `~/.claude/skills/`.**
  Enable the skill for your claude.ai account (Desktop app sidebar → Customize, or the
  skills settings on claude.ai), or for cloud sessions commit it to the target repo's
  `.claude/skills/`.

The pipeline installs its *output* too (Phase 5 symlinks `<slug>-voice/` into
`~/.claude/skills/` or the client project's `.claude/skills/` — it asks which).

## Run

In any Claude Code session:

> build a brand voice skill for acme.com

or invoke `/brand-voice-gen`. It asks a short batch of questions (whose voice, whether
your current site sounds the way you want, regulated-or-not, competitors, channels, who
has final say), then researches on its own while you gather 3–5 pieces of writing you
love and 1–2 you hate — those are required before target-setting starts.

## What it emits

```
<company>-voice/
  SKILL.md              # we-are/we-are-not, hard filters, self-check, exclusions
  profile.yaml          # numeric spine: observed + targets + σ + n, maintenance plan
  references/
    rubric-v1.md        # the anchors — shipped so the skill can run its own checks
    tone-by-channel.md
    lexicon.md
    examples.md         # before + diff + why, from your red-lines
    compliance.md       # regulated companies only, separate owner
```

Work-in-progress files land in `brand-voice-gen-work/<slug>/` — keep them; the quarterly
drift check re-scores the archived corpus.

## Layout

```
SKILL.md                        # the orchestrator (5 phases)
agents/footprint-researcher.md  # subagent prompt for the public-footprint sweep
references/rubric-v1.md         # six dimensions × five anchors + scoring procedure
references/templates/           # emission templates
```

## Design notes

- Scoring is rubric-constrained and versioned, not "deterministic." Per-passage scores
  snap to anchors; every threshold derives from a measured test–retest σ.
- AI text is never silent source material. Generated drafts enter examples only as
  "before"; an "after" becomes canon only past an edit-depth gate. Ship gate requires
  ≥2 shipped human pieces.
- No planted errors, ever — every draft is a genuine attempt. After each review round
  the builder runs its own kill-list and we-are-not checks against its drafts and openly
  surfaces anything the user missed. Rubber-stamping is structurally blocked anyway: an
  approved-untouched draft never becomes a teaching example (edit-depth gate), so
  approve-everything cannot ship.
- Plain in chat, precise on disk: the conversation assumes a non-technical marketer
  (no σ, no jargon — anchor labels and high/medium/low confidence); full statistics
  live in the phase files and profile.yaml, shown on request.
- Design doc + adversarial review history: session of 2026-07-28.
