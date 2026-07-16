# SOURCE_MAP — Grok Codex ← Hermes

Independent Codex leaf plugin. Not Hermes.

| Hermes source | This plugin | What was taken |
| --- | --- | --- |
| `hermes_cli/providers.py` xai overlay | `grok_codex/api.py` | base URL `https://api.x.ai/v1` |
| xAI provider docs / issues | `grok_codex/api.py` | strip `reasoningEffort` (HTTP 400 on some models) |
| prompt cache behavior | `grok_codex/api.py` | `x-grok-conv-id` header |
| `agent/codex_responses_adapter.py` | `grok_codex/chat.py` | optional `/v1/responses` path (simplified) |
| — | omitted | SuperGrok OAuth, agent loop, TTS/video plugins, gateway |

## Not ported

- SuperGrok / Premium+ browser OAuth
- Full encrypted-reasoning replay matrix
- Hermes cron / messaging gateway
