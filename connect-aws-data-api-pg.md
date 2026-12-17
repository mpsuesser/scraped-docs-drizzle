---
url: https://orm.drizzle.team/docs/connect-aws-data-api-pg
title: "Connect Aws Data Api Pg"
description: ""
access_date: 2026-12-17T09:36:01.084Z
current_date: 2026-12-17T09:36:01.084Z
---

## Drizzle <> AWS Data API Postgres

This guide assumes familiarity with:

- Database [connection basics](connect-overview.md) with Drizzle
- AWS Data API - [website](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/data-api.html)

Connect with Drizzle Postgres, the driver that ships inside `drizzle-orm`. It calls the Data API over `fetch` and signs requests itself, so you don’t install the AWS SDK. You can also use the `drizzle-orm/aws-data-api/pg` driver with the AWS SDK, see [Other drivers](#other-drivers).

## Drizzle Postgres driver

Connect to Aurora Postgres through the AWS Data API with `drizzle-orm/postgres/aurora`. You don’t install the AWS SDK.

#### Step 1 - Install packages

```shell
npm i drizzle-orm@rc
npm i -D drizzle-kit@rc
```

#### Step 2 - Initialize the driver and make a query

```typescript
import { drizzle } from 'drizzle-orm/postgres/aurora';

// resourceArn and secretArn are required. The region comes from resourceArn.
// Credentials come from the AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY and
// AWS_SESSION_TOKEN environment variables, or from the \`credentials\` option.
const db = drizzle({ connection: {
  database: process.env['DATABASE']!,
  secretArn: process.env['SECRET_ARN']!,
  resourceArn: process.env['RESOURCE_ARN']!,
}});

await db.select().from(...);
```

## Other drivers

### AWS SDK

This guide assumes familiarity with:

- AWS SDK - [website](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-client-rds-data/)

The [Drizzle Postgres driver](#drizzle-postgres-driver) calls the Data API without the AWS SDK.

#### Step 1 - Install packages

```shell
npm i drizzle-orm@rc @aws-sdk/client-rds-data
npm i -D drizzle-kit@rc
```

#### Step 2 - Initialize the driver and make a query

```typescript
import { drizzle } from 'drizzle-orm/aws-data-api/pg';

// These three properties are required. You can also specify
// any property from the RDSDataClient type inside the connection object.
const db = drizzle({ connection: {
  database: process.env['DATABASE']!,
  secretArn: process.env['SECRET_ARN']!,
  resourceArn: process.env['RESOURCE_ARN']!,
}});

await db.select().from(...);
```

If you need to provide your existing driver:

```typescript
import { drizzle } from 'drizzle-orm/aws-data-api/pg';
import { RDSDataClient } from '@aws-sdk/client-rds-data';

const rdsClient = new RDSDataClient({ region: 'us-east-1' });

const db = drizzle({
  client: rdsClient,
  database: process.env['DATABASE']!,
  secretArn: process.env['SECRET_ARN']!,
  resourceArn: process.env['RESOURCE_ARN']!,
});

await db.select().from(...);
```
