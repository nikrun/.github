<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://nikrun.dev/brand/nikrun-lockup-dark.svg">
    <img alt="Nikrun" src="https://nikrun.dev/brand/nikrun-lockup-light.svg" height="52">
  </picture>
</p>

[![CLI](https://img.shields.io/github/actions/workflow/status/nikrun/cli/build.yml?branch=main&label=CLI)](https://github.com/nikrun/cli/actions/workflows/build.yml)
[![SDKs](https://img.shields.io/github/actions/workflow/status/nikrun/sdk/build-fpc-sdk.yml?branch=main&label=SDKs)](https://github.com/nikrun/sdk/actions/workflows/build-fpc-sdk.yml)
[![VS Code Extension](https://img.shields.io/github/actions/workflow/status/nikrun/vscode/build.yml?branch=main&label=VS%20Code%20Extension)](https://github.com/nikrun/vscode/actions/workflows/build.yml)

> **Modern, zero-config toolchain for Free Pascal.**

[nikrun.dev](https://nikrun.dev) · [Docs](https://nikrun.dev/docs/) · [CLI](https://github.com/nikrun/cli) · [SDKs](https://github.com/nikrun/sdk) · [VS Code Extension](https://github.com/nikrun/vscode) · [GitHub Action](https://github.com/nikrun/github-setup) · [Examples](https://github.com/nikrun/examples)

---

**Nikrun** *(named in tribute to [Niklaus Wirth](https://en.wikipedia.org/wiki/Niklaus_Wirth))* brings the cohesive workflow of modern ecosystems like Rust (`rustup` + `cargo`) and Go to **Free Pascal & Object Pascal**. One standalone native binary — the **`nik` CLI** — unites portable multi-arch Free Pascal SDKs, declarative `nik.yaml` builds & cross-compiling, decentralized `nik.lock` packages, `fpcunit` tests with code coverage, and built-in `nik lsp` / `nik dap` / `nik mcp` servers strictly in user scope (`~/.nikrun`).

### Documentation & Quickstart

Read the full documentation at **[nikrun.dev/docs](https://nikrun.dev/docs/)**:

- [Overview & Comparison](https://nikrun.dev/docs/) · [Installation](https://nikrun.dev/docs/installation) · [Quickstart](https://nikrun.dev/docs/quickstart)
- [VS Code Extension (`nikrun.nikrun`)](https://nikrun.dev/docs/vscode) · [CI/CD](https://nikrun.dev/docs/ci) · [AI Agents & `llms.txt`](https://nikrun.dev/docs/ai-agents)
- [CLI Reference](https://nikrun.dev/docs/reference/cli) · [Manifest & Lockfile Reference](https://nikrun.dev/docs/reference/manifest)

```bash
# Install nik (Windows: winget install Nikrun.Cli  or  irm https://nikrun.dev/install.ps1 | iex)
curl -fsSL https://nikrun.dev/install.sh | bash

nik init hello-nikrun && cd hello-nikrun
nik build -p release
./.nik/bin/hello-nikrun
```

---

### Ecosystem Repositories

| Repository | Description |
| :--- | :--- |
| **[`nikrun/cli`](https://github.com/nikrun/cli)** | **Nikrun CLI (`nik`)** — Standalone native toolchain, SDK manager, `nik.yaml` build system, package manager, test runner, and `nik lsp` / `nik dap` / `nik mcp` servers. |
| **[`nikrun/sdk`](https://github.com/nikrun/sdk)** | **Nikrun SDKs** — Automated, SHA-256-verified portable Free Pascal toolchains (`3.2.2`–`3.3.1`) for Windows, Linux, and macOS (`x86_64` & `aarch64`). |
| **[`nikrun/vscode`](https://github.com/nikrun/vscode)** | **Nikrun for VS Code** — Official Visual Studio Code extension (`nikrun.nikrun`). |
| **[`nikrun/github-setup`](https://github.com/nikrun/github-setup)** | **Nikrun GitHub Action** — Official GitHub Action (`uses: nikrun/github-setup@v1`) for Free Pascal & Object Pascal CI workflows. |
| **[`nikrun/skills`](https://github.com/nikrun/skills)** | **Nikrun Agent Skills** — Official Agent Skills for AI coding agents working with Nikrun. |
| **[`nikrun/examples`](https://github.com/nikrun/examples)** | **Nikrun Examples** — Self-contained Free Pascal & Object Pascal example projects. |
| **[`nikrun/pascaline`](https://github.com/nikrun/pascaline)** | **Pascaline** — Layered terminal libraries for Free Pascal (TTY, UTF-8/ANSI layout, styling, Markdown, spinners, CLI). |
| **[`nikrun/web`](https://github.com/nikrun/web)** | **Nikrun Website & Docs** — Official [nikrun.dev](https://nikrun.dev) landing page, documentation hub, and CLI installer endpoints. |
| **[`nikrun/brand`](https://github.com/nikrun/brand)** | **Nikrun Brand Assets** — Canonical vector marks, lockups, application icons, favicons, and social preview cards. |
| **[`nikrun/build-lib`](https://github.com/nikrun/build-lib)** | **Nikrun Build Library** — Shared PowerShell build, packaging, SBOM, and release automation across Nikrun repositories. |
