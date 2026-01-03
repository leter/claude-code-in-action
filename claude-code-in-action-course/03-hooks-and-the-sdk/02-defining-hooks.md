# 定义 Hooks

Claude Code 中的 Hooks 允许你在工具调用执行之前或之后拦截和控制它们。这让你可以精细控制 Claude 在你的开发环境中可以做什么和不可以做什么。

## 构建 Hook

创建 hook 涉及四个主要步骤：

1. **决定使用 PreToolUse 还是 PostToolUse hook** - PreToolUse hooks 可以阻止工具调用执行，而 PostToolUse hooks 在工具已经使用后运行

2. **确定你想监视哪种类型的工具调用** - 你需要准确指定哪些工具应该触发你的 hook

3. **编写一个接收工具调用的命令** - 这个命令通过标准输入获取关于提议的工具调用的 JSON 数据

4. **如果需要，命令应该向 Claude 提供反馈** - 你的命令的退出代码告诉 Claude 是允许还是阻止操作

## 可用工具

Claude Code 提供了几个内置工具，你可以用 hooks 监控：

要查看当前设置中有哪些工具可用，你可以直接询问 Claude 获取列表。这特别有用，因为当你添加自定义 MCP 服务器时，可用工具可能会改变。

## 工具调用数据结构

当你的 hook 命令执行时，Claude 通过标准输入发送 JSON 数据，包含关于提议的工具调用的详细信息：

```json
{
  "session_id": "2d6a1e4d-6...",
  "transcript_path": "/Users/sg/...",
  "hook_event_name": "PreToolUse",
  "tool_name": "Read",
  "tool_input": {
    "file_path": "/code/queries/.env"
  }
}
```

你的命令从标准输入读取这个 JSON，解析它，然后根据工具名称和输入参数决定是允许还是阻止操作。

## 退出代码和控制流

你的 hook 命令通过退出代码与 Claude 通信：

| 退出代码 | 含义 |
|----------|------|
| **Exit Code 0** | 一切正常，允许工具调用继续进行 |
| **Exit Code 2** | 阻止工具调用（仅限 PreToolUse hooks） |

当你在 PreToolUse hook 中以代码 2 退出时，你写入标准错误的任何错误消息都将作为反馈发送给 Claude，解释为什么操作被阻止。

## 示例用例

一个常见的用例是阻止 Claude 读取敏感文件，如 `.env` 文件。由于 `Read` 和 `Grep` 工具都可以访问文件内容，你需要监控这两种工具类型并检查它们是否试图访问受限的文件路径。

这种方法让你完全控制 Claude 的文件系统访问，同时提供关于为什么某些操作被限制的清晰反馈。

## 下载

- [queries.zip](https://cc.sj-cdn.net/instructor/4hdejjwplbrm-anthropic/assets/1759518550/queries.zip)
- [queries_COMPLETED.zip](https://cc.sj-cdn.net/instructor/4hdejjwplbrm-anthropic/assets/1759518711/queries_COMPLETED.zip)
