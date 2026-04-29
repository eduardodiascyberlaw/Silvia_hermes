Verificar estado de saude do sistema SilvIA completo.

1. Estado dos containers:
```bash
ssh root@77.237.233.117 "cd /opt/openclaw && docker compose ps"
```

2. Logs recentes da bridge (ultimas 50 linhas, filtradas):
```bash
ssh root@77.237.233.117 "docker logs --tail 50 zapi-bridge 2>&1 | grep -E '\[router\]|\[fast\]|\[admin\]|\[thread\]|\[error\]|\[pre-rag\]'"
```

3. Estado do router (debug endpoint):
```bash
ssh root@77.237.233.117 "curl -s http://localhost:3003/debug/state | python3 -m json.tool"
```

4. Estado Z-API (conexao WhatsApp):
```bash
curl -s -H 'Client-Token: Fb9968524cdef46c18a2dbf392a788addS' \
  'https://api.z-api.io/instances/3EEFD6809C56F16449AB42F628B35EC0/token/5BFEA5C8BF84590D0A6A16DE/status'
```

5. Verificar shim (hermes-openai-shim):
```bash
ssh root@77.237.233.117 "docker exec hermes-testdrive pgrep -f hermes-openai-shim && echo 'SHIM OK' || echo 'SHIM DOWN'"
```

6. Verificar KB index:
```bash
ssh root@77.237.233.117 "docker exec hermes-testdrive su hermes -c 'ls -la /home/hermes/.hermes/workspaces/silva/.kb-index.json'"
```

Se algum componente estiver down, seguir procedimentos em `.claude/rules/deployment.md`.
