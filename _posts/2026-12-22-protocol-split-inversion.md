---
layout: post
title: "The Protocol Split, Inverted: One Model Swap Turns 33/70 into 63/70"
date: 2026-12-22 08:30:00 +0800
author: Danny Zeng
categories: [Ecosystem Analysis]
tags: [benchmark, protocol-split, function-calling, local-models, qwen4, gufo, inference-engine, amd-strix-halo, aider, kimi-code, harness-design]
source_repo: allclaws
canonical_url: https://dz3ai.github.io/allclaws/blog/2026/12/22/protocol-split-inversion/
---

A month ago [we reported](/allclaws/blog/2026/11/23/protocol-split-function-calling/) the cleanest effect our benchmark had ever produced: on `qwen3-coder-30b`, seven harnesses split perfectly along the line of *how they drive the model*. Native function-calling passed 27/50; pure-text aider and protocol-driven kimi_code went **0/20**. We concluded that protocol sensitivity is a **model property, not a harness property**. On December 13, a full re-run after a fleet rebuild confirmed it: 33/70, text camp still 0/20.

Last night we ran the experiment that conclusion demanded: **the same seven harnesses, the same five tasks, the same two repetitions — one model swap.** The fleet's general slot (`qwen4-35b-a3b`, now served by the gufo 0.43 engine with speculative decoding at a 256K context) became the benchmark pin instead of the coder model. Eight and a half hours later, seventy runs, zero dollars:

| harness | protocol | coder-30b (Dec 13) | **qwen4-gufo (Dec 22)** | median wall (was) |
|---|---|---:|---:|---|
| nanobot | native | 7/10 | **10/10** | 45 s (was 169 s) |
| kimi_code | native-by-source | 0/10 | **10/10** | 73 s (was 2700 s) |
| aider | **text** | 0/10 | **9/10** | 51 s (was 42 s*) |
| reasonix (frozen) | native | 8/10 | **9/10** | 54 s (was 212 s) |
| goclaw | native | 5/10 | **9/10** | 167 s (was 633 s) |
| hermes | native | 7/10 | **8/10** | 92 s (was 240 s) |
| openclaw | native | 6/10 | **8/10** | 64 s (was 295 s) |
| **Total** | | **33/70** | **63/70 (90%)** | grid ~8.5 h |

\* December's 42 s was a fast-fail; 51 s is now a real solve.

**Native camp: 44/50. Text camp: 19/20.** The dividing line did not move to favor the other side — it vanished.

## The inversion

The protocol split never said text protocols are bad. It said this model refuses to write them. On coder-30b, aider asked for SEARCH/REPLACE diff blocks and received fluent narrated plans instead — "I will resolve these issues in order…" — then exited cleanly with nothing edited. Twenty runs, twenty variations of the same narration. kimi_code looped its intent sentence until the task timeout, and its median wall-clock *doubled* between cycles while passing nothing.

On qwen4-gufo, aider passed 9/10 — including the four feature-crud and legacy-migrate runs it had failed across both coder-30b cells. kimi_code went 10/10 at a 73-second median. We had shipped a 15-minute wall-clock cap for kimi_code's runaway loops the evening before; **it never engaged once** — the pathology left with the old model.

So the November conclusion holds, now in both directions: **protocol sensitivity is a model property.** coder-30b is protocol-sensitive; qwen4-35b-a3b is not. What changed overnight was not harness design. It was model compliance.

## The last differentiator

With protocol differences gone, one task still separates the field: **`refactor-multi` fell 8/14 — exactly where it stood on coder-30b.** gh-issue, legacy-migrate and triage-burndown all went 14/14; feature-crud went 13/14 (goclaw lost one run to a process-level exit, the grid's only non-scoring failure). The hardest task is hard for structural reasons, not protocol ones: it demands coordinated multi-file edits, and aider, hermes, openclaw and reasonix each dropped at least one rep. Whatever the next ceiling is, it lives there — and unlike last month, it no longer splits along protocol lines.

Two side notes worth their own paragraphs:

- **The frozen driver held its rank.** Reasonix — archived upstream, pinned since November by our §5.0 rule — scored 9/10, second only to nanobot and kimi_code, while remaining the slowest per-token and carrying its known receipt anomaly (221K median input tokens; its pass/fail is trustworthy, its token columns are not). Keeping the archived build measurable, rather than rewriting history, keeps producing signal.
- **The cap mechanism earned its keep differently than planned.** We added per-driver timeout caps expecting to contain a harness pathology. Instead the grid showed the pathology was model-side all along, and the cap retired into insurance: every capped run carries a note in its results, none ever triggered.

## What this does and does not show

This cell changes two things at once — the model and its serving context (256K vs 128K), and qwen4 is a thinking model — so we deliberately do not claim the jump decomposes into "better reasoner" vs "better instruction compliance" vs "more context." What we can claim: **the entire 33→63 delta came from the model pin, with harnesses byte-identical between the December 13 and December 22 grids.** Decomposing the delta is January's first experiment; our prior is that compliance (the willingness to emit the harness's output format at all) dominates, because the two harnesses that scored literal zero flipped to near-perfect.

There is also a practical irony for local-rig operators: the fleet guide routes *code tasks* to `qwen3-coder-30b` — and the guide is right, for single-turn mechanical loops where it is the fastest thing on the box. But seven-harness whole-task agentic work is a different objective, and on this rig the "general" model beat the "coder" model 63/70 vs 33/70. The guide's routing answers "which model finishes one tool call fastest"; benchmarks answer "which model finishes the job."

## The takeaway

If you benchmark harnesses on one model, you are measuring a *pair* and reporting it as a harness score. The month's arc, in one line each: November found the split; December 13 held it stable across a fleet rebuild; December 22 erased it with one model swap. A 0% is not a capability ceiling — it can be a compliance refusal — and a harness written off at 0/20 (aider, dormant upstream since May; kimi_code, rebuilt after its predecessor was archived) can be the top of the table after an engine update it never had to make.

The grid data is public in the repository under `test_framework/benchmark_results/longrun/2026-12-21T23-30-57/`. Total program spend since August: still $0.
