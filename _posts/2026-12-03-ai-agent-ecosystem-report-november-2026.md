---
layout: post
title: "AI Agent Ecosystem Report: November 2026 — The Model Chooses the Harness"
date: 2026-12-03 09:30:00 +0800
author: Danny Zeng
categories: [Monthly Report]
tags: [ecosystem, monthly-report, benchmark, function-calling, harness-design, local-models, protocol-split, openclaw, hermes, reasonix, release-train, codex, longrun]
source_repo: allclaws
canonical_url: https://dz3ai.github.io/allclaws/blog/2026/12/03/ai-agent-ecosystem-report-november-2026/
---

October's report named **cadence** — release channels, quality doctrine, review pipelines — as this ecosystem's operating doctrine. November produced a result that asks what the cadence is *for*. In three weeks our test platform ran just over 200 agent runs: four harnesses against two models, then seven harnesses against one. The cleanest effect it has ever measured was not a model and not a harness. It was the interaction between them.

The thesis of this report: **a harness ranking is a (model × harness × task-shape) tensor.** Every leaderboard that collapses it to one axis — and nearly every one does — is measuring the collapse, not the agents. Our grids showed it from the measurement side. The ecosystem's own source code, and its release logs, say the same thing from the other side.

*Window: November 2026 (Nov 1 → Dec 1). The eight tracker projects come from three weekly submodule runs (Nov 2→13, 13→20, 20→Dec 1); the other twenty repositories from a GitHub API pass on Dec 2; benchmark figures from the grids of Nov 14–23. Counts include CI and merge noise where noted.*

---

## The grid that broke the leaderboard

**Two tiers, eighty runs** ([Nov 18](/allclaws/blog/2026/11/18/the-model-harness-interaction/)). The same four drivers — hermes, aider, kimi_code, reasonix — ran five tasks against a local 35B generalist and cloud glm-5.3. On the local model all four scored 8/10 and looked interchangeable. On the cloud model they separated: hermes 10/10, reasonix 9/10, kimi_code 8/10, aider 6/10. The discriminator was `refactor-multi`'s structural check — "this formula may appear at most once across the repo" — which killed every driver on the 35B (0/8) and then yielded to hermes 2/2 and reasonix 1/2 on glm-5.3. Aider moved the *other* way on `legacy-migrate`: 2/2 local, 0/2 cloud, a half-migrated tree reported as success with exit code 0.

A single-model benchmark would have concluded two false things: that the 35B cannot refactor, and that aider is fine.

**One model, seven harnesses, seventy runs** ([Nov 23](/allclaws/blog/2026/11/23/protocol-split-function-calling/)). The same five tasks on `qwen3-coder-30b`, behind our LAN fleet router. The dividing line was how a harness drives the model — native function-calling (send a tools schema, parse `tool_calls`) or a text protocol (ask for diffs and commands as prose, parse the prose):

| harness | protocol | passes (of 10) |
|---|---|---:|
| reasonix, hermes, nanobot, openclaw | native | 6 each |
| goclaw | native | 3 |
| aider | text | 0 |
| kimi_code | native by source | 0 |

Native harnesses scored 27/50; aider 0/10; kimi_code 0/10. On the 35B generalist the four original drivers had all scored 8/10 regardless of protocol. **Protocol sensitivity is a model property, not a harness property.** The failure has a shape: aider's model *narrates* — a fluent plan, then silence, exit 0, 55 seconds median; kimi_code repeats its opening sentence until the task timeout.

And the task table reshuffles with the model. `legacy-migrate`, trivially solved by the 35B, fell to 1/14; `refactor-multi`, never solved on the 35B, was cracked 3/14 — by three different native harnesses, once each, never twice. The coder model trades generalist breadth for a code-shaped attention to structural detail.

## The ecosystem already voted

Before the second grid ran, we classified all 29 tracked repositories by how they drive the model, from source ([taxonomy](https://github.com/dz3ai/allclaws/blob/main/docs/reports/harness-function-calling-taxonomy.md)): **17 native, 1 pure text, 5 hybrid, 4 frameworks, 2 riding a host or not inspectable.** The split we then measured is the split the ecosystem had already made.

- **aider is the lone pure-text harness — and it is dormant.** No push since May 22. The diff era's last survivor is unmaintained, and it is also the harness our coder-30b grid punished hardest.
- **The hybrids inherit the failure mode.** qwen-agent and agent-zero keep text-protocol parsing as a fallback for models without native tool-calling — and with it every way that parsing can fail.
- **Native is necessary, not sufficient.** kimi_code ships a full `tool_calls` pipeline (kosong → openai-common) and has passed nothing across two grids. Both grids ran build **2.5.3** (Nov 10). Upstream then shipped ten stable releases to 2.8.1 by Nov 26, and in the days after landed commits titled *announce the current tool catalog after compaction* and *restore loop tool baseline from session journal* — fixes in exactly the layer where our paradox lives. That is not a conclusion; it is December's first experiment.
- **The largest platform made its assumptions explicit.** OpenClaw's `feat(models): declare every Chat Completions compat default` is a small commit with a large meaning: which protocol defaults a harness has been silently relying on is now a list.

## The same story one layer down: the wire

Our codex driver never ran a local tier. Codex speaks the Responses API; DeepSeek's and Zhipu's coding endpoints are chat-only. That is a protocol choice by one vendor that becomes a compatibility decision for everyone downstream — the same shape as the function-calling split, one layer lower.

November's release logs show the ecosystem absorbing it. **NanoClaw pins Codex 0.169.0 "so ChatGPT logins can use GPT-6.2"** — 0.169.0 was released Nov 13, one of **nine Codex stable releases this month** (rust-v0.167.0 → 0.172.0, with nearly 60 pre-releases alongside). Hermes fixed *replaying merged compaction summaries on Codex Responses*. OpenClaw routes purchased Codex credits once the included quota is exhausted and explains Codex workspace sandbox failures. ZeroClaw shipped a Codex device-code login and shows Codex subscription usage in its CLI. PraisonAI now reuses stored Responses conversation state.

Read together: the function-calling protocol decides which harnesses work with a model; the wire API decides which models a harness can reach. The model chooses the harness; the wire chooses the models.

## Cadence, multi-tracked — and a shutdown

**OpenClaw** landed about 11,000 commits on `main` in the tracking windows and created **27 version tags in November** — against 28 in all of October. Thirteen were stable releases of the 11.x line (`v2026.11.1` on Nov 4 through `.13` on Nov 30), seven of them in the final nine days. Around them: the `.5` and `.10` beta lines, the December train (`v2026.12.1-beta.1`, Nov 27, at beta.4 by Dec 1), an October line still taking releases (`v2026.10.10` on Nov 2, backports `.33` and `.34`) and one backport to the *September* line (`v2026.9.37`). `v2026.11.10` (Nov 25) is the feature release — **Deep Research** (a cited report that quotes conflicting sources side by side and lists open questions under *Unresolved*), **Knowledge** (an opt-in local vault of people, projects and decisions, with automatic recall starting in shadow mode) and **Browser handoff** (the user steps into the agent-controlled tab at sign-in walls and CAPTCHAs) — with a changelog-declared 7,671 pull requests and 349 contributors.

One structural finding from the Dec 1 tracking run: none of the release tags checked is an ancestor of `main`. Releases are cut on a separate line carrying unsquashed history — 8,309 commits sit between the `.9` and `.10` tags, while about 770 landed on `main` over those two days. `main`'s log is not a release's contents, and any tracker that reads only `main` will undercount. Daily volume climbed through the month (172 on Nov 20 → 666 on Nov 30), and `test` commits rose fivefold in the last window.

**Hermes-Agent** logged 18,726 commits — about 620 a day, roughly its October pace once the noise is discounted. The noise has a name: a **plugin catalog** wave, with "Plugin Hackathon" entries, review disclosures and re-pins filling the early-month log. The late month is compaction fixes, gateway-launcher exit codes and release engineering. Eight stable releases (`v0.22.6` → `v0.23.5`) plus near-daily canaries.

The rest of the cohort, by release count: **kimi-code** 14 stables (2.5.0 → 2.8.1) plus a desktop line (1.4.0 → 1.5.1) and daily canaries; **browser-use shipped 1.0.0 on Nov 10** and patched it to 1.0.10 by Nov 30; **copilot-cli** 12 stables and ~45 suffix builds, its public repo now documenting a CLI *server* container; **praisonai** nine (v4.7.23 → v4.8.4); **GoClaw** nine betas (`.242` → `.250`) and then silence after Nov 19 — the 3.15.0 stable October expected still has not shipped. **NanoClaw's** `v2026.11.0` went final on Nov 20, eleven days after beta.1. **NanoBot** tagged `v0.4.1` and `v0.4.2`. **ZeroClaw** shipped `v0.9.0` on Nov 11 and then ran 269 commits without a tag.

**And Reasonix was archived on Nov 12.** Seven Studio releases in twelve days (`v2.56.1` → `v2.61.0`), then a README notice: *"Reasonix is no longer maintained as of 2026-11-12. The final release is v2.61.0; there will be no further releases, fixes or issue triage. The project is MIT-licensed and forks are welcome."* The final day's commits are a shutdown in plain sight — retire the feedback channel, crash-report upload and anonymous statistics; remove community channels, donation info and sponsor sections; bump Go to 1.26.11 for GO-2026-6859. It is the second Tier-1 platform archived by its upstream this quarter, after kimi-cli on Sep 21. Our grids ran it four to ten days *after* the archival — 17/20 in the two-tier grid, 6/10 on coder-30b. The second-best harness in that cohort is unmaintained. It was not alone: **AutoGen was archived by Microsoft in October** (final 0.7.5; maintenance mode since April) — unnoticed until the governance review on Dec 3.

## Safe by default

The month's quietest cross-project pattern: the safe state stopped being an option.

**NanoBot** restricts new profiles to their workspace by default, with access chosen at profile creation rather than at runtime. **ZeroClaw** spent the weeks after `v0.9.0` on confinement — six RustSec patches, MCP SSE endpoints held to the server origin, SOP decisions that fail closed — then added `file_read` glob filtering, DNS-pinned direct transport, a Slack `block_actions` allowlist, and a refusal to run `zeroclaw estop` while no runtime path enforces it. **OpenClaw** masked short request credentials in HTTP debug captures, moved read-authority checks to admission, and required the authenticated IMAP sender to match an allowlist. **OpenHuman** — 2,151 commits and no tag since Oct 9 — built a jailed command policy: jailed commands stay off the host, the protected-path floor is waived only for sandboxed shells, and waived-floor commands that resolve to the host are refused. **Eliza** closed loopback trust gaps (`.localhost` subdomains, IPv4-translated wildcard addresses, bind-port validation) without widening local trust. **Agent-Zero** required authentication for OAuth model proxies and stopped A2A ambient token forwarding — on the same day it fixed a backup-restore path traversal. **OpenWorker** ran cluster agent loops in a private OpenShell sandbox and added workspace file-approval controls. **HiClaw** verified Worker MCP authorization through the gateway.

One rollback is worth recording: RocketRide landed live authority rechecks and connection revocation on Nov 24 and reverted them on Nov 30 — the same hardening-then-revert pattern Kimi-Code showed in October. Security that breaks workflows still gets walked back first.

## The bill reaches the terminal

October flagged billing visibility as the ecosystem's loudest unmet demand; November moved it into the CLI layer. **OpenClaw** signed in with Google AI Ultra plans, showed the plan's weekly end and warned a day before it expired, routed purchased Codex credits after the included quota, and put usage and plan limits in its iOS app. **ZeroClaw** displayed Codex subscription usage and an OpenRouter balance toggle in the terminal. **NanoBot** showed the full token-usage picture in settings. Not token-level accounting yet — our own grids still cannot rank on tokens — but the direction held.

## Platform activity summary

| Platform | Key changes | Activity |
|----------|-------------|----------|
| OpenClaw | ~11,000 commits; **27 version tags** (13 stable 11.1→11.13; 12.1 train opened Nov 27; Oct + Sep backports); v2026.11.10 feature release (Deep Research, Knowledge, Browser handoff); tags cut off `main` | 🔴 |
| Hermes-Agent | 18,726 commits (plugin-catalog wave); v0.22.6→v0.23.5 (8 stables) + near-daily canaries; compaction, gateway-launcher, release engineering | 🔴 |
| Eliza | 4,812 commits on `develop` (merge-heavy); v2.0.5; loopback/bind-host trust hardening; model-output fence | 🔴 |
| OpenHuman | 2,151 commits; **no tag since v0.64.15 (Oct 9)**; jailed command policy; memory harness | 🔴 |
| Codex | 9 stables (rust-v0.167.0→0.172.0) + ~60 pre-releases; Responses-only wire kept it off our local tiers | 🔴 |
| Dify | 1,014 commits; 1.19.0, 1.20.0; strict-typing migration continued; end-user authentication | 🟠 |
| PraisonAI | 1,001 commits; v4.7.23→v4.8.4 (9); Responses conversation-state reuse; closed structured-output schemas; webhook signature validation | 🟠 |
| Nanobot | 300+ commits; v0.4.1, v0.4.2; session-management redesign; new profiles workspace-restricted by default; benchmark debut 6/10 | 🟠 |
| ZeroClaw | v0.9.0 (Nov 11), then 269 commits with no tag; RustSec sweep; OIDC refresh grants; 4 breaking removals (`gemini_cli` retired) | 🟠 |
| Browser-Use | **1.0.0 (Nov 10)** → 1.0.10; `rotate_proxy` with country hints; user's Chrome via remote debugging | 🟠 |
| Kimi-Code | 504 commits; 2.5.0→2.8.1 (14 stables) + desktop 1.4.0→1.5.1; built-in browser as a native agent tool; benchmark 0/10 on 2.5.3 | 🟠 |
| NanoClaw | v2026.11.0 final (Nov 20) after beta.1→rc.3 in ten days; Codex 0.169.0 pin; post-release maintenance | 🟡 |
| AgentScope | 298 commits; v2.0.12; RAG parsing fixes; context-compression shielding; `$ref`/`$defs` schema resolution | 🟡 |
| OpenWorker | 289 commits; skills-v0.1.0-beta.2 (pre); private OpenShell sandboxes for cluster loops; persistent Modal workspaces | 🟡 |
| HiClaw | 212 commits; v1.2.6→v1.2.9; Worker MCP authorization via gateway; Worker-local MCP file staging | 🟡 |
| GoClaw | beta.242→.250 (9), then silent after Nov 19; 3.15.0 stable still unshipped; benchmark 3/10 at 850 s median | 🟡 |
| RocketRide | 170 commits; server-v3.6.0 / clients v1.6.0 / vscode-v1.6.0 (Nov 4–5); auth-recheck fix landed and reverted | 🟡 |
| Agent-Zero | 62 commits on `ready`; v2.15, v2.16; OAuth proxy auth; A2A ambient token forwarding stopped; A0Cleaner | 🟡 |
| Copilot-CLI | 24 changelog commits; v1.0.106→v1.0.117 (12 stables + ~45 suffix builds); CLI server container; connection tokens no longer file-based | 🟢 |
| Claw-AI-Lab | 5 docs commits on `master` (GitHub Pages site, CITATION.cff, MIT license) — first push in five months | 🟢 |
| Reasonix | **Archived Nov 12**; final v2.61.0 after 7 Studio releases in 12 days; shutdown release retired telemetry, sponsors and channels | ⚫ |
| Aider | 0 commits; last push May 22 — the ecosystem's only pure-text harness is unmaintained | ⚫ |
| AutoGen | **Archived upstream in October 2026** (final 0.7.5; maintenance mode since April) | ⚫ |
| MaxClaw | Dormant since Jun 13 — archived from the catalog at the Q4 governance review | ⚫ |
| IronClaw | No commits (head since Sep 29) | ⚫ |
| ClawTeam | 17 README commits (Bilibili link, AI creator contest) | ⚫ |
| MetaGPT (demoted to Tier 2) / Qwen-Agent | 0 commits (last pushes Jan 21 / Mar 4) | ⚫ |
| Kimi-CLI | Archived Sep 21 | ⚫ |

## AllClaws project updates

The test platform grew up this month. The **first task cohort closed on Nov 14** — five scenarios, 13/13 valid agent runs, every reference patch re-validated byte-identical, four harness bugs found and fixed. The **two-tier grid** and the **protocol-split grid** followed: just over 200 runs across eight of the eleven drivers and three models, at $0 in API spend. Three drivers were promoted from the taxonomy to the benchmark — nanobot, goclaw and openclaw — and each needed a different key to run headless; openclaw's `agent exec --json` turned out to be purpose-built for reproducible runs. The local tier moved behind the fleet router, so one endpoint now serves every local model.

Four posts ([Nov 14](/allclaws/blog/2026/11/14/test-platform-first-cohort-closed/), [Nov 18](/allclaws/blog/2026/11/18/the-model-harness-interaction/), [Nov 20](/allclaws/blog/2026/11/20/weekly-highlights-release-train-week/), [Nov 23](/allclaws/blog/2026/11/23/protocol-split-function-calling/)), three weekly tracking runs, and a December 1 refresh of the [Latest Updates](https://github.com/dz3ai/allclaws/blob/main/docs/LATEST_UPDATES.md) page in both languages. The H2 roadmap shows 13 of 13 items done; Q4-8, the paradigm-durability deep-dives, is still marked planned.

Tracking hygiene: Claw-AI-Lab's default branch is now `master` (the branch map still says `preview-v1.1.0`); OpenClaw's release tags live off `main`; IronClaw carries two tag schemes and its newest is `ironclaw-v1.4.1`. The Nov 13 weekly digest under-reported OpenClaw's tags — seven were created in its window and only arrived with later `--tags` fetches.

## Looking forward — December

**(1)** Re-run kimi_code on a build that includes the late-November tool-catalog fixes — does the paradox survive? **(2)** goclaw's 3/10 at 850 seconds median smells like an iteration budget, not a protocol problem; find out. **(3)** Verify aider's inversion from the archived transcripts before committing to the mechanism. **(4)** Normalize token accounting across drivers before anyone ranks on cost. **(5)** Governance: the overdue quarterly review was held on Dec 3, the day this report was finalized — four upstream archivals ruled on (kimi-cli, AutoGen, Reasonix, UI-TARS), MaxClaw archived, MetaGPT demoted to Tier 2, Pi promoted — with the Reasonix driver frozen at the exact build these grids ran ([governance.md](https://github.com/dz3ai/allclaws/blob/main/docs/governance.md)). **(6)** Release-watch: OpenClaw's 12.1 train, Hermes past 0.23.5, GoClaw's overdue stable, ZeroClaw's first tag since 0.9.0. **(7)** The Year-in-Review.

---

*[中文版](/allclaws/blog/2026/12/03/ai-agent-ecosystem-report-november-2026-zh/)*

*Data: eight tracked projects from three weekly submodule runs over git (Nov 2 → Dec 1); the other twenty repositories from the GitHub API on 2026-12-02 (commits on the mapped active branch, Nov 1 → Dec 1; releases by publish date); OpenClaw tags by creation date; benchmark grids at [benchmark_results/longrun](https://github.com/dz3ai/allclaws/tree/main/test_framework/benchmark_results/longrun) (2026-11-17T21-50-22, 2026-11-22T14-46-42); weekly digests for [Nov 13](https://github.com/dz3ai/allclaws/blob/main/docs/reports/weekly/2026-11-13-submodule-weekly.md), [Nov 20](https://github.com/dz3ai/allclaws/blob/main/docs/reports/weekly/2026-11-20-submodule-weekly.md) and [Dec 1](https://github.com/dz3ai/allclaws/blob/main/docs/reports/weekly/2026-12-01-submodule-weekly.md). Commit counts include catalog, CI and merge noise where noted. Project: [dz3ai/allclaws](https://github.com/dz3ai/allclaws).*
