## HTTP-сервис для получения актуальных складских остатков из 1С.

---

## Архитектура:

```
External System
↓
GET /hs/stocks
↓
HTTP Service
↓
Register Query
↓
JSON Response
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
