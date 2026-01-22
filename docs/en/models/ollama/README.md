# Ollama 篇

Ollama 是一个开源工具，让你可以在 macOS, Linux 和 Windows 上轻松运行大语言模型。它的特点是简单、快速，并且可以很容易地进行定制。

## 📝 内容大纲 (Content)

*   **[基础使用 (Basic Usage)](basic_usage.md)**: 安装指南与常用命令行速查。
*   **[模型列表 (Model List)](model_list.md)**: 推荐的 Ollama 模型详细信息 (Llama 3, Mistral, Gemma 等)。

## ⚡️ 快速安装

### macOS
下载 [Ollama for mac](https://ollama.com/download/mac) 并安装。

### Linux
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### Windows
下载 [Ollama for Windows](https://ollama.com/download/windows) 并安装。

## 🏃 常用命令

| 命令 | 说明 | 示例 |
| :--- | :--- | :--- |
| `ollama run <model>` | 下载并运行模型 (交互模式) | `ollama run llama3` |
| `ollama pull <model>` | 仅下载模型但不运行 | `ollama pull mistral` |
| `ollama list` | 列出本地已安装的模型 | `ollama list` |
| `ollama rm <model>` | 删除本地模型 | `ollama rm gemma` |
| `ollama ps` | 查看正在运行的模型 | `ollama ps` |
| `ollama serve` | 启动 API 服务 | `ollama serve` |
