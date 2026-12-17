---
url: https://orm.drizzle.team/docs/connect-vercel-postgres
title: "Connect Vercel Postgres"
description: ""
access_date: 2026-12-17T09:36:01.084Z
current_date: 2026-12-17T09:36:01.084Z
---

## Drizzle <> Vercel Postgres

This guide assumes familiarity with:

- Database [connection basics](connect-overview.md) with Drizzle
- Vercel Postgres database - [website](https://vercel.com/docs/storage/vercel-postgres)
- Drizzle PostgreSQL drivers - [docs](get-started-postgresql.md)

According to their **[official website](https://vercel.com/docs/storage/vercel-postgres)**, Vercel Postgres is a serverless SQL database designed to integrate with Vercel Functions.

Connect with Drizzle Postgres, the driver that ships inside `drizzle-orm`. You can also use the **[@vercel/postgres](https://vercel.com/docs/storage/vercel-postgres)** driver, see [Other drivers](#other-drivers).

Check out the official **[Vercel Postgres + Drizzle](https://vercel.com/docs/storage/vercel-postgres/using-an-orm#drizzle)** docs.

## Drizzle Postgres driver

#### Step 1 - Install packages

```shell
npm i drizzle-orm@rc
npm i -D drizzle-kit@rc
```

#### Step 2 - Prepare Vercel Postgres

Setup a project according to the **[official docs.](https://vercel.com/docs/storage/vercel-postgres/quickstart)**

#### Step 3 - Initialize the driver and make a query

```typescript
import { drizzle } from 'drizzle-orm/postgres';

const db = drizzle(process.env.POSTGRES_URL!);

const result = await db.execute('select 1');
```

Use TCP in Vercel Functions on the Node.js runtime. On Vercel, Drizzle Postgres treats the connection as pooled and turns off prepared statements. Use HTTP where TCP is not available, such as the Edge runtime. Vercel Postgres databases run on Neon, so for WebSockets and more options see [Neon](connect-neon.md).

## Other drivers

### @vercel/postgres

This guide assumes familiarity with:

- Vercel Postgres driver - [docs](https://vercel.com/docs/storage/vercel-postgres/sdk) & [GitHub](https://github.com/vercel/storage/tree/main/packages/postgres)

Drizzle ORM natively supports the **[@vercel/postgres](https://vercel.com/docs/storage/vercel-postgres)** serverless driver with the `drizzle-orm/vercel-postgres` package. The [Drizzle Postgres driver](#drizzle-postgres-driver) connects without this package.

#### Step 1 - Install packages

```shell
npm i drizzle-orm@rc @vercel/postgres
npm i -D drizzle-kit@rc
```

#### Step 2 - Initialize the driver and make a query

```typescript
import { drizzle } from 'drizzle-orm/vercel-postgres';

const db = drizzle();

const result = await db.execute('select 1');
```

If you need to provide your existing driver:

```typescript
import { sql } from '@vercel/postgres';
import { drizzle } from 'drizzle-orm/vercel-postgres';

const db = drizzle({ client: sql })

const result = await db.execute('select 1');
```

With **[@vercel/postgres](https://vercel.com/docs/storage/vercel-postgres)** severless package you can access Vercel Postgres from either serverful or serverless environments with no TCP available, like Cloudflare Workers, through websockets.

If you’re about to use Vercel Postgres from a *serverfull* environment, you can also access the DB through `postgresql://` with **[`node-postgres` or `postgres.js`](get-started-postgresql.md#other-drivers)**.
