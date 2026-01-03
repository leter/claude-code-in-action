# GitHub 集成

Claude Code 提供官方的 GitHub 集成，让 Claude 可以在 GitHub Actions 中运行。此集成提供两个主要工作流程：对 issues 和 pull requests 的提及支持，以及自动的 pull request 审查。

## 设置集成

要开始使用，在 Claude 中运行 `/install-github-app`。此命令会引导你完成设置过程：

1. 在 GitHub 上安装 Claude Code 应用
2. 添加你的 API 密钥
3. 自动生成包含工作流文件的 pull request

生成的 pull request 会向你的仓库添加两个 GitHub Actions。合并后，你的 `.github/workflows` 目录中就会有工作流文件。

## 默认 GitHub Actions

集成提供两个主要工作流程：

### 提及 Action

你可以使用 `@claude` 在任何 issue 或 pull request 中提及 Claude。被提及时，Claude 会：

- 分析请求并创建任务计划
- 以完全访问你代码库的权限执行任务
- 直接在 issue 或 PR 中回复结果

### Pull Request Action

每当你创建 pull request 时，Claude 会自动：

- 审查提议的更改
- 分析修改的影响
- 在 pull request 上发布详细报告

## 自定义工作流程

合并初始 pull request 后，你可以自定义工作流文件以适应你项目的需求。以下是如何增强提及工作流程：

### 添加项目设置

在 Claude 运行之前，你可以添加步骤来准备你的环境：

```yaml
- name: Project Setup
  run: |
    npm run setup
    npm run dev:daemon
```

### 自定义指令

为 Claude 提供关于你项目设置的上下文：

```yaml
custom_instructions: |
  The project is already set up with all dependencies installed.
  The server is already running at localhost:3000.
  Logs from it are being written to logs.txt.
  If needed, you can query the db with the 'sqlite3' cli.
  If needed, use the mcp__playwright set of tools to launch a browser and interact with the app.
```

### MCP 服务器配置

你可以配置 MCP 服务器来给 Claude 额外的能力：

```yaml
mcp_config: |
  {
    "mcpServers": {
      "playwright": {
        "command": "npx",
        "args": [
          "@playwright/mcp@latest",
          "--allowed-origins",
          "localhost:3000;cdn.tailwindcss.com;esm.sh"
        ]
      }
    }
  }
```

## 工具权限

在 GitHub Actions 中运行 Claude 时，你必须明确列出所有允许的工具。这在使用 MCP 服务器时尤其重要。

```yaml
allowed_tools: "Bash(npm:*),Bash(sqlite3:*),mcp__playwright__browser_snapshot,mcp__playwright__browser_click,..."
```

与本地开发不同，GitHub Actions 中没有权限快捷方式。每个 MCP 服务器的每个工具都必须单独列出。

## 最佳实践

设置 Claude 的 GitHub 集成时：

- 从默认工作流程开始，逐步自定义
- 使用自定义指令提供项目特定的上下文
- 使用 MCP 服务器时明确工具权限
- 在复杂任务之前用简单任务测试你的工作流程
- 在配置额外步骤时考虑你项目的具体需求

GitHub 集成将 Claude 从开发助手转变为自动化的团队成员，可以直接在你的 GitHub 工作流程中处理任务、审查代码并提供见解。
