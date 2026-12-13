---
name: butler-progress
description: Show structured progress for the current Butler-enabled project. Default is the full report, brief is one line, and talk or 口述 is a spoken summary with a character chart. Use when the user asks for project progress, status overview, current state, or how things are going in a Butler project.
---

After `PROJECT_ROOT` is known, record usage with `python3 $BUTLER_PATH/tools/usage/usage.py record --project-root $PROJECT_ROOT --id workflow:progress`. Ignore collection failure; do not invent a different id.

# Butler Progress

执行只读进度聚合。**严禁修改任何文件、严禁执行写入**。

> **唯一真源**：完整细节见 `$BUTLER_PATH/.claude/commands/butler/progress.md`，本文件保持同一路由与口径。

## 第 0 步（强制）先解析项目根并确认已接 Butler

按 `$BUTLER_PATH/Coder/20_Workflow_Lifecycle/mcv-deployment.md §0.1` 解析唯一 `PROJECT_ROOT`，再检查 `$PROJECT_ROOT/.ai/`。解析失败直接停下说明，不猜目录。若目标项目尚未接入 Butler，一句话提示先执行 `$butler-init`。

## 参数切分与验收条数

先去掉参数两端空白，再按空白切开，只看第一段并区分大小写。没有第一段视为留空。`briefly`、`Talk`、「口述。」不命中。

验收条数供九段表和口述共用。一条验收是 `.ai/AC_LIST.md` 的 Acceptance Checklist 里，以 `- [ ]` 或 `- [x]` 开头、并带 AC 编号的一行。同一条只进一个组：已确认（该行是 `[x]`，或正文写了「已确认」）、未通过（没算已确认且正文写了「未通过」）、待验证（没落入前两类且正文写了「待验证」）、其他。总条数是这些行的条数。文件不存在就没有这个清单。

## 分支 A ─ 第一段正好是 `brief`

只读 `.ai/task-state.md`，输出一行后停止：`<project> │ <iteration or "none"> │ <phase or "—"> │ <status>`。不读其他文件。

## 分支 B ─ 第一段正好是 `talk` 或 `口述`

先运行一次 `python3 "$BUTLER_PATH/tools/project-config/config.py" resolve --project-root "$PROJECT_ROOT"`。失败不中断其余只读内容。再读 `CLAUDE.md`、`AGENTS.md` 的版本戳和 `.ai/task-state.md`。版本号不写进正文。缺戳不算冲突，也不改读 `VERSION` 来补口述。

没有正在做的迭代（当前迭代是「无 active」或「无活跃迭代」，或没有迭代号）时：

- 写项目名，取法与下面 §1 相同。
- 写「当前没有在做的迭代」。
- `.ai/MILESTONES.md` 的 `current` 不是 `none` 时附一行里程碑号和标题。
- 不读验收清单、方案和验证报告，不画条，也不把这三份文件的结论列进风险。

有正在做的迭代时，项目名取法与 §1 相同，先读验收清单、方案、验证报告和任务状态，再输出四段，不输出九段表：

1. 抬头写项目名、迭代号、阶段和目标状态。目标状态按 `goal-contract.md §3` 推导后换成固定中文：`active` 是还在推进，`at-risk` 是有风险但还能做，`blocked` 是被卡住了，`completion-candidate` 是事情做完了还没收口，`complete` 是已完成，`abandoned` 是已放弃。定不出来就写「目标状态还定不了」。
2. 验收和执行各画 10 格，字符只用 `█` 和 `░`。满格数是整数除法 `(完成数 × 10 + 总数 ÷ 2) ÷ 总数`，再夹到 0 和 10。验收完成数是已确认条数。执行只数方案里的 `[x]` 和 `[ ]`，不数 `[X]`。旁边写完成数和总数。总数为 0、验收文件不存在、方案不存在或方案里没有这两种步骤时，该行只写「没有」，不画空条。已确认是 0 但总数大于 0 时画满空格。验证不画条，也不写百分比。有验证报告就写自动道、人测道、置信档，未通过条数大于 0 时写上条数。没有报告就写「还没有」。
3. 人话只复述任务状态里「状态」和「下一动作」两栏的原文。都空就省掉。不编文件里没有的工作主题。
4. 三条警告有才各写一行，行首用 ⚠️，不占风险名额：配置解析失败；`legacy_conflicts` 非空；两份入口版本戳都存在且不一致。缺戳不算冲突。开关表、版本号和最近变更不进正文。风险顺序与 §8 相同。没有正在做的迭代时只保留校准信号。超过 3 条时写前 3 条，并写还有几条。没有风险就写「当前没有已知的风险或阻塞」，不加 ⚠️。

## 分支 C ─ 留空或其他词

普通问进度但第一段不是 `talk` 或 `口述` 时走这里。先运行一次上面的 `project-config` `resolve`。成功就复用 JSON，并呈现 `source`、两个开关（`dangerous`、`independent_review`）、`profiles` 和 `legacy_conflicts`。失败时配置按 fail-closed 标出，其余台账继续只读。缺数据写「无」，不编造。

固定九段，顺序不跳：

1. **§1 Project overview**：git remote 名或目录名。Butler 版本先看 `CLAUDE.md` / `AGENTS.md` 的戳，冲突必须亮牌；无戳再读 `VERSION`。部署状态。resolve 的 `source`、开关、`profiles`、`legacy_conflicts`。
2. **§2 Milestone**：读 `.ai/MILESTONES.md` 的 current、标题、状态、路线项和候办数量。
3. **§3 Current iteration**：读 `.ai/task-state.md` 的迭代号、里程碑、阶段、状态、下一动作。
4. **§4 Goal state**：读 Goal Calibration。按 `goal-contract.md §3` 推导 active / at-risk / blocked / completion-candidate / complete / abandoned。
5. **§5 Acceptance progress**：用上面的验收条数分组。文件不存在就写无验收标准文件。头部 `ack-frozen` 时注明已冻结。
6. **§6 Execution progress**：读 `.ai/TECH_PLAN.md` 的方案结论，以及 `[x]` / `[ ]` 的已勾和总数。
7. **§7 Verification status**：读 `.ai/VERIFY_REPORT.md` 的自动道、人测道、置信档和未完成项。
8. **§8 Risks & blockers**：未关闭的校准信号，非 pass 的方案结论，未通过的验证项。
9. **§9 Recent changes**：`.ai/01_CHANGELOG.md` 最近 5 条。

开头一行：`<project> │ <iteration> │ <phase> │ <goal state>`。状态符号沿用 ✅ 完成、⏳ 待验证、❌ 未通过、⚠️ 风险、— 不适用。
