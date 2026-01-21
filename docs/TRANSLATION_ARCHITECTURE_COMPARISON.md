# Translation Architecture Comparison

## Option 1: JSONB (Recommended)
**Single Row for all languages.**

### Table Schema (`products`)
| id | name (JSONB) | description (JSONB) | price | stock |
|----|--------------|---------------------|-------|-------|
| 1  | `{"en": "Apple", "ar": "تفاحة"}` | `{"en": "...", "ar": "..."}` | 5.00 | 100 |

### POST / PUT Request
**Update/Add Language:**
```json
// PUT /products/1
{
  "name": {
    "ar": "تفاحة"
  },
  "language": "ar" // Helper param to tell backend which key to merge
}
```

### GET Request
**`GET /products/1?language=ar`**
*Backend extracts the "ar" key and returns a flat string.*
```json
{
  "id": 1,
  "name": "تفاحة",
  "price": 5.00
}
```

---

## Option 2: Row-Per-Language (Admin UI Style)
**Separate Rows for each language.**

### Table Schema (`products`)
| id | group_id | language | name (String) | price | stock |
|----|----------|----------|---------------|-------|-------|
| 1  | 100      | en       | Apple         | 5.00  | 100   |
| 2  | 100      | ar       | تفاحة         | 5.00  | ?**   |

**Problem:** You must manually sync Stock (100) and Price (5.00) between Row 1 and Row 2.

### POST Request
**Add Language (Create New Row):**
```json
// POST /products
{
  "group_id": 100, // Link to original
  "language": "ar",
  "name": "تفاحة",
  "price": 5.00,
  "stock": 100
}
```

### GET Request
**`GET /products?group_id=100&language=ar`**
```json
{
  "id": 2, // Different ID!
  "name": "تفاحة",
  "price": 5.00
}
```
