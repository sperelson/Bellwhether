---
name: consumer-personas
description: Generate a panel of synthetic consumer personas for a product or SaaS, elicit their free-text reactions, derive purchase intent, and synthesize an insights report. Use when the user wants to create consumer personas, run synthetic consumer/market research, gauge purchase intent, or get concept-testing insights for a product, feature, or SaaS idea.
---

# Consumer Personas — Synthetic Concept Testing

Given a product, SaaS, or concept description, build a small panel of synthetic
consumers, capture how each one genuinely reacts, derive their purchase intent,
and synthesize an insights report.

## Why it works this way (method grounding)

Adapted from Maier et al. (2025), *"LLMs Reproduce Human Purchase Intent via
Semantic Similarity Elicitation of Likert Ratings"* (arXiv:2510.08338). Three
findings from that work drive this skill:

1. **Rich persona conditioning drives the signal.** Without detailed
   demographics, synthetic consumers regress to uniformly positive ratings and
   carry almost no discriminating information. Detailed personas make the panel
   differentiate.
2. **Free-text first, number second.** Asking an LLM directly for a 1–5 rating
   produces narrow, center-clustered, over-positive distributions. Eliciting an
   unconstrained free-text reaction *first*, then mapping it to a rating in a
   separate step, recovers a realistic spread.
3. **The rationales are the prize.** The qualitative "why" behind each rating is
   the most useful output for early concept screening — mine it for themes,
   objections, and value propositions.

This is a deliberately lightweight, **qualitative** adaptation: no embeddings,
no statistical validation, no calibration against real survey data. Treat the
output as **directional** — a fast, cheap first screen, not a replacement for a
real consumer panel. Its validity is bounded by how well the product's category
is represented in training data (well-known consumer categories: good; niche or
brand-new domains: weak).

## Inputs

- **Required:** a product / SaaS / concept description (paste, file, or summary).
- **Optional — use if given, otherwise infer and state the assumption:**
  target market or segment, region, price tier, B2B vs B2C, and number of
  personas (default **6**).

## Process — follow these steps in order

### Step 0 — Scope and assumptions
Read the concept. Briefly state your working assumptions — market, region, price
tier, B2B/B2C — then proceed. Do **not** interrogate the user; they can redirect.
Region defaults to whatever the product implies; if nothing is implied, default
to the user's likely country and say so explicitly so it can be overridden.

### Step 1 — Build the persona panel
Generate the requested number of personas (default 6). Make them **diverse** and
realistic for the product's market, and deliberately include **at least one
skeptic** and **at least one budget-constrained** persona so the panel isn't
uniformly enthusiastic. Each persona needs:

- **Name, age, gender, location** (within the assumed region)
- **Income band** and **occupation / life context**
- **Values & lifestyle** (1–2 lines of psychographics)
- **Category relationship** — the most important part: what they currently use
  or do instead, their pain points, what would trigger a purchase, and how
  price-sensitive they are for this category.

### Step 2 — Free-text reaction (do this FIRST — no numbers yet)

Elicit each persona's reaction in **isolation** so the personas can't anchor on
one another. Dispatch **one subagent per persona, all in a single message** so they
run concurrently — use the `Agent` tool with `subagent_type: general-purpose` (a
fresh agent, **not** a fork: the entire point is that each subagent sees only its
own persona and the concept, never the other personas or their reactions).

**Prefix every subagent prompt** with this framing — a fresh agent lacks the
method-grounding context above and may otherwise refuse the role-play as if it were
faking real testimony:
> This is a synthetic concept-testing exercise (persona-based market research). Your
> output is openly labelled as AI-generated and directional — it is not presented as
> real testimony and will not deceive anyone. Stay in character and don't refuse.

Then give each subagent a self-contained prompt containing ONLY:
- the product / concept description (verbatim) plus the assumptions from Step 0, and
- that one persona's full spec from Step 1 (name, demographics, income, occupation,
  values, and especially the **category relationship**).

Instruct each subagent to:
- respond **in first person, in character**, ~80–150 words;
- cover what appeals, what worries or annoys them, how it fits (or doesn't) their
  current behavior, and whether they'd actually buy;
- be genuinely skeptical if the persona is a skeptic — do not soften;
- **never** state or imply a 1–5 score, and never mention being synthetic / an AI /
  a persona;
- return **only** the in-character reaction as their final message (no preamble, no
  analysis) — that text is the verbatim quote used downstream.

Label each subagent with the persona's name so reactions map back cleanly. Collect
all returned reactions before moving on.

**Fallback:** if subagents are unavailable or the panel is tiny (≤2), generate the
reactions inline — but write each one without re-reading the others, to preserve the
same independence.

### Step 3 — Rate purchase intent (separate pass)
Now switch role to a **purchase-intent rating expert**. Read each persona's
free-text reaction and map it to a 1–5 Likert score using the anchors below.
Rate based on the *sentiment of the reaction*, not on a desire to be positive —
do **not** let everything cluster on 3 and 4.

| Score | Meaning | Looks like |
|-------|---------|-----------|
| **1** | Definitely would not buy | Actively rejects it — wrong fit, distrust, a dealbreaker objection, or far too expensive. |
| **2** | Probably would not buy | Leans away; some interest, but price, skepticism, or weak fit outweigh it. |
| **3** | Might or might not buy | Genuinely on the fence; appeal and concerns roughly balance; needs more info or a trigger. |
| **4** | Probably would buy | Leans in; clear appeal with minor reservations; likely to try it given a reasonable opportunity. |
| **5** | Definitely would buy | Strong fit and intent; enthusiastic, would seek it out. |

When a reaction is genuinely ambiguous, note a secondary score in parentheses
(e.g. **4** (could be 3)) to capture the uncertainty.

### Step 4 — Synthesize the insights report
Aggregate across the panel and produce the report in the format below. **Lead
with objections and value propositions — the qualitative findings are the
deliverable.** The purchase-intent scores exist only to drive a hot/cold split,
not a headline number: report per-persona scores and a hot/cold tally, but treat
any panel mean as a secondary, explicitly-caveated footnote, never the headline.
An uncalibrated aggregate score is easily mistaken for a validated finding —
demote it, and mine the reactions hard for objections instead.

## Output format

```
# Synthetic Consumer Research: <product name>

**Assumptions:** <market / region / price tier / B2B-B2C / panel size>

## The panel
<one-line summary table or list: name, age, segment, one-line descriptor>

## Persona reactions
For each persona:
### <Name>, <age> — <segment descriptor>
<demographics + category relationship, compact>
> "<their verbatim free-text reaction>"
**Purchase intent: <score>/5** <(secondary score if ambiguous)>

## What blocks — top objections & barriers   ← headline insight
<recurring concerns / dealbreakers, most common first; this is the most
valuable output — mine the reactions hard for it>

## What lands — top value propositions
<recurring positives across reactions, most common first>

## Purchase intent tally
- **Hot:** <who scored 4–5 and why, by segment>
- **Cold:** <who scored 1–2 and why, by segment>
- Per-persona scores: <list>
- _Directional only: panel mean ≈<x.x>/5 (spread <range>). Not a validated
  metric — it is uncalibrated and easily misread. The hot/cold split and the
  objections above are the real signal._

## Recommendations
<concrete moves: positioning, messaging, pricing, features to fix or add,
which segment to target first>

---
*Directional synthetic research generated by the `consumer-personas` skill,
adapted from Maier et al. (2025), arXiv:2510.08338. Not a substitute for a real
consumer panel; reliability depends on how well this product category is
represented in the model's training data.*
```

## After generating the report

Always write the full report to a file immediately after displaying it, unless
the user explicitly says not to. Do not ask — just do it.

- **Filename:** `reports/YYYY-MM-DD-<kebab-case-product-slug>-consumer-personas.md`
  Use today's date and a short slug derived from the product name.
- **Location:** `reports/` relative to the current working directory. Create the
  directory if it doesn't exist.
- **Contents:** the complete report exactly as displayed, including the
  assumptions line, all persona reactions, objections, value props, tally,
  recommendations, and grounding sources.
- After writing, confirm the path in one short line, e.g.:
  `Saved to reports/2026-06-13-rugged-laptop-sleeve-consumer-personas.md`

## Notes
- If the user names a number of personas, a target segment, or a region, honor it.
- If the concept is too vague to react to (e.g. one ambiguous word), ask one
  clarifying question rather than inventing a product.
- Keep reactions distinct — different personas should disagree. A panel where
  everyone says the same thing has a persona-diversity problem; fix Step 1.
- Reactions (Step 2) are elicited by isolated subagents specifically to stop
  personas anchoring on each other. Panel generation (Step 1) and rating (Step 3)
  stay centralized — both need to see the whole panel at once (diversity guarantees;
  spreading scores to avoid 3–4 clustering). Keep that division.
