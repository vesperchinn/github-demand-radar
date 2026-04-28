# AI Agent 生态明星项目监控清单

> **用途**: 当用户说"扫一下明星项目"时，Skill 按此列表依次分析。
>
> **筛选标准**: 处于爆发期、生态尚未固化、官方团队人手有限 → 独立开发者切入空间最大。
>
> **维护说明**: 你可以随时手工增删。每行格式固定为 `- owner/repo`，Skill 解析二级标题下的此格式行。

---

## Coding Agents（AI 驱动的编码 Agent）

- anthropics/claude-code
- openclaw/openclaw

## Agent Frameworks（Agent 框架与工具链）

- nousresearch/hermes-agent

## AI Dev Tooling（AI 开发周边工具）

- obra/superpowers

---

## 📝 添加新项目的说明

1. 找到一个满足以下条件的项目：
   - GitHub Stars 1k-50k（太小没生态，太大已固化）
   - 过去 3 个月 issue 活跃（> 20 个 open issue）
   - 官方维护者人数 ≤ 5 人（意味着有生态空缺）
2. 在对应分类下添加 `- owner/repo` 一行
3. 保存文件即生效，下次运行 Skill 时自动纳入扫描范围
