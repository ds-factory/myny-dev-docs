---
sidebar_position: 5
---

# Admin — DS User

Rotas disponíveis para admins com ability `ds_user`.  
Todas exigem `Authorization: Bearer {{adminToken}}`.

---

## Impostos (Taxes)

### Listar impostos

```bash
curl -X GET '{{baseUrl}}/api/admin/ds_user/taxes' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Ver imposto

```bash
curl -X GET '{{baseUrl}}/api/admin/ds_user/taxes/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Criar imposto

```bash
curl -X POST '{{baseUrl}}/api/admin/ds_user/taxes' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "description": "IVA 23%",
    "value": 23,
    "exemption_reason": null
  }'
```

### Atualizar imposto

```bash
curl -X PATCH '{{baseUrl}}/api/admin/ds_user/taxes/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"value":6}'
```

### Eliminar imposto

```bash
curl -X DELETE '{{baseUrl}}/api/admin/ds_user/taxes/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

---

## Tiers (Planos)

### Listar tiers

```bash
curl -X GET '{{baseUrl}}/api/admin/ds_user/tiers' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Ver tier

```bash
curl -X GET '{{baseUrl}}/api/admin/ds_user/tiers/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Criar tier

```bash
curl -X POST '{{baseUrl}}/api/admin/ds_user/tiers' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "name": "Plano Básico",
    "price_monthly": 19.90,
    "price_annual": 199.00,
    "document_limit": 50,
    "trial_days": 14
  }'
```

### Atualizar tier

```bash
curl -X PATCH '{{baseUrl}}/api/admin/ds_user/tiers/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"price_monthly":24.90}'
```

### Eliminar tier

```bash
curl -X DELETE '{{baseUrl}}/api/admin/ds_user/tiers/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

---

## Providers

### Listar providers

```bash
curl -X GET '{{baseUrl}}/api/admin/ds_user/providers' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Ver provider

```bash
curl -X GET '{{baseUrl}}/api/admin/ds_user/providers/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Criar provider

```bash
curl -X POST '{{baseUrl}}/api/admin/ds_user/providers' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "name": "Nome da Empresa",
    "email": "empresa@example.com",
    "address": "Rua Exemplo, 1",
    "phone": "910000000",
    "nif": "999999999",
    "invoice_express_account_name": "minhaconta",
    "invoice_express_api_key": "API_KEY_INVOICE_EXPRESS",
    "eupago_api_key": "demo-ac4b-48f2-bd25-912",
    "eupago_base_url": "https://sandbox.eupago.pt"
  }'
```

### Atualizar provider

```bash
curl -X PATCH '{{baseUrl}}/api/admin/ds_user/providers/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "eupago_api_key": "nova-key",
    "eupago_base_url": "https://clientes.eupago.pt"
  }'
```

### Eliminar provider

```bash
curl -X DELETE '{{baseUrl}}/api/admin/ds_user/providers/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

---

## Subscrições

### Listar subscrições

```bash
curl -X GET '{{baseUrl}}/api/admin/ds_user/subscriptions' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Ver subscrição

```bash
curl -X GET '{{baseUrl}}/api/admin/ds_user/subscriptions/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Ativar subscrição

```bash
curl -X POST '{{baseUrl}}/api/admin/ds_user/subscriptions' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "provider_id": "UUID_DO_PROVIDER",
    "tier_id": "UUID_DO_TIER",
    "billing_period": "monthly"
  }'
```

### Atualizar subscrição

```bash
curl -X PATCH '{{baseUrl}}/api/admin/ds_user/subscriptions/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"status":"active"}'
```

### Cancelar subscrição

```bash
curl -X DELETE '{{baseUrl}}/api/admin/ds_user/subscriptions/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

---

## Pagamentos de Subscrição

### Listar pagamentos

```bash
curl -X GET '{{baseUrl}}/api/admin/ds_user/subscription-payments' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Ver pagamento

```bash
curl -X GET '{{baseUrl}}/api/admin/ds_user/subscription-payments/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

---

## Admins

### Listar admins

```bash
curl -X GET '{{baseUrl}}/api/admin/ds_user/admins' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Ver admin

```bash
curl -X GET '{{baseUrl}}/api/admin/ds_user/admins/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Criar admin

```bash
curl -X POST '{{baseUrl}}/api/admin/ds_user/admins' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "name": "Admin Name",
    "email": "admin@example.com",
    "password": "secret"
  }'
```

### Atualizar admin

```bash
curl -X PATCH '{{baseUrl}}/api/admin/ds_user/admins/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"name":"Novo Nome"}'
```

### Eliminar admin

```bash
curl -X DELETE '{{baseUrl}}/api/admin/ds_user/admins/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Reenviar link de password

```bash
curl -X POST '{{baseUrl}}/api/admin/ds_user/resend-password-link' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"email":"admin@example.com"}'
```

---

## Perfil DS User

```bash
curl -X PUT '{{baseUrl}}/api/admin/ds_user/profile' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "name": "Novo Nome",
    "email": "novo@example.com"
  }'
```
