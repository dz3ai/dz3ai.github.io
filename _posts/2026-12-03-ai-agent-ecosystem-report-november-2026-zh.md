---
layout: post
title: "AI Agent 生态月报：2026 年 11 月 —— harness 由模型决定"
lang: zh
date: 2026-12-03 09:35:00 +0800
author: Danny Zeng
categories: [月度报告]
tags: [ecosystem, monthly-report, benchmark, function-calling, harness-design, local-models, protocol-split, openclaw, hermes, reasonix, release-train, codex, longrun]
source_repo: allclaws
canonical_url: https://dz3ai.github.io/allclaws/blog/2026/12/03/ai-agent-ecosystem-report-november-2026-zh/
---

十月的月报把**节奏**——发布通道、质量教义、审查流水线——定为这个生态的运行教义。十一月给出的结果，却在追问节奏究竟是为了什么。三周之内，我们的测试平台跑了 200 多次 agent 运行：先是四个 harness 对两个模型，然后是七个 harness 对一个模型。这套测试台到目前为止测到的最干净的效应，不是某个模型，也不是某个 harness，而是**两者之间的交互**。

本报告的论点：**harness 排名是一个（模型 × harness × 任务形状）的张量。**任何把它压成单一维度的排行榜——几乎所有排行榜都在这么做——测的是压缩本身，不是 agent。我们的网格从测量这一侧证明了这一点；生态自己的源码和发布日志，从另一侧说了同一件事。

*数据窗口：2026 年 11 月（11 月 1 日 → 12 月 1 日）。八个跟踪项目来自三次每周子模块运行（11 月 2→13 日、13→20 日、20 日→12 月 1 日）；其余二十个仓库来自 12 月 2 日的 GitHub API 扫描；基准数字来自 11 月 14–23 日的网格。计数在注明处包含 CI 与合并噪声。*

---

## 打破排行榜的网格

**两层，八十次运行**（[11 月 18 日](/allclaws/blog/2026/11/18/the-model-harness-interaction/)）。同样四个 driver——hermes、aider、kimi_code、reasonix——对本地 35B 通才模型和云端 glm-5.3 各跑五个任务。在本地模型上四个 driver 都是 8/10，看起来可以互换。换到云端模型它们就分开了：hermes 10/10、reasonix 9/10、kimi_code 8/10、aider 6/10。区分它们的是 `refactor-multi` 的结构检查——"这个公式在全仓库最多出现一次"——它在 35B 上杀掉了所有 driver（0/8），然后在 glm-5.3 上被 hermes 2/2、reasonix 1/2 攻克。Aider 在 `legacy-migrate` 上朝*相反*方向移动：本地 2/2，云端 0/2，迁移到一半的代码树以退出码 0 报告成功。

只跑一个模型的基准会得出两个错误结论：35B 不会重构；aider 没问题。

**一个模型、七个 harness、七十次运行**（[11 月 23 日](/allclaws/blog/2026/11/23/protocol-split-function-calling-zh/)）。同样五个任务跑在局域网 fleet 路由后面的 `qwen3-coder-30b` 上。分界线是 harness 怎么驱动模型——原生 function-calling（发一份 tools 定义，解析 `tool_calls`），还是文本协议（让模型用文字写 diff 和命令，再去解析这些文字）：

| harness | 协议 | 通过数（满分 10）|
|---|---|---:|
| reasonix、hermes、nanobot、openclaw | 原生 | 各 6 |
| goclaw | 原生 | 3 |
| aider | 文本 | 0 |
| kimi_code | 按源码为原生 | 0 |

原生 harness 合计 27/50；aider 0/10；kimi_code 0/10。在 35B 通才模型上，原先四个 driver 不分协议都是 8/10。**协议敏感性是模型属性，不是 harness 属性。**失败有固定的形状：aider 的模型在*叙述*——一段流畅的计划，然后沉默，退出码 0，中位数 55 秒；kimi_code 一遍遍重复它的开场句，直到任务超时。

任务表也随模型重排。35B 轻松解决的 `legacy-migrate` 跌到 1/14；35B 上从未解决的 `refactor-multi` 被攻克了 3/14——由三个不同的原生 harness 各破一次，没有一个破两次。coder 模型用通才的广度，换来了对结构细节的、代码形状的注意力。

## 生态早已投过票

第二个网格开跑之前，我们先按"怎么驱动模型"给全部 29 个跟踪仓库做了源码级分类（[分类报告](https://github.com/dz3ai/allclaws/blob/main/docs/reports/harness-function-calling-taxonomy.md)）：**原生 17、纯文本 1、混合 5、框架 4、骑乘宿主或本地不可检 2。**我们随后测出的分界，正是生态早已划下的那条线。

- **aider 是唯一的纯文本 harness——而且它休眠了。**自 5 月 22 日以来没有任何推送。diff 时代最后的幸存者无人维护，而它也正是 coder-30b 网格里被惩罚得最重的 harness。
- **混合型继承了失败模式。**qwen-agent 和 agent-zero 为不支持原生工具调用的模型保留文本协议解析作为兜底——连同这种解析所有可能失败的方式一起继承了。
- **原生是必要条件，不是充分条件。**kimi_code 有一条完整的 `tool_calls` 管线（kosong → openai-common），却在两个网格里一次都没通过。两个网格跑的都是 **2.5.3**（11 月 10 日发布）。上游随后在 11 月 26 日之前发到 2.8.1，共十个正式版，再过几天又落了几个标题为 *announce the current tool catalog after compaction* 和 *restore loop tool baseline from session journal* 的提交——修的恰好是我们的悖论所在的那一层。这不是结论；这是十二月要做的第一个实验。
- **最大的平台把假设摆到了明面上。**OpenClaw 的 `feat(models): declare every Chat Completions compat default` 是一个小提交，含义却很大：harness 一直在默默依赖哪些协议默认值，现在成了一张清单。

## 同一个故事，往下一层：传输线

我们的 codex driver 从未跑过本地层。Codex 说的是 Responses API；DeepSeek 和智谱的编程端点只有 chat。这是一家厂商的协议选择，却变成了下游所有人的兼容性决定——和 function-calling 分界是同一个形状，只是低了一层。

十一月的发布日志显示生态正在消化它。**NanoClaw 钉住 Codex 0.169.0，"让 ChatGPT 登录能用 GPT-6.2"**——0.169.0 发布于 11 月 13 日，是 **Codex 本月九个正式版**之一（rust-v0.167.0 → 0.172.0，旁边还有近 60 个预发布版）。Hermes 修了*在 Codex Responses 上重放合并后的压缩摘要*。OpenClaw 在附带额度用尽后转用购买的 Codex 额度，并解释 Codex workspace 沙箱为何失败。ZeroClaw 上了 Codex 设备码登录，在 CLI 里显示 Codex 订阅用量。PraisonAI 现在复用已存储的 Responses 会话状态。

放在一起读：function-calling 协议决定哪些 harness 能配某个模型；传输线 API 决定某个 harness 能碰到哪些模型。模型选择 harness；传输线选择模型。

## 节奏，多轨并行——以及一次关停

**OpenClaw** 在跟踪窗口里往 `main` 落了约 11,000 个提交，十一月创建了 **27 个版本 tag**——整个十月是 28 个。其中十三个是 11.x 线的正式版（11 月 4 日的 `v2026.11.1` 到 11 月 30 日的 `.13`），七个集中在最后九天。周围是 `.5` 和 `.10` 两条 beta 线、十二月列车（`v2026.12.1-beta.1`，11 月 27 日，到 12 月 1 日已到 beta.4）、仍在接收发布的十月线（11 月 2 日的 `v2026.10.10`，回补 `.33` 和 `.34`），以及一次对*九月*线的回补（`v2026.9.37`）。`v2026.11.10`（11 月 25 日）是特性版本——**Deep Research**（一份带引用的报告，把相互冲突的来源并排引用，把悬而未决的问题列在 *Unresolved* 下）、**Knowledge**（一个可选开启的本地知识库，记录人、项目和决策，自动召回从影子模式开始）和 **Browser handoff**（遇到登录墙和验证码时，用户接管 agent 控制的浏览器标签页）——changelog 给出的规模是 7,671 个 pull request、349 位贡献者。

12 月 1 日的跟踪运行带来一个结构性发现：所检查的发布 tag 没有一个是 `main` 的祖先。发布是在一条独立、保留未压缩历史的线上切出来的——`.9` 和 `.10` 两个 tag 之间有 8,309 个提交，而同样两天里 `main` 上只落了约 770 个。`main` 的日志不等于一个发布的内容，任何只读 `main` 的跟踪都会少算。日提交量在月内一路爬升（11 月 20 日 172 → 11 月 30 日 666），最后一个窗口的 `test` 提交周环比涨了五倍。

**Hermes-Agent** 记录了 18,726 个提交——约每天 620 个，把噪声折算掉之后和它十月的节奏差不多。噪声有个名字：一波**插件目录**，"Plugin Hackathon"的条目、审核披露和重新钉选填满了月初的日志。月末则是压缩修复、gateway 启动器退出码和发布工程。八个正式版（`v0.22.6` → `v0.23.5`）加上几乎每日的 canary。

其余成员按发布数排：**kimi-code** 14 个正式版（2.5.0 → 2.8.1）加一条桌面线（1.4.0 → 1.5.1）和每日 canary；**browser-use 11 月 10 日发布了 1.0.0**，到 11 月 30 日补到 1.0.10；**copilot-cli** 12 个正式版和约 45 个后缀构建，公开仓库现在记录的是一个 CLI *服务器*容器；**praisonai** 九个（v4.7.23 → v4.8.4）；**GoClaw** 九个 beta（`.242` → `.250`），然后 11 月 19 日之后陷入沉默——十月期待的 3.15.0 正式版至今没有发布。**NanoClaw** 的 `v2026.11.0` 在 11 月 20 日转为正式版，距 beta.1 十一天。**NanoBot** 打了 `v0.4.1` 和 `v0.4.2`。**ZeroClaw** 11 月 11 日发布 `v0.9.0`，之后跑了 269 个提交没有 tag。

**而 Reasonix 在 11 月 12 日被归档。**十二天里七个 Studio 发布（`v2.56.1` → `v2.61.0`），然后是 README 通告：*"Reasonix is no longer maintained as of 2026-11-12. The final release is v2.61.0; there will be no further releases, fixes or issue triage. The project is MIT-licensed and forks are welcome."*最后一天的提交是一场明明白白的关停——退役反馈渠道、崩溃报告上传和匿名统计；移除社区渠道、捐赠信息和赞助商栏目；为了 GO-2026-6859 把 Go 升到 1.26.11。这是本季度第二个被上游归档的 Tier-1 平台，第一个是 9 月 21 日的 kimi-cli。我们的网格在归档之后四到十天跑了它——双层网格 17/20，coder-30b 上 6/10。那个队列里第二好的 harness，已无人维护。它并不孤单：**AutoGen 已于 10 月被微软归档**（最终版 0.7.5；4 月起进入维护模式）——直到 12 月 3 日的治理评审才被发现。

## 默认即安全

本月最安静的一条跨项目模式：安全状态不再是可选项。

**NanoBot** 默认把新 profile 限制在自己的 workspace 内，访问权限在创建 profile 时选定，而不是在运行时。**ZeroClaw** 在 `v0.9.0` 之后的几个星期里做边界收敛——六个 RustSec 补丁、MCP SSE 端点限制在服务器同源、SOP 决策默认拒绝——然后加了 `file_read` glob 过滤、DNS 钉定的直连传输、Slack `block_actions` 白名单，并在没有运行时路径强制执行的情况下拒绝运行 `zeroclaw estop`。**OpenClaw** 在 HTTP 调试抓包里遮蔽短请求凭据，把读权限检查移到准入环节，并要求已认证的 IMAP 发件人匹配白名单。**OpenHuman**——2,151 个提交，自 10 月 9 日起没有 tag——建了一套 jail 命令策略：被 jail 的命令不碰宿主，受保护路径的底线只对沙箱 shell 放宽，放宽后解析到宿主的命令一律拒绝。**Eliza** 补上了 loopback 信任的缺口（`.localhost` 子域、IPv4 转换的通配地址、绑定端口校验）而没有扩大本地信任。**Agent-Zero** 要求 OAuth 模型代理必须认证，并停止 A2A 环境令牌转发——同一天它修了一个备份恢复的路径穿越。**OpenWorker** 在私有 OpenShell 沙箱里跑集群 agent 循环，并加了 workspace 文件审批控制。**HiClaw** 通过 gateway 校验 Worker 的 MCP 授权。

有一次回滚值得记下：RocketRide 11 月 24 日落了实时权限复核和连接撤销，11 月 30 日又撤了——和十月 Kimi-Code 展示的"先加固、再回滚"是同一个模式。会破坏工作流的安全加固，仍然会先被撤回。

## 账单到了终端

十月把账单可见性标为生态最响亮的未满足需求；十一月把它推进到了 CLI 层。**OpenClaw** 支持用 Google AI Ultra 套餐登录，显示套餐的每周结束日期并在到期前一天警告，在附带额度用尽后转用购买的 Codex 额度，并在它的 iOS 应用里放上了用量和套餐限额。**ZeroClaw** 在终端里显示 Codex 订阅用量和一个 OpenRouter 余额开关。**NanoBot** 在设置里展示完整的 token 用图景。还不是 token 级的记账——我们自己的网格仍然不能按 token 排名——但方向没有变。

## 平台活跃度总览

| 平台 | 关键变化 | 活跃度 |
|----------|-------------|----------|
| OpenClaw | 约 11,000 个提交；**27 个版本 tag**（11.1→11.13 共 13 个正式版；12.1 列车 11 月 27 日开启；对 10 月和 9 月线回补）；v2026.11.10 特性版本（Deep Research、Knowledge、Browser handoff）；tag 不在 `main` 上切出 | 🔴 |
| Hermes-Agent | 18,726 个提交（插件目录浪潮）；v0.22.6→v0.23.5（8 个正式版）+ 几乎每日的 canary；压缩、gateway 启动器、发布工程 | 🔴 |
| Eliza | `develop` 上 4,812 个提交（合并居多）；v2.0.5；loopback/bind-host 信任加固；模型输出围栏 | 🔴 |
| OpenHuman | 2,151 个提交；**自 v0.64.15（10 月 9 日）起无 tag**；jail 命令策略；记忆 harness | 🔴 |
| Codex | 9 个正式版（rust-v0.167.0→0.172.0）+ 约 60 个预发布版；Responses-only 的传输线使它进不了我们的本地层 | 🔴 |
| Dify | 1,014 个提交；1.19.0、1.20.0；严格类型迁移继续；终端用户认证 | 🟠 |
| PraisonAI | 1,001 个提交；v4.7.23→v4.8.4（9 个）；复用 Responses 会话状态；封闭的结构化输出 schema；webhook 签名校验 | 🟠 |
| Nanobot | 300+ 个提交；v0.4.1、v0.4.2；会话管理重设计；新 profile 默认限制在 workspace 内；基准首秀 6/10 | 🟠 |
| ZeroClaw | v0.9.0（11 月 11 日），之后 269 个提交无 tag；RustSec 清扫；OIDC refresh grant；4 项破坏性移除（退役 `gemini_cli`） | 🟠 |
| Browser-Use | **1.0.0（11 月 10 日）** → 1.0.10；带国家提示的 `rotate_proxy`；通过远程调试接管用户的 Chrome | 🟠 |
| Kimi-Code | 504 个提交；2.5.0→2.8.1（14 个正式版）+ 桌面版 1.4.0→1.5.1；内置浏览器成为原生 agent 工具；基准在 2.5.3 上 0/10 | 🟠 |
| NanoClaw | v2026.11.0 正式版（11 月 20 日），beta.1→rc.3 用了十天；钉住 Codex 0.169.0；发布后维护 | 🟡 |
| AgentScope | 298 个提交；v2.0.12；RAG 解析修复；上下文压缩保护；`$ref`/`$defs` schema 解析 | 🟡 |
| OpenWorker | 289 个提交；skills-v0.1.0-beta.2（预发布）；集群循环跑在私有 OpenShell 沙箱；持久的 Modal workspace | 🟡 |
| HiClaw | 212 个提交；v1.2.6→v1.2.9；通过 gateway 校验 Worker MCP 授权；Worker 本地 MCP 文件暂存 | 🟡 |
| GoClaw | beta.242→.250（9 个），然后 11 月 19 日后沉默；3.15.0 正式版仍未发布；基准 3/10，中位数 850 秒 | 🟡 |
| RocketRide | 170 个提交；server-v3.6.0 / clients v1.6.0 / vscode-v1.6.0（11 月 4–5 日）；权限复核修复落地又撤回 | 🟡 |
| Agent-Zero | `ready` 上 62 个提交；v2.15、v2.16；OAuth 代理认证；停止 A2A 环境令牌转发；A0Cleaner | 🟡 |
| Copilot-CLI | 24 个 changelog 提交；v1.0.106→v1.0.117（12 个正式版 + 约 45 个后缀构建）；CLI 服务器容器；连接令牌不再落文件 | 🟢 |
| Claw-AI-Lab | `master` 上 5 个文档提交（GitHub Pages 站点、CITATION.cff、MIT 许可证）——五个月来的首次推送 | 🟢 |
| Reasonix | **11 月 12 日归档**；12 天 7 个 Studio 发布后的最终版 v2.61.0；关停版退役了遥测、赞助商和渠道 | ⚫ |
| Aider | 0 个提交；最后一次推送 5 月 22 日——生态里唯一的纯文本 harness 无人维护 | ⚫ |
| AutoGen | **上游 2026 年 10 月归档**（最终版 0.7.5；4 月起进入维护模式） | ⚫ |
| MaxClaw | 自 6 月 13 日休眠——Q4 治理评审退出目录 | ⚫ |
| IronClaw | 无提交（分支头停在 9 月 29 日） | ⚫ |
| ClawTeam | 17 个 README 提交（Bilibili 链接、AI 创作者大赛） | ⚫ |
| MetaGPT（降级为 Tier 2）/ Qwen-Agent | 0 个提交（最后推送 1 月 21 日 / 3 月 4 日） | ⚫ |
| Kimi-CLI | 9 月 21 日归档 | ⚫ |

## AllClaws 项目动态

测试平台这个月长大了。**首个任务队列 11 月 14 日关闭**——五个场景，13/13 次有效 agent 运行通过，每个参考补丁都逐字节重新验证一致，发现并修了四个 harness 缺陷。随后是**双层网格**和**协议分界网格**：十一个 driver 里的八个、三个模型，200 多次运行，API 花费 $0。三个 driver 从分类报告晋升到基准——nanobot、goclaw 和 openclaw——每一个都需要不同的钥匙才能无头运行；openclaw 的 `agent exec --json` 事后证明就是为可复现运行而生的。本地层迁到了 fleet 路由后面，一个端点现在服务所有本地模型。

四篇文章（[11 月 14 日](/allclaws/blog/2026/11/14/test-platform-first-cohort-closed/)、[11 月 18 日](/allclaws/blog/2026/11/18/the-model-harness-interaction/)、[11 月 20 日](/allclaws/blog/2026/11/20/weekly-highlights-release-train-week-zh/)、[11 月 23 日](/allclaws/blog/2026/11/23/protocol-split-function-calling-zh/)），三次每周跟踪运行，以及 12 月 1 日对[最新进展](https://github.com/dz3ai/allclaws/blob/main/docs/LATEST_UPDATES.zh-CN.md)页面的双语刷新。H2 路线图显示 13 项全部完成；Q4-8（范式持久性深挖）仍标记为计划中。

跟踪卫生：Claw-AI-Lab 的默认分支现在是 `master`（分支图里还写着 `preview-v1.1.0`）；OpenClaw 的发布 tag 不在 `main` 上；IronClaw 有两套 tag 命名，最新的是 `ironclaw-v1.4.1`。11 月 13 日的周报少报了 OpenClaw 的 tag——七个在其窗口内创建的 tag 是随着后来的 `--tags` 拉取才到的。

## 展望十二月

**（1）**在包含月末工具目录修复的构建上重跑 kimi_code——悖论还在吗？**（2）**goclaw 的 3/10、中位数 850 秒，闻起来像迭代预算问题而不是协议问题；查清楚。**（3）**在为"aider 换更强的模型反而变差"的机制下定论之前，先从归档的对话记录里验证它。**（4）**在任何人按成本排名之前，先把跨 driver 的 token 记账标准化。**（5）**治理：延期的季度评审已于本报告定稿当天（12 月 3 日）举行——裁决了四起上游归档（kimi-cli、AutoGen、Reasonix、UI-TARS），归档 MaxClaw，将 MetaGPT 降级为 Tier 2，晋升 Pi——Reasonix 的 driver 冻结在这些网格实际跑过的那个构建上（[governance.md](https://github.com/dz3ai/allclaws/blob/main/docs/governance.md)）。**（6）**发布观察：OpenClaw 的 12.1 列车、Hermes 过 0.23.5 之后、GoClaw 迟到的正式版、ZeroClaw 自 0.9.0 以来的第一个 tag。**（7）**年度回顾。

---

*[English version](/allclaws/blog/2026/12/03/ai-agent-ecosystem-report-november-2026/)*

*数据来源：八个跟踪项目来自三次每周子模块运行（git，11 月 2 日 → 12 月 1 日）；其余二十个仓库来自 2026-12-02 的 GitHub API（映射的活动分支上的提交，11 月 1 日 → 12 月 1 日；按发布日期计的 release）；OpenClaw tag 按创建日期；基准网格见 [benchmark_results/longrun](https://github.com/dz3ai/allclaws/tree/main/test_framework/benchmark_results/longrun)（2026-11-17T21-50-22、2026-11-22T14-46-42）；周报见 [11 月 13 日](https://github.com/dz3ai/allclaws/blob/main/docs/reports/weekly/2026-11-13-submodule-weekly.md)、[11 月 20 日](https://github.com/dz3ai/allclaws/blob/main/docs/reports/weekly/2026-11-20-submodule-weekly.md)和 [12 月 1 日](https://github.com/dz3ai/allclaws/blob/main/docs/reports/weekly/2026-12-01-submodule-weekly.md)。提交计数在注明处包含插件目录、CI 和合并噪声。项目：[dz3ai/allclaws](https://github.com/dz3ai/allclaws)。*
