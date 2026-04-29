Reconfigurar o webhook Z-API que reseta silenciosamente em reconexoes.

1. Verificar estado actual da Z-API:
```bash
curl -s -H 'Client-Token: Fb9968524cdef46c18a2dbf392a788addS' \
  'https://api.z-api.io/instances/3EEFD6809C56F16449AB42F628B35EC0/token/5BFEA5C8BF84590D0A6A16DE/status'
```

2. Reconfigurar webhook:
```bash
curl -X PUT -H 'Client-Token: Fb9968524cdef46c18a2dbf392a788addS' \
  -H 'Content-Type: application/json' \
  'https://api.z-api.io/instances/3EEFD6809C56F16449AB42F628B35EC0/token/5BFEA5C8BF84590D0A6A16DE/update-webhook-received' \
  -d '{"value":"https://api-silvia.advocaciadeguerrilha.com/webhooks/zapi"}'
```

3. Testar enviando mensagem no grupo QG ou via DM e verificar logs:
```bash
ssh root@77.237.233.117 "docker logs --tail 20 zapi-bridge"
```
