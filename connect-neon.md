---
url: https://orm.drizzle.team/docs/connect-neon
title: "Connect Neon"
description: ""
access_date: 2026-12-17T09:36:01.084Z
current_date: 2026-12-17T09:36:01.084Z
---

## Drizzle <> Neon Postgres

This guide assumes familiarity with:

- Database [connection basics](connect-overview.md) with Drizzle
- Neon serverless database - [website](https://neon.tech/)
- Drizzle PostgreSQL drivers - [docs](get-started-postgresql.md)

Drizzle Postgres, the driver that ships inside `drizzle-orm`, connects to Neon in three ways. None of them needs the `@neondatabase/serverless` package:

- **HTTP** (`drizzle-orm/postgres/neon-http`) - each query is one HTTP request. It is the fastest option for single queries and non-interactive transactions ([`db.batch()`](batch-api.md#batch)) in serverless and edge functions.
- **WebSockets** (`drizzle-orm/postgres/neon-ws`) - a session over a WebSocket. Use it in serverless and edge functions when you need interactive transactions.
- **TCP** (`drizzle-orm/postgres`) - a regular Postgres connection. Use it in long-running servers.

You can also connect with the Neon serverless driver, `node-postgres` or `postgres.js`. See [Other drivers](#other-drivers).

## Drizzle Postgres driver

Connect to Neon over HTTP, WebSockets or TCP. The driver ships inside `drizzle-orm`, so you don’t install `@neondatabase/serverless`.

#### Step 1 - Install packages

```shell
npm i drizzle-orm@rc
npm i -D drizzle-kit@rc
```

#### Step 2 - Initialize the driver and make a query

```typescript
import { drizzle } from 'drizzle-orm/postgres/neon-http';

const db = drizzle(process.env.DATABASE_URL!);

const result = await db.execute('select 1');
```

If you need to provide your existing client:

```typescript
import { drizzle, NeonHttpClient } from 'drizzle-orm/postgres/neon-http';

const client = new NeonHttpClient(process.env.DATABASE_URL!);
const db = drizzle({ client });

const result = await db.execute('select 1');
```

Neon’s pooled connection strings have `-pooler` in the host name. Drizzle Postgres detects them and adjusts to the pooler, so you can use the pooled and the direct connection string with the same code.

## Other drivers

### Neon serverless driver

This guide assumes familiarity with:

- Neon serverless driver - [docs](https://neon.tech/docs/serverless/serverless-driver) & [GitHub](https://github.com/neondatabase/serverless)

The [Drizzle Postgres driver](#drizzle-postgres-driver) connects to Neon over HTTP and WebSockets without this package.

The `drizzle-orm/neon-http` and `drizzle-orm/neon-serverless` drivers use the `@neondatabase/serverless` package. For an example of using Drizzle ORM with the Neon serverless driver in a Cloudflare Worker, **[see here.](http://driz.link/neon-cf-ex)**

#### Step 1 - Install packages

```shell
npm i drizzle-orm@rc @neondatabase/serverless
npm i -D drizzle-kit@rc
```

#### Step 2 - Initialize the driver and make a query

```typescript
// Make sure to install the '@neondatabase/serverless' package 
import { drizzle } from 'drizzle-orm/neon-http';

const db = drizzle(process.env.DATABASE_URL);

const result = await db.execute('select 1');
```

If you need to provide your existing driver:

```typescript
// Make sure to install the '@neondatabase/serverless' package 
import { neon } from '@neondatabase/serverless';
import { drizzle } from 'drizzle-orm/neon-http';

const sql = neon(process.env.DATABASE_URL!);
const db = drizzle({ client: sql });

const result = await db.execute('select 1');
```

### node-postgres and postgres.js

To use Neon from a long-running server, you can also use the `node-postgres` or `postgres.js` driver, as described in Neon’s **[official Node.js docs](https://neon.tech/docs/guides/node)**. The [Drizzle Postgres driver](#drizzle-postgres-driver) connects over TCP without these packages.

#### Step 1 - Install packages

node-postgres

postgres.js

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
