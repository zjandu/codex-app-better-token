# 让你的codex app 更好用更省token

中文 | [English](#english)

## 中文

这是一套给 Codex Desktop App 使用的轻量项目协作文件。它把项目规则、当前任务、验证结果和错误记录沉淀到项目根目录中，让 Codex 少依赖长聊天记录，少读无关上下文，更稳定地执行和验证任务。

### 包含内容

- `AGENTS.md`：项目工作规则。
- `README_HOW_TO_USE.md`：详细使用说明。
- `PROMPTS.md`：可直接复制的常用提示词。
- `harness/`：项目地图、任务聚焦包、任务状态、任务结果、错误记录模板。

### 使用方法

1. 先把下面内容复制到 Codex 桌面版的自定义指令里：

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

2. 再把本仓库里的所有内容复制到你的项目根目录下。
3. 最后让 Codex 读取所有文档后开始项目：

```text
请先读取 AGENTS.md、README_HOW_TO_USE.md、PROMPTS.md，以及 harness/ 下所有文档，然后按这些规则开始项目。
```

### 建议

- 不要把聊天记录、账号、密钥、私人路径或其他隐私提交进项目。
- 复杂任务先更新 `harness/TASK_FOCUS_PACK.md`。
- 完成任务前必须有实际验证证据。
- 出现错误后，把错误写入 `harness/ERROR_LEDGER.md`，避免重复犯错。

## English

This is a lightweight project collaboration file set for Codex Desktop App. It stores project rules, current task context, verification results, and error records in the project root so Codex relies less on long chat history, reads less irrelevant context, and works with more consistent verification.

### What's Included

- `AGENTS.md`: project working rules.
- `README_HOW_TO_USE.md`: detailed usage guide.
- `PROMPTS.md`: ready-to-copy prompt templates.
- `harness/`: templates for project map, task focus, task status, task result, and error ledger.

### How To Use

1. Copy the global hard rules from the Chinese section above into the custom instructions of Codex Desktop App.
2. Copy all contents of this repository into the root directory of your target project.
3. Ask Codex to read every document before starting:

```text
Please read AGENTS.md, README_HOW_TO_USE.md, PROMPTS.md, and every document under harness/. Then start the project under these rules.
```

### Recommendations

- Do not commit chat history, accounts, keys, private paths, or other private information.
- For complex tasks, update `harness/TASK_FOCUS_PACK.md` first.
- Do not mark a task complete without real verification evidence.
- After a mistake, write it into `harness/ERROR_LEDGER.md` to avoid repeating it.
