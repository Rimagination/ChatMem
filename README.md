<p align="center">
  <img src="src-tauri/icons/128x128.png" alt="ChatMem" width="106">
</p>

<div align="center">

# ChatMem

[简体中文](./README.zh-CN.md) · **English**

**Share local project memory across AI coding agents.** When you move between Claude, Codex, Gemini and other supported agents, recover decisions, recent changes and unfinished checks with links back to the original conversation history.

[Download ChatMem](https://github.com/Rimagination/ChatMem/releases) · [MCP setup](./docs/CHATMEM_MCP_SETUP.md) · [Release notes v1.2.6](./docs/releases/v1.2.6.md)

</div>

<a id="download"></a>

## Quick start

Choose a build from [GitHub Releases](https://github.com/Rimagination/ChatMem/releases). GitHub's automatic source archives are for developers.

| Platform | Download |
| --- | --- |
| Windows | `.exe` installer or `ChatMem-v<version>-portable.zip` |
| macOS Apple Silicon | `ChatMem-v<version>-macOS-Apple-Silicon.dmg` |
| macOS Intel | `ChatMem-v<version>-macOS-Intel.dmg` |

The macOS builds are unsigned and have not been notarized. You may see a security prompt on first launch.

<a id="recommended-workflow"></a>

1. Choose a source with existing conversations in the sidebar. Open a project or local history group, search for a decision you remember and check the original conversation.
2. Go to **Settings → Agent Integration**, choose **Set up all** or configure a single agent, then restart that agent.
3. Open a new agent session in your repository and try a read-only handoff.

```text
Use ChatMem to find the latest handoff for this repository.
List completed changes, outstanding checks and the original conversations.
If the handoff is missing, say so. Leave the files unchanged.
```

<a id="what-chatmem-does"></a>

## Two ways to resume work

**Review the evidence.** Browse, search, favorite or reopen conversations in the desktop app. Organize history by source, machine, project and CLI. Recover deleted conversations from Trash or import local history and link it to the current repository. The interface supports English and Simplified Chinese.

<a id="agent-integration"></a>

**Continue in your agent.** After reviewing the handoff, replace the path below with your repository path.

```text
Use ChatMem to load repo memory for D:\your\repo.
Continue from the latest checkpoint or handoff if one exists.
Explain the evidence for the next step first.
```

ChatMem provides context through MCP. It usually won't appear as `@chatmem` in a chat mention list. Installed builds prefer `ChatMem.exe --mcp` so upgrades do not depend on a development checkout.

## Supported Local Sources

| Source | ChatMem view | Notes |
| --- | --- | --- |
| Claude | Source -> Project -> Conversation | Reads local Claude Code project conversations and subagent tasks. |
| Codex | Source -> Project / Local History -> Conversation | Reads Codex CLI and Codex desktop rollout/session history. |
| Gemini | Source -> Project -> Conversation | Reads Gemini CLI local history. |
| OpenCode | Source -> Project -> Conversation | Reads OpenCode SQLite conversation history. |
| Hermes | Source -> Project -> Conversation | Reads Hermes Agent SQLite history. |
| ZCode | Source -> CLI -> Project -> Conversation | Reads ZCode sessions from the new local session store, the task index, and legacy ACP history, grouped by CLI and project. |

Startup rules, Wiki context, checkpoints, handoffs, runs and artifacts stay separate. An agent can request a concise summary with source snippets and next actions, then retrieve a focused window of the conversation when needed.

## Data and privacy

Original conversations remain tied to each agent's local history. Search and memory indexes live in a local SQLite database. WebDAV and cloud-folder sync are optional. Check the destination before enabling sync. Automatic recovery checkpoints are opt-in.

## MCP Tools

| Task | Tool |
| --- | --- |
| Recall work with source snippets and next steps | `recall_project_work` |
| Load startup rules, recent handoffs, local history and pending suggestions | `get_project_context` |
| Search indexed repository history | `search_repo_history` |
| Read a focused part of a source conversation | `read_history_conversation` |
| Import supported local histories | `import_all_local_history` |
| Scan conversations for the current repository | `scan_repo_conversations` |

[Setup](./docs/CHATMEM_MCP_SETUP.md) · [Architecture and features](./docs/CHATMEM_ARCHITECTURE_AND_FEATURES.md) · [Product strategy](./docs/CHATMEM_PRODUCT_STRATEGY.md)

<a id="current-version"></a>

## Release notes and development

[v1.2.6](./docs/releases/v1.2.6.md) adds support for ZCode's new local session store and full history for built-in GLM sessions. Background snapshot sync, batched full-text index maintenance, new database indexes and WAL mode improve loading. Filter recently updated conversations, sort by creation time and drag to resize the sidebar. The release also switches to Lucide icons and fixes clipped menus and tooltips.

### Local development

Use Node.js 20 or later, stable Rust and a working Tauri build environment for your platform.

```powershell
npm ci
npm run test:run
cargo test --manifest-path .\src-tauri\Cargo.toml
npm run tauri -- build
```

Build the MCP binary separately when testing MCP packaging.

```powershell
cargo build --release --bin chatmem-mcp --manifest-path .\src-tauri\Cargo.toml
```

### Release

Pushing a tag such as `v1.2.5` triggers GitHub Actions. The workflow produces Windows NSIS and MSI installers, a portable zip, Apple Silicon and Intel DMGs, a macOS updater package and Tauri updater metadata. Required repository secrets are `TAURI_PRIVATE_KEY` and `TAURI_KEY_PASSWORD`.

[Updater endpoint](https://github.com/Rimagination/ChatMem/releases/latest/download/latest.json) · [Development](./DEVELOPMENT.md) · [Release checklist](./docs/CHATMEM_RELEASE_CHECKLIST.md) · [MIT license](LICENSE)

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2FChatMem&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2FChatMem&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2FChatMem&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/ChatMem">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2FChatMem&type=date&legend=top-left)
