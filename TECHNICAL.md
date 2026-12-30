# How Savy works

This document is for people working on Savy itself. It explains how each part of the framework works inside: the design decisions, the trade-offs, the protocols it speaks and what things cost. The source files keep very few comments; this is where the explanations live.

For how to *use* Savy, see `README.md` and the docs site in `docs/`.

Savy is a full-stack web framework for Dex: routes, controllers, models, migrations, queues, events, notifications and broadcasting. Each part keeps to familiar names and shapes, so that someone who has built a web app before can guess how it behaves.

## Contents

- [Foundation: the application](#foundation-the-application)
- [Configuration and the environment](#configuration-and-the-environment)
- [Routing](#routing)
  - [Testing](#testing)
- [HTTP](#http)
- [Database](#database)
  - [The connection pool](#the-connection-pool)
  - [The query builder](#the-query-builder)
  - [Relationships](#relationships)
  - [Schema and migrations](#schema-and-migrations)
- [Validation](#validation)
- [Authentication: Warden](#authentication-warden)
- [Cache and rate limiting](#cache-and-rate-limiting)
- [Queues](#queues)
- [Events](#events)
- [Broadcasting](#broadcasting)
- [Mail](#mail)
- [Notifications](#notifications)
- [File storage](#file-storage)
- [Encryption](#encryption)
- [Hashing](#hashing)
- [Task scheduling](#task-scheduling)
- [Support helpers](#support-helpers)

---

## Foundation: the application

`foundation/app.dx`

An app describes itself in `bootstrap/app.dx` with a `Builder`. `configure()` starts an empty builder and each `with...` method returns a new builder with one list of steps filled in:

| Method | What the steps are |
| --- | --- |
| `withConfig` | the files in `config/`, which call `config.set` |
| `withRouting` | the route files |
| `withMigrations` | `database/migrations.dx` |
| `withSeeders` | the seeders `db:seed` runs |
| `withJobs` | `app/jobs.dx`, which registers queue jobs |
| `withSchedule` | the scheduled tasks |
| `withBroadcasting` | `routes/channels.dx`, which says who may join which channels |
| `withEvents` | `app/events.dx`, which registers listeners |

`create()` boots the app in a fixed order:

1. Load `.env`.
2. Run the config steps.
3. Open the database connection, but only if `database.default` is set.
4. Connect the queue, the cache, broadcasting and mail, and register the notification job.
5. Register the routes, then the broadcasting endpoints, then the channel authorizers.
6. Register migrations, jobs, event listeners and the schedule.

`Application.run()` reads the command line. With no arguments it serves: it applies `app.server_mode` (`threads`, `inline` or `uring`) and `app.threads`, starts the broadcasting server (when one is configured), the queue workers (unless `queue.in_process` is false or the driver is `sync`) and the schedule (unless `schedule.in_process` is false or nothing is scheduled), and then the HTTP server on `app.port` (8000 by default). Otherwise the first argument is a command: `migrate`, `migrate:rollback`, `migrate:reset`, `migrate:fresh`, `migrate:status`, `db:seed`, `route:list`, `queue:work` (with `--queue=`, else `queue.names`, and `--stop-when-empty`), `queue:failed`, `queue:retry [id]`, `queue:clear`, `cache:clear`, `event:list`, `key:generate`, `schedule:run`, `schedule:work` and `schedule:list`; any other name runs the app's own command of that name, added with `commands.add` in `routes/console.dx`.

Two details:

- `schedule:run` sleeps for 100 ms after starting the due tasks. Each task runs on its own thread, and the pause lets those threads start before the process exits.
- `key:generate` writes a new `APP_KEY` into `.env` only when the key is empty or missing. If one is already set it is kept, and the new key is only printed, because anything encrypted with the old key could not be read again.

## Configuration and the environment

`config/config.dx`, `support/env.dx`

Configuration is one flat map of strings keyed by dotted names, such as `app.name` or `database.connections.sqlite.database`. The config files call `config.set` while the app boots. Nothing should call it once requests are being served, since the map is not locked. `config.get`, `config.integer` and `config.boolean` read it with a fallback; `config.boolean` is true only for the text `"true"`.

`env.load` reads a `.env` file into the values `env.get` falls back to. It skips blank lines and `#` comments, accepts an `export ` prefix, strips matching single or double quotes, and cuts an unquoted value at ` #`. A variable already set in the process environment wins over the file, so a deployment can override any value without editing it. `env.boolean` accepts `true`, `1`, `yes` and `on`. `env.set` records a value that wins over both, which is how a test suite points the app at its own database before it boots.

## Routing

`routing/route.dx`

Routes are kept in a list as they are registered: method, full path and handler. `route.group(prefix, middleware, body)` pushes a group onto a stack, runs `body`, and pops it again. When a route is added inside groups, its path gets every group's prefix and its handler is wrapped in every group's middleware, innermost group first, so the outermost group's middleware runs first. Middleware is a function `fn(req, next): HttpResponse`; wrapping is done once, at registration, not per request.

`route.serve` hands every route to Dex's `http` module and starts listening. Each handler is wrapped in `rescued`: an exception that escapes a handler, such as a database error, is printed with the method and path and answered with a 500 JSON error, rather than ending the server.

`route.guard(check)` builds a `Guarded<C>`, a small router whose handlers take a second argument, the context `check` returns for the request (typically the signed-in user). If `check` returns null the request is answered 401 and the handler never runs. A guarded router can take a prefix and extra middleware, which wrap the guard.

### Testing

`testing/http.dx`

`route.dispatch(req)` answers an `http.HttpRequest` the way the server would: it walks the routes in registration order, matches the method and the path segment by segment (a `:name` segment takes any one non-empty segment and fills `req.params`), and calls the handler wrapped as `serve` wraps it, in the middleware around everything and in `rescued`. A path nothing matches goes to the fallback, then to the server's own 404 body. `savy/testing/http` builds the request from a path, query string, JSON body, bearer token and header block, dispatches it, and returns a `TestResponse` with `assertStatus`, `json()` and a case-insensitive `header(name)`. Nothing listens on a port, so a test runs its requests one after another in its own process.

## HTTP

### Requests

`http/request.dx`

`request.all(req)` is the request's input as one JSON object: the body, read as a form when the content type is `x-www-form-urlencoded` and as JSON otherwise, plus the query string's values for keys the body does not have. `input`, `has` and the validator are built on it. `query` reads only the query string. Form decoding turns `+` into a space and `%XX` into a byte. `bearerToken` is the text after `Bearer ` in the `Authorization` header.

### Responses

`http/response.dx`

Small helpers that JSON-encode a body with the right status: `ok`, `created`, `noContent`, `badRequest`, `unauthorized`, `forbidden`, `notFound`, `redirect` and the general `send(status, body)`.

### Resources

`http/resource.dx`

API resources: the JSON shape of a model. A resource file defines a `make` function that shapes one row. `resource.collection(rows, make)` maps it over rows. `resource.paginated(page, make)` maps it over a page's rows and keeps the page's position and links.

```dex
return response.ok(resource.paginated(User.query().paginate(req, 15), UserResource.make))
```

### HTTP client

`http/client.dx`

An outgoing HTTP client. `client.request()` starts a `PendingRequest`; each method (`withHeader`, `withToken`, `accept`, `timeout`, `retry`, `asForm`) returns a new one, and `get`, `post`, `put`, `patch` and `delete` send it.

```dex
let res: client.Response = client.request().withToken(apiKey).timeout(5).retry(3, 200).get(url)
```

Bodies are sent as JSON unless `asForm()` was called, in which case they are form encoded. `retry(times, sleepMs)` sends the request up to `times` times in all, trying again only when it could not connect (status 0) or the server answered 5xx, and waiting `sleepMs` between tries. The `Response` reports `successful`, `failed`, `clientError` and `serverError`, decodes `json()`, and finds headers case-insensitively.

## Database

### The connection pool

`database/connection.dx`, `database/db.dx`

Queries run on a pool of connections, opened as they are needed, up to the connection's `pool` setting (10 by default). The pool is capped at 15, because Dex keeps at most 16 connections open in a process.

Each statement takes a free connection when it is prepared and gives it back when it is finalized. So requests on different threads query at once instead of queueing behind one connection. A connection is only ever used by one thread at a time. The pool records which connection each statement handle belongs to. `finalize` removes that record before it frees the handle, because Dex hands a freed handle to the next `prepare` straight away; done the other way round, a thread could read the record of another thread's new statement, give back the wrong connection and lose its own.

`acquire` picks a connection in this order:

1. inside a transaction, the connection the transaction pinned;
2. otherwise a new connection, while the pool has room;
3. otherwise the next connection given back to the `free` channel, waiting for one if all are busy.

The wait always ends, because no query in Savy prepares a statement while another of its own is still open.

`connection.transaction(step)` takes one connection, pins it, and runs `step` between `BEGIN` and `COMMIT`, rolling back if `step` throws. While it is pinned, every statement in the process runs on that connection. That makes it right for commands such as `migrate`, but not for use inside requests.

On SQLite, Savy sets:

- `journal_mode = WAL` (configurable), once, on the first connection. WAL lets any number of readers run beside a writer, and the mode is stored in the database file, so connections opened later find it already set.
- `busy_timeout = 5000` on every connection, so a write waits for another writer instead of failing at once.
- `synchronous = NORMAL`, which syncs at checkpoints rather than on every commit. Under WAL this is safe against a crash of the app, though not of the machine.
- `foreign_keys = ON`.

For Postgres and MySQL the DSN is built from the connection's `host`, `port`, `database`, `username` and `password` settings.

`prepare` compiles a dexqu query and binds its arguments by type (integers, reals, text, booleans as 0/1, null). A caller steps it with `db.next`, reads rows with `db.fill`, and must release it with `connection.finalize`, which also returns its connection. `scalar` reads the first column of the first row as a number (a `COUNT(*)` or an id); `run` executes a statement and returns how many rows it changed.

`db.dx` is the facade apps use: `db.connect`, `db.statement` for SQL that returns no rows (it throws when the database rejects it), `db.model(sample, table)` to start a typed query and `db.table(name)` to start one over plain rows.

`texts(sql, width)` runs raw SQL and returns each row's first `width` columns as text, row after row; the plain-row query reads a table's columns with it. A transaction whose `COMMIT` fails is rolled back and throws.

MySQL has no `RETURNING`, so `insert` reads the new id with `LAST_INSERT_ID()` on the connection that ran the insert, Warden's tokens go through it, and the database cache reads a counter back after its upsert. The database queue cannot claim jobs with one `UPDATE ... WHERE id IN (SELECT ... FROM jobs)` there, as MySQL refuses a subquery on the table being updated, so it reads the due ids and claims each with a conditional update: whichever worker's update changes the row has the job. A plain-row query reads MySQL's `column_type`, as `boolean()` is `tinyint(1)` there.

### The query builder

`database/query.dx`

`Query<T>` is the query builder over [dexqu](https://github.com/ensamuel7/dex-modules), reading rows into the type `T`. `model` starts one from a sample, an empty struct whose fields are the columns:

```dex
db.model(User {}).where("email", email).first()
```

The table is, by default, the struct's name in snake_case with the last word made plural (`strings.table`: `BlogPost` is `blog_posts`, `Person` is `people`), unless `model`'s second argument names one. The plural rules cover the common cases: a short list of words that stay the same (`data`, `news`) and irregulars (`person`, `child`), then `-ies` after a consonant and `y`, `-es` after `s`, `x`, `z`, `ch` or `sh`, otherwise `-s`.

**The core.** Dex compiles a generic struct's methods again for each type they are used with, so everything that does not depend on `T` lives in a plain `Core`: the table, fields and tags, constraint, clauses, relationships to load, the model's name for error messages, whether `T` has `createdAt` and `updatedAt` for `create` and `update` to fill, and the struct's fields as `model` read them with `reflect`. The core builds every statement, runs the checks and the writes, and works out a page. `Query<T>` adds the sample, how a result row becomes a `T` and the model's relations function; each of its methods hands the work to the core and only reads rows into `T`. It holds its core in a one-element array, so a copy of the query retains one reference rather than each of the core's strings and arrays. An app with a few hundred models and read shapes generates less than half the C it did when each `Query<T>` carried the whole builder.

**What is worked out once.** `model` keeps each model's core by type and table, so `reflect` and the field filtering run on its first query only. A read keeps the select list it renders, keyed by the SQL dialect, model, table and alias, whether there are joins, and the projection (`select()` and `selectRaw` change it); later reads of the same shape put the kept text in the SELECT rather than snake-casing and rendering every column again. Neither depends on the database, only on the struct and the query, so nothing is ever cleared; values are bound in the WHERE clause and never kept. Past 4,096 projections a new one is rendered each time rather than kept. `DB.table` reads its columns from the live schema and renders its list each time.

**Plain rows.** `table(name)` queries a table without a model: a `Table` over the same core, whose rows are JSON objects of every column. Dex has no array of `json.Value`, so each row is read as its JSON text into a `Row`, and `get` joins them and decodes the array once. The columns and their kinds (int, real, bool or text) come from `pragma_table_info` on SQLite and `information_schema.columns` in the current schema on Postgres, the first time a table is named, and are cached for the life of the process. A table name may hold only letters, digits and underscores, as it is written into that lookup. A column `select` left out is omitted from the row, rather than given as null. `paginate` encodes the page without its rows (a `Paging`, which holds a page's fields in the order a `Page` does) and puts the joined rows in front of the rest.

Each field reads the column that is the snake_case of its name (`isAdmin` reads `is_admin`), or the column its `db` tag names. A field tagged `db:"-"`, such as a relationship's, is not selected.

**Immutability.** Every method returns a new query and leaves its receiver alone. A base query can be kept and narrowed two different ways. The conditions and eager constraints are copied element by element (`copied`, `copiedConstraints`), not with `xs[:]`: a slice copy does not retain the struct and enum values it holds, so when the narrowed query is released its conditions would be freed under the new one. No SQL exists until the query runs; it is built then from the fields, the table and the query's constraint.

**Constraints.** What narrows a query (selected columns, conditions, order, limit, offset, and nested relationship names) lives in a separate `Constraint` value that names no table. That separation is what lets a constraint be built once and carried to a relationship's query:

```dex
query.newConstraint().select(["id", "user_id", "title"]).orderBy("title")
```

`Constraint.over(base)` applies one constraint on top of another: its conditions are added to the base's, and its columns, order, limit and offset replace the base's when it has them. `Query.constrained(c)` uses it, and also adds the constraint's nested `with` names.

**Conditions.** `where<V>(column, value)` binds the value with its own type, so it is never written into the SQL. The column may carry an operator after it, `where("created_at >=", from)`; alone it means `=`. The operator is one of `= != <> < <= > >= like ilike not like not ilike`, and the column is letters, digits, `_` and `.`; anything else throws. A null value means IS NULL for `=` and IS NOT NULL for `!=`. `ilike` is ILIKE on Postgres and LIKE elsewhere. `whereAny(["name ilike", "email ilike"], value)` matches when any of them does, and `whereIn(column, values)` compares with a list. `whereExpr` takes a `savy/database/sql` expression, for what `where` cannot say. Raw SQL names its bindings, `:team`, from a `json.Value` object.

**Selecting columns.** `select(names)` limits the columns read. Every field still keeps its place in the generated projection, because `db.fill` reads columns in order; a field whose column was not named is selected as `NULL` and reads as empty. Naming a column the model does not have throws. When relationships are being loaded, `id` is added to the selection automatically, since relationships are loaded by the rows' ids. `keeping(column)` adds a column to an existing selection; a relationship uses it to keep the key it groups rows by.

**Reading.** `get`, `first`, `find(id)`, `count` and `exists`. `count` counts the table with its conditions only, without columns or order.

**Pagination.** `paginate(req, perPage)` reads the page named by `?page=`. It costs two queries, the count and the page, and loads relationships for that page's rows only. It returns a `Page<T>` with the usual paginator fields: the rows, `currentPage`, `perPage`, `total`, `lastPage`, `from`, `to`, and the first, last, next and previous page URLs. A page past the last has no rows, and next and previous are null where there is none.

**Writing.**

- `insert(values)` adds one row from a JSON object of column values and returns its id. It uses `RETURNING id`, which answers a row whenever the insert succeeds; so getting no row back is treated as a failure (such as a unique violation) on every driver.
- `create(values)` inserts and reads the row back. If the model has `createdAt` and `updatedAt` fields, `created_at` and `updated_at` are set to now, unless the values already set them. `update` sets `updated_at` the same way.
- `updateOrFail(id, values)` and `deleteOrFail(id)` change one row by key, answering 404 when it is missing, as `findOrFail` reads one.
- `update(values)` and `delete()` change the rows the query's conditions match. A query with no condition is refused, because dexqu refuses to build an `UPDATE` or `DELETE` without a `where()`, so a forgotten `where` cannot rewrite or empty the table.

Values in an object literal are turned into dexqu values by kind: null, boolean, integer (a number with no `.` or exponent), real, or text.

- `upsert(values, uniqueBy, update)` takes one row or an array of rows, `ON CONFLICT (uniqueBy) DO UPDATE` (`ON DUPLICATE KEY UPDATE` on MySQL, which ignores the target and uses every unique key). With no update columns named, every inserted column outside `uniqueBy` is overwritten.
- `setRaw(column, sql)` makes the next `update` set a column to SQL, `NOW()` or `boots + 1`. It is a separate call, not a marker inside the values, so no value from a request can ever be read as SQL. The column must be a plain name.

**Joins, groups and raw SQL.** These live in a `Clauses` value beside the constraint, since a relationship's constraint should not carry them: each join as its kind, table and `ON` text, the `GROUP BY` expressions, the `HAVING` conditions and the raw sets. `join(table, first, op, second)` takes the table, two columns and the operator between them; with two arguments, the second is the whole `ON` condition, which is how a compound condition is written without a closure. The operator is checked against the comparison operators, so it cannot carry SQL. Once a query has a join, the model's plain fields are read through its table's alias (the last word of the table given to `DB.model`), as are `find`'s id, so a joined table's `id` or `name` never clashes. `selectRaw("expr as field")` replaces one field's tag, the expression after the last ` as `, and throws when no field has that name. `count()` on a grouped query selects the group expressions inside the counted subquery, so it counts groups. Raw orders are kept in the constraint's order list marked `RAW `, so they keep their place among the others.

**Expressions.** `database/sql.dx` is the module apps write expressions with, so they never import dexqu: an `sql.Expr` holds a dexqu expression and the name `getAs` reads it into, its `.as` alias or a column's last part. `selectExpr` keeps the expressions and their names in the `Clauses` (`picks`, `pickNames`); `whereExpr`, `groupByExpr` and `having` add theirs to the conditions, groups and havings. One method cannot take both a column name and an expression: Dex has no union of `string` and a struct, and `reflect.typeName` takes only structs, so a generic `select<V>` could tell them apart only by encoding the value, where a `json.Value` could pass for an expression. Hence the `Expr` suffix wherever the plain name takes columns.

`getAs<R>(shape)` builds the query's own `FROM`, joins, conditions, groups, order and limit, and a select list in the order of `R`'s fields, as `db.fill` reads by position: for each field the pick whose name is the field's snake_case (or the field's own name or tag), `NULL` for a field tagged `db:"-"`. A field without a pick, a pick without a field, or a pick with no name throws before the query runs. With no picks, each field reads the model's column of its name, through the alias once the query joins. `get` refuses a query with picks, since it reads `T`. `checkNames` lets `orderBy` name a pick. `asTable(name)` turns the query's picks into `(SELECT ...) AS name`, the `source` of a fresh query whose checks against a table are off, for an aggregate over a window function.

`DB.select`, `selectOne`, `scalar` and `affectingStatement` take SQL with `:name` placeholders and an object of bindings. The SQL is rendered through dexqu as a raw expression, so the placeholders come out as `$1` on Postgres and `?` elsewhere, and the bindings are bound, never interpolated. Rows are read into the struct given with `db.fill`, column by column in field order.

A schema change on one pooled SQLite connection (a `CREATE INDEX` through `DB.statement`) was not seen by the next statement prepared on another connection during the tests: an upsert against the new index failed with "ON CONFLICT clause does not match any PRIMARY KEY or UNIQUE constraint". A unique column declared when the table is created works. Not yet explained.

### Relationships

`database/relation.dx`, `database/query.dx`

A model declares its relationships in one `relations` function, one line each (the skeleton's models import `savy/database/query` as `builder`):

```dex
fn relations(r: builder.Relations<User>): void throws Exception {
    relation.hasMany(r, "posts", Post.query().latest())
    relation.belongsToMany(r, "roles", Role.query())
}
```

The model's `query()` passes this function to `Query.relations`, so `with()` can name its relationships.

**How loading works.** `with(names)` records which relationships to load, each with a constraint. After `get()` reads the rows, the query calls the model's relations function once per relationship asked for, passing a `Relations<T>`: the rows, the name asked for, the constraint `with()` gave it, and a shared one-element `found` flag. Every `relation.*` call in the function checks whether it is the one asked for (`asked`); only the matching one does any work, and it sets `found`. If no line answered, the query throws `Call to undefined relationship [name] on model [Model]`.

The relation function loads the related rows for *all* parents with one query (`WHERE foreign_key IN (...)`), so a list of users and their posts costs two queries, never one per user. It then writes each parent's share into the model field of the same name using `reflect.set`. The rows slice is shared with the caller, so each updated row is written back into it in place. If the model has no field of that name, the error says to add one with `db:"-"`.

**Dotted names.** `with(["posts.author"])` loads `posts`, and records `author` as a nested name on the posts' constraint. When the posts are loaded, `constrained` passes that nested name on, so the Post model's own relations function loads the authors: one query per level. `withConstraint(name, c)` loads a relationship narrowed for this query; its columns, conditions and order replace the order the model gave, and nested names `with()` already recorded for it are kept. `load(rows, names)` loads relationships into rows that were already read.

**Reading relationships together.** With more than one relationship to load, `fill` binds each one's loader to its `Relations` and runs each on a thread of its own (`loadAll`), so each query takes its own pooled connection and the rows wait for the slowest rather than the sum. A loader only reads: the helpers in `relation.dx` queue their writes (`assignMany`, `assignOne`) in `Relations.assignments`, and `fill` runs them once every loader has finished, because writing a row while another thread copies it could hand that thread a field just released. Inside a transaction (`connection.inTransaction`) the loaders run one after another on the calling thread, since only its pinned connection sees the transaction's writes.

**Keys.** Keys that are not given are taken from the model names in snake_case:

| Function | Example | Default keys |
| --- | --- | --- |
| `hasMany` | a user's posts | related `user_id` → parent `id` |
| `hasOne` | a user's profile | related `user_id` → parent `id`; the first row the query gives wins |
| `belongsTo` | a post's author | the relationship's name + `_id` (`author_id`) → related `id` |
| `belongsToMany` | a user's roles | pivot table of both model names in alphabetical order (`role_user`), with `user_id` and `role_id` |

Key values are read from rows as text, through the field the column maps to (its `db` tag, or the field whose snake_case is the column).

**Grouping.** `Many<C>` holds related rows grouped by the key of the parent they belong to. `items` holds the rows; `order` lists their positions grouped by key, so each group is a contiguous run of `order`, found through the `starts` and `counts` maps. It is built with a counting sort in two passes: count each key's rows, then place each row at its key's next slot. That is linear, and within a group the rows keep the order the related query gave them. `One<C>` holds one row per key.

For `belongsToMany`, the pivot table is read first (one query), then the related rows (a second query). Each pivot row is one membership: a related row shared by two parents is held once and listed in both groups.

### Schema and migrations

`database/schema.dx`, `database/migrator.dx`, `database/migration.dx`

`schema.create(table, body)` gives `body` a `Blueprint`, which describes the table's columns. A column method (`id`, `string`, `text`, `integer`, `bigInteger`, `boolean`, `double`, `decimal`, `json`, `date`, `timestamp`, `foreignId`, ...) starts a column, and the modifiers after it (`nullable`, `unique`, `index`, `default`, `constrained`, `cascadeOnDelete`, `nullOnDelete`) change that one. The column being described is held in `pending` and moved into the list when the next column starts or the body ends.

```dex
schema.create("users", fn(table: &schema.Blueprint): void {
    table.id()
    table.string("email").unique()
    table.timestamps()
})
```

A column's type is stored abstractly and written per dialect when the table is created, so `id` is `INTEGER PRIMARY KEY AUTOINCREMENT` on SQLite, `BIGSERIAL PRIMARY KEY` on Postgres and `BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY` on MySQL; `json` is `JSONB`, `JSON` or `TEXT`; and so on. `timestamps()` adds nullable `created_at` and `updated_at`. `constrained()` makes a `foreignId` reference a table's `id`, the column without `_id` made plural with `Str.table` (`category_id` references `categories`) unless another table is named; foreign keys are written as table constraints after the columns. A `default` value is written as a quoted literal, which every database reads as the column's type. Indexes are created after the table. Names are quoted with backticks on MySQL and double quotes elsewhere.

`schema.table` alters an existing table: it adds the new columns, changes those marked `change()` (`ALTER COLUMN ... TYPE ... USING` with the nullability and default on Postgres, `MODIFY COLUMN` on MySQL, a table rebuild on SQLite, described below), renames those named by `renameColumn` and drops those named by `dropColumn`. On SQLite it first reads `sqlite_master`: a pooled connection can hold the schema from before another connection altered the table, and SQLite's `DROP COLUMN` and `RENAME COLUMN` then report "no such column" rather than reading it again. `hasTable` asks `sqlite_master` on SQLite and `information_schema.tables` elsewhere, in the current schema only: Postgres lists every schema there, information_schema's own views among them, so `hasTable("columns")` was true on any database.

SQLite's `change()` follows SQLite's documented rebuild (`schema.rebuild`): it reads the table's `CREATE TABLE` text and its index and trigger SQL from `sqlite_master`, splits the column list at top-level commas (outside quotes and parentheses), and replaces the one item whose leading name is the column with the new definition, adding `UNIQUE` when the old one had it. Every other item, the `FOREIGN KEY` table constraints and anything after the closing parenthesis stay byte for byte. It creates `<table>__rebuild` from that text, copies the rows by column name, drops the table, renames the new one with `legacy_alter_table` on (so the rename does not re-check views and triggers against a schema the table is briefly missing from), puts back the `sqlite_sequence` value so an `AUTOINCREMENT` id is never reused, and runs the index and trigger SQL again. The text, not `pragma_table_info`, is the source because it keeps what the pragmas drop: `AUTOINCREMENT`, quoted names, `ON DELETE` actions and table options. Migrations run in `connection.schemaTransaction`, which on SQLite turns `foreign_keys` off before `BEGIN` and runs `PRAGMA foreign_key_check` before `COMMIT`: the pragma is ignored inside a transaction, and with foreign keys on, `DROP TABLE` on a parent deletes its rows through each child's `ON DELETE` action (`defer_foreign_keys` defers the checks but not the actions). A `change()` outside any transaction runs in a `schemaTransaction` of its own; inside an ordinary transaction, on a table another table references, it throws rather than cascade.

An app's `database/migrations.dx` registers each migration, oldest first, with `migration.add(name, up, down)`. The migrator keeps a `migrations` table (created on first use) of names and batch numbers:

- `migrate` applies every migration that has not run, all in one new batch. Each migration's `up` runs inside a transaction.
- `rollback` reverts the last batch, newest migration first; `reset` reverts every batch; `fresh` resets and migrates again.

#### Models following migrations

`database/modelSync.dx`

While a migration runs, `schema.record(true)` has `create`, `table`, `drop`, `dropIfExists` and `rename` note each change as a `schema.Change`: the table, the kind (`create`, `add`, `change`, `drop`, `rename`, `dropTable`, `renameTable`), the column's definition and, for a rename, the old and new names. After the migration commits, `modelSync.apply` replays them on the source of the struct whose `Str.table` name is the table, scanning `app/models/*.dx` (`database.models`). It edits lines, not a syntax tree: the fields are the lines between `struct Name {` and the first `fn` or closing brace, and a field is the column's when it is named for it in snake_case or tagged `db:"column"`.

- `add` inserts `name: type` before the first timestamp field, or after the last field, unless a field for the column is already there; `change` rewrites the type and keeps the tag; `drop` removes the line and the comment lines above it; `rename` renames the field, or the tag when it has one.
- A `create` for a table with no struct writes a new file named for the singular of the table, the word whose `Str.plural` is the table's last word.
- Types follow the column: `id` and `bigInteger` are `long`, `integer` is `int`, `boolean` is `bool`, `double` and `decimal` are `double`, everything else `string`; nullable makes it optional, except `created_at` and `updated_at`, which are nullable only for the insert that sets them.

It runs only when `app.env` is not `production` and the models folder exists, so a deployed binary never writes source. `database/synced-migrations` (`database.synced`) holds the migrations already applied to the models. It is started with every migration the app has at that moment, which the hand-written models are taken to have, so a fresh database migrating from nothing replays none of them; a migration in it is not applied again, which is what keeps `migrate:fresh`, a new clone or a second machine from replaying every change. `rollback` applies the reverted migration's `down` changes and takes it off the list; `reset` and `fresh` leave both the models and the list alone.

`models:check` reads each model's table through `database/inspect.dx` and lists the columns no field reads. `models:sync` offers each of those columns, and a model for each table with an `id` that has none, one question at a time on stdin: `y` adds the field (typed by `inspect.fieldType`) or writes the model file, `n` appends `table.column` or `table` to `database/skipped-columns` (`database.skipped`), which is never offered again, and any other answer, an empty line at the end of input among them, skips it for this run only. Savy's own tables (the queue's, the cache's, notifications, warden's tokens, roles and permissions) are never offered. `--check` prints the questions and writes nothing. `inspect.columns` describes a table from `pragma_table_info` and `pragma_foreign_key_list` on SQLite and `information_schema` elsewhere: each column's type, length, nullability, whether it has a default, and the table a foreign key references.

#### Generators

`console/make.dx`

`make:migration`, `make:model`, `make:controller`, `make:repository` and `make:resource` write files from line lists, as `make:request` does, and throw rather than overwrite. Each folder is a config key (`database.migrations`, `database.models`, `database.repositories`, `http.controllers`, `http.resources`), and the generated imports are built from the same keys. A migration's stamp is `time.format(time.unixNow(), "%Y_%m_%d_%H%M%S")`, moved past the newest stamp already in the folder, since migrations run in name order and two made in one second would otherwise sort by name. Its body comes from the name: `create_X[_table]` creates `X` with `id()` and `timestamps()`; `add_Y_to_X[_table]` adds a nullable string `Y` to `X` and drops it in `down`. A generated model already has the `id` and timestamp fields, so the create migration's model sync finds nothing to add. `make:controller`, `make:repository` and `make:resource` read the table through `scaffold.fields`, the same names and types `make:request` uses, so the request's fields map one to one onto `New<Model>` and the resource. A field is optional (`T?`) when its column is nullable or has a default; the resource types a column with a default as the model does, without `?`. The repository's `create` passes `arr.filled(json.of(input))`, which drops null values, so a column nobody sent gets its default. `make:controller` takes the model from `--model` or its own name without `Controller`, and writes whichever of `Save<Model>`, `Edit<Model>`, the resource and the repository are missing.

## Validation

`validation/validator.dx`

`validator.validate(req, Sample {})` reads the request's input into a `T` and checks it against the rules in `T`'s `validate` tags:

```dex
struct StoreUser {
    name: string `validate:"required|max:255"`
    email: string `validate:"required|email|unique:users,email"`
}
```

A field's input key is its `json` tag, or its name. It returns the data; input that breaks a rule throws `response.Invalid` with the 422 body, which the router answers.

Rules run per key, in order. A value that is not present (null, an empty or blank string, an empty array) fails `required` and skips every other rule. The supported rules are `required`, `nullable`, `sometimes`, `string`, `integer`, `numeric`, `boolean`, `email`, `url`, `alpha`, `alpha_num`, `min`, `max`, `between`, `in`, `not_in`, `confirmed`, `same`, `different`, `unique` and `exists`; an unknown rule throws. `min`, `max` and `between` compare a number's value when the rules include `integer` or `numeric` (or the value is a JSON number), an array's length, or otherwise a string's length, and the message says "characters" or "items" to match. `unique` and `exists` take `table,column` and count matching rows; the column defaults to the input key.

#### Constraints the database enforces

A write the database refuses over a constraint is the client's input, not a fault. `connection.run` and `connection.insert` read `db.errorCode()` after the step, which reports Postgres's SQLSTATE and the same codes for SQLite and MySQL, and on a `23` class throw `violation.Violation`: the code as a number, and the columns, which each database names differently in `db.errorMessage()` (Postgres's detail `Key (email)=(...)`, SQLite's `UNIQUE constraint failed: users.email`, MySQL's key name or quoted column). The router answers it with `validator.refused`, a 422 keyed by the request's own key for the column: `validate` remembers, for the handler thread, which column each field of the request struct writes to and under which key it arrived. For a constraint over several columns it uses the last one the request has a field for; a column the request never sent is keyed by its camelCase name.

`make:request Name --model=Model` (`validation/scaffold.dx`) writes a request struct from `inspect.columns` into `app/http/requests/<table>.dx`, appending when the file exists: `required` unless the column is nullable or has a default, the type rule, `max` for a `varchar`, `exists:table,id` for a foreign key. It skips `id`, the timestamps and `remember_token`, and is never regenerated. A struct named `Edit...` has every field nullable. `unique` and `exists` take the route's parameters from `validate`: a third part `:name` in `unique:table,column,:name` adds `id <> <param>` to the count.

Messages are plain sentences, with the key turned into words (`first_name` and `firstName` both become "first name"). `Errors` keeps every message by key, in the order the rules ran, so a key can have several. `toJson` produces the 422 body: the first message as `message`, with "(and N more errors)" appended, and every message by key under `errors`. `response()` answers 422 with it.

## Authentication: Warden

`auth/warden.dx`

Warden is API tokens: personal access tokens a user creates, each with its own abilities.

**Issuing.** `createToken(userId, name, abilities, expiresIn)` makes a 20-byte random secret and stores only its SHA-256 in `personal_access_tokens`, so a leaked table leaks no working token. The client gets the token once, as `<id>|<secret>`, in `NewToken.plainText`; it is never seen again. Abilities default to `["*"]`, meaning every ability, and `expiresIn` is in seconds, 0 for never.

**Checking.** `find(plainText)` splits the text at `|`, loads the row by id, compares the hash with a constant-time comparison, and rejects expired tokens. It records `last_used_at`, but at most once a minute, to avoid a write on every request. `getToken(req)` does this for the request's bearer token. The app's guard turns a token into its user, typically with `User.query().find(t.userId)`.

`Token.can(ability)` is true if the token was given that ability or `*`.

**Middleware.** `warden.authenticate` lets through only requests with a valid token and answers 401 otherwise. `warden.ability([...])` requires every listed ability: 403 with "Invalid ability provided." if one is missing, 401 without a valid token.

**Revoking.** A token is revoked by deleting it: `revoke(id)` signs out one device, `revokeAll(userId)` signs out everywhere, and `pruneExpired()` deletes expired tokens and is meant to be scheduled daily. `getTokens(userId)` lists a user's tokens newest first, for a settings page.

The `personal_access_tokens` table comes from the app skeleton's migration.

## Cache and rate limiting

### The cache

`cache/cache.dx`, `cache/drivers/*`

The cache keeps string values by key for a number of seconds, in the store `cache.default` (`CACHE_STORE`) names. A struct goes in as `json.encode(it)` and comes out through `json.decode`. Every key is prefixed with `cache.prefix` (`savy_cache_` by default). A lifetime of 0 means forever.

| Store | Where values live |
| --- | --- |
| `array` | this process's memory, gone when it stops; for development and tests |
| `database` | the `cache` table, from a migration; the default for one or more servers |
| `redis` | a Redis server, shared by every process and machine |

The facade offers `get`, `has`, `put`, `forever`, `add`, `remember`, `rememberForever`, `pull`, `forget`, `increment`, `decrement` and `flush`. `add` stores a value only if the key has none and says whether it did, which makes it usable as a lock or for work done once. `remember` returns the cached value or computes, stores and returns it.

**Array store.** A map of values and a map of expiry times. Request handlers run on several threads, so every read and write holds one mutex. Its `increment` is atomic.

**Database store.** Rows of key, value and expiration (a unix time, 0 for never). An expired row reads as missing and is deleted when next read. `put` is an upsert. `add` first deletes an expired row for the key, then inserts with `ON CONFLICT DO NOTHING`; of two callers racing for the same key, exactly one inserts. `increment` is a single upsert that casts the stored value to a number and adds to it, returning the new value, so increments from any number of threads or processes are never lost. A new key starts at the amount given and an existing key keeps its expiration; an expired key is removed first, so it starts again.

**Redis store.** One string key per value, expired by Redis itself (`SET ... EX`). The client keeps a pool of 16 connections, so requests on different threads reach Redis at once. `add` is `SET NX`, which answers OK only when it set the key; `increment` is `INCRBY`, which is atomic. `flush` deletes only the keys under the cache's prefix, using a Lua script that runs `KEYS prefix*` and deletes them in chunks of 5000, so a Redis shared with the queue or other apps keeps their keys. With an empty prefix that would be every key in the database. Redis errors are reported as exceptions rather than read as empty values. The client is DexModules' `redis` module.

### Rate limiting

`cache/rateLimiter.dx`

The rate limiter counts attempts by key in the cache, for a window that starts with the first attempt. Because it counts in whichever store `CACHE_STORE` names, on the database or Redis every process and server shares the count.

A key uses two cache entries: `limiter:<key>`, the count, and `limiter:<key>:timer`, the unix time the window ends. `hit` creates both with `add` (so only the first attempt in a window sets them) and then increments the count. `attempt(key, max, decay)` refuses once the count has reached `max`, and otherwise counts the attempt. `availableIn` is the seconds left on the timer.

`throttle(max, decaySeconds)` is middleware: `throttle(60, 60)` allows 60 requests a minute. A request whose bearer token `warden` verifies spends that user's budget (`user:<id>`), so made-up headers cannot buy a fresh one; any other request spends its address's, `request.ip(req)`: the connection's peer (`req.remoteAddr`), or, when the peer is one of `app.trusted_proxies` (addresses or CIDR blocks, comma separated), the rightmost `X-Forwarded-For` hop that is not itself a trusted proxy. Each limit counts on its own key, so a route behind a tighter limit as well as the app's does not spend one budget twice. Every response gets `X-RateLimit-Limit` and `X-RateLimit-Remaining`; beyond the limit the answer is 429 with `Retry-After`. If the cache cannot be reached the request is let through, so a cache outage does not take the app down.

## Queues

`queue/queue.dx`, `queue/drivers/*`

**Jobs.** A job is a named handler, `fn(data: json.Value): void`, that fails by throwing. `app/jobs.dx` registers each one by name while the app boots:

```dex
queue.register("send-welcome-email", sendWelcomeEmail.handle)
queue.dispatch("send-welcome-email", { userId: user.id })
```

`dispatch(job, data, delay, onQueue)` refuses a name that was not registered. The stored payload is an envelope, `{"job": ..., "data": ..., "attempts": n}`. The driver is `queue.default`:

- `sync` runs the handler at once, in the caller. (The handler is copied into a local before it is called, because calling `handlers[i](data)` directly compiles to nothing in Dex.)
- `database` and `redis` store the job for a worker.

`afterResponse(task)` hands the work to Dex's `http.afterResponse`, which runs it once the response to the request being served has been written, on the thread that served it; a throw is caught and logged. Outside a request (a command, a job, a test) it runs at once. It is not called `defer` because that is a Dex keyword. Work handed to it is lost if the process stops, so it suits quick follow-up work; anything that must happen should be dispatched.

**Workers.** `start(names)` gives each queue named `queue.workers` threads (1 by default) that loop until the process stops; `serve` calls it through `startInProcess` for `queue.names`, and `queue:work` calls it and then blocks. With `--stop-when-empty` `work` runs each queue on the calling thread until it has nothing due, then returns. An idle database worker blocks on its queue's wake channel. `dispatch` puts a token on it (at most one per worker, so a dispatch never blocks on a full channel), and on Postgres also runs `pg_notify('savy_queue', queue)`; one thread per process, on a connection of its own (`connection.openOwn`), `LISTEN`s with `db.notification` and wakes that queue's workers. The same thread wakes every queue each `queue.sleep` ms, for delayed jobs, retries and expired claims; without Postgres it only does that. A batch runs between `os.holdExit` and `os.releaseExit`, and `os.stopping` is checked before each job: on SIGTERM the running job finishes, the rest of the batch is released, and the last release ends the process. Each job is run by `run`, which prints a line with the time, job name, DONE or FAIL and the duration. A failed job is retried after `queue.backoff` seconds until it has had `queue.tries` attempts (3 by default); then it is stored in `failed_jobs` with its payload and error. Without a database connection a failed job is printed and dropped. `queue:retry` re-queues failed jobs (all, or one by id) with their attempts reset and removes them from `failed_jobs`.

**Database driver.** The `jobs` table holds every waiting job. A worker claims a job by setting `reserved_at`. A claim older than `retry_after` (90 seconds) is taken to belong to a worker that died, and the job is claimed again.

`reserve` claims up to `queue.batch` (10) due jobs in one statement: an `UPDATE` of the rows a subquery picks, which bumps `attempts` and returns the rows. On Postgres the subquery uses `FOR UPDATE SKIP LOCKED`, so workers claim different jobs without waiting on each other. SQLite runs one writer at a time, so there the statement is atomic as it stands. When nothing is due the worker sleeps `queue.sleep` ms (1000).

Finished jobs are deleted together once the batch is done: one write per batch instead of one per job. `deleteAll` throws if fewer rows went than were named, because a job left behind would run again once its claim passed `retry_after`; the worker prints that error and carries on. A failed job is released by clearing `reserved_at` and moving `available_at` forward by the backoff.

**Redis driver.** Under `queues:<name>` there is a list of ready payloads, a sorted set `:delayed` of delayed payloads scored by when they are due, and a list `:reserved` of the payloads workers have taken. A push with no delay is an `LPUSH`; a delayed one is a `ZADD`.

A worker waits on `BLMOVE` (up to one second), which moves a job from the queue to the reserved list as it takes it. So an idle queue costs no polling, and a pushed job starts at once. Because a blocking `BLMOVE` holds its socket for as long as it waits, each worker opens a client of its own with one connection; dispatching uses a shared client with a pool of 8. About once a second (not before every job) a worker runs a Lua script that moves due delayed jobs onto the queue. The attempt count lives in the payload itself, so releasing a failed job removes the old payload from the reserved list and schedules a new payload with the incremented count in the delayed set.

## Events

`events/event.dx`

Events: the app announces that something happened, and the listeners registered for it act.

```dex
event.listen("order.shipped", [updateDashboard.handle, recordShipment.handle])
event.listenQueued("order.shipped", "update-search-index")
event.dispatch("order.shipped", { orderId: order.id })
```

`dispatch` runs the listeners in the order they were registered, then dispatches a queued job for each queued listener. A plain listener that throws stops the rest, and the exception reaches the caller. A listener whose work the client need not wait for wraps it in `queue.afterResponse`, so it runs once the response is out and its failure is logged. `event:list` prints each event and what listens to it.

## Broadcasting

`broadcasting/broadcast.dx`, `broadcasting/channels.dx`, `broadcasting/drivers/*`

Broadcasting: events sent from the app to browsers over a WebSocket, on channels. `broadcasting.default` (`BROADCAST_CONNECTION`) picks how:

| Driver | What it does |
| --- | --- |
| `savy` | Savy's own WebSocket server, beside the app on `BROADCAST_PORT` (8080), speaking the Pusher protocol, so pusher-js and the clients built on it connect unchanged |
| `livething` | a LiveThing server, for browsers using `@livething/client` |
| `log` | prints each event, for development |
| `null` | sends nothing |

`broadcast.event(channel, name, payload)` sends an event to everyone on a channel.

### Channel authorization

A channel named `private-*` or `presence-*` is joined only when the app says so. `routes/channels.dx` registers authorizers:

- `broadcast.channel(pattern, check)` for private channels. `check` gets the request and the values of the pattern's placeholders and returns a bool.
- `broadcast.presence(pattern, member)` for presence channels. `member` returns `{ id, info }` for who the member is, or `broadcast.refuse()` to keep them out.

The pattern names the channel without its prefix. A `{placeholder}` matches one dot-separated part, so `orders.{id}` matches `private-orders.42`. `channels.authorize` returns `""` when the request may not join, `"{}"` for an allowed private (or public) channel, or the presence `channel_data`, `{"user_id": ..., "user_info": ...}`. Both drivers ask the same authorizers.

### The endpoints

When the driver is `savy` or `livething`, `broadcast.routes()` adds two endpoints to the app:

- `POST /broadcasting/auth`: the client calls it before joining a private or presence channel, with `socket_id` and `channel_name` in the form. Savy runs the authorizer and, if it allows, answers with the Pusher signature (and, for presence, the `channel_data`). Otherwise it answers 403.
- `POST /broadcasting/events`: receives events relayed from other processes (see below).

### Relay between processes

Only the process running `serve` holds the WebSocket connections. `serve` starts the socket server on its own thread beside the HTTP server and marks the process as serving. When `broadcast.event` is called in a process that is not serving, such as a queue worker or a scheduled task, it relays the event instead: it POSTs `{channel, event, data}` to `/broadcasting/events` on `broadcasting.relay` (by default `http://127.0.0.1:<app.port>`), with an `X-Savy-Signature` header holding the HMAC-SHA256 of the body under the app's broadcasting secret. The endpoint rejects a missing secret or a wrong signature with 403, then delivers the event through the serving driver and answers how many connections it reached.

### The Pusher protocol server

`broadcasting/drivers/pusherDriver.dx`

A WebSocket server speaking version 7 of the Pusher protocol, so a browser connects with stock pusher-js or any client built on it:

```js
new Pusher("<BROADCAST_KEY>", { cluster: "", wsHost: "localhost", wsPort: 8080, forceTLS: false, enabledTransports: ["ws"], authEndpoint: "/broadcasting/auth" })
```

- **Connecting.** A client connects to `/app/<key>`. Any other path gets a `pusher:error` with code 4001 ("Application does not exist") and is closed. On success the server assigns a socket id (`<counter>.<fd>`) and sends `pusher:connection_established` with it and an activity timeout of 30 seconds. `pusher:ping` is answered with `pusher:pong`.
- **Subscribing.** A public channel is joined freely. A private or presence channel needs the signature `/broadcasting/auth` gave the browser: `<key>:` followed by the HMAC-SHA256, under the app's secret, of `socket_id:channel` (with `:channel_data` appended for presence). A wrong signature gets error 4009 ("Connection is unauthorized"). A successful subscription is answered with `pusher_internal:subscription_succeeded`; for presence it carries the current members (`ids`, `hash`, `count`), each user listed once with the info from their `channel_data`.
- **Presence.** A user may have several connections in one presence channel. The others are told `pusher_internal:member_added` only for a user's first connection, and `pusher_internal:member_removed` only when the user's last connection leaves.
- **Client events.** Events named `client-*` sent on a private or presence channel the sender is in are forwarded to the channel's other members. This is how a client tells others it is typing, without going through the app.
- **Publishing.** An event goes out as `{"event", "channel", "data"}`, where `data` is the payload's JSON as a string, as Pusher's data field carries it.

The state is four maps under one mutex, because request threads publish while the server's thread reads and writes them: the socket id by fd, the channels each fd is in, the fds in each channel, and each presence member's `channel_data` by channel and fd. Lists are held as text, one entry per line. Frames are written outside the lock.

### LiveThing

`broadcasting/drivers/livethingDriver.dx`

For browsers using `@livething/client`, the app runs a livething `App` (from DexModules) whose channels follow the same rules as Savy's own server. Connections are accepted without a check, because who may join is decided per channel by its authorizer. When a client subscribes, the driver builds an HTTP request from the socket's opening request, carrying its `Cookie`, `Origin` and `Authorization` headers (with the client's token as a bearer token when there is no `Authorization` header), and passes it to `channels.authorize`. So the guard that signs in an HTTP request signs in a socket the same way. Broadcasting only goes from the app to the browser: events and requests sent by clients are not taken.

## Mail

`mail/mail.dx`, `mail/drivers/smtpDriver.dx`

Mail: a message is built, then sent now or queued. `mail.default` (`MAIL_MAILER`) picks how it leaves:

| Mailer | What it does |
| --- | --- |
| `smtp` | sends through `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD` |
| `log` | prints the recipient and subject, for development |
| `array` | keeps messages in memory, for tests to read with `mail.sent()` |

```dex
mail.send(mail.to(user.email).subject("Welcome").text("Hello").html("<p>Hello</p>"))
```

Each `Message` method returns a new message, so one can be the base of several. `text` is the plain-text body every client can show; `html` is what a client that renders HTML shows instead. `from` overrides `MAIL_FROM_ADDRESS` for one message. A message is sent to each recipient separately.

`mail.queue(m)` dispatches the message as the `savy:send-mail` job, which `mail.connect` registers, so a request does not wait on the mail server. Inside the module the sending function is called `deliver`, because a statement that starts with `send(...)` would be read as a channel send in Dex.

Over SMTP, port 465 uses TLS from the start and any other port upgrades with STARTTLS; when a username is set, an unencrypted connection is refused rather than sending the password in the clear. The driver hands the message to Dex's `smtp.sendHtml`.

## Notifications

`notifications/notify.dx`

Notifications: one message to a user, on the channels it names.

| Channel | What is sent |
| --- | --- |
| `mail` | the notification's mail message; with no recipient it goes to the user's address |
| `database` | a row in `notifications`, read back for a bell icon |
| `broadcast` | an event on the user's private channel, which the browser listens for |

```dex
notify.send(
    notify.to(user.id, user.email),
    notify.newNotification("InvoicePaid").via(["mail", "database", "broadcast"])
        .mail(mail.to(user.email).subject("Invoice paid").text("Thanks!"))
        .with({ invoiceId: invoice.id })
)
```

`notify.to(id, email)` names the recipient, broadcast on `private-users.<id>`. Each delivery gets a UUID, used as the database row's id and in the broadcast. The broadcast event has the fixed name in `notify.dx` that stock Pusher clients listen for as a notification, and carries `id`, `type` and the notification's data fields. `notify.queue` sends from a queue worker through the `savy:send-notification` job. `unread`, `all`, `markAsRead` and `markAllAsRead` read and update the stored rows; `read_at` of 0 means unread.

## File storage

`filesystem/storage.dx`, `filesystem/drivers/*`

Storage: files kept by path on a disk. `filesystems.default` (`FILESYSTEM_DISK`) picks the default disk, and `storage.getDisk(name)` gives any of them:

| Disk | Where files live |
| --- | --- |
| `local` | under `storage/app` on this machine |
| `public` | under `storage/app/public` |
| `s3` | an S3 bucket: `AWS_BUCKET`, `AWS_DEFAULT_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_ENDPOINT` for MinIO, R2 or Spaces |

A disk has `put`, `get` (empty when the file is missing), `exists`, `missing`, `delete`, `url` and, for local disks, `path`. A local file's URL is under `APP_URL/storage`, served from the public `storage` folder; an S3 object's URL is its address, public when the bucket allows it.

**Local.** Writes create missing directories and are atomic (`file.writeAtomic`, mode 0644).

**S3.** Works with Amazon S3 or any service that speaks its API at an endpoint of its own (MinIO, Cloudflare R2, DigitalOcean Spaces). On AWS the bucket is addressed virtual-hosted style (`https://<bucket>.s3.<region>.amazonaws.com`); with an endpoint, path style (`<endpoint>/<bucket>`).

Every request is signed with AWS Signature Version 4:

1. Each part of the key is percent-encoded as SigV4's canonical URI requires (everything but `A-Z a-z 0-9 - _ . ~`), keeping the slashes between parts.
2. The canonical request is the method, the URI, an empty query string, the signed headers `host`, `x-amz-content-sha256` and `x-amz-date`, and the SHA-256 of the body.
3. The string to sign is `AWS4-HMAC-SHA256`, the timestamp, the scope `<day>/<region>/s3/aws4_request`, and the SHA-256 of the canonical request.
4. The signing key is derived by chained HMAC-SHA256: `"AWS4" + secret` over the day, then the region, then `s3`, then `aws4_request`.
5. The request carries the `Authorization` header with the credential, signed headers and signature, plus `x-amz-content-sha256` and `x-amz-date`, and a `Content-Type` when given. Requests time out after 30 seconds.

## Encryption

`encryption/crypt.dx`

Encryption uses AES-256-GCM with the app's key. Each encryption uses a fresh nonce, so the same value never encrypts the same way twice, and anything altered or cut short fails to decrypt. `APP_KEY` is the key, 64 hex digits (32 random bytes); `key:generate` makes one. `encrypt` throws if the key is not valid, `decrypt` throws "The payload is invalid" when the value was not sealed with this key or was changed since, and both throw if no key is set.

## Hashing

`hashing/hash.dx`

Hashing: password hashes that are salted and slow on purpose. `hash.make` produces PBKDF2-HMAC-SHA-256 at 600,000 iterations, stored as `pbkdf2-sha256$...`. `hash.check` also accepts bcrypt's `$2y$` hashes, so users brought over from a PHP app's database sign in with the passwords they already have. That needs libxcrypt on the system, which bcrypt depends on. An empty stored hash never matches.

## Task scheduling

`scheduling/schedule.dx`

The schedule is a list of tasks, each a five-field cron expression, a function and a label:

```dex
schedule.call(pruneSessions).hourly()
schedule.job("send-digest", { kind: "daily" }).dailyAt("07:30")
```

`call` adds a function that runs every minute until given a frequency. `job` adds a task that dispatches a queued job, so a worker runs it rather than the scheduler; its data is encoded once and decoded on each run. Both return an `Event`, which holds the task's position, and its methods (`everyMinute` to `monthly`, `hourlyAt`, `dailyAt("HH:MM")`, `cron`, `name`) set that task's expression and return it, so they chain. `weekdays()` and `weekends()` keep the minute and hour already set and only limit the day of the week: `daily().weekdays()` is midnight, Monday to Friday.

`schedule:run`, meant to be called by cron once a minute, starts every task due this minute, each on its own thread, so a slow task does not hold back the rest. A task that throws prints its error. `schedule:work` runs the schedule in-process, waking at the start of each minute, for places without cron. `serve` runs the same loop on a thread of its own unless `schedule.in_process` is false, which a deployment with several servers sets so each task runs once.

`due` checks an expression field by field (minute, hour, day of month, month, day of week) against the current time. Each field may be `*`, `*/n`, `a`, `a-b`, `a-b/n`, or a comma-separated list of those.

## Support helpers

`support/str.dx`, `support/strings.dx`, `support/env.dx`

`str` holds the string helpers: `slug` (lowercase words joined by a separator), `kebab`, `snake`, `camel`, `studly`, `title`, `limit`, `after`, `before`, `between`, `mask` (hides all but the first characters), `random` (letters and digits from a secure source) and `uuid`.

`strings` holds helpers the framework itself uses: `quoted` (a string as a JSON string literal), `snake` (a field name as its column, `createdAt` → `created_at`), `words` (a key as a message names it, `first_name` and `firstName` → "first name") and `join`.

`env` is described under [Configuration and the environment](#configuration-and-the-environment).
