---
url: https://orm.drizzle.team/docs/singlestore/tutorials/node-fly-pg
title: "Node Fly Pg"
description: ""
access_date: 2026-12-18T10:17:19.763Z
current_date: 2026-12-18T10:17:19.763Z
---

## Drizzle with Node.js and PostgreSQL on Fly.io

This tutorial demonstrates how to use Drizzle ORM with [Node.js](https://nodejs.org/) and [Fly.io Managed Postgres](https://docs.fly.io/postgres), with the app deployed on [Fly.io](https://fly.io/).

This guide assumes familiarity with:

- You should have [Node.js](https://nodejs.org/) installed. You can install it by following the [official guide](https://nodejs.org/en/download/).
- You should have a [Fly.io](https://fly.io/) account and [flyctl](https://docs.fly.io/flyctl/install) installed.

## Setup Drizzle ORM

#### Create a project

Create an empty directory and add a `package.json` file. The `start` script runs the server, and the `migrate` script applies migrations on Fly.io.

```json
{
  "name": "drizzle-fly-example",
  "private": true,
  "type": "module",
  "scripts": {
    "start": "tsx server.ts",
    "migrate": "tsx migrate.ts"
  }
}
```

#### Install packages

Install Drizzle ORM and `tsx` to run TypeScript files directly:

```bash
npm install drizzle-orm@rc tsx
npm install -D drizzle-kit@rc
```

`tsx` is a regular dependency because the production image runs the TypeScript files with it.

#### Create tables

Create a `schema.ts` file and declare your table:

```typescript
import * as p from "drizzle-orm/pg-core";

export const messagesTable = p.pgTable("messages", {
  id: p.integer().primaryKey(),
  body: p.text().notNull(),
});
```

#### Setup Drizzle config file

**Drizzle config** - a configuration file that is used by [Drizzle Kit](../../kit-overview.md) and contains all the information about your database connection, migration folder and schema files.

Create a `drizzle.config.ts` file in the root of your project and add the following content:

```typescript
import { defineConfig } from "drizzle-kit";

export default defineConfig({
  schema: "./schema.ts",
  out: "./migrations",
  dialect: "postgresql",
  dbCredentials: {
    url: process.env.DATABASE_URL!,
  },
});
```

#### Generate migrations

```bash
npx drizzle-kit generate
```

The `generate` command creates migration SQL files from your schema. It does not connect to the database, so you can run it before the database exists. Commit the `migrations` directory with the rest of your code.

## Basic file structure

```plaintext
📦 <project root>
 ├ 📂 migrations
 │  └ 📂 20261217104358_clever_rocket_racer
 │     ├ 📜 migration.sql
 │     └ 📜 snapshot.json
 ├ 📜 .dockerignore
 ├ 📜 Dockerfile
 ├ 📜 drizzle.config.ts
 ├ 📜 migrate.ts
 ├ 📜 package.json
 ├ 📜 schema.ts
 └ 📜 server.ts
```

## Deploy the App to Fly.io

#### Create a migration script

Create a `migrate.ts` file. Fly.io runs it before each release. It applies any new migrations and inserts one example row. The fixed `id` and `onConflictDoNothing()` keep later deploys from inserting the row again.

```typescript
import { drizzle } from "drizzle-orm/postgres";
import { migrate } from "drizzle-orm/postgres/migrator";
import { messagesTable } from "./schema";

const db = drizzle(process.env.DATABASE_URL!);

try {
  await migrate(db, { migrationsFolder: "./migrations" });
  await db
    .insert(messagesTable)
    .values({ id: 1, body: "Hello from Fly.io" })
    .onConflictDoNothing();
} finally {
  await db.$client.end();
}
```

#### Create the server

Create a `server.ts` file. It listens on port `8080` on all interfaces and returns the example row. Following Fly.io’s [client recommendations](https://docs.fly.io/postgres/client-configuration) for Managed Postgres, the pool closes connections that sit idle for 5 minutes, before Fly.io’s proxy closes them:

```typescript
import { createServer } from "node:http";
import { eq } from "drizzle-orm";
import { drizzle } from "drizzle-orm/postgres";
import { messagesTable } from "./schema";

const db = drizzle({
  connection: {
    url: process.env.DATABASE_URL!,
    idleTimeoutMillis: 300_000,
  },
});

createServer(async (req, res) => {
  if (req.url !== "/") {
    res.writeHead(404).end();
    return;
  }
  try {
    const rows = await db
      .select()
      .from(messagesTable)
      .where(eq(messagesTable.id, 1));
    res.writeHead(200, { "Content-Type": "application/json" });
    res.end(JSON.stringify(rows));
  } catch (err) {
    console.error(err);
    res.writeHead(503).end("Database unavailable");
  }
}).listen(8080, "0.0.0.0");
```

#### Add a Dockerfile

Create a `Dockerfile` in the root of your project. The image includes the migration script and the SQL files. Drizzle Kit is a dev dependency, so it stays out of the image.

```dockerfile
FROM node:22-slim
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY schema.ts migrate.ts server.ts ./
COPY migrations ./migrations
USER node
EXPOSE 8080
CMD ["npm", "start"]
```

Create a `.dockerignore` file to keep local files out of the image:

```plaintext
node_modules
.env
```

#### Create the app and the database

Log in to Fly.io and launch the app with a Managed Postgres database:

```bash
fly auth login
fly launch --db=mpg --no-deploy --internal-port 8080
```

`fly launch` creates the app, writes a `fly.toml` file, creates a Managed Postgres cluster and sets the `DATABASE_URL` secret on the app. `--no-deploy` skips the first deploy, so you can add the migration step first.

IMPORTANT

Managed Postgres is billed monthly. Check the Postgres line in the launch summary before you confirm. The Basic plan costs $38 a month, and the [Developer plan](https://docs.fly.io/postgres/developer-plan) costs $4. flyctl lets you change the plan in the Fly.io web UI before it creates anything.

`fly launch` prints the `DATABASE_URL` value. Save it for running Drizzle Studio from your machine later.

#### Run migrations before each release

Add a [release command](https://docs.fly.io/reference/configuration/#run-one-off-commands-before-releasing-a-deployment) to the generated `fly.toml`. Fly.io runs it on a temporary Machine with the new image before it starts the app. If the migration fails, the deploy stops and the running version stays up.

```toml
[deploy]
  release_command = "npm run migrate"
```

#### Deploy

```bash
fly deploy
```

The deploy log shows `release_command ... completed successfully` once the migration has run.

#### Verify your setup

Open the app in your browser:

```bash
fly apps open
```

You should see the example row:

```json
[{"id":1,"body":"Hello from Fly.io"}]
```

Run `fly deploy` again. The migration runs again, but there is nothing new to apply, and the page shows the same single row.

If the page returns `Database unavailable`, check the app logs:

```bash
fly logs --no-tail
```

## Browse your database with Drizzle Studio

Managed Postgres is only reachable from your Fly.io private network. To use [Drizzle Studio](https://orm.drizzle.team/drizzle-studio/overview) or `drizzle-kit migrate` from your machine, open a proxy with flyctl.

#### Start the proxy

Find your cluster ID and start the proxy. Keep it running in a separate terminal.

```bash
fly mpg list
fly mpg proxy <cluster-id>
```

The proxy listens on `localhost:16380`.

#### Setup connection string variable

Create a `.env` file in the root of your project. Use the `DATABASE_URL` that `fly launch` printed, and replace the host with `localhost:16380`. Add `.env` to your `.gitignore` so the password stays out of git.

```plaintext
DATABASE_URL=postgresql://fly-user:password@localhost:16380/fly-db
```

#### Run Drizzle Studio

```bash
npx drizzle-kit studio
```

Open the link that Drizzle Studio prints, and you should see the `messages` table with the example row.
