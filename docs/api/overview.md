---
sidebar_position: 1
---

# Visão Geral da API

A **MyNY API** é uma API REST construída com Laravel 11. Todos os endpoints retornam JSON e exigem os headers `Accept: application/json` e `Content-Type: application/json`.

## Variáveis do Postman

Crie uma **Collection** no Postman e adicione as seguintes variáveis de coleção:

| Variável | Exemplo (local) | Descrição |
|---|---|---|
| `{{baseUrl}}` | `http://localhost:8000` | URL base da API |
| `{{adminToken}}` | *(gerado no login)* | Token Sanctum — admin (`super_user` ou `ds_user`) |
| `{{providerToken}}` | *(gerado no login)* | Token Sanctum — provider |

## Como obter um token

### Login Admin

```bash
curl -X POST '{{baseUrl}}/api/admin/login' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"email":"admin@example.com","password":"secret"}'
```

### Login Provider

```bash
curl -X POST '{{baseUrl}}/api/provider/login' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"email":"provider@example.com","password":"secret"}'
```

A resposta contém o campo `token` — copie-o para a variável `{{adminToken}}` ou `{{providerToken}}` da coleção.

## Grupos de Rotas

| Grupo | Prefixo | Autenticação |
|---|---|---|
| [Autenticação](./auth) | `/api/...` | Pública |
| [Pública](./public) | `/api/...` | Pública |
| [Provider](./provider) | `/api/provider/...` | `Bearer {{providerToken}}` |
| [Admin DS User](./admin-ds-user) | `/api/admin/ds_user/...` | `Bearer {{adminToken}}` + ability `ds_user` |
| [Admin Super User](./admin-super-user) | `/api/admin/super_user/...` | `Bearer {{adminToken}}` + ability `super_user` |
