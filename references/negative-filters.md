# 噪音过滤规则

> Bouncer 的职责：不让任何"伪需求"通过，哪怕它热度再高。

---

## Phase 1 硬过滤（代码层，gh CLI 参数实现，零 LLM 消耗）

### 直接排除的 issue 标签
```
question
invalid
duplicate
wontfix
help wanted
good first issue
can't reproduce
works as intended
```

### 标题正则（满足任一即排除）
```
(?i)^how (to|do I|can I)
(?i)^why (does|is|can't|won't)
(?i)^(cannot|can't|failed to) install
(?i)^error (when|while|on|during)
(?i)^(installation|setup|config) (issue|problem|error|help)
```

### body 特征（满足即排除）
- 连续 5 行以上纯错误堆栈（形如 `at Xxx.yyy (file.js:NN:NN)`）
- 仅包含"谢谢"/"thanks"/"+1"/"same issue"，正文不足 100 字符
- body 为空或纯截图描述（无文字内容）

---

## Phase 3 软过滤（Bouncer 角色语义判断，LLM 执行）

以下类型 issue 即使通过了 Phase 1，也应被 Bouncer 拦截：

### ❌ 自行车棚效应（Bikeshedding）
**特征**：讨论热烈但只涉及表面风格，不影响功能/性能/业务流程。
**典型句式**：「颜色应该改成...」「变量名 xxx 不直观」「这个图标不好看」「按钮文案建议...」
**判定规则**：如果把这个需求实现了，用户能多做到之前做不到的任何业务事项吗？如果不能，拦截。

### ❌ 伸手党（No-Context Wish List）
**特征**：纯功能许愿，无真实场景、无痛点描述、无 Workaround 证据。
**典型句式**：「能不能支持 xxx 功能」「希望加一个 yyy」「建议增加 zzz」
**判定规则**：Issue 中是否描述了"如果没有这个功能，我现在的工作流是怎样被阻碍的"？没有则拦截。

### ❌ 政治化/社区规范争议
**特征**：rename master→main、blacklist→denylist、行为准则讨论等。
**判定规则**：与产品功能/性能/体验无关，拦截。

### ❌ 已修复/已关闭（无后续）
**特征**：Issue 已关闭，关联 PR 已 merged，且关闭后无新评论抱怨问题复现。
**判定规则**：state == "CLOSED" AND 关闭后 7 天内无新评论 → 拦截。

---

## 🟡 不该被拦截的（常见误判）

以下情况**看起来像噪音，但不是**，必须放行：

| 看起来像... | 实际上是... | 放行原因 |
|---|---|---|
| 很多人"+1"但没说原因 | 沉默的多数在表达共鸣 | reactions 数是 Reach 的核心指标 |
| 有人贴了很长的 Shell 脚本 | 这是金矿：丑陋的 Workaround | Workaround 是 Impact=8 的硬信号 |
| 官方以"不在路线图"关闭 | 生态位空缺确认 | 正好是独立开发者的机会 |
| 很久以前的 issue 还没解决 | 持续痛点 | 时间跨度越长说明越刚需 |
| 用词激烈（"broken"/"terrible"） | 痛点强度信号 | 情绪强度 = Impact 维度的加分项 |
