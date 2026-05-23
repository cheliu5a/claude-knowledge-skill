# 🧠 Claude Knowledge Management Skill

Turn your **Claude Code** into a proactive technical writer! This skill forces Claude to automatically document your bug fixes, architectural decisions, and feature implementations into a structured local knowledge base.

让你的 **Claude Code** 变成一个主动的技术文档记录员！这个技能会强制 Claude 在每次完成核心开发或修复 Bug 后，自动将技术方案沉淀到你本地的知识库中。

## ✨ Features (核心特性)

- 🤖 **Proactive Prompting (主动询问)**: Claude will ask for your permission before generating documents, avoiding unwanted files.
- 📂 **Auto-Organization (自动归档)**: Automatically saves markdown files to the `docs/knowledge/` directory.
- 📝 **Structured Format (结构化输出)**: Every document strictly follows a 4-part structure: Background, Core Solution, Code Snippets, and Gotchas.
- 🏷️ **Standardized Naming (规范命名)**: Files are named as `YYYY-MM-DD-keyword.md`.

## 🚀 Installation (如何安装)

### Option 1: Quick Install (快速安装)
Run this command in your project's root directory to download the rule directly:
在你的项目根目录运行以下命令，直接下载规则文件：

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/cheliu5a/claude-knowledge-skill/main/CLAUDE.md
