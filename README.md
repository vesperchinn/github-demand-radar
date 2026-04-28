<div align="center">

# GitHub Demand Radar

**穿透 GitHub 噪音，找到真正值得做的商业需求**

<img src="assets/banner.png" alt="GitHub Demand Radar — Agent Skill for finding high-value commercial opportunities in GitHub issues and PRs" width="100%">

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Claude_Code_/_Copilot_CLI-orange.svg)](https://github.com/anthropics/claude-code)
[![Requires](https://img.shields.io/badge/Requires-gh_CLI_+_jq-green.svg)](https://cli.github.com)

</div>

---

## 这是什么

GitHub Demand Radar 是一个 AI Agent Skill，安装后可扫描任意 GitHub 仓库的 issue 和 PR，用 **JTBD + RICE 框架**识别出具备独立商业化潜力的真实需求，并自动生成可立即使用的 fake door 验证探针草稿。

```
输入：github.com/owner/repo（任意开源仓库）
输出：RICE ≥ 50 的需求卡片 + probes/ 目录下的验证回复草稿
```

不是 issue 总结工具。目标是**找到维护者不想做、用户又迫切需要的市场空白**。

---

## 核心特性

<img src="assets/features.png" alt="GitHub Demand Radar 六大核心能力：Issue扫描、PR信号雷达、JTBD+RICE框架、探针生成、批量扫描、生态雷达" width="100%">

---

## 工作流程

<img src="assets/workflow.png" alt="五阶段流水线：前置检查 → 数据摄取 → Bouncer过滤 → RICE深析 → 探针草稿" width="100%">

---

## 安装

**前置依赖：**

```bash
# 1. 安装 gh CLI（GitHub 官方命令行工具）
brew install gh   # macOS
gh auth login     # 完成认证

# 2. 安装 jq
brew install jq
```

**安装 Skill：**

```bash
# Claude Code
gh repo clone geekjourneyx/github-demand-radar ~/.claude/skills/github-demand-radar

# Copilot CLI
gh repo clone geekjourneyx/github-demand-radar ~/.agents/skills/github-demand-radar
```

---

## 快速上手

安装完成后，直接在 Claude Code 或 Copilot CLI 中对话：

```
# Issue 扫描模式
"帮我扫一下 anthropics/claude-code 的需求"

# PR 扫描模式（发现被官方拒绝的需求）
"扫描 anthropics/claude-code 的 PR"

# 批量明星项目扫描
"扫一下明星项目"

# 跨生态共振需求
"找跨生态共振需求"
```

Skill 会自动完成前置检查、数据摄取、Bouncer 过滤、RICE 评分，并在 `probes/` 目录下生成验证探针草稿。

---

## 目录结构

```
github-demand-radar/
├── SKILL.md                      # Agent Skill 核心 SOP（主入口）
├── references/
│   ├── rice-jtbd-rubric.md       # RICE + JTBD 评分细则
│   ├── negative-filters.md       # Bouncer 噪音黑名单
│   ├── pr-scan-guide.md          # PR 三类信号定义与评分
│   ├── probe-template.md         # Fake door 探针模板（中英各4套）
│   └── starred-repos.md          # 默认扫描的高活跃仓库列表
├── probes/                       # 生成的验证探针草稿（.gitkeep）
└── reports/                      # 生成的需求分析报告
```

---

## 许可证

[MIT](./LICENSE) — 自由使用、修改、分发。

---

## 关于作者

| | |
|:---|:---|
| GitHub | [geekjourneyx](https://github.com/geekjourneyx) |
