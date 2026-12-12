# Microservices LAB — Node.js + MySQL

ร้านค้าออนไลน์แบบ microservices: API Gateway (8080) + Product / Cart / Order service
แต่ละ service มีฐานข้อมูลของตัวเอง (Database-per-Service)

```
Client → API Gateway :8080 → Product :3001 (product_db)
                           → Cart    :3002 (cart_db)
                           → Order   :3003 (order_db)   Order → Product: /internal/stock/*
```

## วิธีรัน 1 — Docker Compose (แนะนำ)

```bash
cp .env.example .env
docker compose up -d --build
docker compose ps                 # รอจน container ทั้งหมดเป็น healthy
node tests/e2e.mjs                # 26 passed, 0 failed
docker compose logs -f gateway    # access log แบบ JSON
docker compose down -v            # ปิด + ลบข้อมูล (init script ทำงานเฉพาะ volume ใหม่)
```

## วิธีรัน 2 — รันเองในเครื่อง (ไม่ใช้ Compose สำหรับ service)

```bash
# MySQL: เลือกอย่างใดอย่างหนึ่ง
mysql -uroot -p < db/init/01-init.sql          # A) MySQL ในเครื่อง (port 3306)
docker compose up -d mysql                      # B) MySQL ใน Docker (port 3307 -> ใช้ DB_PORT=3307)

# แต่ละ service ใช้คนละ terminal (ครั้งแรกให้ npm install ก่อน)
cd product-service && npm install && npm run dev      # :3001
cd cart-service    && npm install && npm run dev      # :3002
cd order-service   && npm install && npm run dev      # :3003
cd gateway         && npm install && npm run dev      # :8080

node tests/e2e.mjs
```

ถ้าใช้ MySQL ใน Docker (ข้อ B) ให้เติม `DB_PORT=3307` หน้าคำสั่ง เช่น `DB_PORT=3307 npm run dev`
(ใน PowerShell: `$env:DB_PORT=3307; npm run dev`)

## ผู้ใช้สำหรับทดสอบ

| username | password | role  |
|----------|----------|-------|
| alice    | alice123 | user (u1) |
| bob      | bob123   | user (u2) |
| admin    | admin123 | admin (u99) |

```bash
curl -s -X POST localhost:8080/auth/login -H 'Content-Type: application/json' \
  -d '{"username":"alice","password":"alice123"}'
curl -s localhost:8080/api/products
curl -s localhost:8080/api/cart -H "Authorization: Bearer <token>"
```

## Endpoints (ผ่าน gateway)

| Method | Path | Access |
|---|---|---|
| POST | /auth/login · GET /auth/me | public · user |
| GET | /health (รวมทุก service) · /healthz | public |
| GET | /api/products, /api/products/:id | public |
| POST/PUT/DELETE | /api/products[/:id] | admin |
| GET/DELETE | /api/cart | user |
| POST | /api/cart/items {productId, qty} | user |
| PATCH/DELETE | /api/cart/items/:productId | user |
| POST/GET | /api/orders (ส่ง `Idempotency-Key` ได้) · /api/orders/:id | user |
| POST | /api/orders/:id/cancel | user |

ทดสอบ Saga: ส่ง header `X-Simulate-Payment: fail` ตอน `POST /api/orders` → 402 และสต็อกถูกคืน

## โครงสร้าง

```
gateway/          config.js (route table) · middleware.js (request id, log, authorize) · proxy.js · index.js
product-service/  db.js · index.js (CRUD + /internal/stock/reserve|release)
cart-service/     db.js · lib/http.js (timeout, retry, circuit breaker) · index.js
order-service/    db.js · lib/http.js · index.js (Saga + idempotency + cancel)
tests/e2e.mjs     26 automated checks
```
