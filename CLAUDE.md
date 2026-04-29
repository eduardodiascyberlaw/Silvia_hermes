# CLAUDE.md — Hermes SilvIA

## Identidade

**Hermes SilvIA** e o sistema de IA juridica da Advocacia de Guerrilha / SD-Legal. A SilvIA e uma tutora de Direito da Imigracao e Asilo que opera via WhatsApp (grupo QG + DMs) e Telegram.

**REGRA:** "SilvIA" = "Hermes SilvIA" SEMPRE. Nao existe "openclaw" como produto — e nome historico de directorio.

## Equipa

- **Eduardo Dias** — criador, administrador, unico developer

## Stack

- **Hermes:** framework de agentes IA open-source (Python 3.13, uv, Playwright)
- **Shim:** `hermes-openai-shim.py` — API OpenAI-compatible na porta 9120 (dentro do container)
- **Bridge:** `zapi-bridge` (Node.js, Express) — router WhatsApp na porta 3003
- **LLM:** Kimi K2.5 via OpenRouter (primary), Gemini 2.5 Flash via OpenRouter (multimodal)
- **RAG:** Pre-RAG forcado na bridge (KB chunks + LexCorpus jurisprudencia)
- **WhatsApp:** Z-API (webhook → bridge → shim → hermes)
- **Containers:** Docker Compose no VDS Contabo (77.237.233.117)
- **Custom config:** `custom-config/` — persona, skills, bins, config.yaml

Detalhes em `.claude/rules/architecture.md`.

## Regras absolutas

1. **SOUL.md e sagrado.** Alteracoes ao `custom-config/SOUL.md` requerem confirmacao explicita do Eduardo. E a personalidade e etica da SilvIA.

2. **Bridge NAO e git.** O codigo da bridge (`/opt/zapi-bridge/index.js`) vive directamente no servidor. Qualquer edicao e imediata e potencialmente irreversivel. SEMPRE fazer backup antes.

3. **DRY_RUN antes de LIVE.** Ao alterar logica de envio na bridge, testar com `DRY_RUN=true` primeiro.

4. **Nao activar `plugins.whatsapp.enabled`** em `openclaw.json` / `config.yaml`. A arquitectura usa `zapi-bridge` externo. Plugin built-in Baileys duplicaria o canal.

5. **Webhook Z-API reseta silenciosamente.** Se SilvIA parar de responder, verificar webhook primeiro (ja aconteceu 3x).

6. **Nao inventar jurisprudencia.** Qualquer alteracao a knowledge base, playbooks ou instrucoes da SilvIA deve preservar a regra de 3 gradacoes de incerteza (Tenho / Tenho por analogia / Nao tenho).

7. **API keys nunca em commits.** Keys em `.env` (local) ou env vars no `docker-compose.yml` do servidor. Nunca hardcoded no codigo.

8. **PT-PT em todo o conteudo da SilvIA** — persona, playbooks, knowledge base, respostas.

## Onde esta o que

- Arquitectura: `.claude/rules/architecture.md`
- Deploy e operacoes: `.claude/rules/deployment.md`
- Persona e regras SilvIA: `.claude/rules/persona.md`
- Bridge (zapi-bridge): `.claude/rules/bridge.md`
- Seguranca: `.claude/rules/security.md`
- Comandos operacionais: `.claude/commands/`
- Permissoes: `.claude/settings.json`

## Localizacoes

| O que | Local | Servidor |
|-------|-------|----------|
| Repo Hermes (fork) | `/Users/eduardodias/hermes-silvia/` | — |
| Custom config SilvIA | `custom-config/` | `/home/hermes/.hermes/` (volume) |
| Bridge code | — | `/opt/zapi-bridge/index.js` |
| Docker Compose | — | `/opt/openclaw/docker-compose.yml` |
| KB / Playbooks / Skills | `custom-config/workspaces/silva/` | `/home/hermes/.hermes/workspaces/silva/` |
| Minutas (bridge fallback) | — | `/opt/openclaw/openclaw-data/minuta-data/minutas/` |
| Minutas (hermes nativo) | — | `/home/hermes/.hermes/minuta-data/minutas/` |
| Hermes config | `custom-config/config.yaml` | `/home/hermes/.hermes/config.yaml` |
| Shim | — | `/home/hermes/.hermes/bin/hermes-openai-shim.py` |

## Servidor VDS Contabo

- **IP:** 77.237.233.117
- **SSH:** `ssh root@77.237.233.117` (chave configurada)
- **DNS:** `api-silvia.advocaciadeguerrilha.com` → Caddy → localhost:3003
- **Containers activos:** `hermes-testdrive` (9120/7681/9119), `zapi-bridge` (3003)
- **Container PARADO:** `openclaw` (substituido pelo hermes-testdrive)

## Variaveis de ambiente criticas

No `docker-compose.yml` do servidor:
- `OPENROUTER_API_KEY` — acesso a Kimi K2.5 e Gemini Flash
- `ZAPI_INSTANCE_ID`, `ZAPI_TOKEN`, `ZAPI_CLIENT_TOKEN` — credenciais Z-API
- `BOT_PHONE=351918507488` — numero WhatsApp da SilvIA
- `BOT_LID=204247908016249` — lid interno para mencoes
- `ALLOWED_GROUPS=120363422917132387@g.us` — QG
- `PRE_RAG_ENABLED=true` — RAG forcado na bridge
- `DRY_RUN=false` — LIVE (CUIDADO ao alterar)
