# ⚡ AKA Agents SOP

> A 5-agent stack for building authority sites at scale using the AKA SEO Wireframe framework.

A free SOP by [Rob Rizk](https://github.com/lebtiga). Works with any LLM — ChatGPT, Claude, Gemini, Perplexity, or your AI tool of choice.

## Why a 5-Agent Stack?

You don't build a 200-page authority site with one giant prompt. One giant prompt produces mediocre everything. You build it with **specialized agents** — each one with a narrow job, a specialized prompt, and a clear handoff to the next.

This SOP gives you all 5 agents, the prompt templates, and the handoff structure.

## The Architecture

```
Phase 1: RECON
    └── Agent 1: Scout
              ↓
Phase 2: PLAN
    └── Agent 2: AKA Planner
              ↓
Phase 3: WRITE (parallel)
    ├── Agent 3: Authority Writer
    ├── Agent 4: Knowledge Writer
    └── Agent 5: Answer Writer
```

**5 agents. 3 phases. Same skeleton for the writers, different specializations.**

## What's In This Repo

| File | Purpose |
|------|---------|
| `agents/01-scout.md` | Recon — ICP, competitive analysis, keyword strategy |
| `agents/02-aka-planner.md` | Maps research into the full AKA site blueprint |
| `agents/03-authority-writer.md` | Writes 4,000-word pillar Authority hubs |
| `agents/04-knowledge-writer.md` | Writes 2,000-word deep-dive Knowledge pages |
| `agents/05-answer-writer.md` | Writes 1,000-word snippet-optimized Answer pages |
| `handoffs/workflow.md` | How to chain the agents together |
| `examples/sample-handoff.md` | Worked example: Scout → Planner → first Authority hub |

## How to Use This SOP

### Option 1 — Copy-paste prompts

Each `agents/` file contains a full prompt template you can paste into ChatGPT, Claude, Gemini, or any LLM. Fill in the inputs, run the agent, hand off the output to the next agent in the chain.

### Option 2 — Build it as a workflow

If you're using a tool like Make.com, n8n, Claude Code, or OpenClaw, wire the agents together as a sequential workflow. Outputs flow downstream.

### Option 3 — Use as a methodology doc

Treat the SOP as a reference for your team. Each agent template doubles as a brief for human writers if you have a content team.

## Required Companion: AKA SEO Wireframe

Agent 2 (AKA Planner) loads the **AKA SEO Wireframe** framework:

→ **https://github.com/lebtiga/aka-seo-wireframe**

Install that one too. Without the AKA framework loaded, the Planner doesn't know the structure to plan toward.

## Why This Architecture Works

**1. Each agent gets really good at its narrow job.**
A 4,000-word Authority hub written by a specialized Authority Writer beats one written by a generalist every single time.

**2. You can iterate prompts independently.**
If your Answer pages aren't getting cited in AI Overviews, you tune the Answer Writer's prompt. You don't break Authority. You don't break Knowledge.

**3. You can parallelize.**
Scout runs once. Planner runs once. But the writers? Three writers running in parallel against 200 pages — that's where speed comes from.

## Where the Wall Hits

Honest part: you can build all 5 of these agents. You can run them in sequence. You'll get 200 markdown files with great AKA-structured content.

But then:

- You still don't have a website. You need to push it somewhere.
- You still don't have images. Every page is a wall of text.
- You still don't have a custom theme. Stock themes look like every other site.
- You still don't have QA. Hallucinations, broken internal links, schema errors — all on you.
- You still don't have deployment. Local files don't rank.

That's the wall. That's where most people stop.

## License

Free for any use. Attribution appreciated but not required. Fork it, build the agents, run them this weekend.

---

## ⚡ Want it automated?

Building these 5 agents and chaining them yourself = a real weekend project. Then you still have to solve theme, images, QA, and deployment on top.

A complete AI pipeline that runs Scout → Planner → all 3 Writers → custom theme → image generation → SEO + accessibility QA → live deploy is launching as a founding cohort — closes May 11.

→ **https://sonic.saasperity.com**

10 seats minimum. Dynamic pricing (more buyers = lower price for everyone). Refund if cohort doesn't fill. Includes a full-day live workshop where I walk through every agent.

---

⚡ *Gotta go fast.*
