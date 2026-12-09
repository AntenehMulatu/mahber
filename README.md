# Mahber

Community & property management platform for Ethiopian iddir/community associations (mahber). Multi-tenant: one registry control plane (Postgres) + one database per tenant, Next.js 16 App Router + TypeScript + Prisma.

## Modules

- **Dues & billing** — member invoices, wallets, autopay mandates, hosted gateway checkout (Chapa / Telebirr) with webhooks + reconciler, MRC receipts, four-eyes treasury adjustments.
- **Public Buy & Rent portal** (root `/`, Amharic-first) — verified listings for rent and sale, no-account apply wizard (OTP-verified, code+phone tracking), offer history, deal lifecycle.
- **Marketplace deals (Phases 1–3)** — in-app agreement capture, woreda-signed contract upload + admin verification as the only closure (in-app documents are records, not contracts), commission engine with versioned fee policy (superadmin-configurable, community/platform split), pay-and-record settlement, and **online commission settlement** via hosted gateway with public payment links.
- **Registry ledger** — append-only hash-chained commission events, monthly platform-share statements settled offline.
- **Income & spend (Phases A–E4)** — ancillary income, treasury, parking, facilities, expenses, procurement (vendors/tenders), vouchers, payroll, budget-vs-actual and P&L reporting, official stationery engine, public tender portal.
- **Telegram** — resident notification channel + commands, community group broadcasts, command menu, deep links.
- **Platform admin** — tenant registry, PFCS secret-key administration, Telegram bot config, marketplace fee policy configurator, commission statements.

## Development

```bash
bun install
bun run dev          # http://localhost:3000
bun run lint         # eslint
bun run db:push      # push tenant schema (SQLite dev)
```

- Registry client: `src/generated/registry` (schema `prisma/schema.registry.postgres.prisma`)
- Tenant client: `@prisma/client` (schema `prisma/schema.postgres.prisma` for Postgres, `prisma/schema.prisma` for SQLite dev)
- Money: integer santim / `d2()` helpers in `src/lib/money.ts` — no float arithmetic.

## Deployment

Production runs on Vercel (project `mahber`, mahber.et) with Neon Postgres:

```bash
VERCEL_TOKEN=<token> bash scripts/deploy-vercel.sh            # deploy only
VERCEL_TOKEN=<token> bash scripts/deploy-vercel.sh --provision # deploy + registry provisioning
```

Tenant isolation is a security contract: every tenant-scoped query runs under `runWithTenantSlug`; public endpoints are code+phone gated (OTP / deal phone), rate-limited, and audited.
