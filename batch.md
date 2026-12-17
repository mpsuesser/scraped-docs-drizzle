---
url: https://orm.drizzle.team/docs/batch
title: "Batch"
description: ""
access_date: 2026-12-17T19:16:47.214Z
current_date: 2026-12-17T19:16:47.214Z
---

## .batch()

`db.batch()` runs all statements in one transaction. If one statement fails, PostgreSQL rolls back the whole batch.

It is available on the Drizzle Postgres driver (`drizzle-orm/postgres`) and over [HTTP](#http-connections). To let each query commit on its own, use [`.pipeline()`](pipeline.md) or [`.parallel()`](parallel.md).

In this example, if the insert fails on a unique constraint on `stockReceipts.id`, PostgreSQL rolls back the stock update.

```ts
const sku = 'usb-c-cable';
const quantity = 20;

const response = await db.batch([
  db.update(products)
    .set({ stock: sql\`${products.stock} + ${quantity}\` })
    .where(eq(products.sku, sku))
    .returning({ stock: products.stock }),
  db.insert(stockReceipts).values({ id: 'receipt-1042', sku, quantity }),
]);

console.log(response[0]); // [{ stock: 20 }] if the product started at zero
```

Drizzle wraps the statements in `BEGIN` and `COMMIT`, pipelines them in one round trip, and returns results in input order.

How a batch runs

Drizzle writes `BEGIN`, every statement and `COMMIT` to the connection without waiting for each reply, then reads the replies in order. The batch costs one network round trip, however many statements it has.

```plaintext
┌──────────────────────────┐
│ ~ db.batch([...])        │
└─┬────────────────────────┘
  │                                                ┌──────────────────────┐
  └ Pipeline in one round trip:                    │                      │
      BEGIN                                   ---> │                      │
      UPDATE "products" SET ...               ---> │                      │
      INSERT INTO "stock_receipts" ...        ---> │       DATABASE       │
      COMMIT                                  ---> │                      │
                                                   │                      │
  ┌ Results in input order                 <------ │                      │
  │                                                │                      │
  │                                                └──────────────────────┘
  v
  response
```

If the `INSERT` fails, PostgreSQL doesn’t run the statements after it and turns `COMMIT` into a rollback, so the stock update is undone too. `db.batch()` then rejects with the error.

## Transaction options

Use `isolation` to control which changes from other transactions each query can see.

At PostgreSQL’s default isolation level, `read committed`, the count can include a product inserted after the list was read. With `repeatable read`, both queries read from the same snapshot. [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)

```ts
const [page, total] = await db.batch([
  db.select().from(products).orderBy(products.sku).limit(25),
  db.$count(products),
], { isolation: 'repeatable read', readOnly: true });
```

Set `readOnly: true` to run a read-only transaction. In a read-only `serializable` transaction, `deferrable: true` lets PostgreSQL wait for a safe snapshot.

Use `snapshot` to import a snapshot exported by another transaction that is still open. This requires `repeatable read` or `serializable`. [PostgreSQL transaction options](https://www.postgresql.org/docs/current/sql-set-transaction.html)

## Metrics

Set `metrics` to measure the batch. `response.metrics.total` includes time spent waiting for a connection, and `roundTrips` counts network round trips. Find each query’s timings in `response.metrics.queries`, in input order.

```ts
const response = await db.batch([
  db.$count(products),
  db.$count(stockReceipts),
], { metrics: 'us' });

console.log(response.metrics.total, response.metrics.roundTrips);
```

Use `metrics: true` for fractional milliseconds, `'ms'` for whole milliseconds, or `'us'` for whole microseconds.

## Prepared queries

`db.batch()` accepts prepared queries. In this example, call `.prepare()` once and `.bind()` for each SKU.

```ts
const productBySku = db.select().from(products)
  .where(eq(products.sku, sql.placeholder('sku')))
  .prepare('product_by_sku');

const [usb, hdmi] = await db.batch([
  productBySku.bind({ sku: 'usb-c-cable' }),
  productBySku.bind({ sku: 'hdmi-cable' }),
]);
```

## HTTP connections

- `drizzle-orm/postgres/http` supports `batch`.
- `drizzle-orm/postgres/neon-http` supports `batch`. Use it to run queries in a transaction.
- Use `drizzle-orm/postgres` for prepared queries and batch metrics.

If you use `drizzle-orm/postgres/http/neon`, change the import to `drizzle-orm/postgres/neon-http` when you upgrade to v1.
