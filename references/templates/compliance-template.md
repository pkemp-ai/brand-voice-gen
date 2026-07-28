# {{company}} — regulated-claims guardrails

**Hard constraints, not style preferences.** This file has its own owner, separate from
the marketing owner: **{{compliance_owner}}**. Voice rules elsewhere in this skill are
rule-plus-reason so the model can generalize; this file is absolute prohibitions —
generalize the *caution*, never the permission.

This template ships with structural categories only. The contents below must be filled
and approved by {{compliance_owner}} before the skill is used on public copy. Until
then, treat every category as "route, don't draft."

## Banned claim shapes

{{filled by compliance owner. Typical categories for this industry:}}
- {{e.g. yield/return implications, "safe", "guaranteed", "risk-free"}}
- {{e.g. forward-looking statements}}
- {{e.g. comparative claims about another party's regulatory standing}}
- {{e.g. anything that reads as investment/medical/legal advice}}

## Entity and jurisdiction precision

{{which legal entity offers what, where. Collapsing distinct entities into one brand
name is a legal error wearing a style error's clothes.}}

## Phrases that must be exact (not paraphrasable)

| Phrase | Context | Source of the required wording |
|---|---|---|
| {{verbatim phrase}} | {{where it appears}} | {{doc/approval reference}} |

## Required disclaimers by content type

| Content type | Disclaimer | Where it attaches |
|---|---|---|
| {{type}} | {{text or pointer}} | {{placement}} |

## Escalation rule

The skill declines to draft, and routes to {{compliance_owner}}, when a request involves:
{{list — e.g. anything touching banned claim shapes, new jurisdictions, unreleased
products, legal disputes}}.

A voice skill that knows its own limit beats one that guesses confidently.

**Residual risk, named:** this enforcement is prose the runtime model must read and
follow every time — a markdown skill has no structural way to catch a silently skipped
check. Human review before publish remains the backstop for regulated copy; this file
narrows what reaches that review, it does not replace it.

Last reviewed: {{date}} by {{name}}. Unreviewed after 6 months → treat all categories as
route-don't-draft.
