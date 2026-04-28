# PR 扫描指南

PR 是比 Issue 更强的需求信号：有人已愿意写代码，说明痛点足够强烈。

---

## 📦 三类 PR 信号

| 类型 | 状态 | 含义 | 商业价值 |
|------|------|------|---------|
| **A - Open** | is:open | 社区想要，等待合并 | 中：验证需求存在 |
| **B - Rejected** | is:closed+is:unmerged | 官方明确拒绝的功能 ⭐ | **最高**：市场空白已被确认 |
| **C - Stale** | is:open + 180天未更新 | 维护者无暇顾及 | 高：切入点明确 |

**类型 B 是最高价值信号**：如果官方关闭了一个有 100+ reactions 的功能 PR，理由通常是"不在路线图"或"架构冲突"——这意味着他们永远不会做，市场空白被官方亲手确认。

---

## 🛂 PR 专用 Bouncer 规则

### 硬性过滤（任一命中则排除）

- PR 标题含 `fix/bug/typo/chore/docs/readme/revert/hotfix/patch` 且 reactions < 20
- PR 只修改了 `.md`/`.txt`/`CHANGELOG` 等文档文件
- PR 是 dependabot/bot 自动创建的（author 含 `bot`/`dependabot`）
- PR 被关闭理由是"重复"（labels 含 `duplicate`）

### 特别保留（即使有 bug/fix 关键词）

- 类型 B（被拒绝）且 reactions ≥ 10 → **必须保留**，这是最强商业信号
- 类型 C（Stale）且 reactions ≥ 5 → 保留，说明社区一直在等

### 噪音关键词（软过滤，需结合 reactions 判断）

- `update dependencies` / `bump version` / `ci:` / `test:`
- 纯样式/格式更改（lint、prettier、eslint fix）

---

## 📊 RICE 评分加成规则

基础评分参考 `rice-jtbd-rubric.md`，PR 扫描时叠加以下加成：

| 条件 | 加成项 | 理由 |
|------|--------|------|
| `pr_type == "B-rejected"` | Confidence +1 | 需求真实性被官方审核确认（他们看了并选择不做） |
| `pr_type == "C-stale"` | Impact +1 | 有人付出开发成本却被搁置，痛点已被行动验证 |
| `reactions ≥ 100` | Reach +1 | 超高社区关注度 |
| PR 有代码实现（非 draft） | Confidence +1 | 技术可行性已被证明 |
| PR 关联了多个 issues | Reach +1 | 涉及多个独立用户的场景 |

**加成上限**：各维度最高 10 分（不超过 rubric 定义的上限）。

---

## 💡 商业化信号解读

### 被拒绝的 PR 如何判断商业机会？

看拒绝理由（通常在关闭评论里）：

| 拒绝理由 | 商业机会判断 |
|---------|-------------|
| "不在我们的路线图" | ✅ 永久空白，独立产品机会 |
| "架构上不适合做成内置功能" | ✅ 插件/扩展机会 |
| "请使用 API 自行实现" | ✅ 他们在暗示可以做工具 |
| "性能影响太大" | ⚠️ 技术挑战，需评估 |
| "已有类似功能" | ❌ 可能已有解决方案 |
| "We'll implement this ourselves" | ❌ 官方要做，竞争激烈 |

### Stale PR 的切入策略

Stale PR 的价值在于：**需求已被验证，代码已写了一半，维护者没时间管**。

切入形态：
1. **Fork + 维护**：接手这个 PR，发布为独立 fork 或插件
2. **提取核心逻辑**：把 PR 的实现思路做成独立 CLI 工具
3. **商业化包装**：提供比 PR 方案更完整的实现（有 UI、文档、更新保证）

---

## 📋 PR 扫描报告格式补充

PR 报告在需求卡中增加一行：

```
PR 状态: [A-Open / B-Rejected / C-Stale]
拒绝/停滞原因: <从关闭评论中提取>
技术可行性: 已证明（有代码实现）/ 未证明
```
