In the rare case where it's preferable to dynamically generate a query from TypeScript, the `Client` instance provides a few methods that it also uses under-the-hood for the generated Postgres function wrappers.

#### Type safety

These methods are *not* type-safe by default. If you use them, you'll have to manually provide a return type. For example, `queryRowList<User>()` will return an array of `User` objects, and only you can guarantee that it's the correct type.

This is not ideal in many cases. You may need to update this callsite when the schema is changed in the future, which you may forget to do, and now you have a bug. For this reason, it's generally not recommended to use these methods except when absolutely necessary. Much of the time, it's a sign that you're not using Postgres functions to their full potential, and therefore a code smell.

#### Security

To ensure your dynamic queries are safe from SQL injection attacks, you must use our `sql` tagged template literal to define the query. See the page on [SQL Templating](./sql-templating) for more information.


#### Query streaming

Some of the methods support query streaming, a feature that allows you to read the result rows one by one without having to load the entire result set into memory. This allows for faster time-to-first-byte and lower memory usage.

To enable query streaming, use the `for..await` syntax pattern instead of using `await` on the return value.

```typescript
import { sql } from 'pg-nano';
import { User } from './sql/schema';
import { client } from './client';

for await (const row of client.queryRowList<User>(sql`SELECT * FROM users LIMIT 100`)) {
  console.log(row);
}
```

## Client Methods

### query(sql)

Execute one or more statements, returning an array of [`Result`](https://github.com/pg-nano/pg-nano/blob/6b4813742245d52eb699caab105b7be00d83631d/packages/pg-native/src/result.ts#L5-L12) objects (one per statement).

*This method supports query streaming.*

```typescript
import { sql } from 'pg-nano';
import { client } from './client';

const results = await client.query(sql`
  INSERT INTO users (name, email) VALUES ('John Doe', 'john@example.com');
  UPDATE products SET stock = stock - 1 WHERE id = 123;
`);

console.log(`${results.length} statements executed`);
```

### queryRowList(sql)

Execute one statement that returns multiple rows.

*This method supports query streaming.*

```typescript
import { sql } from 'pg-nano';
import { client } from './client';
import { User } from './sql/schema';

const users = await client.queryRowList<User>(sql`
  SELECT * FROM users WHERE active = true
`);
console.log(`Found ${users.length} active users`);
```

### queryValueList(sql)

Execute one statement that returns multiple rows, each with a single column value. If any row has more than one column, the method will throw an error.

*This method supports query streaming.*

```typescript
import { sql } from 'pg-nano';
import { client } from './client';

const userIds = await client.queryValueList<number>(sql`
  SELECT id FROM users WHERE active = true
`);
console.log(`Found ${userIds.length} active users`);
```

### queryRow(sql)

Execute one statement that returns a single row. If the statement returns no rows, the method will return `null`. If the statement returns multiple rows, the method will throw an error.

```typescript
import { sql } from 'pg-nano';
import { client } from './client';
import { User } from './sql/schema';

const user = await client.queryRow<User>(sql`
  SELECT * FROM users WHERE id = ${sql.val(userId)} LIMIT 1
`);
console.log(`Found user: ${user.name}`);
```

### queryValueOrNull(sql)

Execute one statement that returns a single column value. If the statement returns no rows, the method will return `null`. If the statement returns multiple rows, the method will throw an error.

```typescript
import { sql } from 'pg-nano';
import { client } from './client';

const userId = await client.queryValueOrNull<number>(sql`
  SELECT id FROM users WHERE username = ${sql.val(username)} LIMIT 1
`);
console.log(userId ? `User found with ID: ${userId}` : 'No user found');
```

### queryValue(sql)

Execute one statement that returns a single column value. If the statement returns no rows, the method will throw an error. If the statement returns multiple rows, the method will throw an error. If the statement returns a single row with multiple columns, the method will throw an error.

```typescript
import { sql } from 'pg-nano';
import { client } from './client';

const count = await client.queryValue<number>(sql`
  SELECT COUNT(*) FROM users
`);
console.log(`Total users: ${count}`);
```

## Options

Each method also accepts an optional `options` parameter. 

### signal: AbortSignal

This allows you to cancel a query early. When aborted, the client uses libpq's [PQcancel](https://www.postgresql.org/docs/current/libpq-cancel.html) to request that Postgres abandon processing of the current command.

```typescript
import { sql } from 'pg-nano';
import { client } from './client';
import { User } from './sql/schema';

const abortController = new AbortController();

// Cancel the query after 5 seconds
setTimeout(() => abortController.abort(), 5000);

const users = await client.queryRowList<User>(
  sql`SELECT * FROM users WHERE active = true`,
  { signal: abortController.signal }
);
```
