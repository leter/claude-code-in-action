# Hooks 介绍

Hooks 允许你在 Claude 尝试运行工具之前或之后运行命令。它们对于实现自动化工作流程非常有用，比如在文件编辑后运行代码格式化器、在文件更改时执行测试，或阻止访问特定文件。

## Hooks 如何工作

要理解 hooks，让我们先回顾一下与 Claude Code 交互时的正常流程。当你向 Claude 提问时，你的查询会连同工具定义一起发送到 Claude 模型。Claude 可能会通过提供格式化的响应来决定使用工具，然后 Claude Code 执行该工具并返回结果。

Hooks 将自己插入这个过程中，允许你在工具执行发生之前或之后执行代码。

有两种类型的 hooks：

| 类型 | 说明 |
|------|------|
| **PreToolUse hooks** | 在工具被调用之前运行 |
| **PostToolUse hooks** | 在工具被调用之后运行 |

## Hook 配置

Hooks 在 Claude 设置文件中定义。你可以将它们添加到：

| 位置 | 文件 | 说明 |
|------|------|------|
| **全局** | `~/.claude/settings.json` | 影响所有项目 |
| **项目** | `.claude/settings.json` | 与团队共享 |
| **项目（不提交）** | `.claude/settings.local.json` | 个人设置 |

你可以手动在这些文件中编写 hooks，或者在 Claude Code 中使用 `/hooks` 命令。

## PreToolUse Hooks

PreToolUse hooks 在工具执行之前运行。它们包含一个匹配器，指定要针对哪些工具类型：

```json
"PreToolUse": [
  {
    "matcher": "Read",
    "hooks": [
      {
        "type": "command",
        "command": "node /home/hooks/read_hook.ts"
      }
    ]
  }
]
```

在 'Read' 工具执行之前，此配置运行指定的命令。你的命令会收到 Claude 想要进行的工具调用的详细信息，你可以：

- 允许操作正常进行
- 阻止工具调用并向 Claude 发送错误消息

## PostToolUse Hooks

PostToolUse hooks 在工具执行之后运行。这是一个在写入、编辑或多文件编辑操作后触发的示例：

```json
"PostToolUse": [
  {
    "matcher": "Write|Edit|MultiEdit",
    "hooks": [
      {
        "type": "command",
        "command": "node /home/hooks/edit_hook.ts"
      }
    ]
  }
]
```

由于工具调用已经发生，PostToolUse hooks 无法阻止操作。但是，它们可以：

- 运行后续操作（如格式化刚刚编辑的文件）
- 向 Claude 提供关于工具使用的额外反馈

## 实际应用

以下是使用 hooks 的一些常见方式：

| 用途 | 说明 |
|------|------|
| **代码格式化** | 在 Claude 编辑文件后自动格式化文件 |
| **测试** | 在文件更改时自动运行测试 |
| **访问控制** | 阻止 Claude 读取或编辑特定文件 |
| **代码质量** | 运行 linter 或类型检查器并向 Claude 提供反馈 |
| **日志记录** | 跟踪 Claude 访问或修改的文件 |
| **验证** | 检查命名约定或编码标准 |

关键洞察是 hooks 让你通过将自己的工具和流程集成到工作流程中来扩展 Claude Code 的能力。PreToolUse hooks 让你控制 Claude 可以做什么，而 PostToolUse hooks 让你增强 Claude 已经做的事情。
