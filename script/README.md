# 📡 GitHub Demand Radar — Scanner Script

本目录包含命令行版本，可直接通过 cron 定时执行，无需 Agent 环境。

## 前置要求

```bash
# GitHub CLI（已认证）
brew install gh
gh auth login

# 无需 jq — 本脚本使用纯 Python stdlib
python3 --version  # 3.8+
```

## 快速使用

```bash
# 默认扫描 4 个明星仓库，输出 markdown 报告
python3 script/scan.py

# 指定单一仓库
python3 script/scan.py --repo anthropics/claude-code

# 指定扫描窗口
python3 script/scan.py --days 7

# 指定输出目录
python3 script/scan.py --output /path/to/reports/
```

## CI / 定时自动化

项目内置 GitHub Actions 工作流，每天 UTC 01:00（= 北京时间 09:00）自动运行：

```yaml
# .github/workflows/demand-radar.yml
on:
  schedule:
    - cron: '0 1 * * *'  # UTC 01:00 = Asia/Shanghai 09:00
  workflow_dispatch:
```

在 GitHub 上启用：仓库 → Actions → 选择 "Daily GitHub Demand Radar" → Enable

## 输出

报告写入 `reports/report_YYYY-MM-DD.md`，格式：

```
# 📡 GitHub Demand Radar · 2026年05月25日

## 📊 概览
## 🔥 HIGH 需求（独立开发者优先切入）
## 🟡 MEDIUM 需求（持续观察）
```

## 评分标准

| 评分 | 条件 | 说明 |
|------|------|------|
| HIGH | reactions ≥ 8 或 comments ≥ 6 | 强需求信号，独立开发者优先切入 |
| MEDIUM | reactions 5-7 或 comments 4-5 | 持续观察，等待更多信息 |
| 候选 | reactions ≥ 3 或 comments ≥ 3 | 进入评分池 |

评分池过滤：reactions < 3 且 comments < 3 的 issue 视为噪音忽略。