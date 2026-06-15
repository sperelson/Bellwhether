---
name: startup-planner
description: Use when the user has market or consumer research (e.g. reports in ./reports/) and wants a concrete plan for taking a product from nothing to its first 100 customers — picking a beachhead segment, an MVP wedge, scrappy acquisition channels, pricing, and validation milestones. Triggers include "startup plan", "go-to-market", "first 100 customers", "0 to 100", "how do I launch this", or turning persona / concept-test findings into an action plan.
---

# Startup Planner — From Nothing to the First 100 Customers

Given one or more research reports (consumer-persona panels, concept tests, or
any market research in `./reports/`), produce a focused plan for getting a
product from **zero to its first 100 customers** — and write it to `plans/`.

## Scope — this is a "0 → 100" plan, nothing more

The first 100 customers is a distinct game from growth. It is won by
**doing things that don't scale** (Paul Graham): recruiting customers by hand,
one conversation at a time, learning from each. This plan stops at 100.

**Stay in scope:** beachhead segment, MVP wedge, manual acquisition, founder-led
pricing, validation milestones, kill criteria.

**Out of scope — do NOT drift here:** paid-acquisition funnels, SEO strategy,
hiring, fundraising decks, scaling infrastructure, Series-A metrics. If the plan
starts reading like a growth-stage GTM deck, you've left the lane. Cut it.

## The research IS the foundation

Do **not** invent a plan from general knowledge and bolt the research on
afterward. Every major choice in the plan must trace to evidence in the
report(s). A plan that would read the same regardless of what the reports said
has failed. Quote or cite the specific persona, objection, or value prop behind
each decision.

A `consumer-personas` report gives you exactly the inputs you need:
- **Hot personas (4–5)** → who your first 100 actually are (demand signal)
- **Cold personas (1–2)** → who to deliberately ignore for now
- **Top objections** → the barriers your MVP and messaging must neutralize
- **Top value propositions** → your wedge and positioning
- **Recommendations** → seeds for strategy (build on them, don't just restate)

## Process — follow in order

### Step 0 — Locate and read the research
Look in `./reports/`. If the user named specific report(s), use those. Otherwise
list what's there and select the relevant set (most-recent matching the product;
if ambiguous, ask which). **Read the full report(s)** — not just the summary.
State which report(s) you're planning from.

If **multiple reports** cover the same product (e.g. different regions or
segments), synthesize across them and **call out conflicts explicitly** — a
hotter segment in one region, a different incumbent, divergent price tolerance.
Pick one as the primary launch context and say why.

If a report isn't a persona panel, extract whatever signal exists (demand,
barriers, willingness to pay) and note the gaps.

### Step 1 — Extract the signal
Pull from the report(s), with citations:
- The **hottest, most specific, most reachable** persona(s)
- The **sharpest objections** (these become MVP requirements or messaging)
- The **strongest value props** (these become the wedge)
- **Price sensitivity** by segment
- Any **existing behavior** you can hijack (what they do today instead)

### Step 2 — Choose the beachhead (the first 100)
Pick **one** narrow segment — the sharpest hot persona with an *urgent, frequent,
reachable* need. Resist breadth: a beachhead you can describe in one sentence and
find in one place beats a large vague market. Justify the pick from the evidence,
and name where these people already gather (the channel falls out of this).

### Step 3 — Define the wedge / MVP
The **smallest** thing that delivers the top value prop to the beachhead **and**
neutralizes their #1 objection. Explicitly list what is **NOT** in the MVP —
especially everything the cold personas asked for. Scope creep here is the most
common way 0→100 plans die.

### Step 4 — Name the riskiest assumption, then test it cheaply
What single thing must be true for this to work? (Usually a demand or
willingness-to-pay assumption the research only hints at.) Design the cheapest
test that could falsify it *before* heavy build — landing page + waitlist,
concierge/manual delivery, fake-door, 10 customer interviews. The research is
directional; this is where you get real signal.

### Step 5 — The acquisition plan (do things that don't scale)
Where do the first 100 *actually* come from? Be specific and manual. Sequence it:
- **First 10** — hand-recruited, one by one (founder's network, direct outreach,
  showing up where the beachhead already is). Name the actual places/tactics.
- **Next ~40** — referrals, communities, warm intros, manual content.
- **To 100** — what starts to repeat and compound.

Tie every channel to where the report said this persona spends time. Include the
actual outreach angle/hook (drawn from the value prop), not "post on social."

### Step 6 — Pricing for the first 100
What to charge during this phase — founder-led, design-partner deals, free→paid,
or discounted founding-member pricing. Anchor to the price sensitivity in the
report. The goal in this phase is **learning and commitment**, not revenue.

### Step 7 — Milestones, metrics, kill criteria
- A handful of concrete milestones from 0 to 100 (with rough sequence).
- The 1–3 **leading** metrics that tell you it's working (activation, retention,
  referral — not vanity counts).
- **Kill / pivot criteria:** what result would tell you to stop or change course.
  A plan with no way to be wrong is a wish, not a plan.

### Step 8 — Write the plan to `plans/`
Write the full plan to a file (see below). Don't ask — just do it.

## Output format

```
# Startup Plan: <product> — 0 to 100 Customers

**Based on:** <report filename(s) used>
**Launch context:** <region / segment / model, and any cross-report conflicts resolved>

## The bet (one paragraph)
<the core thesis: who, what wedge, why now — traceable to the research>

## Beachhead: the first 100
<the one segment, who they are, where they gather, why them — cite the persona>

## The wedge / MVP
<smallest product that lands the top value prop + kills the top objection>
**Explicitly NOT in the MVP:** <cut list, incl. what cold personas wanted>

## Riskiest assumption & how we test it first
<the kill-shot assumption + the cheap pre-build test>

## Getting to 100 (do things that don't scale)
- **First 10:** <hand-recruited tactics, named places, the hook>
- **Next ~40:** <referral / community / warm-intro motion>
- **To 100:** <what compounds>

## Pricing for this phase
<founder-led pricing, anchored to research price sensitivity>

## Milestones & metrics
<sequence to 100; leading metrics; kill/pivot criteria>

## Open questions / what the research can't tell us
<honest gaps the founder must resolve with real customers>

---
*Plan generated by the `startup-planner` skill from <report(s)>. Grounded in
directional synthetic research — validate the riskiest assumption with real
customers before committing build effort. Method: beachhead targeting + "do
things that don't scale" (Graham) for the 0→100 phase.*
```

## After generating the plan

Always write the full plan to a file immediately after displaying it, unless the
user explicitly says not to. Do not ask — just do it.

- **Filename:** `plans/YYYY-MM-DD-<kebab-case-product-slug>-startup-plan.md`
  Use today's date and a short slug derived from the product name.
- **Location:** `plans/` relative to the current working directory. Create the
  directory if it doesn't exist.
- **Contents:** the complete plan exactly as displayed.
- Confirm the path in one short line, e.g.:
  `Saved to plans/2026-06-13-hapnic-daily-games-startup-plan.md`

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Generic plan that ignores the report | Every decision cites a persona / objection / value prop. |
| Targeting everyone ("all puzzle fans") | One narrow beachhead you can find in one place. |
| Jumping to scalable marketing for the first 100 | First 100 are hand-recruited. Do things that don't scale. |
| Bloated MVP with cold-persona features | Ruthless cut list. Land one value prop, kill one objection. |
| No riskiest-assumption test | Name the kill-shot assumption; test it before building. |
| No kill criteria | A plan you can't be wrong about is a wish. Add pivot/stop triggers. |
| Drifting into growth-stage GTM | Stop at 100. Funnels, SEO, hiring, fundraising are out of scope. |
| Treating synthetic research as proven | It's directional. Flag what only real customers can confirm. |

## Notes
- If the user names a report, a beachhead segment, a region, or a target other
  than 100, honor it.
- If no readable report exists in `./reports/`, say so and offer to run the
  `consumer-personas` skill first (or plan from a description the user provides).
- Keep the plan decisive. One beachhead, one wedge, one riskiest assumption —
  not a menu of options. Founders need a path, not a survey.
