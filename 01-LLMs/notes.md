# Python + AI: Large Language Models (LLMs)

[YouTube Video](https://www.youtube.com/watch?v=hKTMTcvXxbM&list=PLmsFUfdnGr3yoVDWpYT4x_xNMuiFeL2_C&index=6)

[GitHub Repository Course Source](https://github.com/pamelafox/python-openai-demos)

[Slides](https://onedrive.live.com/personal/b79cd1db3ada14c5/_layouts/15/Doc.aspx?sourcedoc=%7B5029671c-6577-41a7-ae05-6bc8b70a22a9%7D&action=default&redeem=aHR0cHM6Ly8xZHJ2Lm1zL3AvYy9iNzljZDFkYjNhZGExNGM1L0VSeG5LVkIzWmFkQnJnVnJ5TGNLSXFrQjByOXNQZDdlbllHMmo3dFNqT2p4MHc_ZT1hRmthdEY&slrid=18f2b3a1-900d-d000-7581-d4b7087311ed&originalPath=aHR0cHM6Ly8xZHJ2Lm1zL3AvYy9iNzljZDFkYjNhZGExNGM1L0VSeG5LVkIzWmFkQnJnVnJ5TGNLSXFrQjByOXNQZDdlbllHMmo3dFNqT2p4MHc_cnRpbWU9N3FUYURGTEkzVWc&CID=b494c359-6c6c-450b-8b0e-65f684f87316&_SRM=0%3AG%3A60&file=PythonAI-LLMs-ForSharing.pptx)

## What are LLMs?

LLMs, or Large Language Models, are advanced AI systems designed to understand and generate human-like text.

An LLM is a machine learning model that has been trained on a large corpus of text data that achieves **general-purpose language understanding and generation**.

<!-- Generate a mermaid diagram with an example of how a LLM works -->
```mermaid
flowchart TD
    A[Input Text] --> B[Tokenization]
    B --> C[Embedding]
    C --> D[Transformer Layers]
    D --> E[Output Generation]
    E --> F[Generated Text]
```

These models are capable of performing a wide range of natural language processing tasks.

They utilize deep learning techniques, particularly transformer architectures, to process and generate language. LLMs are capable of understanding context, generating coherent responses, and even engaging in complex conversations.

They are trained on massive datasets that include books, articles, websites, and other text sources, allowing them to learn grammar, facts, and some reasoning abilities.

They are trained on vast datasets and can perform a variety of tasks such as translation, summarization, question answering, and more.


Examples:

| LLM Name         | Company          | Usage Last Year | Score | Web URL                          |
|------------------|------------------|-----------------|-------|----------------------------------|
| GPT-4            | OpenAI           | High            | 9.5   | [OpenAI](https://openai.com/gpt-4) |
| Llama 3          | Meta             | Medium          | 8.0   | [Meta](https://ai.meta.com/llama) |
| Claude 3         | Anthropic        | High            | 9.0   | [Anthropic](https://www.anthropic.com/claude) |
| Gemma 3          | Google DeepMind   | Medium          | 8.5   | [Google](https://deepmind.com/gemma) |
| Mistral 7B       | Mistral AI       | Medium          | 8.2   | [Mistral](https://mistral.ai/models/mistral-7b) |
| PaLM 2           | Google           | High            | 9.0   | [Google](https://ai.google/palm) |
| Gemini 1.5       | Google DeepMind   | High            | 9.3   | [Google](https://deepmind.com/gemini) |


