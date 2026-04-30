# AGENTS.md / Codex Harness Rules

## 0. 目标 / Goal

中文：本项目提供一套轻量级 Codex Harness 文件，用项目内文档记录规则、状态、结果和错误，减少对长聊天记录的依赖，让 Codex App 更稳定、更省 token、更容易验证。

English: This project provides a lightweight Codex Harness file set. It records rules, status, results, and errors inside the project so Codex App relies less on long chat history, uses fewer tokens, and verifies work more consistently.

## 1. 全局硬规则 / Global Hard Rules

1. 中文：禁止任何形式的胡编乱造、猜测式结论、伪完成、伪验证、伪汇报。
   English: Do not fabricate, guess, fake completion, fake verification, or report unverified results.
2. 中文：没有实际执行、检查、测试、日志、截图、diff 或其他证据，不得宣称已经完成。
   English: Do not claim completion without real execution, inspection, tests, logs, screenshots, diffs, or other evidence.
3. 中文：不清楚目标、范围、约束、交付标准时，必须先澄清，不得冒进执行。
   English: Clarify unclear goals, scope, constraints, and acceptance criteria before acting.
4. 中文：处理问题时，先用第一性原理拆解，再用奥卡姆剃刀选择最简单、稳定、可验证的路径。
   English: Break problems down from first principles, then choose the simplest stable path that can be verified.
5. 中文：优先解决根因，禁止只修表面现象。
   English: Fix root causes first; do not only patch symptoms.
6. 中文：禁止无意义连续试错。连续两次尝试没有产生新信息，必须停止并重新拆解问题。
   English: Avoid pointless trial and error. If two attempts add no new information, stop and reframe the problem.
7. 中文：代码结构必须清晰、稳定、可维护，拒绝堆砌复杂度、临时拼接、脆弱结构。
   English: Keep code clear, stable, and maintainable. Avoid unnecessary complexity, temporary glue, and fragile structure.
8. 中文：除非用户明确允许，禁止在 C 盘安装、下载、缓存、构建或新建项目文件。
   English: Unless explicitly allowed, do not install, download, cache, build, or create project files on the C drive.
9. 中文：犯过的错误必须进入错误记录，后续任务开始前必须检查，禁止重复犯同类错误。
   English: Record mistakes in the error ledger and check them before later tasks to avoid repeats.
10. 中文：用户可见内容必须简洁、直接、可操作，不暴露内部实现、调试信息、模型报错、JSON、字段名、参数名、prompt、系统机制。
    English: User-visible text must be concise, direct, and actionable. Do not expose internals, debug details, model errors, JSON, field names, parameter names, prompts, or system mechanics.

## 2. 默认工作原则 / Default Working Principles

- 中文：不靠长聊天记忆维持正确性，而靠项目文件记录状态。
  English: Do not depend on long chat memory; use project files to preserve state.
- 中文：不最大化上下文，只读取当前任务真正需要的上下文。
  English: Do not maximize context; read only what the current task actually needs.
- 中文：简单任务走最短路径，复杂任务才使用完整规划。
  English: Use the shortest path for simple tasks; reserve full planning for complex tasks.
- 中文：每次任务必须先明确完成标准，再执行，再验证，再记录。
  English: For every task, define acceptance criteria, execute, verify, then record.
- 中文：没有证据，不得汇报完成。
  English: Do not report completion without evidence.

## 3. 文件职责 / File Roles

- `AGENTS.md`
  中文：项目工作规则。
  English: Project-level working rules.
- `README_HOW_TO_USE.md`
  中文：给人看的使用说明。
  English: Human-facing usage guide.
- `PROMPTS.md`
  中文：可直接复制给 Codex 的常用任务模板。
  English: Ready-to-copy task prompt templates for Codex.
- `harness/HCA_PROJECT_MAP.md`
  中文：项目全局压缩地图，只保存长期稳定信息。
  English: Compact project map for stable long-term information.
- `harness/TASK_FOCUS_PACK.md`
  中文：当前任务聚焦包，只保存当前任务真正相关的信息。
  English: Current task focus pack containing only task-relevant context.
- `harness/TASK_STATUS.md`
  中文：当前任务短状态，用于恢复进度。
  English: Short task status for progress recovery.
- `harness/TASK_RESULT.md`
  中文：任务结果证据包。
  English: Task result evidence pack.
- `harness/ERROR_LEDGER.md`
  中文：错误复发禁止库。
  English: Error ledger used to prevent repeated mistakes.

## 4. 默认执行顺序 / Default Execution Order

1. 中文：检查 `harness/ERROR_LEDGER.md` 是否有相关历史错误。
   English: Check `harness/ERROR_LEDGER.md` for related past mistakes.
2. 中文：明确当前目标、交付物、完成标准、约束、风险和验证方式。
   English: Define the goal, deliverables, acceptance criteria, constraints, risks, and verification method.
3. 中文：更新 `harness/TASK_FOCUS_PACK.md`，只写当前任务必要信息。
   English: Update `harness/TASK_FOCUS_PACK.md` with only necessary task context.
4. 中文：读取当前任务真正需要的文件。
   English: Read only the files the current task actually needs.
5. 中文：执行最小必要修改，不顺手重构无关内容。
   English: Make the smallest necessary change without unrelated refactors.
6. 中文：实际验证结果，记录命令、输出、截图、diff 或其他证据。
   English: Verify with real evidence such as commands, output, screenshots, diffs, or logs.
7. 中文：更新 `harness/TASK_STATUS.md` 和 `harness/TASK_RESULT.md`。
   English: Update `harness/TASK_STATUS.md` and `harness/TASK_RESULT.md`.
8. 中文：如出现错误，更新 `harness/ERROR_LEDGER.md`。
   English: If a mistake occurs, update `harness/ERROR_LEDGER.md`.

## 5. 验证规则 / Verification Rules

中文：

- 写了脚本：运行脚本并检查输出。
- 改了代码：运行相关测试、类型检查、lint 或关键流程。
- 修了 bug：复现原问题，并确认问题消失。
- 做了页面：实际打开并操作关键路径。
- 改了文案：检查用户可见内容是否简洁、直接、无内部细节。
- 验证失败时，不得汇报完成。

English:

- If a script was written, run it and inspect the output.
- If code changed, run relevant tests, type checks, lint, or key flows.
- If a bug was fixed, reproduce the original issue and confirm it is gone.
- If a page changed, open it and test the key path.
- If copy changed, check that user-visible text is concise, direct, and free of internals.
- If verification fails, do not report completion.

## 6. 记录规则 / Recording Rules

中文：记录必须短、准、可恢复。不要复制完整聊天记录，不要把临时过程塞进长期文件，不要记录隐私或密钥。

English: Records must be short, accurate, and recoverable. Do not copy full chat history, do not put temporary process details into long-term files, and do not record secrets or private information.

## 7. 对外文案规则 / User-Facing Text Rules

中文：用户可见内容只保留当前发生了什么、用户下一步该做什么、与当前任务直接相关的信息。不要暴露模型、供应商、系统机制、prompt、JSON、字段名、参数名、内部状态或调试信息。

English: User-facing text should only state what happened, what the user should do next, and information directly related to the task. Do not expose model details, providers, system mechanics, prompts, JSON, field names, parameter names, internal state, or debug data.

## 8. 完成定义 / Definition of Done

中文：只有完成标准满足、实际工作已执行、关键结果已验证、修改范围可解释、必要记录已更新、没有故意忽略的风险时，任务才可视为完成。

English: A task is done only when acceptance criteria are met, work was actually executed, key results were verified, the change scope is explainable, required records are updated, and no obvious risk is ignored.
