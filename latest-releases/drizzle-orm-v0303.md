---
url: https://orm.drizzle.team/docs/latest-releases/drizzle-orm-v0303
title: "Drizzle Orm V0303"
description: ""
access_date: 2026-12-20T09:21:11.491Z
current_date: 2026-12-20T09:21:11.491Z
---

## DrizzleORM v0.30.3 release

## New Features

- Added raw query support (`db.execute(...)`) to batch API in Neon HTTP driver

To get started with Neon and Drizzle follow the [documentation](../connect-neon.md)

## Fixes

- Fixed `@neondatabase/serverless` HTTP driver types issue ([#1945](https://github.com/drizzle-team/drizzle-orm/issues/1945), [neondatabase/serverless#66](https://github.com/neondatabase/serverless/issues/66))
- Fixed sqlite-proxy driver `.run()` result

To get started with SQLite proxy driver and Drizzle follow the [documentation](../sqlite/connect-drizzle-proxy.md)
