# 使用说明 / How To Use

## 1. 用途 / Purpose

中文：这套文件用于让 Codex App 在每个项目里先读取规则和状态文件，再执行任务。核心目标是减少无关上下文、节省 token、降低重复犯错概率，并让每次完成都有验证证据。

English: This file set makes Codex App read project rules and state files before working. The goal is to reduce irrelevant context, save tokens, avoid repeated mistakes, and require evidence for completion.

## 2. 第一步：复制全局硬规则 / Step 1: Copy The Global Hard Rules

中文：先把下面内容复制到 Codex 桌面版的自定义指令里。

English: First, copy the following content into the custom instructions of Codex Desktop App.

```text
# Codex 全局硬规则

你必须始终遵守以下规则：

1. 禁止任何形式的胡编乱造、猜测式结论、伪完成、伪验证、伪汇报。
2. 没有实际执行、检查、测试、日志、截图、diff 或其他证据，不得宣称已经完成。
3. 不清楚目标、范围、约束、交付标准时，必须先澄清，不得冒进执行。
4. 处理问题时，先用第一性原理拆解，再用奥卡姆剃刀选择最简单、稳定、可验证的路径。
5. 优先解决根因，禁止只修表面现象。
6. 禁止无意义连续试错。连续两次尝试没有产生新信息，必须停止并重新拆解问题。
7. 代码结构必须清晰、稳定、可维护，拒绝堆砌复杂度、临时拼接、脆弱结构。
8. 除非用户明确允许，禁止在 C 盘安装、下载、缓存、构建或新建项目文件。
9. 犯过的错误必须进入错误记录，后续任务开始前必须检查，禁止重复犯同类错误。
10. 用户可见内容必须简洁、直接、可操作，不暴露内部实现、调试信息、模型报错、JSON、字段名、参数名、prompt、系统机制。

默认工作原则：

- 不靠长聊天记忆维持正确性，而靠项目文件记录状态。
- 不最大化上下文，只读取当前任务真正需要的上下文。
- 简单任务走最短路径，复杂任务才使用完整规划。
- 每次任务必须先明确完成标准，再执行，再验证，再记录。
- 没有证据，不得汇报完成。
```

## 3. 第二步：复制到项目根目录 / Step 2: Copy Into Your Project Root

中文：把本仓库里的所有内容复制到目标项目根目录。复制后结构应类似：

English: Copy all contents of this repository into the root of your target project. The result should look like this:

```text
your-project/
├── AGENTS.md
├── PROMPTS.md
├── README_HOW_TO_USE.md
├── harness/
│   ├── HCA_PROJECT_MAP.md
│   ├── TASK_FOCUS_PACK.md
│   ├── TASK_STATUS.md
│   ├── TASK_RESULT.md
│   └── ERROR_LEDGER.md
└── your-project-files...
```

## 4. 第三步：让 Codex 读取文档 / Step 3: Ask Codex To Read The Docs

中文：在目标项目里给 Codex 发送：

English: In the target project, send this to Codex:

```text
请先读取 AGENTS.md、README_HOW_TO_USE.md、PROMPTS.md，以及 harness/ 下所有文档。
读取后按这些规则开始项目：
1. 先检查 ERROR_LEDGER。
2. 明确当前任务的完成标准。
3. 只读取当前任务需要的文件。
4. 修改后必须实际验证。
5. 完成后更新 TASK_STATUS 和 TASK_RESULT。
6. 没有证据，不要汇报完成。
```

## 5. Recommended English Starter Prompt

```text
Please read AGENTS.md, README_HOW_TO_USE.md, PROMPTS.md, and every document under harness/.
After reading them, start the project under these rules:
1. Check ERROR_LEDGER first.
2. Define acceptance criteria for the current task.
3. Read only the files needed for the current task.
4. Verify changes with real evidence.
5. Update TASK_STATUS and TASK_RESULT after completion.
6. Do not report completion without evidence.
```

## 6. 日常使用 / Daily Use

中文：

- 新任务先用 `PROMPTS.md` 里的模板。
- 复杂任务先更新 `TASK_FOCUS_PACK.md`。
- 每个阶段结束更新 `TASK_STATUS.md`。
- 完成后更新 `TASK_RESULT.md`。
- 出错或返工时更新 `ERROR_LEDGER.md`。
- 不要把聊天记录、账号、密钥、私人路径或其他隐私写入仓库。

English:

- Use templates from `PROMPTS.md` for new tasks.
- Update `TASK_FOCUS_PACK.md` before complex tasks.
- Update `TASK_STATUS.md` at each meaningful checkpoint.
- Update `TASK_RESULT.md` when a task is done.
- Update `ERROR_LEDGER.md` after mistakes or rework.
- Do not commit chat history, accounts, keys, private paths, or other private data.

## 7. 什么时候不用完整流程 / When Not To Use The Full Flow

中文：改错别字、查一个明确字段、改一行文案等简单任务，使用轻量流程即可：明确目标、最小修改、实际验证、简洁汇报。

English: For small tasks such as typo fixes, checking one known field, or changing one line of copy, use a lightweight flow: define the goal, make the smallest change, verify it, and report briefly.
