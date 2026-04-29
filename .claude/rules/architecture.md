# Arquitectura — Hermes SilvIA

## Visao geral

```
WhatsApp (grupo QG / DMs)
  └─ Z-API webhook (cloud) → POST /webhooks/zapi
       └─ zapi-bridge (Node.js, porta 3003, container)
            ├─ fast_reply → Kimi K2.5 via OpenRouter (saudacoes, agradecimentos, 1-2s)
            ├─ multimodal → Gemini 2.5 Flash via OpenRouter (audio transcricao, imagem OCR)
            └─ silvia_tutora → hermes-openai-shim (porta 9120, container hermes-testdrive)
                 └─ hermes chat -q --skills lex-search,minuta-link
                      └─ modelo: moonshotai/kimi-k2.5 via OpenRouter
                      └─ tools: lex-search (270k acordaos), minuta-link (watermark+delivery)

Pre-RAG (forcado na bridge):
  ├─ KB chunks (keyword search, 4511 chunks em memoria, reload 5min)
  └─ LexCorpus jurisprudencia (POST 37.60.249.36:3010/api/search/directed, keyword extraction)
  → Injectados no system prompt ANTES de chamar o modelo

Telegram @Hermesstestebot
  └─ hermes gateway run → mesma SilvIA, mesmo Hermes
```

## Containers (docker-compose em `/opt/openclaw/docker-compose.yml`)

| Container | Imagem | Portas | Papel |
|-----------|--------|--------|-------|
| `hermes-testdrive` | build local | 9120 (shim), 7681 (ttyd), 9119 (dashboard) | Runtime SilvIA |
| `zapi-bridge` | build `/opt/zapi-bridge` | 3003 | Router WhatsApp ↔ Hermes |
| `openclaw` | ghcr.io/openclaw | — | **PARADO** (substituido) |
| `evolution-api` | atendai/evolution-api:v1.8.7 | 8080 | WhatsApp API alt (nao usado activamente) |

## Componentes chave

### hermes-openai-shim.py (porta 9120)

- Path: `/home/hermes/.hermes/bin/hermes-openai-shim.py`
- Expoe API OpenAI-compatible (`/v1/chat/completions`)
- Chama `hermes chat -q --skills lex-search,minuta-link` internamente
- Max turns: 5
- Attachment pipeline: detecta file paths no output hermes, le ficheiros, envia base64 no campo `attachments`

### zapi-bridge (porta 3003)

- Path no servidor: `/opt/zapi-bridge/index.js` (NÃO é git)
- Webhook receiver para Z-API
- Router: fast_reply / multimodal / silvia_tutora
- Pre-RAG: injeta KB chunks + jurisprudencia no system prompt
- Document delivery: detecta paths de ficheiros na resposta → base64 → Z-API `send-document/{ext}`
- Rate limit: 3/min por participante, 40/min global, circuit breaker 60/min
- Thread continuity: 10 min TTL por participante
- Anti-loop: `fromMe`, dedup messageId (5min TTL)

### Workspace SilvIA

- Path: `/home/hermes/.hermes/workspaces/silva/`
- `SOUL.md` — personalidade e etica (SAGRADO)
- `IDENTITY.md` — dados de identidade
- `TOOLS.md`, `RULES.md`, `AGENTS.md` — configuracao
- `knowledge/` — legislacao (CPTA, Lei 23/2007, Lei 37/81, etc.)
- `playbooks/sd-legal/` — 8+ playbooks de estrategia juridica
- `memory-silva/` — memoria persistente do agente
- Skills: `lex-search` (jurisprudencia), `minuta-link` (entrega minutas watermarked)

### Dois sistemas de minutas (ATENCAO)

1. **Hermes nativo** (usado pelo minuta-link tool): `/home/hermes/.hermes/minuta-data/minutas/` — INDEX.json com campo `ficheiro`
2. **Bridge INDEX legado** (fallback via `findMinutaInResponse`): `/opt/openclaw/openclaw-data/minuta-data/minutas/` — INDEX.json com campo `file`

## Custom config local (`custom-config/`)

Directorio local que espelha a estrutura `~/.hermes/` do container:
- `config.yaml` — configuracao do Hermes (provider, model, toolsets)
- `SOUL.md`, `IDENTITY.md` — persona SilvIA
- `bin/` — scripts Python (minuta-link, minuta-archive, md2docx-minutas)
- `skills/domain/` — lex-search, minuta-link (skill wrappers)
- `skills/law/` — skills juridicas especializadas
- `workspaces/` — workspace silva (playbooks, knowledge)

## Dependencias externas

| Servico | URL/Endpoint | Notas |
|---------|-------------|-------|
| OpenRouter | `https://openrouter.ai/api/v1` | LLM (Kimi K2.5 + Gemini Flash) |
| Z-API | `https://api.z-api.io` | WhatsApp gateway |
| LexCorpus | `37.60.249.36:3010/api/search/directed` | 270k acordaos portugueses |
| Caddy | localhost → 77.237.233.117 | Reverse proxy + TLS |
