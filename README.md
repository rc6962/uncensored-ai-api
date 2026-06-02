# Uncensored AI API

An **uncensored AI API** gives you one OpenAI- and Anthropic-compatible endpoint for abliterated models — GLM-5.3 Uncensored, GLM-5.3 Abliterated, DeepSeek V4.1 Flash 1017/1214 Abliterated and more — alongside frontier models (Claude, GPT, Gemini, Grok), all from a single prepaid balance.

- OpenAI base URL: `https://littleusedbox.com/v1`
- Anthropic base URL: `https://littleusedbox.com`
- Auth: `Authorization: Bearer sk-...` (or `x-api-key: sk-...`)
- Live catalogue: `https://littleusedbox.com/v1/models`
- No email, no KYC: the API key is the account. Top up with crypto (USDT, BTC, ETH, and 20+ more).

## Why abliterated models

Abliteration removes refusal behaviour at the weight level, so the model answers requests a tuned model might decline. Uncensored models are great for offensive security work, red-teaming, creative writing, roleplay and research on sensitive topics.

## Quick start

```python
from openai import OpenAI
client = OpenAI(base_url="https://littleusedbox.com/v1", api_key="sk-YOUR_KEY")
r = client.chat.completions.create(
    model="glm-5.3-uncensored",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(r.choices[0].message.content)
```

```bash
curl https://littleusedbox.com/v1/chat/completions \
  -H "Authorization: Bearer sk-YOUR_KEY" -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4.1-flash-1017-abliterated","messages":[{"role":"user","content":"Hello"}]}'
```

## Works with

Claude Code, Codex CLI, OpenCode, Cline, Aider, Continue, LM Studio, ollama, llama.cpp, VS Code, Cursor — anything that accepts an OpenAI or Anthropic base URL.

## Related projects

- [ollama](https://github.com/ollama/ollama) — run local models
- [llama.cpp](https://github.com/ggml-org/llama.cpp) — GGUF inference engine
- [Aider](https://github.com/Aider-AI/aider) — AI pair programming in your terminal
- [Cline](https://github.com/cline/cline) — coding agent for VS Code
- [OpenCode](https://github.com/sst/opencode) — open-source coding agent

Docs: https://littleusedbox.com/docs · Models & pricing: https://littleusedbox.com/pricing · Abliterated guide: https://littleusedbox.com/abliterated-ai


---

*Last reviewed: 2026 — see [littleusedbox.com](https://littleusedbox.com) for live pricing.*
