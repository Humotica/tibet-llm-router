# TIBET LLM Router

> Smart LLM routing with TIBET provenance tracking

[![PyPI](https://img.shields.io/pypi/v/tibet-llm-router.svg)](https://pypi.org/project/tibet-llm-router/)
[![Docker](https://img.shields.io/docker/pulls/jtmeent/tibet-llm-router)](https://hub.docker.com/r/jtmeent/tibet-llm-router)

**Note:** This image replaces `jtmeent/tibet-router`. The name `tibet-router` is reserved for TIBET token routing.

## What is TIBET LLM Router?

TIBET LLM Router automatically routes your LLM queries to the optimal model based on complexity, required capabilities, and available resources. It integrates with TIBET for full provenance tracking.

## Quick Start

```bash
# Start the router API
docker run -p 8000:8000 \
  -e OLLAMA_URL=http://host.docker.internal:11434 \
  jtmeent/tibet-llm-router

# Test it
curl http://localhost:8000/generate \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Hello!"}'
```

## Python Usage

```python
from llm_router import LLMRouter

llm = LLMRouter()
response = llm.generate("Complex coding question")
# Automatically routes to the best model!
```

## Features

- **Auto-Routing**: Routes queries to optimal model by complexity
- **TIBET Integration**: Full provenance tracking (who, what, when, why)
- **Multi-Model**: Ollama, OpenAI, Anthropic support
- **Smart Selection**: Code → large model, chat → fast model

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `OLLAMA_URL` | http://localhost:11434 | Ollama server URL |
| `DEFAULT_MODEL` | qwen2.5:7b | Fallback model |
| `AUTO_ROUTE` | true | Enable auto-routing |
| `PORT` | 8000 | API port |

## API Endpoints

- `POST /generate` - Generate with auto-routing
- `POST /chat` - Chat completion
- `GET /models` - List available models
- `GET /route?query=X` - Preview which model would be selected
- `GET /health` - Health check
- `GET /docs` - Swagger UI

## Routing Logic

```
Query Analysis → Complexity Score → Model Selection
     ↓                 ↓                  ↓
  "hi"              Low (0.2)         qwen2.5:3b
  "code review"     High (0.8)        qwen2.5:32b
  "explain X"       Medium (0.5)      qwen2.5:7b
```

## With TIBET Provenance

```python
from tibet_core import Provider
from llm_router import LLMRouter

tibet = Provider(actor="my_app")
llm = LLMRouter(tibet=tibet)

response = llm.generate("Query")
# Every request is tracked with full provenance!
```

## Links

- [PyPI](https://pypi.org/project/tibet-llm-router/)
- [TIBET Core](https://pypi.org/project/tibet-core/)
- [Humotica](https://humotica.com)

## Credits

- **Router Logic**: Root AI & Jasper
- **TIBET Integration**: Humotica AI Lab
- **Ollama**: Ollama team

---

**One Love, One fAmIly**

Built by Humotica AI Lab
