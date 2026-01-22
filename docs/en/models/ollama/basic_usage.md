# Ollama 基础使用指南

本指南将详细介绍 Ollama 的安装、命令行使用以及如何自定义模型。

## 📥 安装 (Detailed Installation)

### macOS
1.  下载 [Ollama for mac](https://ollama.com/download/mac)。
2.  解压并运行 `Ollama.app`。
3.  根据引导完成安装命令行工具。

### Linux
使用官方的一键安装脚本：
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### Windows
1.  下载 [Ollama for Windows](https://ollama.com/download/windows)。
2.  运行安装程序 `OllamaSetup.exe`。

---

## ⌨️ 命令行速查 (CLI Cheatsheet)

### 1. 运行模型 (Run)
下载并运行模型。如果模型不存在，会自动下载。
```bash
ollama run llama3
```
*   `Ctrl + d`: 退出对话。

### 2. 下载模型 (Pull)
仅下载模型到本地，不启动对话。
```bash
ollama pull mistral
```

### 3. 查看模型列表 (List)
显示本地已安装的所有模型。
```bash
ollama list
```

### 4. 删除模型 (Remove)
释放磁盘空间。
```bash
ollama rm llama3
```

### 5. 查看运行状态 (Process Status)
查看当前正在显存中运行的模型。
```bash
ollama ps
```

### 6. 复制模型 (Copy)
创建一个模型的副本。
```bash
ollama cp llama3 my-llama3
```

---

## 🛠️ 定制模型 (Modelfile)

通过创建 `Modelfile`，你可以定制模型的 System Prompt (人设) 或参数。

### 步骤
1.  创建一个名为 `Modelfile` 的文件（无后缀）：
    ```dockerfile
    FROM llama3

    # 设置温度 (创造力)
    PARAMETER temperature 0.7

    # 设置系统提示词
    SYSTEM """
    你是一个专业的 Python 编程助手。
    你的回答必须简洁，并且只提供代码示例。
    """
    ```

2.  构建新模型：
    ```bash
    ollama create my-coder -f Modelfile
    ```

3.  运行新模型：
    ```bash
    ollama run my-coder
    ```

---

## 🔌 API 调用

Ollama 启动后会在本地 `11434` 端口提供服务。

**生成回复 (Generate):**
```bash
curl http://localhost:11434/api/generate -d '{
  "model": "llama3",
  "prompt": "如何用 Python 读取文件？",
  "stream": false
}'
```

**对话模式 (Chat):**
```bash
curl http://localhost:11434/api/chat -d '{
  "model": "llama3",
  "messages": [
    { "role": "user", "content": "你好，你是谁？" }
  ],
  "stream": false
}'
```
