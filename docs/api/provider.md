---
sidebar_position: 4
---

# Rotas Provider

Todas as rotas exigem `Authorization: Bearer {{providerToken}}`.

---

## Impostos (Taxes)

### Listar impostos

```bash
curl -X GET '{{baseUrl}}/api/provider/taxes' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

### Ver imposto

```bash
curl -X GET '{{baseUrl}}/api/provider/taxes/{id}' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

---

## Artigos (Articles)

### Listar artigos

```bash
curl -X GET '{{baseUrl}}/api/provider/articles' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

### Ver artigo

```bash
curl -X GET '{{baseUrl}}/api/provider/articles/{id}' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

### Criar artigo

```bash
curl -X POST '{{baseUrl}}/api/provider/articles' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "name": "Nome do Artigo",
    "description": "Descrição",
    "unit_price": 10.00
  }'
```

### Atualizar artigo

```bash
curl -X PATCH '{{baseUrl}}/api/provider/articles/{id}' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"name":"Novo Nome"}'
```

### Eliminar artigo

```bash
curl -X DELETE '{{baseUrl}}/api/provider/articles/{id}' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

---

## Clientes (Customers)

### Listar clientes

```bash
curl -X GET '{{baseUrl}}/api/provider/customers' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

### Ver cliente

```bash
curl -X GET '{{baseUrl}}/api/provider/customers/{id}' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

### Criar cliente

```bash
curl -X POST '{{baseUrl}}/api/provider/customers' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "name": "Nome do Cliente",
    "email": "cliente@example.com",
    "nif": "999999999"
  }'
```

### Atualizar cliente

```bash
curl -X PATCH '{{baseUrl}}/api/provider/customers/{id}' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"name":"Novo Nome"}'
```

### Eliminar cliente

```bash
curl -X DELETE '{{baseUrl}}/api/provider/customers/{id}' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

---

## Subscrição

### Ver a minha subscrição

```bash
curl -X GET '{{baseUrl}}/api/provider/subscription' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

### Histórico de utilização

```bash
curl -X GET '{{baseUrl}}/api/provider/subscription/usage-history' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

---

## EuPago Registration

### Ver registo EuPago

```bash
curl -X GET '{{baseUrl}}/api/provider/eupago-registration' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

### Criar / Atualizar registo EuPago

```bash
curl -X POST '{{baseUrl}}/api/provider/eupago-registration' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "name": "Nome da Empresa",
    "nif": "999999999"
  }'
```

---

## Encomendas (Orders)

### Obter ou criar encomenda pendente

```bash
curl -X GET '{{baseUrl}}/api/provider/orders/pending' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

### Listar encomendas

```bash
curl -X GET '{{baseUrl}}/api/provider/orders' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

### Ver encomenda

```bash
curl -X GET '{{baseUrl}}/api/provider/orders/{order}' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

### Adicionar artigo à encomenda

```bash
curl -X POST '{{baseUrl}}/api/provider/orders/add-article' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "article_id": "UUID_DO_ARTIGO",
    "quantity": 1
  }'
```

### Definir cliente da encomenda

```bash
curl -X POST '{{baseUrl}}/api/provider/orders/{order}/set-customer' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"customer_id":"UUID_DO_CLIENTE"}'
```

### Definir detalhes da encomenda

```bash
curl -X POST '{{baseUrl}}/api/provider/orders/{order}/set-details' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "observations": "Notas internas",
    "due_date": "31/12/2026"
  }'
```

### Confirmar encomenda (cria fatura + pagamento EuPago)

:::warning
Requer quota de subscrição disponível. Devolve `403` se o limite mensal de documentos foi atingido.
:::

```bash
curl -X POST '{{baseUrl}}/api/provider/orders/{order}/confirm' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"payment_method":"mb"}'
```

### Cancelar encomenda

```bash
curl -X POST '{{baseUrl}}/api/provider/orders/{order}/cancel' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

### Adicionar item à encomenda

```bash
curl -X POST '{{baseUrl}}/api/provider/orders/{order}/items' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "article_id": "UUID_DO_ARTIGO",
    "quantity": 2
  }'
```

### Adicionar item vazio

```bash
curl -X POST '{{baseUrl}}/api/provider/orders/{order}/items/empty' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```

### Atualizar item

```bash
curl -X PATCH '{{baseUrl}}/api/provider/orders/{order}/items/{item}' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"quantity":3}'
```

### Definir imposto no item

```bash
curl -X POST '{{baseUrl}}/api/provider/orders/{order}/items/{item}/set-tax' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"tax_id":"UUID_DO_IMPOSTO"}'
```

### Remover item

```bash
curl -X DELETE '{{baseUrl}}/api/provider/orders/{order}/items/{item}' \
  -H 'Authorization: Bearer {{providerToken}}' \
  -H 'Accept: application/json'
```
