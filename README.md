# VAR Agent Creations

**VAR** — Virtual Agent Relay.

A collection of autonomous AI agents built on the Anthropic SDK. Each agent in this repo is a complete, production-ready spec — system prompt, tool definitions, Python scaffold, memory schema, and evaluation cases all in one place.

---

## Agents

### VAR2-D2 — AI Opportunity Scout
`VAR2-D2-agent-spec.md`

A daily intelligence agent that monitors 15+ RSS feeds across tech news, AI outlets, business press, and company blogs. Every morning it filters everything through a three-tier test — actionability, business impact, novelty — and delivers a curated briefing to Discord. It's not a news aggregator. It's a signal extractor.

**What it does:**
- Fetches and parses RSS feeds from 15+ sources
- Deduplicates against a 30-day rolling store so the same story never surfaces twice
- Drops anything that isn't directly actionable — speculation and hype get cut
- Categorizes passing stories into: Industry Disruption, Monetization Opportunities, Tools Worth Watching
- Appends a one-line angle per story specific to my context (agent building, Utah tech scene, monetization)
- Posts the formatted briefing to Discord via webhook and saves a Markdown copy to disk

**Tech stack:** Python, Anthropic SDK, feedparser, Discord webhooks

### Utah Job Scout — Job Search Agent
`job-agent-spec.md`

An autonomous job search agent that runs on a 48-hour schedule. It scrapes BuiltInUtah.com and a curated list of 45+ Utah tech company career pages, deduplicates against a 6-month rolling log, tiers every new listing into Good / Better / Best based on role fit, company culture signals, AI adoption, and compensation, then drops a structured report to a local folder and a summary to Discord.

**What it does:**
- Scrapes BuiltInUtah and 45+ target company career pages for Data Analytics, Information Systems, and AI roles
- Deduplicates against a 6-month seen-jobs log so the same listing never surfaces twice
- Scores each listing across 4 dimensions and assigns it to a tier: Good, Better, or Best
- Writes a full markdown report with tier reasoning for each job to a `potentials/` folder
- Posts a brief summary to Discord after every run — including empty runs
- Accepts an optional `--location` flag to search outside Utah

**Tech stack:** Python, Anthropic SDK, Playwright (for JS-rendered career pages), Discord webhooks

---

## How I Build Agents

### Agent Architect — Interview Prompt
`agent-architect-prompt.md`

Before I build any agent, I run this prompt. It's a structured interview template I paste into a Claude chat to think through an agent spec before writing a single line of code.

The prompt works in two phases:
- **Phase 1 — Interview:** Works through seven dimensions one question at a time — purpose, inputs/outputs, decisions, tools, memory, failure handling, and persona. It pushes back when answers are vague and makes opinionated recommendations when I don't have a strong preference.
- **Phase 2 — Build:** Once I type `BUILD`, it generates all five artifacts: system prompt, tool definitions, Python scaffold, memory schema, and evaluation cases.

This has become the consistent starting point for every agent I build. The output is ready to implement — not a starting point for more planning, just a complete spec.

**How to use it:**
1. Open a new Claude chat
2. Paste the contents of `agent-architect-prompt.md`
3. Answer the interview questions
4. Type `BUILD`
5. Copy the artifacts into your project

---

## Structure

```
AGENTS/
├── agent-architect-prompt.md    # Interview template for designing agents
├── VAR2-D2-agent-spec.md        # Complete spec for the AI Opportunity Scout
├── job-agent-spec.md            # Complete spec for the Utah Job Scout
└── README.md
```

---

## Stack

All agents are built on:
- **Anthropic SDK** (Python) — `claude-opus-4-5` for the agent loop
- **ReAct pattern** — reason, act, observe, repeat until `end_turn`
- **Tool use** — every agent has explicit tool definitions rather than relying on the model to figure out how to act
