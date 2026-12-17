---
url: https://orm.drizzle.team/docs/parallel
title: "Parallel"
description: ""
access_date: 2026-12-17T18:26:47.512Z
current_date: 2026-12-17T18:26:47.512Z
---

## .parallel()

`db.parallel()` runs independent queries concurrently across the pool. Like [`.pipeline()`](pipeline.md), it returns one settled result per query in input order, and a failed query doesn’t roll back the others.

It is available on the Drizzle Postgres driver (`drizzle-orm/postgres`) and over [HTTP](#http-connections).

```ts
const [page, total] = await db.parallel([
  db.select().from(products).orderBy(products.sku).limit(25),
  db.$count(products),
]);

if (page.status === 'rejected') throw page.reason;

const catalog = {
  products: page.value,
  total: total.status === 'fulfilled' ? total.value : null,
};
```

When the list and count need the same snapshot, use [`.batch()` with `repeatable read`](batch.md#transaction-options).

## Prepared queries

`db.parallel()` accepts prepared queries. In this example, call `.prepare()` once and `.bind()` for each SKU.

```ts
const productBySku = db.select().from(products)
  .where(eq(products.sku, sql.placeholder('sku')))
  .prepare('product_by_sku');

const [usb, hdmi] = await db.parallel([
  productBySku.bind({ sku: 'usb-c-cable' }),
  productBySku.bind({ sku: 'hdmi-cable' }),
]);

if (usb.status === 'fulfilled') console.log(usb.value);
```

## HTTP connections

- `drizzle-orm/postgres/http` supports `parallel`. Each query uses a separate HTTP request.
- `drizzle-orm/postgres/neon-http` supports `parallel`.
- Use `drizzle-orm/postgres` for prepared queries.
