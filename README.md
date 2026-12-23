# layered-design

一个 [Agent Skill](https://agentskills.io/)：动手写代码之前，让 AI 按「改起来有多贵」从高到低，一层一层和你确认方案。每轮最多问 3 个问题，用验收场景走查来决定这一层能不能定下来。

我在 Claude Code 上使用。格式遵循 Agent Skills 开放规范，其它支持这个规范的工具也能加载（没有逐个测试）。Skill 正文是中文。

> An Agent Skill for aligning on a design before coding. The agent confirms decisions layer by layer, ordered by cost of change (L0 problem and scope → L1 domain model → L2 lifecycle → L3 external contracts → L4 failure handling and rollout → L5 implementation). It asks at most three questions per round and freezes a layer only when the acceptance scenarios can be walked through it. The skill text is written in Chinese.

## 它解决什么问题

让 AI 写代码很快。返工大多不是因为代码写错，而是早期的决定定错了：一行数据代表什么、状态归谁管、和外部系统以哪边为准。这些决定改起来最贵，却常常埋在一份很长的设计文档里，人审不过来，开发完才发现。

这个 skill 的做法：

- **按改动代价分层**。上一层没定，不展开下一层；讨论数据模型时不谈字段名和函数名。
- **每轮最多 3 个问题**，只问定了就很难回头的决定。有合理默认值的直接采用并列出来；事实由 AI 自己去查，决定留给人。
- **用场景走查决定能不能冻结**。L0 写下的 Given / When / Then 场景，在每一层的产物上逐步走一遍，走不通的地方就是下一轮的问题。
- **场景最后变成测试**。到实现这一层，先把场景逐条写成测试，确认失败，再写实现。
- **每个决定记一行，写明什么情况下推翻**。

## 六层

| 层 | 只确认这些 | 产物（不超过一屏） |
|---|---|---|
| L0 问题与边界 | 谁在什么场景遇到什么后果；主场景 3～5 个（含 1 个异常）；不做什么；成功标准；关键假设 | L0 模板 |
| L1 领域模型 | 有哪些实体；一行 = 什么；实体关系；唯一键 / 幂等键；状态归哪个实体管 | 实体表 |
| L2 生命周期 | 每个实体的状态图；每条边由谁触发 | 状态图 + 触发者表 |
| L3 外部契约 | 与外部系统的交互时序；对外参数 / 幂等键；以哪边数据为准 | 时序图 + 参数表 |
| L4 异常与上线 | 哪里转人工、重试、告警；上线切换和数据迁移顺序 | 列表 |
| L5 实现 | 字段、代码改动、测试 | 直接实现，看 diff 和测试结果 |

## 一轮提问长什么样

```
【L1 领域模型 · 第 1 轮】
❓Q1 重试时沿用原来的退款单，还是新建一条？
   选项：A 原行重试，retry_count+1 / B 每次重试新建一条退款单
   ➡️ 推荐 A：一笔业务退款只对应一行，运营对账不用合并多条记录   返工代价：高
❓Q2 重试时发给支付渠道的请求号怎么取？
   选项：A 沿用原请求号 / B 原请求号加后缀 _r1、_r2
   ➡️ 推荐 B：渠道按请求号幂等，沿用原号只会拿回上一次的失败结果   返工代价：高
已默认：退款金额取自退款单，重试时不可修改
暂存（后续层）：结果未知时能不能重试；先落库还是先调渠道
走查：场景 1 ✅ 场景 2 ✅ 场景 3 ✅ 场景 4 ❌ 卡在「第二个人点重试时，这一行是什么状态」
```

回答「1A 2B」就能进入下一轮。场景 4 走不通，所以下一轮会问状态。

## 产物

每层确认后写入 `docs/<feature>/design.md`，只写决定和产物，不写讨论过程，全文一般不超过 150 行。

完整示例见 [examples/refund-retry/design.md](examples/refund-retry/design.md)。示例的场景是虚构的，用来展示每一层写什么、写多短。

## 安装

**Claude Code（插件）**

```
/plugin marketplace add shfscut/layered-design
/plugin install layered-design@shfscut
```

**其它工具，或者想直接改文件**

```bash
npx skills@latest add shfscut/layered-design
```

**手动**

```bash
git clone https://github.com/shfscut/layered-design.git
cp -r layered-design/skills/layered-design ~/.claude/skills/
```

只想在某个项目里用，就放到该仓库的 `.claude/skills/` 下。

## 使用

说「方案探讨」「设计一下」「分层确认」「开发前先对齐」，或者直接点名：

```
用 layered-design 探讨一下：退款失败后，让运营可以自助重试
```

不适合：小 bug 修复、一次性脚本、方案已经定好只差实现的需求。小需求可以合并层（比如 L2 和 L3 一起问），但 L0 和 L1 必须单独确认。

## 为什么这样设计

- **为什么每轮只问 3 个**：人的注意力是瓶颈。一次给十个问题，很难每个都认真想；问题按「答错了返工多大」排序后，前 3 个最值得认真答。
- **为什么分层**：下层的问题依赖上层的答案。实体还没定就讨论字段，上层一改，下层的讨论全部作废。
- **为什么用场景走查当冻结条件**：「看起来没问题」无法验证。场景能在产物上一步步走通，并且不需要新增实体或状态，才算定下来。
- **为什么每个决定要写「什么情况下推翻」**：决定都依赖假设。写明假设，后面发现假设不成立时就回到对应的层去改，不在实现里打补丁。

## 来源和致谢

- 这个 skill 是我在一个资金结算系统的开发中用出来的，用它定了十多份设计。公开版把例子换成了通用场景，其余内容和我自己用的一致。
- 每轮提问的格式（❓ 问题 / ➡️ 推荐答案）和「事实自己查、决定交给用户」的分工，来自 Matt Pocock 的 [grilling](https://github.com/mattpocock/skills) skill。layered-design 在它之上加了分层、每轮问题上限、场景走查和决定记录。
- 仓库结构参考了 [anthropics/skills](https://github.com/anthropics/skills) 和 [obra/superpowers](https://github.com/obra/superpowers)。

## License

[MIT](LICENSE)
