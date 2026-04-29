# Seguranca — Hermes SilvIA

## API Keys

| Key | Onde vive | Estado |
|-----|----------|--------|
| OpenRouter | `docker-compose.yml` env var `OPENROUTER_API_KEY` | ACTIVA |
| Gemini | `docker-compose.yml` env var `GEMINI_API_KEY` | SUSPENSA (nao usar) |
| Z-API (3 keys) | `docker-compose.yml` hardcoded | ACTIVA |
| LexCorpus | `docker-compose.yml` env var `LEXCORPUS_API_KEY` | ACTIVA |

**Nunca commitar API keys.** O `docker-compose.yml` do servidor NAO e versionado (nao e git).

## Z-API credentials

Hardcoded no `docker-compose.yml` (risco se ficheiro for versionado):
- `ZAPI_INSTANCE_ID`, `ZAPI_TOKEN`, `ZAPI_CLIENT_TOKEN`
- Considerar migrar para `.env` no futuro

## Webhook Z-API

- URL: `https://api-silvia.advocaciadeguerrilha.com/webhooks/zapi`
- **Reseta silenciosamente** em reconexoes — verificar se SilvIA parar de responder
- Client-Token: `Fb9968524cdef46c18a2dbf392a788addS`

## Rate limiting

- 3 msgs/min por participante
- 40 msgs/min global
- Circuit breaker: 60 msgs/min → para de responder temporariamente
- Dedup por messageId (TTL 5min)
- Anti-loop via `fromMe !== false`

## RGPD

A SilvIA tem instrucoes no SOUL.md para:
1. Alertar sobre dados pessoais sensiveis
2. Pedir que apague a mensagem
3. Nao reproduzir dados pessoais na resposta

## Container security

- Container `hermes-testdrive` corre como user `hermes` (UID 10000)
- Volumes montados como `:ro` quando possivel
- Portas 9120/7681/9119 NAO expostas publicamente (so via Caddy para 3003)

## Backups

- Bridge: `/opt/openclaw/.backups/` + `/opt/zapi-bridge/index.js.bak.*`
- Docker compose: `/opt/openclaw/docker-compose.yml.bak.*`
- Persona: `SOUL.md.bak.*`, `USER.md.bak.*`, `IDENTITY.md.bak.*`
- KB index: reconstruivel via `kb-search index`
