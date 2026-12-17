---
url: https://orm.drizzle.team/docs/get-started-postgresql
title: "Get Started Postgresql"
description: ""
access_date: 2026-12-17T09:36:01.084Z
current_date: 2026-12-17T09:36:01.084Z
---

## Drizzle <> PostgreSQL

This guide assumes familiarity with:

- Database [connection basics](connect-overview.md) with Drizzle

Drizzle has its own PostgreSQL driver, Drizzle Postgres. It ships inside `drizzle-orm`, so you don’t install a separate driver package. Use it for new projects.

Drizzle Postgres pipelines queries on a connection, reuses named prepared statements and detects connection poolers. It also gives you [`db.batch()`, `db.pipeline()`, `db.parallel()`, `db.bulkInsert()` and `db.bulkUpdate()`](batch-api.md).

You can still connect with `node-postgres` or `postgres.js`. See [Other drivers](#other-drivers).

## Drizzle Postgres driver

#### Step 1 - Install packages

```shell
npm i drizzle-orm@rc
npm i -D drizzle-kit@rc
```

#### Step 2 - Initialize the driver and make a query

```typescript
import { drizzle } from 'drizzle-orm/postgres';

const db = drizzle(process.env.DATABASE_URL!);

const result = await db.execute('select 1');
```

If you need to provide your existing pool:

```typescript
import { drizzle, createPool } from 'drizzle-orm/postgres';

const pool = createPool(process.env.DATABASE_URL!);
const db = drizzle({ client: pool });

const result = await db.execute('select 1');
```

#### Runtimes

Import `drizzle` from the entry for your runtime. All entries take the same arguments.

| Runtime | Import |
| --- | --- |
| Node.js, Bun | `drizzle-orm/postgres` |
| Cloudflare Workers | `drizzle-orm/postgres/cf` |
| Deno | `drizzle-orm/postgres/deno` |

For Neon over HTTP or WebSockets, see [Neon](connect-neon.md). For an in-process database, see [PGlite](connect-pglite.md).

#### Connection poolers

A transaction-mode pooler, such as PgBouncer, does not keep a session between queries. When Drizzle Postgres detects one, it turns off named prepared statements and pipelining, so you don’t need `prepare: false`. It detects:

- hosts that contain `-pooler.` (Neon, Vercel)
- port `6543` (Supabase transaction mode) and port `6432` (PgBouncer)
- `pooled.db.prisma.io` (Prisma Postgres)
- any connection made on Vercel

For another pooler, add `?pooler=true` to the connection URL or set `pooler: true`:

```typescript
import { drizzle } from 'drizzle-orm/postgres';

const db = drizzle({
  connection: {
    url: process.env.DATABASE_URL!,
    pooler: true,
  },
});
```

## Other drivers

You can also connect with the `node-postgres` or `postgres.js` driver. There are a few differences between them that we discovered while integrating them with the Drizzle ORM:

- With `node-postgres`, you can install `pg-native` to boost the speed of both `node-postgres` and Drizzle by approximately 10%.
- `node-postgres` supports providing type parsers on a per-query basis without globally patching things. For more details, see [Types Docs](https://node-postgres.com/features/queries#types).
- `postgres.js` uses prepared statements by default, which you may need to opt out of. This could be a potential issue in AWS environments, among others, so please keep that in mind.
- If there’s anything else you’d like to contribute, we’d be happy to receive your PRs [here](https://github.com/drizzle-team/drizzle-orm-docs/pulls)

### node-postgres

This guide assumes familiarity with:

- node-postgres [basics](https://node-postgres.com/)

The [Drizzle Postgres driver](#drizzle-postgres-driver) connects without the `pg` package.

#### Step 1 - Install packages

```shell
npm i drizzle-orm@rc pg
npm i -D drizzle-kit@rc @types/pg
```

#### Step 2 - Initialize the driver and make a query

```typescript
// Make sure to install the 'pg' package 
import { drizzle } from 'drizzle-orm/node-postgres';

const db = drizzle(process.env.DATABASE_URL);
 
const result = await db.execute('select 1');
```

If you need to provide your existing driver:

```typescript
// Make sure to install the 'pg' package 
import { drizzle } from "drizzle-orm/node-postgres";
import { Pool } from "pg";

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});
const db = drizzle({ client: pool });
 
const result = await db.execute('select 1');
```

### postgres.js

This guide assumes familiarity with:

- postgres.js [basics](https://github.com/porsager/postgres?tab=readme-ov-file#usage)

The [Drizzle Postgres driver](#drizzle-postgres-driver) connects without the `postgres` package.

#### Step 1 - Install packages

```shell
npm i drizzle-orm@rc postgres
npm i -D drizzle-kit@rc
```

#### Step 2 - Initialize the driver and make a query

```typescript
import { drizzle } from 'drizzle-orm/postgres-js';

const db = drizzle(process.env.DATABASE_URL);

const result = await db.execute('select 1');
```

If you need to provide your existing driver:

```typescript
// Make sure to install the 'postgres' package
import { drizzle } from 'drizzle-orm/postgres-js';
import postgres from 'postgres';

const queryClient = postgres(process.env.DATABASE_URL);
const db = drizzle({ client: queryClient });

const result = await db.execute('select 1');
```
