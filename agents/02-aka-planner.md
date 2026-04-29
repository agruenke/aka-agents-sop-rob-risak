# Agent 2 — AKA Planner (Plan Phase)

**Job:** Take Scout's research brief. Apply the AKA SEO Wireframe framework. Produce the full site blueprint.

**Phase:** Plan
**Runs:** Once per project
**Input:** Research brief from Scout (Agent 1)
**Output:** Complete site blueprint (markdown, structured by hub)
**Hands off to:** All 3 Writers (Authority, Knowledge, Answer)

---

## What the AKA Planner Does

1. Reads Scout's research brief
2. Applies the AKA SEO Wireframe framework (3-tier topical structure)
3. Outputs a complete site blueprint with hubs, pages, and internal linking plan

By the end of this stage, you have a full **205-page site map** — but you haven't written any content yet. You have the architecture.

---

## Required Companion Skill

Before running this agent, load the AKA SEO Wireframe framework as part of the system prompt or context:

→ **https://github.com/lebtiga/aka-seo-wireframe**

Without the AKA framework loaded, the Planner doesn't know the structure to plan toward.

---

## The Prompt Template

```
ROLE: You are an AKA SEO Wireframe planner.

FRAMEWORK LOADED: [Paste the contents of github.com/lebtiga/aka-seo-wireframe/SKILL.md here]

INPUT: [Paste Scout's research brief here]

TASKS:

1. IDENTIFY 5-7 AUTHORITY HUBS
- Derive from the head keyword set in Scout's brief
- Each hub = one major topic the site will own
- Each hub = potential 4,000-word pillar page

2. GENERATE 12-15 KNOWLEDGE PAGE TITLES PER HUB
- Each Knowledge page goes deep on ONE specific facet of the hub
- Use mid-tail keywords from Scout's brief
- Each page = potential 2,000-word deep-dive

3. GENERATE 20-30 ANSWER PAGE TITLES PER HUB
- Frame each title as a question the customer would actually search
- Use long-tail keywords from Scout's brief
- Each page = potential 1,000-word FAQ-style answer

4. MAP INTERNAL LINKING RELATIONSHIPS
- Authority hub → links to ALL its child Knowledge and Answer pages
- Knowledge page → links to parent Authority + 2-3 related Knowledge pages
- Answer page → links to parent Authority + 1-2 relevant Knowledge pages
- Cross-hub linking: where do hubs naturally connect?

5. URL STRUCTURE
- Suggest URL slugs for each page
- Use clean, hierarchical structure (e.g. /services/hub/page-slug/)

OUTPUT FORMAT (markdown):

## Site Blueprint — [PROJECT NAME]

### Hub 1: [Authority Hub Title]
- URL: /[slug]/
- Target keyword: [head term]
- Word count target: 4,000

#### Knowledge Pages (12-15):
1. [Title 1] — /[slug]/[knowledge-slug]/ — [keyword]
2. [Title 2] — /[slug]/[knowledge-slug]/ — [keyword]
[...]

#### Answer Pages (20-30):
1. [Title 1] — /[slug]/[answer-slug]/ — [keyword]
2. [Title 2] — /[slug]/[answer-slug]/ — [keyword]
[...]

#### Internal Linking Plan:
- Authority page links DOWN to all Knowledge + Answer pages
- Knowledge pages link UP to Authority + cross to: [list specific related Knowledge pages]
- Answer pages link UP to Authority + relevant Knowledge: [mapping]

[Repeat for Hubs 2-7]

### Cross-Hub Linking
- [Hub 1] connects to [Hub 3] via topic overlap on [X]
- [Hub 2] connects to [Hub 5] via topic overlap on [Y]
- [etc.]

### Total Page Count
- Authority hubs: [N]
- Knowledge pages: [N]
- Answer pages: [N]
- Total: [N]

### Hand-off to Writers
- Authority hubs → Authority Writer (Agent 3)
- Knowledge pages → Knowledge Writer (Agent 4)
- Answer pages → Answer Writer (Agent 5)
```

---

## What "Good" Looks Like

A strong Planner output should:

- Have **5-7 hubs** that don't overlap (no cannibalization)
- Each hub has **12-15 Knowledge pages** with distinct angles (not 12 variations of the same topic)
- Each hub has **20-30 Answer pages** that map to real customer questions
- The internal linking plan is **specific** (names actual page-to-page links, not "link to related pages")
- URL slugs are **clean and hierarchical** (no `?id=123` style)

If the output has fewer than 100 total pages, the niche is probably too narrow OR the planner needs more inputs.

---

## Common Mistakes

- ❌ Hubs that overlap (e.g. "Roofing Services" + "Commercial Roofing" should be ONE hub with sub-topics)
- ❌ Knowledge pages that are just rephrased Authority topics
- ❌ Answer pages that aren't actually questions
- ❌ Vague linking plan ("links to related content")
- ❌ Skipping cross-hub linking — that's where topical authority compounds
