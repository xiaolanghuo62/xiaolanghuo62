# Hi, I'm xiaolanghuo62 👋

Building **safety-first, deterministic, and reversible** Windows open-source utilities & AI Agent Skills.

专注打造**安全先行、确定性校验、操作可逆**的 Windows 开源工具与 AI Agent Skills。

## 🚀 Featured Projects / 开源项目

| Project / 项目 | Status / 状态 | Description / 简介 |
| :--- | :--- | :--- |
| **[windows-disk-cleanup-skill](https://github.com/xiaolanghuo62/windows-disk-cleanup-skill)** | ![v1.1.0](https://img.shields.io/badge/v1.1.0-MIT-brightgreen?style=flat-square) | **Safety-first Windows disk cleanup Skill** for Antigravity, Claude Code & Codex. Features an inline C# read-only scanner, PS 5.1 nested `ReparsePoint` stack guard, 3-tier risk classification, `SendToRecycleBin` reversible cleanup, and zero-overwrite `install.ps1`.<br>专为中文 Windows 打造的防误删磁盘清理 Skill：只读先行、防符号链接穿透、分级释放、一键多平台安装。 |

## 🛡️ Design Principles / 设计原则

1. **Read-Only First (只读先行)** — Never mutate system state before presenting a structured, human-readable audit report.
2. **Deterministic Pre-Checks (确定性校验)** — Guard OS pitfalls (like NTFS Junction traversal, active processes & env references) with verifiable code instead of trusting LLM guesses.
3. **Human-in-the-Loop & Reversible (人工授权与可逆操作)** — Explicit three-tier approval and Recycle Bin / backup fallback wherever possible.

## 🔧 Tech Focus / 技术栈

![Windows](https://img.shields.io/badge/Windows-10%2F11-0078D6?style=flat-square&logo=windows&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?style=flat-square&logo=powershell&logoColor=white)
![C#](https://img.shields.io/badge/C%23-Inline-239120?style=flat-square&logo=csharp&logoColor=white)
![AI Agent Skills](https://img.shields.io/badge/AI_Agent_Skills-Antigravity_%7C_Claude_Code_%7C_Codex-8A2BE2?style=flat-square)
