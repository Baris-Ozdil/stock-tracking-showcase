# Stock Tracking & Sales

Multi-location inventory, sales and order management panel for small online and offline retailers, with marketplace integrations and a full audit trail.

> The source code is private. This repository describes the product and its engineering.

## What it does

**Inventory**
- Products with variants, barcodes and price lists; barcode labels
- Stock ledger, purchase orders, transfers between locations and stock counts
- Product CSV import / export

**Sales and orders**
- Orders with payments, shipments, refunds and cancellations
- Discount engine: percentage, fixed amount, free shipping, buy-X-get-Y; campaigns and coupons
- Gift cards with balance usable as payment
- PDF documents: order, packing slip, transfer slip, purchase order (QuestPDF)

**Marketplaces**
- Trendyol, Hepsiburada and Amazon SP-API connectors behind a common provider interface
- Connection test, product matching, stock and price push, order import
- Sync jobs processed by a background queue; channel credentials encrypted at rest

**Team and audit**
- Custom roles with read / write permissions per module and per-location restrictions
- Audit log: data changes recorded in the same transaction (EF Core interceptor), denied requests, exports and logins
- Audit and stock-movement tables protected against update / delete by database triggers
- Retention worker with optional archiving; diff view and per-record history in the UI

**Other**
- Dashboard, sales and stock-value reports with CSV export
- WhatsApp / Instagram inbox with signed webhooks
- Turkish / English interface

## Architecture

```
Vue 3 SPA (features per module, shadcn-vue components)
        │  /api/v1 (JWT, ProblemDetails errors, rate-limited login)
ASP.NET Core Minimal API — vertical slices per feature
        │        └─ background workers (marketplace sync, audit retention)
PostgreSQL               Local disk or MinIO (files)
```

## Tech stack

| Layer | Technologies |
|---|---|
| Backend | .NET 10 Minimal API, EF Core 10, Npgsql, JWT, QuestPDF, MinIO |
| Frontend | Vue 3, TypeScript, Vite, Pinia, Vue Router, vue-i18n, Tailwind CSS, shadcn-vue, TanStack Table, vee-validate + zod |
| Data | PostgreSQL |
| Tests | xUnit + Testcontainers on real PostgreSQL and MinIO (~80 tests, including tenant isolation), Vitest (~130 frontend tests) |

## Screenshots

_Coming soon._
