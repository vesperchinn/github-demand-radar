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
# 默认扫描 4 个明星仓库，输出 markdown 报告到 reports/
python3 script/scan.py

# 指定单一仓库
python3 script/scan.py --repo anthropics/claude-code

# 指定扫描窗口
python3 script/scan.py --days 7

# 指定输出目录
python3 script/scan.py --output /path/to/reports/
```

## Cron / 定时自动化

可以用 cron 每天定时执行，例如每天北京时间 09:00 运行：

```cron
0 9 * * * cd /path/to/github-demand-radar && mkdir -p logs && python3 script/scan.py >> logs/demand-radar.log 2>&1
```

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
