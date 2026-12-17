---
url: https://orm.drizzle.team/docs/connect-pglite
title: "Connect Pglite"
description: ""
access_date: 2026-12-17T18:26:47.512Z
current_date: 2026-12-17T18:26:47.512Z
---

## Drizzle <> PGlite

This guide assumes familiarity with:

- Database [connection basics](connect-overview.md) with Drizzle
- ElectricSQL - [website](https://electric-sql.com/)
- PgLite driver - [docs](https://pglite.dev/) & [GitHub](https://github.com/electric-sql/pglite)

According to the **[official repo](https://github.com/electric-sql/pglite)**, PGlite is a WASM Postgres build packaged into a TypeScript client library that enables you to run Postgres in the browser, Node.js and Bun, with no need to install any other dependencies. It is only 2.6mb gzipped.

It can be used as an ephemeral in-memory database, or with persistence either to the file system (Node/Bun) or indexedDB (Browser).

Unlike previous “Postgres in the browser” projects, PGlite does not use a Linux virtual machine - it is simply Postgres in WASM.

Connect with Drizzle Postgres, the driver that ships inside `drizzle-orm`. It runs over PGlite with named statements and pipelining, and gives you [`db.batch()`](batch.md), [`db.pipeline()`](pipeline.md), [`db.bulkInsert()`](bulk-inserts-updates.md#bulkinsert) and [`db.bulkUpdate()`](bulk-inserts-updates.md#bulkupdate). You can also use the [`drizzle-orm/pglite`](#drizzle-ormpglite) driver.

Run PGlite in process with `drizzle-orm/postgres/pglite`, in memory or in a directory.

#### Step 1 - Install packages

```shell
npm i drizzle-orm@rc @electric-sql/pglite
npm i -D drizzle-kit@rc
```

#### Step 2 - Initialize the driver and make a query

```typescript
import { drizzle } from 'drizzle-orm/postgres/pglite';

const db = drizzle();

await db.select().from(...);
```

If you need to provide your existing PGlite instance:

```typescript
import { PGlite } from '@electric-sql/pglite';
import { drizzle } from 'drizzle-orm/postgres/pglite';

const client = await PGlite.create();
const db = drizzle({ connection: client });

await db.select().from(users);
```

Drizzle leaves your instance open when you close `db.$client`.

### drizzle-orm/pglite

Drizzle Postgres, shown at the top of this page, also runs over PGlite, with named statements, pipelining and the batch API.

#### Step 1 - Install packages

```shell
npm i drizzle-orm@rc @electric-sql/pglite
npm i -D drizzle-kit@rc
```

#### Step 2 - Initialize the driver and make a query

```typescript
import { drizzle } from 'drizzle-orm/pglite';

const db = drizzle();

await db.select().from(...);
```

If you need to provide your existing driver:

```typescript
import { PGlite } from '@electric-sql/pglite';
import { drizzle } from 'drizzle-orm/pglite';

// In-memory Postgres
const client = new PGlite();
const db = drizzle({ client });

await db.select().from(users);
```
