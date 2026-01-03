# 实现 Hook

让我们构建一个自定义 hook 来阻止 Claude 读取敏感文件，如 .env。这是一个实际示例，展示 hooks 如何在开发会话期间保护你的环境变量和其他机密数据。

## 设置 Hook 配置

首先，我们需要在设置文件中配置 hook。打开你的 `.claude/settings.local.json` 文件并找到 hooks 部分。我们将创建一个 PreToolUse hook，因为我们想在工具调用执行之前拦截它们。

配置需要两个关键部分：

| 部分 | 说明 |
|------|------|
| **Matcher** | 指定要监视哪些工具 |
| **Command** | 当这些工具被调用时运行的脚本 |

对于 matcher，我们想捕获可能访问 .env 文件的读取和搜索操作：

```json
"matcher": "Read|Grep"
```

管道符号（|）充当 OR 运算符，所以这将在任一工具上触发。对于命令，我们将指向一个 Node.js 脚本：

```json
"command": "node ./hooks/read_hook.js"
```

## 理解工具调用数据

当 Claude 尝试使用工具时，你的 hook 通过标准输入作为 JSON 接收关于该调用的详细信息。这些数据包括：

- Session ID 和 transcript 路径
- Hook 事件名称（在我们的例子中是 PreToolUse）
- 工具名称（Read、Grep 等）
- 工具输入参数，包括文件路径

你的 hook 脚本处理这些数据，可以允许操作继续或通过以特定代码退出来阻止它。

## 实现 Hook 脚本

hook 脚本需要从标准输入读取工具调用数据，并检查 Claude 是否试图访问 .env 文件。以下是核心逻辑：

```javascript
async function main() {
  const chunks = [];
  for await (const chunk of process.stdin) {
    chunks.push(chunk);
  }
  
  const toolArgs = JSON.parse(Buffer.concat(chunks).toString());
  
  // 提取 Claude 试图读取的文件路径
  const readPath = toolArgs.tool_input?.file_path || 
                   toolArgs.tool_input?.path || "";
  
  // 检查 Claude 是否试图读取 .env 文件
  if (readPath.includes('.env')) {
    console.error("You cannot read the .env file");
    process.exit(2);
  }
}
```

脚本检查文件路径中是否包含 .env，如果找到则阻止操作。当你以代码 2 退出时，Claude 会收到错误消息并理解操作被 hook 阻止了。

## 测试你的 Hook

保存配置和 hook 脚本后，重启 Claude Code 使更改生效。然后通过要求 Claude 读取你的 .env 文件来测试它。

当 Claude 尝试读取操作时，你的 hook 会拦截它并返回错误消息。Claude 会识别到操作被阻止并向你解释这一点，通常会提到读取 hook 阻止了对文件的访问。

同样的保护也适用于 grep 操作——如果 Claude 试图在 .env 文件中搜索，hook 也会阻止它。

## 主要优势

这种方法提供了几个优势：

| 优势 | 说明 |
|------|------|
| **主动保护** | 在敏感数据被读取之前阻止访问 |
| **透明操作** | Claude 理解为什么操作失败 |
| **灵活匹配** | 适用于多个工具（read、grep 等） |
| **清晰反馈** | 提供有意义的错误消息 |

虽然这个具体示例专注于 .env 文件，但同样的模式可以保护项目中的任何敏感文件或目录。你可以扩展逻辑以检查多个文件模式，或根据你的安全要求实现更复杂的访问控制。
