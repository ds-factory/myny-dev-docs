---
sidebar_position: 2
---

# Autenticação

Rotas públicas de autenticação, registo e recuperação de password.

---

## Login Admin

```bash
curl -X POST '{{baseUrl}}/api/admin/login' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"email":"admin@example.com","password":"secret"}'
```

## Login Provider

```bash
curl -X POST '{{baseUrl}}/api/provider/login' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"email":"provider@example.com","password":"secret"}'
```

## Registar Provider

```bash
curl -X POST '{{baseUrl}}/api/register' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "name": "Nome do Provider",
    "email": "provider@example.com",
    "password": "secret",
    "password_confirmation": "secret"
  }'
```

## Logout

```bash
curl -X POST '{{baseUrl}}/api/logout' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

## Reenviar E-mail de Verificação

```bash
curl -X POST '{{baseUrl}}/api/email/resend' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

## Esqueci a Password — Provider

```bash
curl -X POST '{{baseUrl}}/api/password/forgot' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"email":"provider@example.com"}'
```

## Redefinir Password — Provider

```bash
curl -X POST '{{baseUrl}}/api/password/reset' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "email": "provider@example.com",
    "token": "TOKEN_DO_EMAIL",
    "password": "nova_senha",
    "password_confirmation": "nova_senha"
  }'
```

## Esqueci a Password — Admin

```bash
curl -X POST '{{baseUrl}}/api/admin/password/forgot' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"email":"admin@example.com"}'
```

## Redefinir Password — Admin

```bash
curl -X POST '{{baseUrl}}/api/admin/password/reset' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "email": "admin@example.com",
    "token": "TOKEN_DO_EMAIL",
    "password": "nova_senha",
    "password_confirmation": "nova_senha"
  }'
```
