# Claude Code 审计日志 Hooks

这个目录用于给当前项目的 Claude Code CLI 增加审计日志能力：记录 hook 事件，并在每轮对话结束时尝试和 Claude Code 的 transcript 文件合并，生成更方便分析的报告。

## 会记录什么

- `UserPromptSubmit`：用户输入的 prompt。
- `PreToolUse`、`PostToolUse`、`PostToolUseFailure`：每次工具调用的开始、结束、失败信息。
- 工具名称、工具输入、工具返回结果、失败信息和工具耗时。
- `PostToolBatch`：Claude 下一次模型请求前收到的序列化 `tool_result` 内容，这部分更接近“模型实际看到的工具结果”。
- `Stop.last_assistant_message`：本轮结束时 Claude 的最终回复文本。
- transcript 补充信息：模型名称、usage/token 信息、assistant 文本、可见 thinking 块、tool_use 块、tool_result 块。
- 子 agent 的开始和结束元数据。
- 如果 `SubagentStop` 里包含 `agent_transcript_path`，会读取 subagent 自己的 transcript，并在主会话的 `analysis.json.subagents` 里生成汇总。
- 如果启动 Claude Code 前设置了测试环境变量，会写入 `analysis.json.test_context`，方便把日志和 subagent 测试用例对应上。

## 文件说明

- `.claude/settings.json`：Claude Code hooks 配置。
- `.claude/hooks/claude_audit.py`：统一日志记录和合并分析脚本。
- `.claude/logs/<session_id>/hook_events.jsonl`：原始 hook 事件流，一行一个事件，最底层、最详细。
- `.claude/logs/<session_id>/analysis.json`：合并后的分析报告，日常分析优先看这个。
- `.claude/logs/latest_analysis.json`：最近一次生成的分析报告，方便快速查看。

## 怎么看日志

日常分析优先看：

```text
.claude/logs/<session_id>/analysis.json
```

如果需要追溯某个事件的原始 payload，再看：

```text
.claude/logs/<session_id>/hook_events.jsonl
```

推荐流程：先看 `analysis.json`，发现某个工具调用或结果需要核对时，再回查 `hook_events.jsonl`。

## Subagent 记录说明

主会话调用 subagent 时，Claude Code 通常会产生两类数据：

```text
主会话 transcript
subagent 自己的 transcript
```

两者不是同一个文件。当前日志系统通过 `SubagentStop` 的 payload 把它们关联起来：

```text
SubagentStop.payload.session_id
SubagentStop.payload.agent_id
SubagentStop.payload.agent_transcript_path
```

如果 `agent_transcript_path` 存在并且文件可读，主会话的 `analysis.json` 会多出：

```json
{
  "subagents": [
    {
      "agent_id": "...",
      "agent_transcript_path": "...",
      "last_assistant_message": "...",
      "transcript_summary": {
        "models": [],
        "latest_usage": {},
        "assistant_texts": [],
        "thinking_blocks": [],
        "tool_use_blocks": [],
        "tool_result_blocks": []
      }
    }
  ]
}
```

如果只看原始事件，仍然可以在：

```text
.claude/logs/<主会话 session_id>/hook_events.jsonl
```

里查到 `SubagentStart` 和 `SubagentStop` 的完整 payload。

## Subagent 手动调试标记

如果你把某个 subagent 的 `.md` 临时复制成 `CLAUDE.md`，然后直接启动 `claude` 手动调试，它会被当成普通 session 记录。

为了让日志里知道这次是在测哪个 subagent，可以启动前设置环境变量：

```sh
export CLAUDE_TEST_CASE_ID="manual_tc_01"
export CLAUDE_TEST_AGENT_NAME="your-subagent"
export CLAUDE_TEST_MD_PATH=".claude/agents/your-subagent.md"
export CLAUDE_TEST_MD_VERSION="$(shasum -a 256 .claude/agents/your-subagent.md | awk '{print $1}')"
claude
```

这些字段会出现在：

```text
.claude/logs/<session_id>/analysis.json
```

里的 `test_context` 字段中。

## 如何临时关闭

在 `.claude/settings.json` 顶层加入：

```json
{
  "disableAllHooks": true,
  "hooks": {}
}
```

或者直接删除、改名 `.claude/settings.json`。

## 如何彻底删除

执行：

```sh
rm -rf .claude/settings.json .claude/hooks/claude_audit.py .claude/logs
```

如果只是想停止记录，但保留脚本，删除或改名 `.claude/settings.json` 即可。

## 如何迁移到其他项目

复制这几个文件到目标项目：

```text
.claude/settings.json
.claude/hooks/claude_audit.py
.claude/README.md
```

不要复制 `.claude/logs/`，那是当前项目产生的历史日志。

目标项目建议在 `.gitignore` 加上：

```gitignore
.claude/logs/
__pycache__/
*.py[cod]
```

## 可配置项

通过环境变量控制：

- `CLAUDE_AUDIT_LOG_DIR`：修改日志输出目录。
- `CLAUDE_AUDIT_MAX_STRING_CHARS`：单个字符串最多保留多少字符，默认 `200000`。
- `CLAUDE_AUDIT_MAX_TRANSCRIPT_RECORDS`：合并分析时最多读取多少条 transcript 记录，默认 `2000`。
- `CLAUDE_AUDIT_REDACT=0`：关闭基础密钥脱敏。默认开启脱敏。

## 能力边界

Claude Code hooks 不能拿到这些信息：

- Anthropic API 原始请求体。
- Anthropic API 原始响应 JSON。
- 模型内部隐藏 reasoning。
- provider 侧精确 API latency。

这套日志记录的是 Claude Code 层面可观察到的执行链路，以及 transcript 中可见的补充信息。
