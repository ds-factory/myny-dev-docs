# 📦 Order Lifecycle & Billing Flow

## 🧠 Overview

This document describes the order lifecycle and billing flow used in the system.

There are two billing flows:

- **standard** → invoice → payment → receipt  
- **paid** → already paid → invoice/receipt  

---

## 🔷 Main Flow

```mermaid
flowchart TD

A[Order Created] --> B[PENDING]

B --> C{billing_flow == paid?}

C -- YES --> D[PAID]
C -- NO --> E[SENT_TO_CUSTOMER]

E --> F[AWAITING_PAYMENT]
F --> G[PAID]

D --> H[ISSUE INVOICE / RECEIPT]
G --> H

H --> I[FINISHED]
```

---

## 🔷 Order Status

| Status               | Description |
|--------------------|------------|
| pending            | Order created, waiting processing |
| sent_to_customer   | Order sent to customer |
| awaiting_payment   | Waiting for customer payment |
| paid               | Payment confirmed |
| finished           | Order completed |
| canceled           | Order canceled |
| blocked            | Order blocked |

---

## 🔷 Billing Flow

### 1. Standard
```
invoice → send → await payment → paid → receipt
```

### 2. Paid
```
already paid → invoice/receipt → finished
```

---

## 🔷 Important Rules

- If `billing_flow = paid`, order goes directly to **PAID**
- `sent_to_customer` and `awaiting_payment` only exist in **standard flow**
- Invoice and receipt are **actions**, not order statuses
- Order is only **finished after receipt is issued**

---

## 🔷 Events (Recommended)

- order.created  
- order.sent_to_customer  
- invoice.generated  
- payment.received  
- order.paid  
- receipt.issued  
- order.finished  

---

## 🔷 Notes

- Keep **order status** separate from **payment status**
- Billing integrations (like Invoice Express) should be treated as external actions
