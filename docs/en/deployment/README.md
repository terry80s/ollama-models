# AI 上线篇 (Deployment)

训练好的模型如何服务于用户？本篇介绍模型的部署与 API 封装。

## 📝 内容大纲

*   **推理框架**: 介绍 vLLM, TGI (Text Generation Inference), Ollama 等高并发推理引擎。
*   **API 封装**: 如何提供 OpenAI 兼容的 API 接口。

## 🚀 常见部署方案

### 1. 本地/开发环境
*   **Ollama**: 最简单的本地部署方案，自带 API 服务。
*   **LM Studio**: 图形化界面，适合个人使用。

### 2. 生产环境 (高并发)
*   **vLLM**: 目前最流行的开源推理框架，吞吐量极大，支持 PagedAttention。
*   **TGI (Hugging Face)**: Hugging Face 官方推理容器，优化极佳。
*   **TensorRT-LLM**: NVIDIA 推出的极致优化推理库。

## 🔌 API 示例 (Ollama)

Ollama 默认提供 REST API，调用方式如下：

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "llama3",
  "prompt": "Why is the sky blue?"
}'
```
