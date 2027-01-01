<div align="center">

<img src="docs/brand/rushwind-tile.svg" width="120" alt="RushWind Shop">

# RushWind Shop

**Enterprise-grade multilingual e-commerce platform for global markets — Protobuf-first Rust backend + Vue 3 admin + Nuxt storefront**

**English** | [中文](./README_cn.md) | [日本語](./README_ja.md)

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Rust](https://img.shields.io/badge/Rust-1.81+-DEA584?logo=rust)](https://www.rust-lang.org/)
[![Vue](https://img.shields.io/badge/Vue-3.x-4FC08D?logo=vuedotjs)](https://vuejs.org/)
[![Nuxt](https://img.shields.io/badge/Nuxt-3.x-00DC82?logo=nuxt)](https://nuxt.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2463EB?logo=docker)](https://www.docker.com/)
[![last commit](https://img.shields.io/github/last-commit/tx7do/rushwind-shop?label=last%20commit&color=8A8A2E)](https://github.com/tx7do/rushwind-shop/commits)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-2EA043)](https://github.com/tx7do/rushwind-shop/pulls)
[![codecov](https://codecov.io/gh/tx7do/rushwind-shop/graph/badge.svg)](https://codecov.io/gh/tx7do/rushwind-shop)

</div>

---

## Overview

RushWind Shop is an enterprise-grade multilingual e-commerce platform aimed at international (going-global) markets. The backend is built on [RushWind](https://github.com/tx7do/rushwind), the Rust microservice framework, and follows a **Protobuf-first (contract-driven)** workflow; the admin console is Vue 3 + TypeScript, and the storefront is Nuxt + Vue 3.

## Highlights

- **Contract-driven (Protobuf-first)**: APIs, data models, and error codes all take proto as the single source of truth. On the Rust side, `rushwind-proto-build` (buf compilation) + `rushwind-gen-http` (route/binding/trait/mount generation) produce the HTTP face directly from contracts, while tonic generates the gRPC face of the domain services
- **Three-service BFF architecture**: thin `admin` / `app` gateways + the `core` implementation — business logic decoupled from the transport layer
- **Full-suite RushWind assembly**: authn-jwt + authn-gate (session checking), authz-rbac, SeaORM storage (soft-delete / cache / observability decorators), Redis cache, apalis async tasks, registry service discovery, OpenTelemetry tracing, SSE push
- **Broker engine abstraction**: order/inventory events ride RushWind's 14-engine messaging contract — `memory` in development, one config line to switch to kafka/rabbitmq/… in production
- **Dual frontends**: the admin console (Vue 3 + Element Plus) and the storefront (Nuxt) evolve together in one repo, all driven by the same contract-generated TS clients
- **Production-ready**: JWT authentication, RBAC authorization, one-command Docker deployment

## Feature overview

Mall business (the `mall_*` domains):

- **Product center**: products / SKUs / categories / brands / product attributes & values, all fully carrying `zh-CN` / `en-US` translation tables; reviews and replies (with moderation state transitions)
- **Trade pipeline**: cart → checkout → order (totals computed server-side; client-side amounts are reference values only) → payment records → shipment / receipt; the order state machine refuses illegal transitions (e.g. `paid → cancelled` is rejected outright)
- **Marketing & after-sales**: coupon templates & redemption, promotions (special price / spend-threshold discounts), flash sales, group buys, points ledger, membership tiers, refund records, invoices, tax rates, shipping-fee templates
- **Inventory**: SKU stock and an inventory-operation ledger (deduct on order, alert rules)

User side:

- **Accounts**: registration (AES-encrypted envelope transport), login, password change, forgot password (email verification code), TOTP two-step verification (RFC 6238; secrets stored as ciphertext, challenges atomically consumed to prevent replay)
- **Membership**: address book, favorites, membership tiers (matched by cumulative spend), points check-in & redemption, in-site message center

Platform side:

- **Permissions**: multi-tenant row-level isolation, users / roles / permissions, login policy (IP / region allow-deny lists), login audit
- **Governance**: parameter config, dictionaries, access keys (AK/SK exchanged for machine identity, constant-time digest comparison), plan packages & quotas, async tasks, scheduled tasks
- **Extensions**: script engine (Lua / JavaScript sandboxes, TestRun + mount points), object storage (S3 / MinIO, presigned upload/download, per-request dynamic engines by bucket name), server / Redis cache monitoring
- **AI assistant**: OpenAI-compatible provider (cloud models or local Ollama), AI chat (SSE streaming, persisted), product copy generation, NL2SQL data Q&A (SELECT-only fence + row-count cap), AI agent (graph execution + human approval gate), review-insight summaries, token-usage ledger

## Implementation boundaries

Payment channels currently ship only the built-in simulated channel (no real gateway integration); the EMAIL / SMS / WEBHOOK notification channels only record delivery ledgers (external providers required); knowledge-base semantic retrieval degrades to keyword matching until an embedding runtime is wired in. Unimplemented surfaces in this repo answer honestly with error codes — nothing pretends to succeed.

## UI preview

Admin console (Vue 3 + Element Plus, dark theme):

| Login (branding + captcha) | Analytics (live metrics + status distribution) |
| --- | --- |
| ![Admin login](docs/screenshots/admin-login.png) | ![Analytics](docs/screenshots/admin-analytics.png) |
| **Product list (driven by contract-generated TS clients)** | |
| ![Product list](docs/screenshots/admin-products.png) | |

Storefront (Nuxt 3, i18n + dark theme):

| Home (category nav + featured products) | Product grid | Product detail (variants / review insights) |
| --- | --- | --- |
| ![Storefront home](docs/screenshots/app-home.png) | ![Product grid](docs/screenshots/app-home-products.png) | ![Product detail](docs/screenshots/app-product.png) |
| **Cart (SKU options inline)** | **Checkout (address + channel + coupons)** | **My orders (full state flow)** |
| ![Cart](docs/screenshots/app-cart.png) | ![Checkout](docs/screenshots/app-checkout.png) | ![Order list](docs/screenshots/app-orders.png) |

## System architecture

```
HTTP/REST requests
  └─ admin-service  (admin gateway BFF, REST:10600 / SSE:10601)
       └─ gRPC → core-service  (core business + data access)

app-service (storefront gateway BFF, REST:10700) ──gRPC──→ core-service
core-service (gRPC, business implementation and data access)
```

| Service | Role | Touches DB |
|------|------|:---:|
| `app/admin/service` | Admin gateway BFF (REST → gRPC forwarding) | ❌ |
| `app/app/service` | Storefront gateway BFF | ❌ |
| `app/core/service` | Core business implementation (persistence, real logic) | ✅ |

## Tech stack

| Layer | Technologies |
|------|------|
| **Backend framework** | `Rust` · `RushWind` · `Protobuf / Buf` · `tonic (gRPC)` |
| **ORM** | `SeaORM` · `PostgreSQL` · `MySQL` |
| **Middleware** | `Redis` · `SeaweedFS` (S3-compatible object storage) · `ElasticSearch / OpenSearch` · `etcd` (service discovery) |
| **Authn / authz** | `rushwind-authn-jwt` (JWT) · `rushwind-authn-gate` (session allow/block lists) · `rushwind-authz-rbac` |
| **Realtime** | `SSE` (server push) · `apalis-postgres` (async tasks) |
| **Message queue** | RushWind broker contracts (memory / kafka / rabbitmq / … 14 engines) |
| **Distributed** | `OpenTelemetry + Jaeger` (tracing) |
| **Admin frontend** | `Vue 3` · `TypeScript` · `Vite` · `Element Plus` |
| **Storefront frontend** | `Nuxt` · `Vue 3` · `TypeScript` · `Tailwind CSS` · `i18n` |
| **Deployment** | `Docker` · `Docker Compose` |

## Quick start

### Requirements

| Tool | Version |
|------|------|
| Rust | 1.81+ (stable toolchain) |
| buf | 1.50+ (contract compilation, on PATH) |
| Node.js | >= 20.10.0 |
| pnpm | >= 10.0.0 |
| Docker | 20.0+ |

> The RushWind framework is wired in via local path dependencies (`../rushwind/crates/*`); before building, make sure the rushwind repository sits next to this one (or adjust the paths in `backend/Cargo.toml`).

### Start the middleware (recommended dev mode)

```bash
cd backend
docker compose -f docker-compose.libs.yaml up -d
```

### Initialize the database (schema + demo data)

```bash
createdb rushwind_shop   # or psql -c "CREATE DATABASE rushwind_shop"
psql -d rushwind_shop -f backend/sql/schema.sql
psql -d rushwind_shop -f backend/sql/postgresql-demo-data.sql
```

The demo data includes 22 products (with 122 SKUs and Chinese/English translations), 6 brands, 12 categories, 27 orders covering every state, and complete snapshots of coupons / promotions / flash sales / reviews / in-site messages. On first start, `core-service` runs its bootstrap automatically (idempotent): table creation and seeding the platform admin and navigation tree.

### Demo accounts

| Frontend | Account | Password | Notes |
|------|------|------|------|
| Admin console `:10300` | `admin` | `admin123` | Platform admin (`sys:platform_admin`) |
| Storefront `:3000` | `suxiaotong` / `chenyi` / `heyutong` / `linzhiyuan` | `admin123` | Demo customers (cart / orders / messages pre-seeded) |

### Run the backend

```bash
cd backend
cargo run -p core-service    # core business (gRPC)
cargo run -p admin-service   # admin gateway (REST :10600)
cargo run -p app-service     # storefront gateway (REST :10700)
```

### Run the frontends

```bash
cd frontend/admin && pnpm install && pnpm dev    # admin console
cd frontend/app && pnpm install && pnpm dev      # storefront
```

## Repository layout

```
rushwind-shop/
├── backend/               # Rust workspace
│   ├── api/               # proto contracts (buf workspace, the single source of truth)
│   ├── crates/proto/      # contract crate: buf → prost/pbjson types + the gen-http route face
│   ├── app/
│   │   ├── admin/service/ # admin gateway BFF
│   │   ├── app/service/   # storefront gateway BFF
│   │   └── core/service/  # core business (gRPC + SeaORM)
│   ├── pkg/               # shared libraries (middleware assembly, error mapping, config)
│   └── sql/               # database init & demo data
├── frontend/              # frontends (driven by contract-generated TS clients)
│   ├── admin/             # admin console (Vue 3 + Element Plus)
│   └── app/               # storefront (Nuxt 3)
├── docs/                  # docs & brand assets
└── frontend/*/deploy/     # per-frontend nginx deploy configs
```

## License

[MIT](./LICENSE)

<div align="center">

**"Swift as the wind."** — Sun Tzu, *The Art of War* (「其疾如風」)

</div>
