# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # start dev server with watch mode (tsx)
npm run build        # compile TypeScript to dist/
npm run start        # run compiled server from dist/main.js

npm run db:generate  # regenerate Prisma Client after schema changes
npm run db:push      # push schema changes to DB without a migration file
npm run db:migrate   # create and apply a migration (dev)
npm run db:seed      # seed the database via prisma/seed.ts
```

There is no test runner configured yet.

## Architecture

This is a **NestJS + Prisma + PostgreSQL** API using ESM (`"type": "module"`).

**Request flow:** HTTP request → NestJS controller (`src/*.controller.ts`) → service (`src/*.service.ts`) → `PrismaService` → PostgreSQL via `@prisma/adapter-pg`.

**Database access pattern:**
- `src/lib/prisma.ts` — creates the `PrismaPg` adapter from `DATABASE_URL` and exports `prismaClientOptions`. This is the single place DB connection config lives.
- `src/prisma.service.ts` — NestJS injectable that extends `PrismaClient` using those options. Inject this into any service that needs DB access.
- Generated Prisma types and client are written to `src/generated/prisma/` — do not edit those files manually; run `db:generate` after schema changes.

**Environment:** Requires `DATABASE_URL` set in a `.env` file (loaded via `dotenv/config`). The app hard-fails at startup if it is missing. Port defaults to `3000`, overridable via `PORT`.

**Adding a new resource:** create `src/<resource>.controller.ts` and `src/<resource>.service.ts`, then register both in `src/app.module.ts` under `controllers` and `providers`.
