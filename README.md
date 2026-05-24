# GitHub Demand Radar

> 从 GitHub issues 和 PR 中发现可商业化产品机会的 Agent Skill。

![GitHub Demand Radar banner](assets/banner.png)

[![Platform](https://img.shields.io/badge/Platform-Agent%20Skill-orange.svg)](./SKILL.md)
[![Requires](https://img.shields.io/badge/Requires-gh%20CLI%20%2B%20jq-green.svg)](#%E5%89%8D%E7%BD%AE%E8%A6%81%E6%B1%82)
[![Install](https://img.shields.io/badge/Install-npx%20skills%20add-blue.svg)](#%E5%AE%89%E8%A3%85)

## 这是什么

GitHub Demand Radar 是一个分析 GitHub issue 和 PR 的 Agent Skill，用于发现可商业化的开发者工具机会。

它会重点识别这些信号：

- 用户反复抱怨，但官方不一定会做的需求
- 被关闭、被搁置、长期无人处理的功能 PR
- 用户已经写脚本、绕路方案或临时工具解决的问题
- 可做成 CLI、插件、MCP Server 或小型 SaaS 的机会

输出内容包括需求卡片、优先级评分、切入建议和社区验证草稿。

## 核心能力

![GitHub Demand Radar features](assets/features.png)

## 适合谁

- 想从开源生态里找产品机会的独立开发者
- 想验证一个开发者工具方向是否真实存在需求的人
- 想批量扫描热门项目，寻找跨项目共性痛点的人
- 想从 issue 和 PR 里提炼商业信号的产品或增长团队

## 安装

推荐使用 `npx skills add` 安装：

```bash
npx skills add https://github.com/geekjourneyx/github-demand-radar
```

安装完成后，在支持 Agent Skill 的环境里使用 `github-demand-radar`。

手动安装：

```bash
# Claude Code
gh repo clone geekjourneyx/github-demand-radar ~/.claude/skills/github-demand-radar

# Codex
gh repo clone geekjourneyx/github-demand-radar ~/.codex/skills/github-demand-radar

# Copilot CLI
gh repo clone geekjourneyx/github-demand-radar ~/.agents/skills/github-demand-radar
```

## 前置要求

GitHub Demand Radar 需要本机能访问 GitHub，并安装以下工具：

```bash
# GitHub 官方命令行工具
brew install gh
gh auth login

# JSON 处理工具
brew install jq
```

验证是否准备好：

```bash
gh auth status
jq --version
```

## 快速上手

安装后，直接用自然语言发起扫描：

```text
帮我扫一下 anthropics/claude-code 的需求
```

```text
扫描 vercel/next.js 最近 90 天的 PR，找被拒绝但可能有商业价值的需求
```

```text
扫一下明星项目，找独立开发者机会
```

```text
找跨生态共振需求
```

## 它会做什么

![GitHub Demand Radar workflow](assets/workflow.png)

扫描流程：

1. 检查 GitHub 登录状态和目标仓库是否可访问
2. 拉取近期 issue 或 PR，并过滤掉明显噪音
3. 找出高互动、高痛点、被拒绝或长期搁置的候选需求
4. 判断用户真正想完成的任务
5. 计算优先级，给出商业化判断和独立开发者切入方式
6. 为高分需求生成可用于社区验证的回复草稿

## 输出内容

扫描输出：

- 需求卡片：说明真实痛点、用户场景、证据来源和优先级
- 商业化判断：标记为 HIGH、MEDIUM 或 LOW
- 切入建议：例如独立 CLI、MCP Server、插件、SaaS 或模板工具
- 探针草稿：可发布到原 issue 或 PR 下验证需求
- 报告文件：用于沉淀、复盘和跨项目对比

## 使用模式

### Issue 扫描

用于发现社区正在抱怨、讨论或反复请求的功能需求。

```text
分析 supabase/supabase 最近 30 天的 issue，找商业化机会
```

### PR 扫描

用于发现已经有人愿意写代码，但官方没有合并的市场空白。

```text
扫一下 langchain-ai/langchain 最近 90 天被关闭但未合并的 PR
```

### 明星项目批量扫描

用于从高活跃开源项目里批量寻找机会。

```text
扫一下明星项目
```

### 跨生态共振

用于从历史报告中发现多个项目都出现过的相似需求。

```text
找跨生态共振需求
```

## 项目结构

```text
github-demand-radar/
├── SKILL.md
├── references/
│   ├── rice-jtbd-rubric.md
│   ├── negative-filters.md
│   ├── pr-scan-guide.md
│   ├── probe-template.md
│   └── starred-repos.md
├── reports/
├── assets/
└── results.tsv
```

## 使用边界

- 只整理 issue 列表
- 目标仓库近期几乎没有 issue 或 PR 活动
- 判断官方路线图
- 只要一次性的点子列表，不做后续验证

## GitHub 页面建议

推荐仓库简介：

```text
Agent Skill for finding commercial product opportunities from GitHub issues and PRs.
```

推荐 Topics：

```text
agent-skill, github, product-research, indie-hacker, demand-discovery, jtbd, rice-scoring, github-issues, github-prs, mcp
```

## 作者

| | |
|:---|:---|
| 个人主页 | [jieni.ai](https://jieni.ai) |
| GitHub | [geekjourneyx](https://github.com/geekjourneyx) |
| Twitter | [@seekjourney](https://x.com/seekjourney) |
| 公众号 | 微信搜「极客杰尼」 |

## 许可证

[MIT](./LICENSE) — 可以自由使用、复制、修改、合并、发布、分发、再授权和销售本项目副本，但需要保留原始版权和许可声明。
