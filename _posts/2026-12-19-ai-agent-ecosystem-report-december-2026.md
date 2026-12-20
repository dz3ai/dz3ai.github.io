---
layout: post
title: "AI Agent Ecosystem Report: December 2026 — 2026 in Review: From a List to an Instrument"
date: 2026-12-19 10:30:00 +0800
author: Danny Zeng
categories: [Monthly Report]
tags: [ecosystem, monthly-report, year-in-review, benchmark, governance, catalog, meta-harness, function-calling, protocol-split, openclaw, pi, omnigent, openhands, longrun]
source_repo: allclaws
canonical_url: https://dz3ai.github.io/allclaws/blog/2026/12/19/ai-agent-ecosystem-report-december-2026/
---

November's report ended with a thesis — **a harness ranking is a (model × harness × task-shape) tensor** — and a to-do list. December answered the to-do list, settled the governance debt the catalog had been carrying since October, and caught a wave we did not have a name for in August. This is the December report and the 2026 Year-in-Review in one: the year the project stopped being a list of repositories and became a governed instrument — a catalog with a constitution, a benchmark with a baseline, and a watchlist with a process.

The year in one sentence each: **the catalog got a cap and tiers** (August), **the benchmarks got a method** (November's tensor), **the governance got teeth** (December 3 — five rulings executed the same day), **the theory got industrialized** (the meta-harness wave), and **the measurement got a baseline** (December 13: 33/70 against November's 27/70, same model pin).

*Window: January → December 19, 2026. December platform movement comes from the submodule tracker runs of Dec 1→12, 12→13 and 13→19 (per-project reports under [docs/reports/](https://github.com/dz3ai/allclaws/blob/main/docs/reports/)) and a December 19 GitHub API pass over the non-tracked platforms; benchmark figures from the grids of Nov 14–23 and the December 13 re-run. All spend: $0.*

---

## From a list to an instrument: the governance arc

For most of this year the catalog was a list that grew. August drew the line: a **35-platform cap** on full tracking, a three-tier model, codified admission criteria, and a stale-queue process ([governance.md](https://github.com/dz3ai/allclaws/blob/main/docs/governance.md)). It also, characteristically, went unenforced for a quarter — the Q4 review was due October 5 and ran December 3, and the catch-up is now a rule.

December 3 was the reckoning. Four upstream archivals had accumulated with no rule to catch them — **kimi-cli** (archived Sep 21), **AutoGen** (archived by Microsoft in October, unnoticed for six weeks), **Reasonix** (archived Nov 12, while ranked second in our November grid), plus the stale **MaxClaw**. All four left the catalog the same day, and **MetaGPT** (10 months without a commit, still cited by every survey) took the demotion path to Tier 2 instead. The quarter's real discovery was procedural: nothing in the rules covered *upstream archival*, so the review wrote the rule it needed — **§5.0** — whose most important clause survives the platform: **a benchmarked driver whose upstream dies is FROZEN at the exact build the published results used, labelled frozen in every future grid, never silently dropped.** Reasonix's driver now runs pinned at `4d4700a`, the build the November grids actually measured. Its final release was never benchmarked, and nothing in our records will pretend otherwise.

The catalog the review produced — 30 platforms, reconciled and counted correctly for the first time since August — lasted sixteen days. On December 19, **Pi was admitted as platform #31** (below). The slot accounting now reads: 10 claw + 16 external frameworks + 4 CLI coding agents + 1 personal AI harness = **31/35**, with five freed slots held open as budget, not obligation.

## The measurement year

The benchmark program went from one driver and a spreadsheet to a grid pipeline, in three moves:

- **The first task cohort closed (Nov 14)** — five scenarios, 13/13 valid runs, every reference patch re-validated byte-identical, four harness bugs found and fixed on the way.
- **November's grids** — the two-tier experiment (80 runs: on the local 35B all four drivers looked interchangeable at 8/10; on glm-5.3 they separated) and the protocol-split grid (70 runs on `qwen3-coder-30b`: native function-calling 27/50, pure-text aider 0/10, native-by-source kimi_code 0/10) produced the year's cleanest result: **protocol sensitivity is a model property, not a harness property.**
- **The December 13 baseline re-run** — the entire 7-driver grid re-executed after a fleet rebuild, same model pin, 70 runs: **33/70, up from 27/70.** The native camp rose to 33/50; the text camp stayed at 0/20. The task table moved more than the drivers: `refactor-multi`, cracked 3/14 in November, fell 8/14 in December — with the model pinned and four of seven harnesses unchanged, which puts the delta in the fleet build, the harness updates, or stochasticity, and is January's first experiment. The December grid's best harness was **reasonix — frozen, archived upstream since November 12, pinned at the build it was benchmarked on in November.** The archived driver outscored every maintained peer in the cohort. That is the §5.0 mechanism doing exactly what it was written to do: keeping a dead platform measurable instead of quietly rewriting history.

Year totals: **~270 agent runs, three models (a local 35B generalist, cloud glm-5.3, local `qwen3-coder-30b`), eleven drivers built, eight to eleven used per grid, $0 in API spend.** One open anomaly carried into January: kimi_code's median wall-clock doubled (1283 s → 2700 s) while still passing nothing.

## The protocol arc completed its first loop

The year's through-line was protocols, and it ran in three layers, each discovered in sequence:

1. **Function calling** (November): how a harness drives the model — native `tool_calls` vs a text protocol — decided which harnesses worked with the coder model at all. The ecosystem had already voted: 17 of 29 tracked repositories drive natively; aider is the lone pure-text holdout, and it is dormant (last push May 22).
2. **The wire** (November): Codex speaks the Responses API; DeepSeek's and Zhipu's coding endpoints are chat-only. The model chooses the harness; the wire chooses which models a harness can reach.
3. **Declared defaults** (December): the assumptions stopped being silent. OpenClaw shipped `feat(models): declare every Chat Completions compat default` in November and spent December aligned to **GPT-6.3 Astra** (recommended model, Astra Persistent reasoning across runtimes) — as did NanoBot's providers and NanoClaw's **Codex 0.177.1 pin** ("so ChatGPT logins can use GPT-6.3 Astra", up from 0.169.0 for GPT-6.2). AgentScope unlocked its `mcp < 2.0.0` pin — an early signal of the MCP 2.x ecosystem migration. The layering held all year: **MCP owns tools, ACP owns client↔agent, A2A owns discovery, and vendor APIs remain the default wire.**

## The wave we almost missed: meta-harnesses

The December candidate scan ([report](https://github.com/dz3ai/allclaws/blob/main/docs/reports/candidate-scan-2026-12.md)) went looking for new open-source agents and found something the August catalog freeze predated: a **meta-harness wave** — orchestration layers that sit *above* coding-agent harnesses rather than replacing them. **Omnigent** (11.9K★ in six months, Apache-2.0) drives Claude Code, Codex, Cursor, Pi, OpenCode, Goose and custom agents through one policy/collaboration layer; **Tierwyn** and **sMind** occupy the same shape at smaller scale, and **PiChamber** does it for sessions.

AllClaws formalized this in theory in July — HarnessX (arXiv:2606.14249) made the harness a first-class evolvable object, and it has been a README key insight since. By December the ecosystem had converged on the same conclusion from the tooling side. Omnigent is admitted as the seventh tracked harness ecosystem, with a research stance worth the section on its own: dsh embeds a sandbox seam in-bundle, Pi refuses a permission system, **Omnigent enforces policies above the harness** — the guardrail design space now has three poles.

The scan's process findings mattered as much as the admissions. Roughly twenty-four candidate names surfaced; seven survived API verification. Eight names from search snippets 404'd outright. And the finds exposed two different drift modes: **OpenHands** — 95.9K★, MIT, pushed daily — was invisible to the Q4 review's sweep because the org moved from All-Hands-AI to OpenHands (the old spelling returned a clean 404 on Dec 15 and redirects fine today — a single-404 conclusion is fragile); **copilot-cli** turned out to be the opposite failure: tracking was healthy all along (`.gitmodules` already pointed at `github/copilot-cli`, upstream pushed Dec 18), but the catalog's own platform entry still linked the repo's pre-move home, now 404. The quarterly sweep greps `.gitmodules`, so untracked-platform renames are structurally invisible — and nothing checks the catalog's recorded links. Both fixes are Q1 engineering items, not footnotes.

## The admissions file

- **Pi → Tier 1, executed December 19.** The year's last promotion and the cleanest: form check passed (one-command installer at `pi.dev`, interactive TUI, print/JSON automation, RPC, a TypeScript SDK — a product, not a library), pinned at v1.10.0, ~127.7K★, MIT, pushed daily since August 2025. CLI Coding Agents is now a four-platform category. The harness-lineage section stays in [agent_harnesses.md](https://github.com/dz3ai/allclaws/blob/main/architecture/agent_harnesses.md) as provenance.
- **Q1 2027 docket, already loaded:** the **OpenHands ruling** (§8 scope — is a Devin-lineage dev platform an excluded ADE or a standalone agent platform? — plus the category check) is the biggest decision waiting; **Frona** (203★, monthly CalVer, a genuinely novel one-policy-language authorization+sandbox engine) stays watched because it is **BSL 1.1 — source-available, not open source**; **dsh** still owes a 1.0 trigger; **ChatDev** is write-or-drop; **LangBot** gets its category re-check; **Letta vs Mem0** gets decided; **ClawTeam** (README-only since July) reaches its archive decision; **Heracles** (7★, Android, PRoot sandbox — the first mobile-form-factor candidate) needs traction data. One more landed on the pile during writing: **OpenFang's** main branch has been quiet since July 2 — past the stale bar, pending the same verification the Q4 review ran for the others.

## December movement (Dec 1 → 19)

- **OpenClaw** — 4,895 commits (~408/day, 139 contributors) and **12 stable tags in 12 days** (`v2026.12.1` → `.10`, about one per day) plus an October-line backport and a new beta train. GPT-6.3 Astra became the recommended ChatGPT model, with Astra Persistent reasoning across runtimes. The security-audit stream matured (self-suppression warnings, dangerous HTTP tool aliases flagged, loopback binds classified). One reversal worth the record: `test` commits fell 761 → 185 while `fix` rose 2,754 → 3,638. Post-window (Dec 13→19): i18n/locale refresh, Gateway restart fixes for agents using another directory name, knowledge standing-index timeout handling — and `test` commits kept shrinking (entailed UI and migration checks removed). The pre-window micro-PR campaign inflated daily counts without a matching feature burst — the same main-vs-releases distortion flagged in November.
- **NanoBot** — **`v0.5.0`** (Dec 7), first minor since October: a WebUI redesign wave (liquid glass, a Git-History Trajectory reasoning shell, project-grouped chats, conversation search), GPT-6.3 Astra reasoning in its OpenAI and Codex providers, ACP stdio clients, agent-managed session-local triggers, Russian i18n. Post-window: agent output budgets now fit the model and the remaining context, plus WebUI polish (overlay scrollbars, preserved message heights during search).
- **GoClaw** — woke up after 12 days of silence: 71 commits on `dev` and **62 betas** (`beta.251` → `.312`), led by a security sweep (cloud-metadata blocking, provider/STT/Slack/TTS secret masking, Authorization-header redaction, ACP workspace-boundary symlink resolution, tenant-admin gates) and provider churn (gemini-2.0-flash defaults retired; MiniMax M4/H3 in). The 3.15.0 stable has been "almost here" since October. Post-window: Codex native image generation now reports usage details and SSE errors; Ollama streams that end early fail loudly; retired Claude model ids cleaned out of examples.
- **NanoClaw** — quiet (11 commits) but load-bearing: **CVE-2026-137199** patched via cross-spawn 7.0.6 → 7.1.2, and the Codex pin moved to **0.177.1** for GPT-6.3 Astra logins.
- **ZeroClaw** — 260 commits, no tag: install-integrity fixes (SHA256SUMS anchored to exact asset names), `glob_search` allowed-root gating extended to `~/` and Windows drive letters, OIDC refresh grants sealed at device enrollment, built-in skills gated behind runtime profiles, opt-in web search. Post-window: direct coding-CLI argument-boundary tests, A2A peer-field persistence through the local CLI, and a gateway fix discarding generated titles that arrive after a session reset.
- **IronClaw / ClawTeam** — dormant; both ride into the Q1 review (IronClaw's tracked line is `release/*`; ClawTeam's archive decision is due).

## Platform activity summary

*Tracker projects: December windows Dec 1→12, 12→13, 13→19. Non-tracked platforms: December 19 GitHub API pass — stars and last-push dates verified that day; release details land with the January survey.*

| Platform | December 2026 | Activity |
|----------|---------------|----------|
| OpenClaw | 4,895 commits; 12 stable tags in 12 days; GPT-6.3 Astra; security-audit stream; test-commit reversal | 🔴 |
| Hermes-Agent | ~274K★, pushed Dec 19; past v0.23.5 (per Nov); canary cadence continues | 🔴 |
| Codex | ~139K★, pushed daily; nine stables in Nov, December detail lands with the January survey | 🔴 |
| Dify | ~163K★, pushed Dec 19; strict-typing anti-mock reform continues | 🔴 |
| Pi | **Admitted #31 (Dec 19)**; ~127.7K★; v1.10.0 (Dec 11); packages/mcp adapter | 🔴 |
| browser-use | ~124K★, pushed Dec 16; post-1.0 maintenance | 🟠 |
| CrewAI | ~62K★, pushed Dec 19 | 🟠 |
| LangGraph | ~47K★, pushed Dec 18 | 🟠 |
| OpenHuman | ~43K★, pushed Dec 15; no new tag noted this window | 🟠 |
| AgentScope | ~38K★, pushed Dec 18; unlocked the `mcp < 2.0.0` pin (MCP 2.x migration signal) | 🟠 |
| NanoBot | **v0.5.0** (Dec 7); WebUI redesign; GPT-6.3 Astra reasoning; ACP stdio | 🟠 |
| GoClaw | 62 betas after 12 silent days; security sweep; 3.15.0 still unshipped | 🟠 |
| ZeroClaw | 260 commits, no tag; install-integrity and sandbox-gating hardening | 🟠 |
| SmolAgents | ~31K★, pushed Dec 19 | 🟡 |
| Eliza | ~20K★, pushed Dec 18 | 🟡 |
| Agent-Zero | ~20K★, pushed Dec 18 (submodule pin still v2.14; upstream at v2.16+) | 🟡 |
| OpenWorker | ~24K★, pushed Dec 17 | 🟡 |
| Kimi-Code | ~8.5K★, pushed Dec 19; benchmark wall-clock anomaly carried to January | 🟡 |
| PraisonAI | ~10.6K★, pushed Dec 19 | 🟡 |
| Swarms | ~7.5K★, pushed Dec 19 | 🟡 |
| OpenAgents | ~4.6K★, pushed Dec 19 | 🟡 |
| NanoClaw | 11 commits; CVE-2026-137199 fixed; Codex 0.177.1 pin | 🟢 |
| Rocketride | Server line active (pushed December); clients at v1.5.0+ | 🟢 |
| Omnigent | **Admitted as harness ecosystem (Dec 15)**; 11.9K★, pushed daily | 🟢 |
| Copilot-CLI | Upstream healthy at github/copilot-cli (pushed Dec 18; 11.6K★) — only the platform entry's old githubnext link was stale, corrected Dec 19 | 🟢 |
| OpenHands *(watchlist)* | ~95.9K★, MIT, pushed daily — Q1 admission candidate | 🟠 |
| Frona *(watchlist)* | v2026.12.0 (Dec 15, monthly CalVer); 203★; **BSL 1.1** | 🟢 |
| Heracles *(watchlist)* | 7★, pushed Dec 14 — Android/mobile form factor | 🟢 |
| IronClaw | Dormant (tracked line: `release/*`) | ⚫ |
| ClawTeam | Dormant since July (README-only) — Q1 archive decision | ⚫ |
| Aider | 0 commits; last push May 22 — held as the text-protocol reference specimen | ⚫ |
| Qwen-Agent / OpenFang / MetaGPT (Tier 2) | Qwen-Agent stale since Mar 4; OpenFang main quiet since Jul 2 — Q1 sweep items | ⚫ |
| kimi-cli / AutoGen / Reasonix / MaxClaw | Archived (kimi-cli Sep 21; AutoGen Oct; Reasonix Nov 12 — driver FROZEN; MaxClaw Dec 3) | ⚫ |

## AllClaws project updates

The instrument itself was the year's project. The benchmark program grew from a single driver to a grid pipeline — task cohort (Nov 14), two-tier (Nov 18), protocol-split (Nov 23), and the December 13 baseline — ~270 runs at $0. The catalog got a constitution: governance drafted in August, revised and *executed* in December, with a removal checklist, an admission checklist, a FROZEN mechanism, and a quarterly review that now catches up when missed. The docs caught up with the rules: a bilingual glossary of ~60 terms (Dec 13), the audit corrections of Dec 13 (counts 34/35 → 30, openhuman reclassified), and a candidate-scan report with a per-candidate audit trail (Dec 15/16). Blog cadence held: monthly reports February-style gaps aside, four mid-month posts in November, and this year-in-review closes the volume.

Twelve governance commits landed in December — five of them the December-3 executions (four archivals, one demotion), the rest rule revisions, scan admissions and this record — each traceable to a ruling in [governance.md](https://github.com/dz3ai/allclaws/blob/main/docs/governance.md).

## Looking forward — Q1 2027

**(1)** The **OpenHands ruling**: §8 scope (dev platform vs ADE) plus the category check — the largest decision on the table. **(2)** The **kimi_code anomaly**: wall-clock doubled, passes still zero — driver config first, conclusions later. **(3)** Explain the **refactor-multi jump** (3/14 → 8/14 on an unchanged pin): fleet build, harness updates, or noise. **(4)** **Frona's license trajectory** and whether the catalog wants a source-available lane. **(5)** The stale sweep OpenFang just joined, plus **ClawTeam's** archive decision. **(6)** **dsh's 1.0 trigger**, **ChatDev** write-or-drop, **LangBot** category re-check, **Letta vs Mem0**, **Heracles** traction. **(7)** A **drift watch with two halves** — rename drift (OpenHands: the old org spelling 404'd once on Dec 15 and redirects fine today) and link rot (copilot-cli: tracking healthy, catalog link dead until Dec 19). The sweep should check both: candidate orgs by name *and* the catalog's recorded URLs. **(8)** The **January monthly report** with a full-December GitHub API pass, closing the window this report could only half-cover.

---

*[中文版](/allclaws/blog/2026/12/19/ai-agent-ecosystem-report-december-2026-zh/)*
