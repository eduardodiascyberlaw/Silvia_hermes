# Bridge (zapi-bridge) — Convencoes

## Localizacao

- **Codigo:** `/opt/zapi-bridge/index.js` no servidor (NÃO é git)
- **Dockerfile:** `/opt/zapi-bridge/Dockerfile`
- **Docker Compose:** `/opt/openclaw/docker-compose.yml` (servico `zapi-bridge`)
- **Backups:** `/opt/openclaw/.backups/` e `/opt/zapi-bridge/index.js.bak.*`

## REGRA: SEMPRE backup antes de editar

```bash
ssh root@77.237.233.117 "cp /opt/zapi-bridge/index.js /opt/zapi-bridge/index.js.bak.\$(date +%Y%m%d-%H%M%S)"
```

## Fluxo de uma mensagem

```
Z-API webhook POST /webhooks/zapi
  → isIncomingUserMessage() — filtra fromMe, dedup, tipo
  → isGroupJid() — detecta grupo vs DM
  → Se grupo: shouldRespondInGroup() — keyword/reply/mencao/thread
  → Se DM: sempre responde
  → routeMessage():
      ├─ fast_reply (saudacao/agradecimento) → OpenRouter Kimi K2.5 (1-2 frases)
      ├─ multimodal (audio/imagem) → OpenRouter Gemini 2.5 Flash
      └─ silvia_tutora (juridico) → askOpenClaw()
           ├─ kbSearch(query) — KB chunks em memoria (top 5, score>0.3)
           ├─ lexCorpusSearch(query) — se detectLegalQuery()
           ├─ Injeta contexto no system prompt
           └─ POST http://172.18.0.1:9120/v1/chat/completions
  → extractAndSendDocuments() — detecta paths, envia docx/pdf via Z-API
  → sendText() — envia resposta texto
```

## Funcoes principais

| Funcao | Papel |
|--------|-------|
| `isIncomingUserMessage()` | Filtro: permite `ReceivedCallback`, rejeita `fromMe`, dedup |
| `isGroupJid()` | Detecta `@g.us` e `-group` |
| `shouldRespondInGroup()` | Keyword + reply + mencao + thread TTL 10min |
| `routeMessage()` | Router: fast_reply / multimodal / silvia_tutora |
| `askOpenClaw()` | Pre-RAG + POST ao shim, retorna `{ reply, attachments }` |
| `kbSearch(query)` | Cosine similarity KB chunks em memoria, fallback keyword |
| `lexCorpusSearch(query)` | POST ao LexCorpus, keyword extraction automatica |
| `detectLegalQuery(query)` | ~30 keywords juridicas com word boundaries |
| `extractAndSendDocuments()` | Regex paths → base64 → Z-API send-document |
| `sendDocument()` | Envia ficheiro base64 via Z-API |
| `findMinutaInResponse()` | Fallback: interceptor de minutas no INDEX legado |

## Env vars da bridge

| Var | Valor actual | Notas |
|-----|-------------|-------|
| `DRY_RUN` | `false` | `true` para testes sem enviar msgs |
| `ALLOWED_GROUPS` | `120363422917132387@g.us` | Whitelist (QG) |
| `GROUP_TRIGGER_KEYWORDS` | `silvia,silv,@silvia` | Trigger em grupo |
| `BOT_PHONE` | `351918507488` | Numero da SilvIA |
| `BOT_LID` | `204247908016249` | Lid interno para mencoes |
| `RATE_LIMIT_PER_PARTICIPANT` | `3` | Msgs/min por participante |
| `RATE_LIMIT_GLOBAL` | `40` | Msgs/min global |
| `CIRCUIT_BREAKER_THRESHOLD` | `60` | Msgs/min circuit breaker |
| `PRE_RAG_ENABLED` | `true` | RAG forcado |
| `OPENCLAW_URL` | `http://172.18.0.1:9120` | Hermes shim |
| `KB_INDEX_PATH` | `/data/workspace-silva/.kb-index.json` | Indice KB |

## Volumes montados na bridge

```yaml
volumes:
  - ./openclaw-data/workspace-silva:/data/workspace-silva:ro   # KB index
  - ./openclaw-data/minuta-data:/data/minuta-data:ro           # Minutas fallback
```

## Bugs conhecidos e corrigidos (referencia)

- `ReceivedCallback` filter: permitir (nao rejeitar) — CORRIGIDO
- `-group` vs `@g.us`: normalizar groupId — CORRIGIDO
- `BOT_LID` para mencoes @lid: detectar via `messageMentions` — CORRIGIDO
- LexCorpus response path: `data.data.results` — CORRIGIDO
- Keyword extraction: preservar diacriticos (LexCorpus precisa) — CORRIGIDO
- `detectLegalQuery`: usar word boundaries (evitar falsos positivos) — CORRIGIDO

## Rebuild da bridge

```bash
cd /opt/openclaw && docker compose build zapi-bridge && docker compose up -d zapi-bridge
```
