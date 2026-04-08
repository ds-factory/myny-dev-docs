---
sidebar_position: 3
---

# Rotas Públicas

Rotas sem autenticação — acessíveis por qualquer cliente.

---

## Status da API

```bash
curl -X GET '{{baseUrl}}/api' \
  -H 'Accept: application/json'
```

## Server Time

```bash
curl -X GET '{{baseUrl}}/api/server-time' \
  -H 'Accept: application/json'
```

## Listar Tiers (Planos)

```bash
curl -X GET '{{baseUrl}}/api/tiers' \
  -H 'Accept: application/json'
```

## Ver Tier

```bash
curl -X GET '{{baseUrl}}/api/tiers/{id}' \
  -H 'Accept: application/json'
```
