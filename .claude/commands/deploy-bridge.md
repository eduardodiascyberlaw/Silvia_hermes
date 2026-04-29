Deploy de alteracoes na bridge (zapi-bridge).

AVISO: A bridge NAO e git. Edicoes sao directas no servidor e potencialmente irreversiveis.

1. Fazer backup do codigo actual:
```bash
ssh root@77.237.233.117 "cp /opt/zapi-bridge/index.js /opt/zapi-bridge/index.js.bak.\$(date +%Y%m%d-%H%M%S)"
```

2. Se a edicao for local, enviar ficheiro:
```bash
scp /path/to/index.js root@77.237.233.117:/opt/zapi-bridge/index.js
```

3. Rebuild e restart da bridge:
```bash
ssh root@77.237.233.117 "cd /opt/openclaw && docker compose build zapi-bridge && docker compose up -d zapi-bridge"
```

4. Verificar logs:
```bash
ssh root@77.237.233.117 "docker logs --tail 30 zapi-bridge"
```

5. Testar com mensagem no QG ou DM e confirmar resposta.

Se algo correr mal, restaurar backup:
```bash
ssh root@77.237.233.117 "cp /opt/zapi-bridge/index.js.bak.YYYYMMDD-HHMMSS /opt/zapi-bridge/index.js && cd /opt/openclaw && docker compose build zapi-bridge && docker compose up -d zapi-bridge"
```
