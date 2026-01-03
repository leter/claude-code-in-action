# Hooks 注意事项

你可能注意到运行 `npm run dev` 命令后，`.claude` 目录中有两个 `settings.json` 文件。让我解释一下这是怎么回事。

Claude Code 文档列出了一些关于 hooks 安全性的建议：

其中一个建议是对脚本使用绝对路径（而不是相对路径）。这有助于缓解[路径拦截](https://attack.mitre.org/techniques/T1574/007/)和[二进制植入](https://owasp.org/www-community/attacks/Binary_planting)攻击。

## 路径问题

这个建议也使得共享 `settings.json` 文件变得更加困难。原因很简单：在**你的**机器上任何 hook 脚本的绝对路径可能与**我的**机器上的绝对路径不同，仅仅是因为我们可能会将项目放在不同的目录中。

## 解决方案

为了解决这个问题，我们的项目有一个 `settings.example.json` 文件。在其中，脚本引用包含一个 `$PWD` 占位符。

当我们运行 `npm run setup` 时，会安装一些依赖项，但它也会运行放在 scripts 目录中的 `init-claude.js` 脚本。这个脚本会：

1. 用你机器上项目的绝对路径替换那些 `$PWD` 占位符
2. 复制 `settings.example.json` 文件
3. 将其重命名为 `settings.local.json`

这个脚本允许我们共享 settings.json 文件，但仍然使用推荐的绝对路径！
