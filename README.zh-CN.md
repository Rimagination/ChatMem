<p align="center">
  <img src="src-tauri/icons/128x128.png" alt="ChatMem" width="106">
</p>

<div align="center">

# ChatMem

**简体中文** · [English](./README.md)

**让 Codex、Claude、Gemini 等编程助手在本机共享项目记忆。** 切换窗口或交接任务时，找回已确认的决定、最近的改动和仍需验证的工作，并能回到对应的历史对话。

[下载桌面端](https://github.com/Rimagination/ChatMem/releases) · [配置 MCP](./docs/CHATMEM_MCP_SETUP.md) · [版本说明 v1.2.6](./docs/releases/v1.2.6.md)

</div>

## 快速开始

从[发行页](https://github.com/Rimagination/ChatMem/releases)选择适合平台的安装包。GitHub 自动生成的源码压缩包仅供开发使用。

| 平台 | 安装包 |
| --- | --- |
| Windows | `.exe` 安装程序或 `ChatMem-v<version>-portable.zip` 便携版 |
| macOS Apple Silicon | `ChatMem-v<version>-macOS-Apple-Silicon.dmg` |
| macOS Intel | `ChatMem-v<version>-macOS-Intel.dmg` |

macOS 构建尚未签名或公证，首次打开可能出现系统安全提示。

1. 在左侧选择已有会话的来源，打开一个项目或本地历史分组，搜索一条你记得的决定，核对原始对话。
2. 打开设置中的 Agent Integration，选择 Set up all 或单独配置一个助手，然后重启该助手。
3. 在项目目录开启新会话，先试一次只读交接。

```text
请用 ChatMem 找到这个仓库最近的交接记录。列出已完成的工作、
未运行的检查和对应的原始对话。找不到记录时直接说明，暂时不要改文件。
```

## 两种继续工作的方式

**回看依据**。在桌面端搜索、收藏或重新打开对话，按来源、设备、项目和 CLI 整理，误删时可从回收站恢复。也可以导入本机历史并关联仓库。界面支持简体中文和英文。

**在助手中继续**。核对交接记录后，可把下面的示例路径换成实际仓库路径。

```text
请用 ChatMem 读取 D:\your\repo 的项目记忆，
从最近的检查点或交接记录继续。先说明下一步依据。
```

ChatMem 通过 MCP 提供上下文，通常不显示为聊天提及列表中的 `@chatmem`。安装版优先用 `ChatMem.exe --mcp` 启动，无需固定开发目录。

## 本地来源与返回内容

| 来源 | 读取内容与分组 |
| --- | --- |
| Claude | Claude Code 的项目对话和子任务 |
| Codex | CLI 与桌面端的会话记录，按项目或本地历史分组 |
| Gemini | Gemini CLI 本地项目记录 |
| OpenCode | SQLite 中的项目对话 |
| Hermes | Hermes Agent 的 SQLite 历史 |
| ZCode | 新本地会话库、任务索引和旧 ACP 记录，按 CLI 和项目分组 |

项目规则、Wiki、检查点、交接、运行记录与产物分开管理。助手可先获取摘要、来源片段和后续动作，需要时再读取指定对话的局部内容。

## 数据与隐私

原始对话来自各助手的本地历史，检索与记忆索引保存在本机 SQLite。WebDAV 或云盘同步目录为可选项，自动恢复检查点须另行开启。启用同步前请确认目标位置可接收这些记录。

## MCP 工具

| 任务 | 工具 |
| --- | --- |
| 提取项目摘要、来源和下一步 | `recall_project_work` |
| 读取规则、近期交接和待处理建议 | `get_project_context` |
| 检索已索引的仓库历史 | `search_repo_history` |
| 读取单条对话的相关片段 | `read_history_conversation` |
| 导入支持的本机记录 | `import_all_local_history` |
| 扫描当前仓库的会话 | `scan_repo_conversations` |

[配置指南](./docs/CHATMEM_MCP_SETUP.md) · [架构与功能](./docs/CHATMEM_ARCHITECTURE_AND_FEATURES.md) · [产品设计](./docs/CHATMEM_PRODUCT_STRATEGY.md)

## 版本与开发

[v1.2.6](./docs/releases/v1.2.6.md) 支持新版 ZCode 本地存储与内置 GLM 会话历史。后台快照同步、批量维护全文索引、新增数据库索引和 WAL 模式改善会话加载。资料库支持最近更新筛选和按创建时间排序，侧栏支持拖动调宽。图标统一为 Lucide，并修复菜单和提示裁切。

本地开发需要 Node.js 20 或更高版本、稳定版 Rust 和所在平台的 Tauri 构建环境。

```powershell
npm ci
npm run test:run
cargo test --manifest-path .\src-tauri\Cargo.toml
npm run tauri -- build
```

验证 MCP 打包时单独构建二进制文件。

```powershell
cargo build --release --bin chatmem-mcp --manifest-path .\src-tauri\Cargo.toml
```

推送形如 `v1.2.5` 的标签会触发 GitHub Actions，生成 Windows 的 NSIS、MSI 和便携压缩包，macOS 的 Apple Silicon 与 Intel DMG、更新包，以及 Tauri 更新元数据。仓库 Secrets 需要 `TAURI_PRIVATE_KEY` 和 `TAURI_KEY_PASSWORD`。

[更新端点](https://github.com/Rimagination/ChatMem/releases/latest/download/latest.json) · [开发说明](./DEVELOPMENT.md) · [发布清单](./docs/CHATMEM_RELEASE_CHECKLIST.md) · [MIT 许可](LICENSE)

## 作者名片

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="川柏同学的名片，含 GitHub 账号 Rimagination 和微信二维码。点击查看原图。"></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2FChatMem&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2FChatMem&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2FChatMem&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub Star 变化曲线 · Rimagination/ChatMem">
    </picture>
  </a>
</p>

[查看交互版 Star History](https://www.star-history.com/?repos=Rimagination%2FChatMem&type=date&legend=top-left)
