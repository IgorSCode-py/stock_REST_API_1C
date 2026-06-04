## HTTP-сервис для получения актуальных складских остатков из 1С.

---

## Архитектура:

```mermaid
flowchart LR
    Client[External System]

    Client -->|GET /hs/stocks?sku=100001| Auth

    Auth[API Key Check<br/>v2]
    Auth --> RateLimit

    RateLimit[Rate Limiting<br/>v5]
    RateLimit --> Service

    Service[HTTP Service]
    Service --> Query[Register Query]
    Query --> Register[(Accumulation Register)]

    Register --> Query
    Query --> Response[JSON Response]

    Response --> Client

    Service --> Log[(Logging<br/>v3)]
    Service --> Retry[Retry Logic<br/>v4]

    Service -. Future .-> Queue[(Message Queue<br/>v6)]
```

---

## Пример запроса:

```
GET /hs/stocks?sku=100001
```

---
## Пример ответа:

```
{  "sku": "100001",  "name": "Ноутбук Lenovo",  "stock": 15}
```

---

## Используемые технологии:

- HTTP Services
- JSON
- Query Language
- Accumulation Registers
- Extensions
- EDT
- Git

---

## Roadmap


### v1

Получение остатков

✅

---

### v2

API Key authentication

---

### v3

Logging

---

### v4

Retry

---

### v5

Rate Limiting

---

### v6

Async integration via queue

---
