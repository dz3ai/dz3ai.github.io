---
layout: post
title: "十一月月报已发布——同时有五个平台退出目录"
lang: zh
date: 2026-12-04 10:05:00 +0800
author: Danny Zeng
categories: [项目更新]
tags: [AllClaws, monthly-report, governance, catalog, archival, kimi-cli, autogen, reasonix, maxclaw, metagpt, frozen-driver]
source_repo: allclaws
canonical_url: https://dz3ai.github.io/allclaws/blog/2026/12/04/november-report-and-catalog-trim-zh/
---

本周有两件事赶在了一起。[十一月生态月报](/allclaws/blog/2026/12/03/ai-agent-ecosystem-report-november-2026-zh/)发布了——而在对照上游核对它的平台表时，我们补跑了已经迟到两个月的季度治理评审。这次评审让五个平台退出目录。这篇文章是两件事的简版。

## 十一月月报

论点：**harness 由模型决定。**harness 排名是一个（模型 × harness × 任务形状）的张量，任何把它压成单一维度的排行榜，测的都是压缩本身，不是 agent。它建立在 11 月 200 多次 agent 运行、API 花费 $0 之上：同样四个 harness 在本地 35B 上看起来可以互换，换到前沿模型就分开了；七个 harness 在同一个本地 coder 模型上，一边是原生 function-calling（27/50），一边是彻底失败的两个（0/20）。周围还有：OpenClaw 的 27 个版本 tag、browser-use 的 1.0、Codex 的九个正式版，以及一个早已投过票的生态——月报分类的 29 个仓库里有 17 个原生驱动模型，只有一个还在说散文。

## 为什么五个平台退出

评审原定 10 月 5 日，一直没有举行。把每个仓库逐一对照上游，发现**一个季度里有四起归档没人处理过**——kimi-cli（9 月 21 日）、AutoGen（10 月）、Reasonix（11 月 12 日）和 UI-TARS——而规则手册里没有任何一条能接住它们：唯一的出口是"六个月无提交"，按这条，kimi-cli 要到明年 3 月才会被移出。所以评审先修规则，再执行：

| 平台 | 上游发生了什么 | 我们做了什么 | 留下了什么 |
|---|---|---|---|
| **kimi-cli** | 9 月 21 日归档（最终版 1.52.0）；由 kimi-code 接替 | 归档——移除 submodule、config 条目和它的基准 driver | 接替者 kimi-code，继续跟踪 |
| **AutoGen** | 10 月被微软归档（最终版 0.7.5；4 月起进入维护模式） | 归档——直到这次评审才被发现；移除 config 与运行时基准条目 | 引用它的十份研究报告，保持原样 |
| **Reasonix** | 11 月 12 日归档（最终版 v2.61.0）："不再维护" | 退出目录；基准 driver **冻结**在 11 月网格实际跑过的构建上 | 11 月结果的可复现性——今后每次运行都标注*冻结* |
| **MaxClaw** | 自 6 月 13 日起无实质性提交 | 归档——四个月规则下的首次停滞平台移除；每周 tracker 减为 7 个项目 | — |
| **MetaGPT** | 自 1 月 21 日起无实质性提交（最后发布 v0.8.2） | **降级为 Tier 2**——移除 submodule 和 config | 它在外部框架文档中的章节，标注为 Tier 2 |

UI-TARS——上游已归档、自 2025 年起沉默——同时移出观察名单。

## 对读者意味着什么

- **Tier-1 平台 35 → 30**：10 个 claw、16 个外部框架、3 个 CLI 编程代理、1 个数字孪生。Tier 2 是 MetaGPT 加 7 个 harness 生态。
- **CLI 编程代理成了最薄的类别**——aider、copilot-cli、codex——而 aider 自己从 5 月 22 日起就休眠了。它留下来，是因为它是生态中唯一的纯文本 harness、是一个开放的研究问题，不是因为它还在前进。
- **平台比较文档末尾新增了历史附录**，记录每一次退出：最终版本、日期、原因。研究报告不动。
- **十一月月报里的任何内容都没有撤回。**数字成立；冻结的 Reasonix driver 钉在产生这些数字的那个提交上。

## 规则变化，简述

- 上游归档——或维护者宣布停止维护——平台在下一个月度周期退出目录，不做标准检验。
- *停滞*现在指四个月无实质性提交，以上游为准。仅文档的提交潮不重置计时。
- "被两份以上报告引用"改为"有报告的结论依赖于它"。旧标准早已无法满足：每个候选都有四份以上的引用。
- 错过的季度评审在下一个月度周期补跑并记录。下一次是 2027 年 1 月 4 日。
- 准入与移除 checklist 逐项写出——15 个和 20 个文件。此前它们只被提及过。

## 接下来

Pi 晋升 Tier 1（125.4K★，v1.8.0）已批准，等一次形态核查。LangBot、Letta 与 Mem0 之间的取舍、dsh 的 1.0，都在 Q1 的议程上。给所有复现我们网格的人一句话：Reasonix 的 driver 从一个钉住的提交构建，并会把自己报告为冻结。它不会再被当作仍在维护的 harness 排名。

---

*[English version](/allclaws/blog/2026/12/04/november-report-and-catalog-trim/)*

*来源：[十一月月报](/allclaws/blog/2026/12/03/ai-agent-ecosystem-report-november-2026-zh/)；治理规则 [governance.zh-CN.md](https://github.com/dz3ai/allclaws/blob/main/docs/governance.zh-CN.md) 与[评审记录](https://github.com/dz3ai/allclaws/blob/main/docs/PROJECT_STATUS.md)；平台比较文档中的[历史附录](https://github.com/dz3ai/allclaws/blob/main/architecture/platform_comparison.zh-CN.md)；承载这一切的[十二个提交](https://github.com/dz3ai/allclaws/compare/42455b1...cfc905e)。项目：[dz3ai/allclaws](https://github.com/dz3ai/allclaws)。*
