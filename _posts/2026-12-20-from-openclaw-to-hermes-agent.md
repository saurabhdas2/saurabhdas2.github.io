---
title: "From OpenClaw to Hermes Agent: Building a Reliable 24/7 AI Companion on a Raspberry Pi"
date: 2026-12-20
categories:
  - Blog
tags:
  - Raspberry Pi
  - LLM
  - Hermes Agent
  - OpenClaw
  - Nous Research
  - OpenRouter
  - Telegram
  - Self-Hosted
header:
  teaser: /assets/images/hermes-agent-pi.jpg
excerpt: "How my personal AI assistant evolved from an unstable, token-heavy OpenClaw setup on a Raspberry Pi into a streamlined, cost-effective 24/7 companion powered by Nous Research's Hermes Agent and Telegram."
---

After spending months experimenting with local LLMs and trained small language models across the cloud, desktop PCs, and a Raspberry Pi, moving to an autonomous, always-on personal assistant felt like the logical next step. A standard chat window works well for one-off questions, but an active agent running around the clock—proactively fetching data, scheduling jobs, and managing workflows—fundamentally changes how you interact with AI.

Here is how my self-hosted setup evolved from an early prototype into a rock-solid daily driver.

---

## Starting Out with OpenClaw and Telegram

I began with [OpenClaw](https://openclaw.ai/), a free and open-source autonomous AI agent created by Peter Steinberger in November 2025 (originally released as *Warelay* before rebranding to OpenClaw in January 2026). It executes tasks via large language models using everyday messaging apps as its primary interface.

Connecting OpenClaw to a **Telegram** bot backed by **OpenRouter** gave me an ideal testing sandbox. OpenRouter made it effortless to swap models on the fly, letting me compare output quality, latency, and cost across frontier and open-weight architectures.

Within days, the setup became central to my daily routine:

* **Real-Time Data Feeds:** Stock market movements, tech industry roundups, and local weather forecasts.
* **Domain-Specific Calculations:** Astronomy visibility windows, planetary rise/set times, and coordinate tracking equations.
* **Hobby Tracking:** Live chess updates, tournament schedules, and round-start reminders.
* **Knowledge Capture:** Instant note-taking, idea dumps, and quick summaries.

---

## The Breaking Point: Context Bloat and Fragile Upgrades

While OpenClaw proved the value of a continuous assistant, operational friction quickly mounted. OpenClaw relies heavily on a local skills system for tool calling, which introduced recurring bottlenecks on my Pi:

* **Hanging Threads & Execution Errors:** Tool calls frequently stalled mid-execution, forcing manual process restarts.
* **Context Drift:** Multi-turn conversations occasionally lost track of prior state, leading to fragmented or repetitive responses.
* **Inflated Token Consumption:** Even straightforward, low-context prompts consumed far more tokens on OpenRouter than expected due to bulky system-prompt overhead.
* **Upgrade Headaches:** Routine updates repeatedly broke dependencies. When a minor version bump forced a complete, ground-up reinstall on the Pi, it was time to look for a cleaner alternative.

---

## Switching to Hermes Agent by Nous Research

Moving to [Hermes Agent](https://hermes-agent.nousresearch.com) by [Nous Research](https://nousresearch.com/) (released in February 2026) eliminated nearly every pain point from day one. Designed as a self-improving agent framework, Hermes uses a closed learning loop: it writes reusable skills from experience, persists key knowledge across sessions, and builds a deeper model of your preferences over time.

What makes it a natural fit for a Raspberry Pi is its light local footprint. The Pi only runs the agent's control loop, SQLite/FTS5 full-text memory, and messaging gateway, while heavy model inference stays on your cloud LLM provider. Installation took only a few minutes.

Although the interactive setup wizard (`hermes setup`) can automatically detect an existing `~/.openclaw` directory and migrate personas, memories, skills, and platform configs, **I chose to skip migration and start completely fresh.** Starting from a clean slate helped me learn the framework inside out as I rebuilt my market-research trackers, astronomy routines, and daily alerts from scratch.

Just as before, I paired **Hermes Agent** with **Telegram** as my cross-device command center and **OpenRouter** as the LLM gateway. Not only did every workflow from my OpenClaw setup carry over cleanly, but Hermes also unlocked capabilities I hadn't been able to run reliably before.

### What Changed Immediately

* **Lower Token Overhead:** Because Hermes loads `SKILL.md` instructions progressively on demand rather than stuffing every tool definition into the base prompt, daily OpenRouter token usage dropped noticeably for the exact same workload.
* **Resilient Telegram Gateway:** Push alerts, bidirectional commands, and message streaming run cleanly in private chats without dropped connections.
* **Rock-Solid 24/7 Execution:** Background jobs and tool calls run reliably without hanging threads or locking up the chat interface.
* **Clean Updates:** Pulling updates via `hermes update` keeps dependencies intact without breaking the environment or wiping local state.
* **Built-In GTD & On-Demand Scripting:** Beyond simple alerts, Hermes turns quick natural-language messages into structured Getting Things Done (GTD) task lists, organized markdown notes, and lightweight custom scripts for recurring routines.
* **Seamless Scheduling & Model Switching:** Built-in cron jobs, event triggers, and mid-session model swaps work smoothly without losing conversational state or reasoning depth.

---

## The Value of an Always-On Assistant

Running a proactive assistant quietly on low-power hardware—one that pings you on Telegram before a chess round starts, computes tonight's sky-watching window, and keeps your task list organized before you even ask—turns AI from a chat novelty into everyday leverage.

Next, I am expanding this setup by adapting [Andrej Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) to run directly on top of Hermes. Rather than treating every research question as a stateless lookup, an LLM Wiki compiles raw sources into a persistent, interlinked directory of Markdown pages—complete with an `index.md`, an activity `log.md`, and periodic linting for stale claims or contradictions. Because the wiki is just plain Markdown under Git, a Raspberry Pi can continuously ingest new material, file synthesized answers back into the knowledge base, and power automated research across multiple domains:

* **Cross-Industry Market Intelligence:** Running structured market surveys, competitive tracking, and sector deep dives across life sciences, retail, finance, and adjacent industries.
* **Investing & Financial Research:** Synthesizing company filings, earnings takeaways, and macro trends into living research notes to support long-term market investing decisions.
* **AI & Research Radar:** Delivering curated AI industry-wide alerts, breaking news digests, and automated summaries of newly published arXiv papers straight to Telegram.
