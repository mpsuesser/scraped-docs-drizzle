---
url: https://orm.drizzle.team/docs/connect-supabase
title: "Connect Supabase"
description: ""
access_date: 2026-12-17T10:27:15.995Z
current_date: 2026-12-17T10:27:15.995Z
---

## Drizzle <> Supabase

This guide assumes familiarity with:

- Database [connection basics](connect-overview.md) with Drizzle
- Drizzle PostgreSQL drivers - [docs](get-started-postgresql.md)

According to the , Supabase is an open source Firebase alternative for building secure and performant Postgres backends with minimal configuration.

Checkout official **[Supabase + Drizzle](https://supabase.com/docs/guides/database/drizzle)** docs.

Connect with Drizzle Postgres, the driver that ships inside `drizzle-orm`. You can also use [`postgres.js`](#postgresjs).

#### Step 1 - Install packages

```shell
npm i drizzle-orm@rc
npm i -D drizzle-kit@rc
```

#### Step 2 - Initialize the driver and make a query

```typescript
import { drizzle } from 'drizzle-orm/postgres';

const db = drizzle(process.env.DATABASE_URL!);

const allUsers = await db.select().from(...);
```

If you need to provide your existing pool:

```typescript
import { drizzle, createPool } from 'drizzle-orm/postgres';

const pool = createPool(process.env.DATABASE_URL!);
const db = drizzle({ client: pool });

const allUsers = await db.select().from(...);
```

Supabase’s connection pooler (described [here](https://supabase.com/docs/guides/database/connecting-to-postgres#poolers)) runs “Transaction” pool mode on port `6543`. Drizzle Postgres detects this port and turns off prepared statements, so you don’t need to change anything.

Connect to your database using the Connection Pooler for **serverless environments**, and the Direct Connection for **long-running servers**.

### postgres.js

Drizzle Postgres, shown at the top of this page, connects without the `postgres` package and needs no `prepare: false` for the pooler.

#### Step 1 - Install packages

```shell
npm i drizzle-orm@rc postgres
npm i -D drizzle-kit@rc
```

#### Step 2 - Initialize the driver and make a query

```typescript
import { drizzle } from 'drizzle-orm/postgres-js'

const db = drizzle(process.env.DATABASE_URL);

const allUsers = await db.select().from(...);
```

If you need to provide your existing driver:

```typescript
import { drizzle } from 'drizzle-orm/postgres-js'
import postgres from 'postgres'

const client = postgres(process.env.DATABASE_URL)
const db = drizzle({ client });

const allUsers = await db.select().from(...);
```

If you decide to use connection pooling via Supabase with “Transaction” pool mode enabled, then ensure to turn off prepare, as prepared statements are not supported.

```typescript
import { drizzle } from 'drizzle-orm/postgres-js'
import postgres from 'postgres'

// Disable prefetch as it is not supported for "Transaction" pool mode 
const client = postgres(process.env.DATABASE_URL, { prepare: false })
const db = drizzle({ client });

const allUsers = await db.select().from(...);
```
