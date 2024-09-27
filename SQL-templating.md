> [!IMPORTANT]
> SQL templating is only intended for edge cases where using Postgres functions directly is impossible or at least very inconvenient. In most cases, it's recommended to use Postgres functions directly.

pg-nano comes with a built-in SQL templating library that allows for dynamic queries.

```ts
import { sql } from 'pg-nano'

const adultUsersQuery = sql`
  SELECT * FROM users WHERE age >= 18
`
```

To embed values within a query, you must wrap them with one of the `sql` methods.

#### Nesting

Queries defined with `sql` can be nested within other `sql` queries. This allows for powerful composition of queries. It can also make complex queries easy to read and maintain, especially when subqueries are used.

#### Multiple statements

When a `sql` query has more than one statement in it, they're executed in a single transaction, [unless](https://www.postgresql.org/docs/current/protocol-flow.html#PROTOCOL-FLOW-MULTI-STATEMENT) explicit `BEGIN`/`COMMIT` commands are used.

## Methods

### sql.val(value)

Wrap a JS value to be used in the query as a “literal”. When the template is stringified, the given JS value is escaped using libpq's [`PQescapeLiteral`](https://www.postgresql.org/docs/current/libpq-exec.html#LIBPQ-PQESCAPELITERAL) function, ensuring there's no risk of SQL injection.

The returned value is called a `SQLToken`, which can be used in a `sql` template.

```ts
import { sql } from 'pg-nano'

// Assume this is only known at runtime.
const age = 50

const users = await client.queryRowList(sql`
  SELECT * FROM users WHERE age >= ${sql.val(age)}
`)
```

### sql.id(...names)

Wrap an identifier (the name of a column, table, or other database object) to be used in the query. The identifier is properly escaped with libpq's [`PQescapeIdentifier`](https://www.postgresql.org/docs/current/libpq-exec.html#LIBPQ-PQESCAPEIDENTIFIER) function.

If you provide multiple names, they are joined with a dot and escaped individually.

```ts
import { sql } from 'pg-nano'

// Assume these are only known at runtime.
const tableName = 'users'
const columnName = 'id'
const columnValue = 1

const user = await client.queryRow(sql`
  SELECT * FROM ${sql.id(tableName)} WHERE ${sql.id(columnName)} = ${sql.val(columnValue)}
`)
```

### sql.unsafe(string)

To help prevent accidental SQL injection, arbitrary syntax must be wrapped with `sql.unsafe()`.

In some cases, you may need a conditional syntax. You can pass an empty string directly when your condition is false, without wrapping it in `sql.unsafe()`.

```ts
import { sql } from 'pg-nano'

// Assume this is only known at runtime.
const limit = 1

const users = await client.queryRowList(sql`
  SELECT * FROM users ${limit != null ? sql.unsafe(`LIMIT ${limit}`) : ''}
`)
```

In the previous example, it would actually be safer to nest a `sql` template instead of using `sql.unsafe()`. You should always avoid value interpolation with `sql.unsafe()` unless you know the value is safe.

```ts
import { sql } from 'pg-nano'

// Assume this is only known at runtime.
const limit = 1

const users = await client.queryRowList(sql`
  SELECT * FROM users ${limit != null ? sql`LIMIT ${sql.val(limit)}` : ''}
`)
```

### sql.join(separator, list)

Join an array of `sql` templates or tokens with a separator. This is useful for dynamic lists of conditions, columns, etc.

The `separator` can be any `SQLToken`, `SQLTemplate`, or a simple string that is known to be safe (e.g. a space, a comma, etc).

```ts
import { sql } from 'pg-nano'

const conditions = [
  sql`status = 'active'`,
  sql`age >= ${sql.val(18)}`,
  sql`age <= ${sql.val(30)}`,
]

const users = await client.queryRowList(sql`
  SELECT * FROM users WHERE ${sql.join(sql.unsafe(' AND '), conditions)}
`)
```
