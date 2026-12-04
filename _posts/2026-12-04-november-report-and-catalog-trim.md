---
layout: post
title: "November Report Is Out — and Five Platforms Just Left the Catalog"
date: 2026-12-04 10:00:00 +0800
author: Danny Zeng
categories: [update]
tags: [AllClaws, monthly-report, governance, catalog, archival, kimi-cli, autogen, reasonix, maxclaw, metagpt, frozen-driver]
source_repo: allclaws
canonical_url: https://dz3ai.github.io/allclaws/blog/2026/12/04/november-report-and-catalog-trim/
---

Two things happened together this week. The [November ecosystem report](/allclaws/blog/2026/12/03/ai-agent-ecosystem-report-november-2026/) went live — and while checking its platform table against upstream, we ran the quarterly governance review that was two months overdue. That review took five platforms out of the catalog. This post is the short version of both.

## The November report

The thesis: **the model chooses the harness.** A harness ranking is a (model × harness × task-shape) tensor, and any leaderboard that collapses it to one axis is measuring the collapse, not the agents. It rests on just over 200 agent runs in November at $0 in API spend: the same four harnesses looked interchangeable on a local 35B and separated on a frontier model; seven harnesses on one local coder model split between native function-calling (27/50) and the two that failed outright (0/20). Around that: OpenClaw's 27 version tags, browser-use's 1.0, nine Codex stable releases, and an ecosystem that has already voted — 17 of the 29 repositories the report classified drive their model natively, one still speaks prose.

## Why five platforms left

The review was due on October 5 and never happened. Checking every repository against upstream turned up **four archivals in a single quarter that nobody had acted on** — kimi-cli (September 21), AutoGen (October), Reasonix (November 12) and UI-TARS — and a rulebook with no clause for any of them. Its only exit was "six months without commits," which would have kept kimi-cli listed until March. So the review fixed the rules first, then applied them:

| Platform | What happened upstream | What we did | What stays |
|---|---|---|---|
| **kimi-cli** | Archived Sep 21 (final 1.52.0); superseded by kimi-code | Archived — submodule, config entries and its benchmark driver removed | Its successor kimi-code, still tracked |
| **AutoGen** | Archived by Microsoft in October (final 0.7.5; maintenance mode since April) | Archived — noticed only at this review; config and runtime-benchmark entries removed | The ten research reports that cite it, as written |
| **Reasonix** | Archived Nov 12 (final v2.61.0): "no longer maintained" | Out of the catalog; its benchmark driver **frozen** at the build the November grids ran | Reproducibility of the November results — every future run is labelled *frozen* |
| **MaxClaw** | No substantive commit since Jun 13 | Archived — the first stale-platform removal under the four-month rule; the weekly tracker drops to 7 projects | — |
| **MetaGPT** | No substantive commit since Jan 21 (last release v0.8.2) | **Demoted to Tier 2** — submodule and config removed | Its section in the external-frameworks doc, marked Tier 2 |

UI-TARS — archived upstream and silent since 2025 — came off the watchlist at the same time.

## What changes for readers

- **35 → 30 Tier-1 platforms**: 10 claw, 16 external frameworks, 3 CLI coding agents, 1 digital twin. Tier 2 holds MetaGPT plus the 7 harness ecosystems.
- **CLI coding agents is now the thinnest category** — aider, copilot-cli, codex — and aider itself has been dormant since May 22. It stays because it is the ecosystem's only pure-text harness and an open research question, not because it is moving.
- **A historical appendix** at the end of the platform comparison now records every departure with its final release, the date and the reason. Research reports are untouched.
- **Nothing in the November report was retracted.** The numbers stand; the frozen Reasonix driver is pinned to the exact commit that produced them.

## The rule changes, briefly

- An archived upstream — or an end-of-maintenance notice — removes a platform at the next monthly cycle. No criteria test.
- *Stale* now means four months without a substantive commit, measured upstream. Documentation-only bursts do not reset the clock.
- "Cited in two or more reports" was replaced by "a report's conclusion depends on it." The old test had become unsatisfiable: every candidate had four or more citations.
- A missed quarterly review runs at the next monthly cycle and is logged. The next one is January 4, 2027.
- The admission and removal checklists are written out — 15 and 20 files. They had only ever been referenced.

## What's next

Pi's promotion to Tier 1 (125.4K★, v1.8.0) is approved and waits on a form check. LangBot, the choice between Letta and Mem0, and dsh's 1.0 are on the Q1 agenda. And for anyone reproducing our grids: the Reasonix driver builds from a pinned commit and reports itself as frozen. It will not be ranked as a maintained harness again.

---

*[中文版](/allclaws/blog/2026/12/04/november-report-and-catalog-trim-zh/)*

*Sources: the [November report](/allclaws/blog/2026/12/03/ai-agent-ecosystem-report-november-2026/); the governance rules, [docs/governance.md](https://github.com/dz3ai/allclaws/blob/main/docs/governance.md), and the [review record](https://github.com/dz3ai/allclaws/blob/main/docs/PROJECT_STATUS.md); the [historical appendix](https://github.com/dz3ai/allclaws/blob/main/architecture/platform_comparison.md) in the platform comparison; the [twelve commits](https://github.com/dz3ai/allclaws/compare/42455b1...cfc905e) that carry all of it. Project: [dz3ai/allclaws](https://github.com/dz3ai/allclaws).*
