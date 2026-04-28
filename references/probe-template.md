# 探针回复草稿模板

> **用途**: Phase 4 中，Skill 根据原 issue 主导语言（中文/英文）和需求场景选择对应模板，
> 填入具体内容后写入 `probes/` 文件。
>
> **核心原则**: 探针的目标是**验证**，不是推销。用第一人称描述自己的痛点，
> 引出解决方向，用开放性问题邀请社区参与——而不是宣布"我做了一个产品"。

---

## ⚠️ 反模式警告（禁止使用）

以下开场会立即暴露"推销意图"，破坏 fake door 信任，绝对不能用：

- ❌ "我开发了一款工具可以解决这个问题..."
- ❌ "我做了一个产品，欢迎试用..."
- ❌ "大家好，我是 xxx 公司的..."
- ❌ "如果大家感兴趣可以给我的仓库 star..."
- ❌ 第一句话就放链接

---

## 英文模板（用于原 issue 主导语言为英文的仓库）

### 🅰️ Template EN-A：开发者同行（最常用）

```
Hey, I've been hitting this exact same wall in our setup — [用1句话描述你的具体场景，要真实].

I've been thinking about building a small standalone [CLI tool / MCP server / wrapper] to handle this:

[展示你设想的 API 设计，2-5 行，要具体]

It would live outside [repo name] completely, so no upstream changes needed.

Before I go down this rabbit hole though — a couple of questions:
1. [最关键的场景验证问题，例如：Do you need X to work with Y, or is standalone Z enough?]
2. [第二个场景问题，例如：Is per-project auto-switching a must-have or nice-to-have?]

If this resonates with more people I'd prioritize getting a PoC out. Happy to share the design doc if there's interest.
```

---

### 🅱️ Template EN-B：早期采用者

```
This has been blocking us from using [repo name] in production for [时间长度].

We ended up with [简短描述你们的 Workaround，要真实可信], which works but feels wrong.

I'm sketching out a [tool type] that would make this a one-liner:

[展示命令示例]

Two things I'm not sure about before building:
- [技术不确定点1]
- [技术不确定点2]

Would this solve it for your use case, or am I missing something about how you're using [repo name]?
```

---

### 🅲️ Template EN-C：企业用户（适用于 ToB 场景需求）

```
We run [repo name] across [N] teams / environments, and this comes up constantly in our internal retrospectives.

Current state: [描述你们的企业级 Workaround，要体现规模感].

We're considering building an internal integration layer for this. Before we keep it internal though, I'm curious if others have faced the same — specifically:

1. Is this primarily an issue for teams with [specific constraint], or is it broader?
2. Would a [tool/plugin/wrapper] that handles [specific job X] be valuable as a standalone open-source project?

Trying to gauge whether this is worth open-sourcing vs keeping internal.
```

---

### 🅳️ Template EN-D：中立观察者（适用于高度敏感的官方主导讨论）

```
Just to add a data point: I've seen this pattern come up in [N] different projects in the [ecosystem] space ([举1-2个例子]).

Each one ends up with their own ad-hoc solution. Makes me think there might be value in a [standardized approach / shared library / spec].

Not sure if that's in scope for [repo name] itself, or better suited as a separate project. What do the maintainers think — is this something you'd want to support natively, or would you be open to an ecosystem plugin?
```

---

## 中文模板（用于原 issue 主导语言为中文的仓库）

### 🅰️ 模板 ZH-A：开发者同行（最常用）

```
碰到了完全相同的问题，我们的场景是：[用1句话描述真实场景].

我在考虑做一个独立的小工具来解决这个，大概的 API 设计是这样的：

[展示你设想的命令/接口，2-5 行，要具体]

完全在 [项目名] 外部跑，不需要改上游代码。

在动手之前想确认几个点：
1. [最关键的场景验证问题]
2. [第二个场景问题]

如果大家遇到的场景类似，我可以先出一个 PoC 验证一下思路，感兴趣的可以聊聊。
```

---

### 🅱️ 模板 ZH-B：早期采用者

```
这个问题导致我们迟迟没能在生产环境用上 [项目名]，目前凑合的方案是 [描述 Workaround]，但很不优雅。

想做一个专门处理这个场景的工具，用起来大概是这样：

[命令示例]

有两个点想先向大家确认一下：
- [技术不确定点1]
- [技术不确定点2]

你们的使用场景是这样吗，还是有什么我没考虑到的边界情况？
```

---

### 🅲️ 模板 ZH-C：企业用户

```
我们在内部跨 [N] 个团队/环境用 [项目名]，这个问题在内部反馈里反复出现。

现在的临时方案是 [描述企业级 Workaround]，勉强能用但维护成本很高。

我们在考虑做一个内部集成层来专门处理这个，但在决定是否开源之前想先了解一下：

1. 这个场景主要出现在 [特定约束] 的团队里，还是更普遍？
2. 如果有人做了一个独立的 [工具/插件] 专门解决 [核心 job]，大家会用吗？
```

---

### 🅳️ 模板 ZH-D：中立观察者

```
补充一个数据点：这个模式我在 [N] 个 [生态] 相关项目里都见过（比如 [举例]），每个项目都有自己的临时方案。

感觉有必要有一个标准化的处理方式。想问问维护者的想法——这个算是 [项目名] 自身要支持的功能，还是更适合作为独立的生态插件来做？
```

---

## 📈 验证清单模板（每个探针文件标配）

```markdown
## 📈 验证清单（发出后 7 天内追踪）

- [ ] 发出后 24h：reactions ≥ 3（基础共鸣信号）
- [ ] 发出后 48h：收到至少 1 条具体场景描述的回复
- [ ] 发出后 7d：累计 reactions ≥ 5
- [ ] 收到至少 1 条隐含付费意愿的信号（"I'd pay for this" / "when can I download" / "DM me"）
- [ ] 触发原 issue 发起人回复（高价值：说明他还在关注这个问题）
- [ ] 触发 maintainer 回复（最高价值：说明官方也在重新考虑这个需求）
- [ ] 未收到任何负面信号（"this is not needed" / "please don't add complexity"）

**判定规则**：
- ✅ 7 条中满足 4 条（含第 4 条）→ **验证通过，值得做 PoC**
- ⚠️ 7 条中满足 2-3 条 → **需求存在但场景可能较窄，考虑细化方向**
- ❌ 7 条中满足 < 2 条 → **需求信号弱，暂时搁置，30 天后复查**
```
