# Claude Code 安装设置

**是时候在本地设置 Claude Code 了！**

完整的安装说明可以在这里找到：https://code.claude.com/docs/en/quickstart

简而言之，你需要完成以下步骤：

## 安装 Claude Code

**MacOS (Homebrew):**
```bash
brew install --cask claude-code
```

**MacOS, Linux, WSL:**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows CMD:**
```bash
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

## 首次运行

安装完成后，在终端中运行 `claude`。第一次运行此命令时，系统会提示你进行身份验证。

## 云服务设置

如果你使用 AWS Bedrock 或 Google Cloud Vertex，还需要一些额外的设置：

- **AWS Bedrock 专用说明：** https://code.claude.com/docs/en/amazon-bedrock
- **Google Cloud Vertex 专用说明：** https://code.claude.com/docs/en/google-vertex-ai
