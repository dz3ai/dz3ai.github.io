---
layout: post
title: "deepseek-harness: A Linux AppImage for 0.3.0-rc.4, Following the Official Tag"
date: 2026-12-20 11:10:00 +0800
author: Danny Zeng
categories: [deepseek-harness, Desktop]
tags: [deepseek-harness, appimage, linux, electron, release, packaging, mirror]
---

My [deepseek-harness fork](https://github.com/dz3ai/deepseek-harness) is now synced with upstream's `dsh-v0.3.0-rc.4` release train, and I've built and published a testable Linux x64 AppImage that follows the official tag. This post records what shipped and the two network obstacles the packaging pipeline hit on a China-side connection — both fixable without touching the product.

## What shipped

- **Release:** [dsh-v0.3.0-rc.4 on the fork](https://github.com/dz3ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.4) — `deepseek-harness-0.3.0-rc.4-linux-x86_64-unsigned.AppImage`, 392 MB, SHA-256 `9c38c43b…d84bf7` in the notes.
- **Honesty detail:** the release tag points at the exact built commit (`9e7a095561`, upstream's rc.4 sync-to-master merge on a clean tree), not at upstream's release-branch tag commit. Artifact ↔ tag stays verifiable.
- **What's inside:** Electron 44.11.5, bundled Node 24.22.3 runtime, and the rc.3+rc.4 changes — allowed-hosts enforcement, Computer Use on by default, Linux AppImage release channels, Connectors MCP import, IM Thread-as-Chat (breaking), workflow/Ralph tool removal.
- **Verification:** the pipeline's packaged-runtime smoke check passed on the final AppImage — bundled CLI offline plugin install/removal, Web boot, Office skills (DOCX/XLSX/PPTX → PDF, rendering, conversion, recalculation), and the koffi/sharp/pty/grep/glob probes all green.

## Obstacle 1: the Electron binary that never finished downloading

The packaging pipeline builds everything in about two minutes on this machine — Host, client bundles, Web frontend, Electron shell — and then stalled for **58 minutes** in `prepare:runtime` → `download:electron`. The culprit: `@electron/get` fetching the Electron 44.11.5 zip from GitHub release assets, which are effectively unusable on this network.

The fix is one environment variable, because `@electron/get` honors `ELECTRON_MIRROR`:

```sh
ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/ pnpm run package:desktop:linux:x64:local
```

Same archive, same version, **8 seconds** instead of an hour. (MirrorZ's `github-release` mirror didn't respond for this path; npmmirror returned 200 in under a second.)

## Obstacle 2: the 5-minute timeout on primary-runtime assets

With Electron solved, the failure moved to `prepare:primary-runtime`, which downloads the payload interpreter stack: Node from nodejs.org, CPython from the `astral-sh/python-build-standalone` GitHub release, and 14 wheels from files.pythonhosted.org. Each asset is fetched with a hard `AbortSignal.timeout` — `DSH_RESOURCE_DOWNLOAD_TIMEOUT_MS`, default 300000 — and CPython's ~40 MB from GitHub blew past it.

The script caches every asset **keyed by its locked SHA-256** and skips any cache file that matches. So instead of fighting timeouts, pre-seed the cache: fetch each locked asset from whatever mirror is fastest (npmmirror for Node, origin or a proxy for GitHub, origin for PyPI — it all worked once not confined to 300 s), verify `sha256sum` against the lock, and place it as `<cache>/<sha256>`. Sixteen assets, all checksum-verified, zero product changes.

After seeding, the full build — compile gates, runtime extraction, electron-builder AppImage, post-pack smoke — takes **~5 minutes**, and rebuilds stay there because every download is a cache hit.

## Caveats

This is an **unsigned local build** for testing, not the official release artifact — the official flow uses preset-configured environments and writes a release manifest. Launch as a regular user; first launch installs the per-user `~/.local/bin/dsh` command, a desktop entry, and the `dsh://open` handler (needs `desktop-file-utils`). Quit fully before switching between builds.
