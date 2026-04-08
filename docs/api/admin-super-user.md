---
sidebar_position: 6
---

# Admin — Super User

Rotas disponíveis apenas para admins com ability `super_user`.  
Têm acesso a todos os recursos de ds_user, mais Email Builder e Report Builder.  
Todas exigem `Authorization: Bearer {{adminToken}}`.

:::info
As rotas de Taxes, Tiers, Providers, Subscrições e Pagamentos seguem o mesmo padrão das [rotas DS User](./admin-ds-user) — substitua `/ds_user/` por `/super_user/` nos exemplos.
:::

---

## Admins

### Listar admins

```bash
curl -X GET '{{baseUrl}}/api/admin/super_user/admins' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Criar admin

```bash
curl -X POST '{{baseUrl}}/api/admin/super_user/admins' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "name": "Super Admin",
    "email": "superadmin@example.com",
    "password": "secret"
  }'
```

### Reenviar link de password

```bash
curl -X POST '{{baseUrl}}/api/admin/resend-password-link' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"email":"admin@example.com"}'
```

---

## Perfil Super User

```bash
curl -X PUT '{{baseUrl}}/api/admin/super_user/profile' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "name": "Novo Nome",
    "email": "novo@example.com"
  }'
```

---

## Email Builder — Templates

### Listar templates

```bash
curl -X GET '{{baseUrl}}/api/admin/super_user/email-templates' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Ver template

```bash
curl -X GET '{{baseUrl}}/api/admin/super_user/email-templates/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Criar template

```bash
curl -X POST '{{baseUrl}}/api/admin/super_user/email-templates' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "name": "Bem-vindo",
    "subject": "Bem-vindo ao MyNY",
    "body": "<p>Olá, bem-vindo!</p>"
  }'
```

### Atualizar template

```bash
curl -X PATCH '{{baseUrl}}/api/admin/super_user/email-templates/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"subject":"Novo Assunto"}'
```

### Eliminar template

```bash
curl -X DELETE '{{baseUrl}}/api/admin/super_user/email-templates/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

---

## Email Builder — Triggers

### Listar triggers

```bash
curl -X GET '{{baseUrl}}/api/admin/super_user/email-triggers' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Ver trigger

```bash
curl -X GET '{{baseUrl}}/api/admin/super_user/email-triggers/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Criar trigger

```bash
curl -X POST '{{baseUrl}}/api/admin/super_user/email-triggers' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "name": "Trigger de Boas-Vindas",
    "email_template_id": "UUID_DO_TEMPLATE",
    "event": "provider.registered"
  }'
```

### Atualizar trigger

```bash
curl -X PATCH '{{baseUrl}}/api/admin/super_user/email-triggers/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"name":"Novo Nome"}'
```

### Eliminar trigger

```bash
curl -X DELETE '{{baseUrl}}/api/admin/super_user/email-triggers/{id}' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Enviar trigger agora (teste)

```bash
curl -X POST '{{baseUrl}}/api/admin/super_user/email-triggers/{id}/send' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```

### Ver logs do trigger

```bash
curl -X GET '{{baseUrl}}/api/admin/super_user/email-triggers/{id}/logs' \
  -H 'Authorization: Bearer {{adminToken}}' \
  -H 'Accept: application/json'
```
