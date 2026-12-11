# Changelog

All notable changes to this project are documented in this file.

## [0.13.0] - 2026-12-11

### Added

- New small models in **Tools > Models > Quick Install**, aimed at low-RAM machines:
  - `bonsai-2:2b` (~0.9 GB) - Prism ML, ternary weights, vision & tools
  - `lfm3:1.7b` (~1.1 GB) - Liquid AI, built for on-device agents
  - `qwen3.5:2b` (~2.7 GB) - Alibaba, vision & tools
  - `ministral-3:3b` (~3.0 GB) - Mistral AI, edge model with vision & tools
  - `qwen3.5:4b` (~3.3 GB) - Alibaba, strong small tool caller
  - `embeddinggemma-2:270m` (~304 MB) - Google, multilingual embeddings
- `qwen3.5:9b` (~6.6 GB) in Quick Install as the step-up model for coding, reasoning and tools on machines with more RAM.

### Changed

- Upgraded Electron from 41 to 45. Electron 41 no longer receives security fixes. Electron 45 no longer downloads its binary during install, so `pnpm dev` now runs `install-electron` first. It downloads the binary only when it is missing.
- Upgraded dev tooling: electron-vite 5 -> 6, TypeScript 6 -> 7, Biome 2.4 -> 2.6, electron-builder 26.8 -> 26.18, lefthook 2.1 -> 2.3, rimraf 6.1.3 -> 6.1.4.
- `@types/node` now follows the Node version bundled with Electron (24.x) instead of 25.x.
- pnpm is pinned to 12.29.0 via `packageManager` in `package.json`. CI reads it from there instead of hardcoding pnpm 10.
- Build-script allowlist moved from `package.json` (`pnpm.onlyBuiltDependencies`, ignored by pnpm 11+) to `allowBuilds` in `pnpm-workspace.yaml`.
- CI and release workflows: `actions/checkout` v7, `pnpm/action-setup` v6, `actions/setup-node` v7, `softprops/action-gh-release` v3, Node.js 24 -> 26.
- Biome now skips git-ignored files such as the `out/` build output. Biome 2.6 lints HTML, so `a11y/useValidAnchor` and `style/noDescendingSpecificity` are turned off to keep the existing markup and CSS as is.
- Docs and sources reformatted by Biome 2.6 (Markdown table alignment, blank lines, import order, line wrapping).

### Removed

- Older Quick Install models that newer ones in the list replace: `qwen3:4b` (use `qwen3.5:4b`), `gemma3:4b` (use `gemma4:e2b` or `qwen3.5:4b`), `phi4-mini` (use `qwen3.5:4b` or `ministral-3:3b`), `mistral-nemo` (use `ministral-3:3b`), `deepseek-r1:7b` and `qwen2.5-coder:7b` (use `qwen3.5:9b`). Models you already installed stay installed.

### Fixed

- After an n8n update, the app could open on a blank "n8n is starting up. Please wait" page that never reloaded. The readiness check now waits on n8n's `/healthz/readiness` endpoint, which only reports ready once database migrations finish.
- `pnpm check` type-checked no files, because the root `tsconfig.json` only references other configs. It now checks the main/preload and renderer projects separately.
- Type errors in the models window that the broken check had hidden.
- `*.tsbuildinfo` files written by the type check are now git-ignored.
- Wrong step number in the startup steps list in `docs/development.md`.
- `gemma4:e2b` download size in Quick Install: ~4.6 GB, not ~7.2 GB.
