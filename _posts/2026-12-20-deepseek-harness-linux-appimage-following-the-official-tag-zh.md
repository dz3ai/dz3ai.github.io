---
layout: post
title: "deepseek-harness：为 Linux 构建的 AppImage —— 跟进官方 0.3.0-rc.4 tag"
lang: zh
date: 2026-12-20 11:00:00 +0800
author: Danny Zeng
categories: [deepseek-harness, 桌面端]
tags: [deepseek-harness, appimage, linux, electron, release, packaging, mirror]
---

我的 [deepseek-harness fork](https://github.com/dz3ai/deepseek-harness) 已同步到上游 `dsh-v0.3.0-rc.4` 发布线，并构建、发布了可测试的 Linux x64 AppImage。这篇文章记录发了什么，以及打包流水线在国内网络下撞到的两个下载障碍——都不用改产品代码就能解决。

## 发布了什么

- **Release**：[fork 上的 dsh-v0.3.0-rc.4](https://github.com/dz3ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.4) —— `deepseek-harness-0.3.0-rc.4-linux-x86_64-unsigned.AppImage`，392 MB，SHA-256 `9c38c43b…d84bf7` 见 release 说明。
- **诚实细节**：release tag 指向实际构建 commit（`9e7a095561`，上游 rc.4 同步到 master 的合并点，干净工作树），而不是上游 release 分支上的 tag commit。产物与 tag 保持可核对。
- **包含内容**：Electron 44.11.5、捆绑 Node 24.22.3 运行时，以及 rc.3+rc.4 的全部变更——allowed-hosts 强制执行、Computer Use 默认开启、Linux AppImage 发布渠道、Connectors MCP 导入、IM Thread-as-Chat（破坏性变更）、workflow/Ralph 工具移除。
- **验证**：流水线对最终 AppImage 跑完了打包后冒烟检查——捆绑 CLI 离线插件安装/卸载、Web 启动、Office 技能（DOCX/XLSX/PPTX 转 PDF、渲染、转换、重算）、koffi/sharp/pty/grep/glob 探针全部通过。

## 障碍一：Electron 二进制永远下载不完

打包流水线在这台机器上编译只要约两分钟——Host、client bundle、Web 前端、Electron shell——然后卡在 `prepare:runtime` → `download:electron` 整整 **58 分钟**。原因：`@electron/get` 从 GitHub release assets 拉 Electron 44.11.5 的 zip，这个源在国内网络基本不可用。

修复只需一个环境变量，因为 `@electron/get` 认 `ELECTRON_MIRROR`：

```sh
ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/ pnpm run package:desktop:linux:x64:local
```

同样的包、同样的版本，**8 秒**搞定。（MirrorZ 的 `github-release` 镜像在这条路径上无响应；npmmirror 不到一秒返回 200。）

## 障碍二：primary-runtime 资产的 5 分钟超时

Electron 解决后，失败转移到了 `prepare:primary-runtime`——它负责下载负载的解释器栈：Node 来自 nodejs.org，CPython 来自 `astral-sh/python-build-standalone` 的 GitHub release，还有 14 个来自 files.pythonhosted.org 的 wheel。每个资产都有硬超时——`DSH_RESOURCE_DOWNLOAD_TIMEOUT_MS`，默认 300000——CPython 那 ~40 MB 在 GitHub 上直接超了。

脚本把每个资产按**锁定的 SHA-256 作为键**缓存，命中且校验一致的文件直接跳过下载。所以与其对抗超时，不如预填缓存：用最快的镜像把每个锁定资产拉下来（Node 走 npmmirror，GitHub 走源站或代理，PyPI 走源站——只要不困在 300 秒里，全都通），用 `sha256sum` 对照 lock 校验，放到 `<cache>/<sha256>`。16 个资产全部校验通过，产品代码零改动。

填完缓存后，完整构建——编译门禁、运行时解包、electron-builder AppImage、打包后冒烟——只要 **~5 分钟**，而且因为每个下载都命中缓存，重建也维持这个速度。

## 注意事项

这是**未签名的本地构建**，用于测试，不是官方发布产物——官方流程使用 preset 配置环境并生成 release manifest。请以普通用户运行；首次启动会安装用户级 `~/.local/bin/dsh` 命令、桌面入口和 `dsh://open` 处理器（需要 `desktop-file-utils`）。切换不同构建前请完全退出。
