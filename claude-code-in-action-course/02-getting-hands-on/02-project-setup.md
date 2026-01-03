# 项目设置

如果你有一个项目可以使用，那么使用 Claude Code 会更有趣。

我准备了一个小项目供你与 Claude Code 一起探索。它是之前视频中展示的 UI 生成应用程序。**注意：** 你不必运行这个项目。如果你愿意，可以在课程的其余部分使用你自己的代码库！

## 设置步骤

这个项目需要少量设置：

1. **确保本地已安装 Node.js。** [安装说明链接](https://nodejs.org/en/download)

2. **下载附加的 `uigen.zip` 文件并解压**

3. **在项目目录中运行 `npm run setup`** 来安装依赖项并设置本地 SQLite 数据库

4. **可选：** 这个项目使用 Claude 通过 Anthropic API 来生成 UI 组件。如果你想完整测试应用程序，你需要提供一个 API 密钥来访问 Anthropic API。*这是可选的。如果没有提供 API 密钥，应用程序仍然会生成一些静态的假代码。*

   获取 API 密钥的步骤：
   - 在 https://console.anthropic.com/ 获取 Anthropic API 密钥
   - 将你的 API 密钥放在 `.env` 文件中

5. **运行 `npm run dev` 启动项目**

## 下载

- [uigen.zip](https://cc.sj-cdn.net/instructor/4hdejjwplbrm-anthropic/assets/1762976642/uigen.zip)
