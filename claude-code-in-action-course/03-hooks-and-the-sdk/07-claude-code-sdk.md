# Claude Code SDK

Claude Code SDK 让你可以在自己的应用程序和脚本中以编程方式运行 Claude Code。它可用于 TypeScript、Python 以及通过 CLI 使用，为你提供与终端中使用的相同的 Claude Code 功能，但集成到更大的工作流程中。

SDK 运行的是你已经熟悉的完全相同的 Claude Code。它可以访问所有相同的工具，并会使用它们来完成你给它的任何任务。这使得它在自动化和集成场景中特别强大。

## 主要特性

- 以编程方式运行 Claude Code
- 与终端版本相同的 Claude Code 功能
- 继承同一目录中 Claude Code 实例的所有设置
- 默认只读权限
- 作为更大管道或工具的一部分最有用

## 基本用法

这是一个简单的 TypeScript 示例，要求 Claude 分析重复查询的代码：

```typescript
import { query } from "@anthropic-ai/claude-code";

const prompt = "Look for duplicate queries in the ./src/queries dir";

for await (const message of query({
  prompt,
})) {
  console.log(JSON.stringify(message, null, 2));
}
```

当你运行这段代码时，你会看到本地 Claude Code 和 Claude 语言模型之间的原始对话，逐条消息显示。最后一条消息包含 Claude 的完整响应。

## 权限和工具

默认情况下，SDK 只有只读权限。它可以读取文件、搜索目录和执行 grep 操作，但不能写入、编辑或创建文件。

要启用写入权限，你可以在查询中添加 `allowedTools` 选项：

```typescript
for await (const message of query({
  prompt,
  options: {
    allowedTools: ["Edit"]
  }
})) {
  console.log(JSON.stringify(message, null, 2));
}
```

或者，你可以在 `.claude` 目录中的设置文件中配置权限，以获得项目范围的访问权限。

## 实际应用

Claude Code SDK 在集成到更大的开发工作流程时表现出色。考虑将其用于：

| 用途 | 说明 |
|------|------|
| **Git hooks** | 自动审查代码更改 |
| **构建脚本** | 分析和优化代码 |
| **辅助命令** | 代码维护任务 |
| **文档生成** | 自动生成文档 |
| **CI/CD 管道** | 代码质量检查 |

SDK 本质上让你可以将 AI 驱动的智能添加到开发过程中任何编程访问有价值的部分。
