# 自定义命令

Claude Code 带有内置命令，你可以通过输入斜杠来访问它们，但你也可以创建自己的自定义命令来自动化你经常运行的重复性任务。

## 创建自定义命令

要创建自定义命令，你需要在项目中设置特定的文件夹结构：

1. 在项目目录中找到 `.claude` 文件夹
2. 在其中创建一个名为 `commands` 的新目录
3. 创建一个带有你想要的命令名称的 markdown 文件（如 `audit.md`）

文件名成为你的命令名称——所以 `audit.md` 创建 `/audit` 命令。

## 示例：审计命令

这是一个审计项目依赖项漏洞的自定义命令的实际示例：

这个审计命令做三件事：

1. 运行 `npm audit` 来查找有漏洞的已安装包
2. 运行 `npm audit fix` 来应用更新
3. 运行测试以验证更新没有破坏任何东西

创建命令文件后，你必须重启 Claude Code 才能让它识别新命令。

## 带参数的命令

自定义命令可以使用 `$ARGUMENTS` 占位符接受参数。这使它们更加灵活和可重用。

例如，一个 `write_tests.md` 命令可能包含：

```markdown
Write comprehensive tests for: $ARGUMENTS

Testing conventions:
* Use Vitests with React Testing Library
* Place test files in a __tests__ directory in the same folder as the source file
* Name test files as [filename].test.ts(x)
* Use @/ prefix for imports

Coverage:
* Test happy paths
* Test edge cases
* Test error states
```

然后你可以使用文件路径运行这个命令：

```
/write_tests the use-auth.ts file in the hooks directory
```

参数不必是文件路径——它们可以是你想传递的任何字符串，为 Claude 提供任务的上下文和方向。

## 主要优势

| 优势 | 说明 |
|------|------|
| **自动化** | 将重复性工作流程转变为单个命令 |
| **一致性** | 确保每次都遵循相同的步骤 |
| **上下文** | 为 Claude 提供项目特定的指令和约定 |
| **灵活性** | 使用参数使命令能够处理不同的输入 |

自定义命令对于项目特定的工作流程特别有用，如运行测试套件、部署代码或按照你团队的约定生成样板代码。
