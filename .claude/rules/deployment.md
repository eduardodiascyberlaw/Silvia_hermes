# Deploy e Operacoes

## Servidor

- **VDS Contabo:** 77.237.233.117
- **SSH:** `ssh root@77.237.233.117` (chave configurada)
- **Stack path:** `/opt/openclaw/` (nome historico)
- **Bridge path:** `/opt/zapi-bridge/`
- **Caddy:** `/etc/caddy/Caddyfile` — `api-silvia.advocaciadeguerrilha.com { reverse_proxy localhost:3003 }`

## Deploy do container hermes-testdrive

O container hermes-testdrive usa uma build local do Dockerfile. Para actualizar:

```bash
# No servidor
cd /opt/openclaw
docker compose build hermes-testdrive
docker compose up -d hermes-testdrive
```

O volume `/opt/data` persiste entre rebuilds (workspaces, memoria, KB index).

## Deploy da bridge

A bridge NAO e git. O codigo vive directamente em `/opt/zapi-bridge/index.js`.

```bash
# 1. SEMPRE fazer backup antes de editar
ssh root@77.237.233.117 "cp /opt/zapi-bridge/index.js /opt/zapi-bridge/index.js.bak.\$(date +%Y%m%d-%H%M%S)"

# 2. Editar o ficheiro (via ssh ou scp)
# 3. Rebuild e restart
ssh root@77.237.233.117 "cd /opt/openclaw && docker compose build zapi-bridge && docker compose up -d zapi-bridge"
```

## Deploy de custom-config (local → servidor)

O `custom-config/` local espelha a estrutura `~/.hermes/` do container. Para sincronizar:

```bash
# Sincronizar ficheiros de config
rsync -avz --exclude '.env' /Users/eduardodias/hermes-silvia/custom-config/ root@77.237.233.117:/opt/openclaw/openclaw-data/

# Depois restart do container para aplicar
ssh root@77.237.233.117 "cd /opt/openclaw && docker compose restart hermes-testdrive"
```

## Restart do shim (sem rebuild)

```bash
docker exec -d hermes-testdrive bash -c 'kill $(pgrep -f hermes-openai-shim); su hermes -c "nohup python3 /home/hermes/.hermes/bin/hermes-openai-shim.py > /home/hermes/.hermes/logs/shim.log 2>&1 &"'
```

## Reindexar knowledge base

```bash
docker exec hermes-testdrive su hermes -c "kb-search index"
```

## Verificar estado

```bash
# Estado dos containers
ssh root@77.237.233.117 "cd /opt/openclaw && docker compose ps"

# Logs da bridge (filtrados)
ssh root@77.237.233.117 "docker logs -f zapi-bridge 2>&1 | grep -E '\[router\]|\[fast\]|\[admin\]|\[thread\]'"

# Estado do router (debug endpoint)
ssh root@77.237.233.117 "curl -s http://localhost:3003/debug/state | python3 -m json.tool"

# Estado Z-API
curl -s -H 'Client-Token: Fb9968524cdef46c18a2dbf392a788addS' \
  'https://api.z-api.io/instances/3EEFD6809C56F16449AB42F628B35EC0/token/5BFEA5C8BF84590D0A6A16DE/status'
```

## Problemas conhecidos

### Webhook Z-API reseta silenciosamente
Acontece em reconexoes / manutencao. Fix rapido:

```bash
curl -X PUT -H 'Client-Token: Fb9968524cdef46c18a2dbf392a788addS' \
  -H 'Content-Type: application/json' \
  'https://api.z-api.io/instances/3EEFD6809C56F16449AB42F628B35EC0/token/5BFEA5C8BF84590D0A6A16DE/update-webhook-received' \
  -d '{"value":"https://api-silvia.advocaciadeguerrilha.com/webhooks/zapi"}'
```

### Processos zombie no container
O container hermes-testdrive acumula processos `<defunct>`. Limpar periodicamente:

```bash
docker exec hermes-testdrive bash -c 'kill -9 $(ps aux | grep defunct | grep -v grep | awk "{print \$2}") 2>/dev/null; echo "cleaned"'
```

### Bridge perde historico ao restart
Por desenho. Se precisar persistencia, integrar Redis/SQLite.
