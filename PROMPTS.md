# 常用提示词 / Common Prompts

## 1. 新项目初始化 / New Project Initialization

```text
请按 AGENTS.md 初始化本项目的 Codex Harness。

要求：
1. 先检查当前项目是否位于 C 盘。
2. 如果不是 C 盘，读取项目根目录结构、README、package/配置文件，初步填写 harness/HCA_PROJECT_MAP.md。
3. 不要改业务代码。
4. 不要扫描无关文件，不要读取大文件。
5. 不确定的信息写“未知”，禁止脑补。
6. 初始化完成后只汇报：
   - 检查了哪些文件
   - HCA_PROJECT_MAP 初步识别了哪些模块
   - 当前还缺哪些信息
   - 当前进度
```

```text
Initialize this project using AGENTS.md and the Codex Harness files.

Requirements:
1. First check whether the project is on the C drive.
2. If it is not on the C drive, read the root structure, README, package/dependency config, and draft harness/HCA_PROJECT_MAP.md.
3. Do not change business code.
4. Do not scan unrelated files or read large files.
5. Write "unknown" for anything not confirmed. Do not guess.
6. Report only:
   - Files inspected
   - Modules initially identified in HCA_PROJECT_MAP
   - Missing information
   - Current progress
```

## 2. 已有项目接入 / Existing Project Adoption

```text
这是一个已经在进行中的项目。请按 AGENTS.md 把 Codex Harness 接入当前项目。

要求：
1. 先检查当前项目是否位于 C 盘。
2. 不要改任何业务代码。
3. 如果 harness/ 已存在，不得覆盖，先读取并合并。
4. 只允许读取 README、依赖配置、目录结构、启动/构建/测试配置，以及我指定的当前任务相关文件。
5. 不允许无目的地扫描整个项目。
6. 根据真实文件和我提供的信息，初步填写 HCA_PROJECT_MAP。
7. 根据当前任务填写 TASK_FOCUS_PACK 和 TASK_STATUS。
8. 无法确认的历史进度、历史决策、已完成事项，一律写“未确认”。
9. 如果发现历史错误、用户明确禁止项、已经踩过的坑，写入 ERROR_LEDGER。
10. 完成后只汇报已更新文件、已确认模块、待补充信息、下一步建议和当前进度。
```

```text
This is an existing project. Adopt Codex Harness for it according to AGENTS.md.

Requirements:
1. First check whether the project is on the C drive.
2. Do not change business code.
3. If harness/ already exists, read and merge it without overwriting.
4. Read only README, dependency config, project structure, start/build/test config, and files I explicitly name for the current task.
5. Do not scan the whole project without a clear reason.
6. Fill HCA_PROJECT_MAP only from real files and information I provide.
7. Fill TASK_FOCUS_PACK and TASK_STATUS for the current task.
8. Mark unconfirmed history, decisions, and completed work as "unconfirmed".
9. Record known mistakes, user prohibitions, and prior pitfalls in ERROR_LEDGER.
10. Report only updated files, confirmed modules, missing information, next suggestions, and current progress.
```

## 3. 每次新任务 / Every New Task

```text
按 AGENTS.md 和 harness/ 规则执行这个任务：

任务：
【写具体任务】

要求：
1. 先检查 ERROR_LEDGER，避免重复犯错。
2. 先更新 TASK_FOCUS_PACK，明确完成标准、相关文件、无关范围、风险点、验证方式。
3. 只读取和当前任务相关的文件。
4. 修改范围最小化，不要顺手重构无关模块。
5. 修改后实际验证。
6. 更新 TASK_STATUS 和 TASK_RESULT。
7. 没有验证证据，不要汇报完成。
```

```text
Follow AGENTS.md and harness/ rules for this task:

Task:
【describe the task】

Requirements:
1. Check ERROR_LEDGER first to avoid repeated mistakes.
2. Update TASK_FOCUS_PACK with acceptance criteria, related files, out-of-scope areas, risks, and verification method.
3. Read only files relevant to this task.
4. Keep the change scope minimal and avoid unrelated refactors.
5. Verify the change with real evidence.
6. Update TASK_STATUS and TASK_RESULT.
7. Do not report completion without verification evidence.
```

## 4. 轻量任务 / Lightweight Task

```text
按 AGENTS.md 轻量执行这个任务：

任务：
【写具体任务】

要求：
1. 明确目标。
2. 最小修改。
3. 实际验证。
4. 更新 TASK_STATUS。
5. 简洁汇报结果和进度。
```

```text
Use a lightweight AGENTS.md flow for this task:

Task:
【describe the task】

Requirements:
1. Define the goal.
2. Make the smallest necessary change.
3. Verify it.
4. Update TASK_STATUS.
5. Report the result and progress briefly.
```

## 5. 继续未完成任务 / Continue An In-Progress Task

```text
按 AGENTS.md 和 harness/ 规则继续当前任务。

要求：
1. 先读取 HCA_PROJECT_MAP、TASK_FOCUS_PACK、TASK_STATUS、ERROR_LEDGER。
2. 不要依赖聊天历史，优先依赖 harness 文件恢复状态。
3. 如果 TASK_STATUS 和实际文件不一致，先暂停并指出不一致。
4. 继续前先明确当前目标、已完成、未完成、下一步、验证方式。
5. 继续执行最小必要修改。
6. 完成后更新 TASK_STATUS 和 TASK_RESULT。
```

```text
Continue the current task according to AGENTS.md and harness/ rules.

Requirements:
1. Read HCA_PROJECT_MAP, TASK_FOCUS_PACK, TASK_STATUS, and ERROR_LEDGER first.
2. Do not depend on chat history. Prefer harness files for recovery.
3. If TASK_STATUS conflicts with actual files, stop and point out the mismatch.
4. Before continuing, define the goal, completed work, remaining work, next step, and verification method.
5. Continue with the smallest necessary change.
6. Update TASK_STATUS and TASK_RESULT when done.
```

## 6. 出错后更新错误库 / Update Error Ledger After A Mistake

```text
你这次出现了错误。按 AGENTS.md 更新 ERROR_LEDGER。

错误现象：
【描述错误】

要求：
1. 先停止当前执行路径。
2. 记录错误现象、发生位置、根因、修复方式、防止复发规则、下次必须检查什么、验证方式。
3. 更新 TASK_FOCUS_PACK，加入本次防复发约束。
4. 重新给出最小修复方案。
5. 未更新 ERROR_LEDGER 前，不得继续执行。
```

```text
A mistake occurred. Update ERROR_LEDGER according to AGENTS.md.

Mistake:
【describe the mistake】

Requirements:
1. Stop the current execution path first.
2. Record the symptom, location, root cause, fix, recurrence-prevention rule, what to check next time, and verification method.
3. Update TASK_FOCUS_PACK with the new prevention constraint.
4. Propose the smallest repair plan.
5. Do not continue before ERROR_LEDGER is updated.
```

## 7. 复核任务 / Review A Task

```text
按 AGENTS.md 和 harness/ 规则复核这个任务。

复核范围：
【写任务或修改范围】

要求：
1. 读取 TASK_FOCUS_PACK、TASK_RESULT、ERROR_LEDGER。
2. 查看实际 diff 和验证证据。
3. 不依赖执行线程的口头描述。
4. 检查是否满足完成标准、是否改了无关文件、是否有验证证据、是否引入新风险、是否重复犯 ERROR_LEDGER 中的错误。
5. 输出通过/不通过、依据、需要返工的具体点和当前进度。
```

```text
Review this task according to AGENTS.md and harness/ rules.

Review scope:
【describe task or change scope】

Requirements:
1. Read TASK_FOCUS_PACK, TASK_RESULT, and ERROR_LEDGER.
2. Inspect the actual diff and verification evidence.
3. Do not rely on verbal claims from the execution thread.
4. Check acceptance criteria, unrelated changes, verification evidence, new risks, and repeated ERROR_LEDGER mistakes.
5. Output pass/fail, evidence, required rework, and current progress.
```
