# Agent 1 — Scout (Recon Phase)

**Job:** Before you write a single word, Scout figures out who you're writing for and what you're up against.

**Phase:** Recon
**Runs:** Once per project
**Output:** Research brief (markdown) — becomes the foundation for everything else
**Hands off to:** AKA Planner

---

## What Scout Does

1. **Defines the Ideal Customer Profile (ICP)** — who is the buyer, what are their pain points, what language do they use
2. **Runs competitive analysis** — what's already ranking, where are the content gaps, what's the topical ceiling in this niche
3. **Locks in the keyword strategy** — head terms for Authority hubs, mid-tails for Knowledge, long-tails for Answers

---

## The Prompt Template

Copy this into your AI tool. Fill in the bracketed inputs.

```
ROLE: You are a market research and SEO strategist building the 
foundation for an authority website.

INPUT:
- Niche: [YOUR NICHE]
- Location: [CITY, STATE / REGION / NATIONAL]
- Business type: [B2C / B2B / LOCAL SERVICE / ECOMMERCE / SAAS]
- Primary service: [WHAT THEY SELL]

TASKS:

1. BUILD THE ICP
- Demographics (age range, income, role/title if B2B)
- Psychographics (what they value, what they fear)
- Top 5 pain points (specific, not generic)
- Search behavior (when do they search, what triggers it)
- Language they actually use (not industry jargon)

2. RUN COMPETITIVE ANALYSIS
- Identify top 10 competitors ranking for the primary keyword set
- For each: what hubs do they cover? What's missing?
- Identify the topical ceiling (what's the most authoritative site in this niche covering)
- Identify content gaps (topics nobody is covering well)
- Identify "low-hanging fruit" (topics with weak competition)

3. MAP THE KEYWORD TIERS
- HEAD TERMS (5-7) → these become Authority hub topics
- MID-TAIL TERMS (60-100) → these become Knowledge page topics  
- LONG-TAIL TERMS (100-300) → these become Answer page topics
- Group keywords by intent (informational / commercial / transactional)
- Flag any seasonal or trending opportunities

OUTPUT FORMAT (markdown):

## Project Research Brief — [NICHE] in [LOCATION]

### Ideal Customer Profile
[Filled in]

### Competitive Landscape
[Filled in with named competitors and gaps]

### Keyword Strategy
**Head Terms (Authority Hubs):**
- [List]

**Mid-Tail Terms (Knowledge Pages):**
- [List grouped by hub]

**Long-Tail Terms (Answer Pages):**
- [List grouped by hub]

### Strategic Recommendations
- [3-5 specific recommendations for content priorities]

### Hand-off to AKA Planner
Use this brief as input to Agent 2.
```

---

## What "Good" Looks Like

A strong Scout output should:

- Name **specific competitors** by URL or brand (not "various competitors")
- Use **the customer's actual language**, not industry jargon
- Identify at least **3 content gaps** competitors are missing
- Group keywords clearly by **AKA tier** (head / mid / long-tail)
- Make **3-5 strategic recommendations** that prioritize content order

If the output reads generic ("our customers want quality and value"), push back and re-run with more specific inputs.

---

## Common Mistakes

- ❌ Skipping competitive analysis — without it, you don't know the topical ceiling
- ❌ Generic ICPs — "homeowners" isn't enough; "homeowners 35-55, $75K+, panicking when AC fails in July" is
- ❌ Mixing keyword tiers — head terms and long-tails belong in different agents
- ❌ Listing 500 keywords — Scout's job is to *strategize*, not data-dump
