# rubric-v1 — six-dimension voice scoring

Versioned scoring instrument. The emitted skill carries a copy; drift checks must pin this
version. If you change an anchor, this becomes rubric-v2 and old profiles are not
comparable to new ones.

## How to score — procedure

1. Read one passage. Score all six dimensions before moving to the next passage.
2. **Snap to the nearest anchor: {0, 25, 50, 75, 100}.** No intermediate per-passage
   values — per-passage precision beyond the anchors is false precision. Finer resolution
   emerges from aggregation only.
3. **Evidence quote required** per dimension per passage — the phrase that put it at that
   anchor. No quote, no score.
4. Score each dimension against ITS anchors only. The dimensions correlate in real text
   (halo risk: an energetic passage reads as playful and warm). A passage can be formal
   AND direct AND warm. Fight the halo by locating the anchor evidence separately per
   dimension.
5. Skip passages tagged `wire-boilerplate` or `ats-boilerplate` — they carry other
   organizations' house styles.
6. **Two passes, always, at build time.** Second pass with passage order shuffled, scored
   fresh without consulting pass 1. Then:
   - final per-passage score = pass 1 (pass 2 exists to measure noise, not to average)
   - σ per dimension = stdev(pass1 − pass2)/√2 across passages, rounded to integer
   - disagreement rate per dimension = fraction of passages where pass1 ≠ pass2
   - **disagreement rate > 20% → mark the dimension `unstable: true`** and multiply its
     downstream thresholds by 1.5. (On anchor-snapped scores, differences are multiples
     of 25, so a σ cutoff barely fires — at 46% disagreement σ is still only ~12. The
     rate is the honest instability trigger; σ remains the unit for comparison bars.)

## Aggregation

- Median per surface per dimension. Report n with every median.
- Spread = IQR **within surface only**. High within-surface IQR = genuine inconsistency
  finding. Between-surface deltas = tone-flex data, never "inconsistency."
- The profile's headline numbers are the **home register's** medians. Other surfaces are
  reported as offsets from home.

## Scoring row format

```
P07 (blog, 2025-11, presumed-human)
  formality:   50 — "You can wire this up in about ten minutes."
  playfulness: 25 — "…which is less fun than it sounds."
  warmth:      50 — "If you get stuck, we're one email away."
  directness:  75 — "Skip the annual plan. Start monthly."
  tech_depth:  50 — "webhooks fire on every state change"
  energy:      50 — mixed lengths, one short punch sentence
```

---

## Dimension 1 — Formality

Register of the language itself: grammar completeness, contraction use, lexical register.
NOT directness (you can be casually evasive or formally blunt) and NOT technical depth.

- **0 — street-casual.** Slang, sentence fragments as default, deliberate lowercase,
  emoji in prose, meme cadence. *"ngl this feature slaps. zero setup."*
- **25 — conversational.** Contractions everywhere, loose grammar accepted, direct
  address, jokes allowed, reads like a good Slack message. *"Here's the thing — you
  don't need another dashboard."*
- **50 — professional-conversational.** Contractions yes, slang no; complete sentences
  dominate; the default register of good B2B blogs. *"You can connect your data in a few
  minutes, and you don't need an engineer to do it."*
- **75 — formal business.** Few or no contractions; precise, complete syntax; third
  person common; enterprise proposal register. *"Organizations can configure access
  controls at the workspace level."*
- **100 — ceremonial/legal.** Hedged, qualified, boilerplate-shaped; disclaimers and
  filings. *"The Company makes no representations or warranties with respect to…"*

## Dimension 2 — Playfulness

Solemnity vs play: humor, wordplay, irreverence. NOT energy (hype can be humorless) and
NOT warmth (care can be grave).

- **0 — solemn.** Zero levity; incident-report or condolence register. *"We are aware of
  the issue and are investigating."*
- **25 — serious with a light touch.** Occasional dry aside; wit never leads.
  *"…which is less fun than it sounds."*
- **50 — balanced.** Wit welcome where it lands, never at the reader's expense; the joke
  supports the point. *"Your CRM shouldn't need a CRM."*
- **75 — playful default.** Puns, asides, running bits; personality leads and information
  follows close behind.
- **100 — comedic brand.** The humor IS the brand; absurdism, irreverence toward the
  category and itself.

## Dimension 3 — Warmth

Relational temperature toward the reader: acknowledged and cared for vs processed. NOT
playfulness, NOT enthusiasm about the product (that's energy).

- **0 — clinical.** Machine-neutral; spec-sheet register; the reader is not present in
  the text. *"The API supports batch operations up to 10,000 records."*
- **25 — courteous.** Polite but impersonal; service-desk professional. *"Please contact
  support for further assistance."*
- **50 — friendly-professional.** Reader acknowledged as a person; help offered plainly.
  *"If you get stuck, we're one email away."*
- **75 — warm.** Empathy named, relationship explicit, "we/you" relational framing;
  feelings acknowledged. *"Migrations are stressful. We'll be on the call with you when
  you cut over."*
- **100 — effusive.** Affectionate, exclamatory care; customer-love register; can tip
  into gushing.

## Dimension 4 — Directness

How straight the claim travels: hedging, qualification, willingness to state and to
disagree. NOT formality and NOT energy.

- **0 — circumspect.** Passive constructions, stacked qualifiers, claims dressed as
  possibilities. *"It may be worth considering whether, in some cases…"*
- **25 — diplomatic.** Softened claims, both-sides framing, disagreement implied rather
  than stated. *"While there are benefits to X, some teams prefer Y."*
- **50 — clear.** Claims stated plainly with ordinary politeness; hedges only where
  uncertainty is real. *"For most teams under 50 people, X is the better choice."*
- **75 — leading.** Opens with the conclusion; imperatives; minimal hedging; will tell
  the reader they're doing it wrong, politely. *"Skip the annual plan. Start monthly."*
- **100 — blunt.** Confrontational; challenges the reader and names competitors' failures
  without softening. *"Your agency is billing you for dashboards nobody opens."*

## Dimension 5 — Technical depth

Assumed domain expertise: vocabulary and concepts the reader is expected to hold. NOT
formality.

- **0 — layperson.** No domain terms; analogies carry everything. *"It's like a filing
  cabinet that organizes itself."*
- **25 — category-aware.** Common category terms used and explained on first use.
  *"…a CRM (where your customer records live)…"*
- **50 — industry.** Category vocabulary unexplained; concepts assumed; ordinary B2B
  practitioner register. *"Sync your pipeline stages before the attribution window
  closes."*
- **75 — practitioner.** Architecture, APIs, specs, tradeoffs discussed natively;
  assumes the reader builds or operates the thing. *"Webhook retries are exponential
  backoff, capped at 24h; dedupe on event_id."*
- **100 — specialist.** Research or spec-grade; formal notation, standards citations;
  written for experts only.

## Dimension 6 — Energy

Pace and urgency of the prose: sentence length, verb activity, exclamation pressure. NOT
playfulness, NOT warmth.

- **0 — still.** Long, measured sentences; no urgency; contemplative documentation
  register.
- **25 — calm.** Even pace; unhurried; confident without pushing.
- **50 — moderate.** Varied sentence lengths; occasional short punch sentence; forward
  motion without sweat.
- **75 — brisk.** Short sentences dominate; active verbs; urgency present; launch-post
  register. *"Ship it today. Measure it tomorrow."*
- **100 — high-octane.** Exclamation marks, all-caps moments, CTA-dense, countdown
  pressure; hype register.

---

## Known correlations (halo warning)

Observed in practice: energy↑ pulls playfulness and warmth scores up; formality↑ pulls
directness scores down. These are scorer biases, not text properties. When two dimensions
land on the same anchor with the same evidence quote, re-examine — each score needs its
own evidence.

## Off-manifold targets

At calibration, run a **per-passage** check — against each scored passage's six-score
vector, never against the medians (the median is a blend that may itself match nothing).
If no single passage is within 2 anchor steps on at least 4 of 6 dimensions of the target
vector, warn the user: no observed writing looks like this combination, it may be hard to
generate consistently, and Phase 4 will stress-test it. Capture their confirmation.
