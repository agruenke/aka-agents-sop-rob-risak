# Workflow — How the 5 Agents Chain Together

This is the end-to-end sequence. Each agent's output becomes the next agent's input.

---

## The Sequence

```
┌─────────────────────────────────────────────────────────────┐
│  PHASE 1 — RECON                                             │
│                                                               │
│   Inputs: Niche, Location, Business type, Primary service    │
│              ↓                                                │
│   AGENT 1: SCOUT                                             │
│              ↓                                                │
│   Output: Research brief (ICP + competitors + keywords)      │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│  PHASE 2 — PLAN                                              │
│                                                               │
│   Input: Scout's research brief                              │
│              ↓                                                │
│   AGENT 2: AKA PLANNER (uses AKA Wireframe framework)        │
│              ↓                                                │
│   Output: Site blueprint (5-7 hubs + 75 Knowledge + 125      │
│   Answer pages with internal linking plan)                   │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│  PHASE 3 — WRITE (parallel)                                  │
│                                                               │
│   Input: Site blueprint                                      │
│              ↓                                                │
│   ┌──────────────────┬──────────────────┬─────────────────┐  │
│   │ AGENT 3:         │ AGENT 4:         │ AGENT 5:        │  │
│   │ AUTHORITY WRITER │ KNOWLEDGE WRITER │ ANSWER WRITER   │  │
│   │ 4,000 words ×7   │ 2,000 words ×75  │ 1,000 words ×125│  │
│   └──────────────────┴──────────────────┴─────────────────┘  │
│              ↓                                                │
│   Output: ~205 publish-ready markdown files                  │
└─────────────────────────────────────────────────────────────┘
                          ↓
                  [YOUR CMS / DEPLOY]
```

---

## Sequencing Rules

### Run Phase 1 first, fully
Don't start the Planner until Scout's brief is complete and reviewed. Bad ICP = bad plan = bad content. Take 30 minutes here to save weeks downstream.

### Run Phase 2 second, fully
Don't start any writer until the full site blueprint exists. Writers need to know what they're linking TO before they write.

### Run Phase 3 in parallel
The 3 writers don't depend on each other — they all consume the blueprint independently. Run them in parallel:
- Authority Writer: 5-7 jobs total
- Knowledge Writer: 75 jobs total
- Answer Writer: 125 jobs total

If your tool supports parallel execution, this is where speed comes from.

---

## Time Estimates (per project)

| Phase | Manual | With agents (sequential) | With agents (parallel writers) |
|-------|--------|-------------------------|-------------------------------|
| Phase 1 — Recon | 4-8 hours | 30-60 min | 30-60 min |
| Phase 2 — Plan | 2-4 hours | 15-30 min | 15-30 min |
| Phase 3 — Write (205 pages) | 4-6 weeks | 8-12 hours | 2-3 hours |
| **Total** | **6+ weeks** | **~10-13 hours** | **~3-4 hours** |

---

## Quality Control Checkpoints

After each phase, do a quick human review before triggering the next:

### After Phase 1 (Scout)
- [ ] ICP is specific (not "homeowners")
- [ ] Top 10 competitors are named with URLs
- [ ] Keyword tiers are clearly grouped (head / mid / long)
- [ ] At least 3 content gaps identified

### After Phase 2 (Planner)
- [ ] 5-7 hubs that don't overlap
- [ ] Each hub has 12-15 distinct Knowledge pages
- [ ] Each hub has 20-30 Answer pages framed as actual questions
- [ ] Internal linking plan is specific (page-to-page)
- [ ] URL slugs are clean

### After Phase 3 (Writers)
- [ ] Authority pages hit 4,000+ words with strong thesis
- [ ] Knowledge pages have distinct angles per page
- [ ] Answer pages put the answer in the first 2 sentences (bolded)
- [ ] All internal links specified in the blueprint are present
- [ ] FAQPage schema on Answer pages
- [ ] No hallucinated stats or fake citations

---

## What Comes After Phase 3

You now have ~205 markdown files. Phase 3 ends here. What's next:

1. **Custom theme / design** — your CMS theme decisions
2. **Image generation** — every page needs at least 1 hero image
3. **Internal link resolution** — convert any remaining placeholders to real URLs
4. **CMS deployment** — push to WordPress, Webflow, Ghost, etc.
5. **Final SEO QA** — duplicate H1 check, schema validation, sitemap.xml
6. **Accessibility QA** — WCAG 2.1 AA compliance pass

This SOP doesn't cover those steps — they're their own engineering problem. See the README for the automated pipeline option.

---

## Tips for Real-World Execution

- **Save Scout's output as a reusable doc** — for any future site in the same niche, you can fork the same research brief
- **Tune the Planner before running writers** — small changes to hub structure are cheap; rewriting 75 Knowledge pages is expensive
- **Run 3-5 Knowledge pages first to validate the writer prompt** — don't generate all 75 until you know the prompt is producing the quality you want
- **Keep a "common edits" log per writer** — every time you edit an output, note the pattern. Use it to refine the prompt for next time.
- **Cross-check internal links after publishing** — agents sometimes generate links that look right but point nowhere

---

## Where People Get Stuck

The most common failure mode: skipping Phase 1 because "I already know my niche." 

You don't. Run Scout. Even for niches you've worked in for 10 years, Scout will surface a competitor angle or content gap you missed. The 45 minutes is always worth it.
