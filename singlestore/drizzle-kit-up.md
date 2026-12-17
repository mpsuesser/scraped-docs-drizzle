---
url: https://orm.drizzle.team/docs/singlestore/drizzle-kit-up
title: "Drizzle Kit Up"
description: ""
access_date: 2026-12-17T17:47:51.826Z
current_date: 2026-12-17T17:47:51.826Z
---

## drizzle-kit up

This guide assumes familiarity with:

- Get started with Drizzle and `drizzle-kit` - [read here](https://orm.drizzle.team/docs/singlestore/get-started)
- Drizzle schema fundamentals - [read here](sql-schema-declaration.md)
- Database connection basics - [read here](connect-overview.md)
- Drizzle migrations fundamentals - [read here](migrations.md)
- Drizzle Kit [overview](kit-overview.md) and [config file](drizzle-config-file.md)
- `drizzle-kit generate` command - [read here](drizzle-kit-generate.md)

`drizzle-kit up` command lets you upgrade drizzle schema snapshots to a newer version. It’s required whenever we introduce breaking changes to the json snapshots of the schema and upgrade the internal version.

---

`drizzle-kit up` command requires you to specify both `dialect` and database connection credentials, you can provide them either via [drizzle.config.ts](drizzle-config-file.md) config file or via CLI options

With config file

As CLI options

```ts
// drizzle.config.ts
import { defineConfig } from "drizzle-kit";

export default defineConfig({
  dialect: "singlestore",
});
```
```shell
npx drizzle-kit up
```

### Multiple configuration files in one project

You can have multiple config files in the project, it’s very useful when you have multiple database stages or multiple databases on the same project:

```shell
npx drizzle-kit migrate --config=drizzle-dev.config.ts
npx drizzle-kit migrate --config=drizzle-prod.config.ts
```

```plaintext
📦 <project root>
 ├ 📂 drizzle
 ├ 📂 src
 ├ 📜 .env
 ├ 📜 drizzle-dev.config.ts
 ├ 📜 drizzle-prod.config.ts
 ├ 📜 package.json
 └ 📜 tsconfig.json
```

### Extended list of configurations

We recommend configuring `drizzle-kit` through [drizzle.config.ts](drizzle-config-file.md) file, yet you can provide all configuration options through CLI if necessary, e.g. in CI/CD pipelines, etc.

|  |  |  |
| --- | --- | --- |
| `dialect` | `required` | Database dialect you are using. Can be `postgresql`, `mysql`, `sqlite`, or `singlestore` |
| `out` |  | Migrations folder, default=`./drizzle` |
| `config` |  | Configuration file path, default= `drizzle.config.ts` |

```shell
npx drizzle-kit up --dialect=singlestore
npx drizzle-kit up --dialect=singlestore --out=./migrations-folder
```

![](https://orm.drizzle.team/_astro/up_mysql.FpcTUeNG_Z1yslYF.webp)
