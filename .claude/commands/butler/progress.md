---
description: 只读聚合当前项目的 Butler 进度。留空是九段报告，brief 是一行摘要，talk 或口述是人话和字符图
argument-hint: "[talk 或 口述=人话和字符图 | brief=一行摘要 | 留空=完整结构化报告]"
---

After `PROJECT_ROOT` is known, record usage with `python3 $BUTLER_PATH/tools/usage/usage.py record --project-root $PROJECT_ROOT --id workflow:progress`. Ignore collection failure; do not invent a different id.

你正在执行 Butler 的**项目进度聚合**动作。本命令是**只读聚合器**——读当前项目 `.ai/` 下的状态文件，按固定格式输出进度。**不修改任何文件、不执行任何写入**。

> **路径约定（本命令可在任意项目里运行，当前目录不一定是 butler 仓）**：下文引用的 `Coder/…` 都是 **butler 规则仓库**里的文件，一律相对 `$BUTLER_PATH` 解析。读取对象是**当前项目**的 `.ai/` 台账。

> **项目根硬门**：读台账前先按 `$BUTLER_PATH/Coder/20_Workflow_Lifecycle/mcv-deployment.md §0.1` 解析 `PROJECT_ROOT`。下文「当前项目」一律指该绝对路径。解析失败就停下说明，不猜目录。

## 第 0 步（强制）先确认当前项目已接 butler

检查 `$PROJECT_ROOT/.ai/` 是否存在：
- **有 `.ai/`** → 继续。
- **没有 `.ai/`** → 一句话告诉用户「当前项目没接 butler，进度报告需要 `.ai/` 台账；请先 `/butler:init` 部署基地车」。不报错、不空跑。

## 验收条数

九段表的验收段和口述共用这一套，不另算。

一条验收是 `.ai/AC_LIST.md` 的 Acceptance Checklist 里，以 `- [ ]` 或 `- [x]` 开头、并带 AC 编号的一行。同一条只进一个组：

- 已确认：该行是 `[x]`，或正文写了「已确认」
- 未通过：没算已确认，且正文写了「未通过」
- 待验证：没落入前两类，且正文写了「待验证」
- 其他：其余

总条数是这些行的条数。文件不存在时，没有这个清单。

## 按 `$ARGUMENTS` 路由

先去掉参数两端空白，再按空白切开，只看第一段，并区分大小写。没有第一段视为留空。`briefly`、`Talk`、「口述。」都不算命中。

### 分支 A ─ 第一段正好是 `brief` → 一行摘要

读 `.ai/task-state.md`，提取当前迭代号、阶段和状态，输出一行：

```
<项目名> │ <迭代号 或 "无活跃迭代"> │ <阶段 或 "—"> │ <状态>
```

结束。不读其他文件。

### 分支 B ─ 第一段正好是 `talk` 或 `口述` → 口述

先运行 `python3 "$BUTLER_PATH/tools/project-config/config.py" resolve --project-root "$PROJECT_ROOT"` 一次。成功就复用这一个 JSON。失败不中断其余只读内容，但必须加一条警告。

再读 `$PROJECT_ROOT/CLAUDE.md` 和 `AGENTS.md` 的 managed Butler 版本戳，以及 `.ai/task-state.md`。版本号本身不写进正文。

**没有正在做的迭代**：当前迭代写着「无 active」或「无活跃迭代」，或没有迭代号。此时只输出：

- 项目名。取法与 §1 相同。
- 一句「当前没有在做的迭代」。
- `.ai/MILESTONES.md` 的 `current` 不是 `none` 时，附一行里程碑号和标题。是 `none` 就不写。
- 不读 `.ai/AC_LIST.md`、`.ai/TECH_PLAN.md`、`.ai/VERIFY_REPORT.md`，不画条，也不把这三份文件的结论列进风险。

**有正在做的迭代**时，项目名取法与 §1 相同，并读取 `.ai/AC_LIST.md`、`.ai/TECH_PLAN.md`、`.ai/VERIFY_REPORT.md` 和任务状态。然后按下面四段输出，不要九段表。

1. 抬头：项目名、迭代号、阶段、目标状态。阶段取任务状态里的当前阶段。目标状态先按 `goal-contract.md §3` 的优先级推导，再换成固定中文，不另写一套判定：
   - `active` → 还在推进
   - `at-risk` → 有风险但还能做
   - `blocked` → 被卡住了
   - `completion-candidate` → 事情做完了还没收口
   - `complete` → 已完成
   - `abandoned` → 已放弃
   - 定不出来 → 目标状态还定不了
2. 两条图和验证文字。验收图的完成数是已确认条数，总数用上面的总条数。执行图只数 `.ai/TECH_PLAN.md` 里的 `[x]` 和 `[ ]`，与 §6 相同，不数 `[X]`。满格数用整数除法：`(完成数 × 10 + 总数 ÷ 2) ÷ 总数`，再夹到 0 和 10。字符只用 `█` 和 `░`，一共 10 格，旁边写完成数和总数。总数为 0，或验收文件不存在，或方案文件不存在，或方案里没有这两种步骤时，该行只写「没有」，不画空条。已确认是 0 但总数大于 0 时，画满 10 个 `░`。验证不画条，也不写百分比。有 `.ai/VERIFY_REPORT.md` 时写自动道、人测道、置信档；未通过条数大于 0 时接上未通过条数。没有这份报告就写「还没有」。
3. 人话只复述任务状态里「状态」和「下一动作」两栏的原文。都空就省掉这段，只留上面的数字。不编文件里没有的工作主题。
4. 警告和风险。下面三条有才各写一行，行首用 ⚠️，不占风险名额：配置解析失败；`legacy_conflicts` 非空；`CLAUDE.md` 和 `AGENTS.md` 的版本戳都存在且不一致。缺版本戳不算冲突。开关表、版本号、最近变更不进正文。风险与 §8 同源，顺序也相同：先是 Goal Calibration 里 status 不是 closed 的信号，再是方案结论不是 pass，再是验证里未通过的项。没有正在做的迭代时，不读方案和验证，风险只保留校准信号。超过 3 条时只写前 3 条，并写还有几条。一条都没有就写「当前没有已知的风险或阻塞」，这句不加 ⚠️。

口述示例只说明版式，数字必须来自文件：

```
<项目名>
<迭代号> · <阶段> · <中文目标状态>

验收  ████████░░  8/10
执行  ██████░░░░  6/10
验证  自动道还没跑，人测道还没跑

<状态原文>
<下一动作原文>
⚠️ <风险原文>
```

### 分支 C ─ 留空或其他词 → 完整结构化报告

按下面 9 个段落（§1–§9）**依次**读取并输出。每段缺失数据时如实标注「无」或「不适用」，**不编造、不推测**。普通问「进度怎么样」但第一段不是 `talk` 或 `口述` 时，走这里。

先运行 `python3 "$BUTLER_PATH/tools/project-config/config.py" resolve --project-root "$PROJECT_ROOT"`。成功时后续报告复用这一个 JSON 结果，不另行解析配置；失败时项目配置标为错误，危险与独立复核均显示 fail-closed，报告仍可只读聚合其余台账。`legacy_conflicts` 非空必须在 §1/§8 亮牌。

---

#### §1 项目概况

| 项 | 值 |
|---|---|
| 项目 | 从 `git remote -v` 取 origin URL 的 repo 名；无 remote 则取目录名 |
| Butler 版本 | 优先读 `$PROJECT_ROOT/CLAUDE.md` / `AGENTS.md` 的 managed Butler 版本戳（两者冲突必须亮牌）；无戳再读 `$PROJECT_ROOT/VERSION`；都没有写「未知」 |
| 部署状态 | `.ai/` 存在即 ✅ |
| 项目配置 | resolve 的 `source`、`dangerous`、`independent_review`、`profiles` 与 `legacy_conflicts` |

#### §2 里程碑

读 `.ai/MILESTONES.md`：
- `current` 指针非 `none` → 报里程碑号、标题、状态、开启日期、含迭代数
- `current: none` → 报「当前无活跃里程碑」
- 附候办区数量（有待办区时）

#### §3 当前迭代

读 `.ai/task-state.md`：
- 当前迭代号（非「无 active」时）
- 当前里程碑归属
- 当前阶段（P1–P5 + 阶段名）
- 状态描述
- 下一动作

无活跃迭代时整段报「当前无活跃迭代」。

#### §4 Goal 状态

读 `.ai/task-state.md` 的 Goal Calibration 表：
- 有信号行 → 逐条列 ID、信号类型、状态、Goal 影响、路由
- 表空或标注 N/A → 报「当前无未闭合运行时信号」

再按 `goal-contract.md §3` 的推导优先级，从已有事实派生 Goal 状态（active / at-risk / blocked / completion-candidate / complete / abandoned），回声派生结果和一句话理由。

#### §5 验收进度

读 `.ai/AC_LIST.md`（不存在则报「无验收标准文件」）：
- 统计总条数
- 按「验收条数」分组计数（已确认 / 待验证 / 未通过 / 其他）
- 若文件头部有 `状态: ack-frozen`，标注「AC 已冻结」

#### §6 执行进度

读 `.ai/TECH_PLAN.md`（不存在则报「无技术方案文件」）：
- 方案状态（pass / draft / revise / 其他）
- 执行步骤：已勾 / 总数（从 `[x]` / `[ ]` 计数）
- 无 TECH_PLAN 时报「不适用（可能尚在 P1/P2）」

#### §7 验证状态

读 `.ai/VERIFY_REPORT.md`（不存在则报「无验证报告」）：
- 自动道状态
- 人测道状态
- 整体置信档
- 未完成的验证项数

#### §8 风险与阻塞

汇总来源，顺序固定：
- `.ai/task-state.md` Goal Calibration 表中 status 非 closed 的信号
- `.ai/TECH_PLAN.md` 的 verdict 非 pass
- `.ai/VERIFY_REPORT.md` 中未通过的验证项

有风险 → 逐条列出，标来源。无风险 → 报「当前无已知风险或阻塞」。

#### §9 最近变更

读 `.ai/01_CHANGELOG.md`（不存在则跳过此段）：
- 取最近 5 条变更条目
- 每条一行：日期 + 类型 + 描述

---

## 输出格式要求

1. **固定段落顺序**：分支 C 的 §1–§9 始终按此顺序输出，不跳段（缺数据标注「无」而非省略段落）。分支 B 用口述自己的四段，不套这九段。
2. **表格优先**：§1 用表格，§5/§6/§7 有可量化数据时用表格或进度条。
3. **状态 emoji 一致**：✅ 完成/通过、⏳ 进行中/待验证、❌ 未通过/失败、⚠️ 风险/注意、— 不适用。口述只在警告和风险行使用 ⚠️。
4. **不解释 butler 概念**：报告是给已在使用 butler 的用户看的，不需要解释什么是 P1/P5、AC 等。
5. **报告开头一行总览**：分支 C 用 `<项目名> │ <迭代号 或 "无活跃迭代"> │ <阶段 或 "—"> │ <Goal 状态 或 "—">`。

## 收尾

分支 C 输出完整报告后不再附加额外说明。分支 A 和分支 B 的输出本身就是最终产物。
