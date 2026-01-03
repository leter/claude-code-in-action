# 另一个有用的 Hook

除了本课程讨论的 `PreToolUse` 和 `PostToolUse` hooks 之外，还有更多类型的 hooks：

| Hook 类型 | 说明 |
|-----------|------|
| **Notification** | 当 Claude Code 发送通知时运行，这发生在 Claude 需要使用工具的权限时，或在 Claude Code 空闲 60 秒后 |
| **Stop** | 当 Claude Code 完成响应时运行 |
| **SubagentStop** | 当子代理（在 UI 中显示为 "Task"）完成时运行 |
| **PreCompact** | 在压缩操作发生之前运行，无论是手动还是自动的 |
| **UserPromptSubmit** | 当用户提交提示时运行，在 Claude 处理之前 |
| **SessionStart** | 在启动或恢复会话时运行 |
| **SessionEnd** | 当会话结束时运行 |

## 令人困惑的部分

- 命令的 stdin 输入会根据正在执行的 hook 类型（`PreToolUse`、`PostToolUse`、`Notification` 等）而改变
- 其中包含的 `tool_input` 会根据被调用的工具而不同（对于 `PreToolUse` 和 `PostToolUse` hooks）

例如，这是一个 hook 的 stdin 输入示例，该 hook 是监视 `TodoWrite` 工具使用的 `PostToolUse`。作为参考，这是 Claude 用来跟踪待办事项的工具。

```json
{
  "session_id": "9ecf22fa-edf8-4332-ae85-b6d5456eda64",
  "transcript_path": "<path_to_transcript>",
  "hook_event_name": "PostToolUse",
  "tool_name": "TodoWrite",
  "tool_input": {
    "todos": [{
      "content": "write a readme",
      "status": "pending",
      "priority": "medium",
      "id": "1"
    }]
  },
  "tool_response": {
    "oldTodos": [],
    "newTodos": [{
      "content": "write a readme",
      "status": "pending",
      "priority": "medium",
      "id": "1"
    }]
  }
}
```

作为比较，这是 `Stop` hook 的输入示例：

```json
{
  "session_id": "af9f50b6-f042-4773-b3e2-c3a4814765ce",
  "transcript_path": "<path_to_transcript>",
  "hook_event_name": "Stop",
  "stop_hook_active": false
}
```

**如你所见，命令的 stdin 输入会根据 hook（`PreToolUse`、`PostToolUse`、`Stop` 等）*和*使用的匹配器（对于 `PreToolUse` 和 `PostToolUse`）而显著不同。** 这可能使编写 hooks 具有挑战性——你可能不知道命令输入的确切结构！

## 调试 Hook 输入

要处理这个挑战，尝试创建一个这样的辅助 hook：

```json
"PostToolUse": [
  // 或 "PreToolUse" 或 "Stop" 等
  {
    "matcher": "*",
    "hooks": [
      {
        "type": "command",
        "command": "jq . > post-log.json"
      }
    ]
  }
]
```

注意提供的命令。它会将此 hook 的输入写入 `post-log.json` 文件，这允许你检查实际会被提供给你命令的内容！**这使你更容易理解你的命令应该检查什么数据。**
