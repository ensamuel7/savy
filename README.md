# Savy

A full-stack web framework for Dex: routes, controllers, models, migrations, queues, events, notifications and broadcasting, compiled to a single native binary.

This repository is the framework itself. The docs (`docs/index.html`, Getting started) build an app from five files. The Dex language itself is documented at https://ensamuel7.github.io/dex/.

```dex
import "savy/routing/route"
import "@/app/http/controllers/userController" as "UserController"
import "@/app/http/middleware/auth"

fn register(): void {
    route.group("/api", [auth.check], fn(): void {
        route.get("/users", UserController.index)
        route.post("/users", UserController.store)
    })
}
```

## App structure

```
myapp/
├── .env                        Local settings. Copied from .env.example.
├── dex.mod                     The module and its dependencies.
├── main.dx                     Entry point: boots the app, runs commands.
├── bootstrap/
│   └── app.dx                  Wires config, routes, jobs and more together.
├── config/                     One file per area, read from .env.
├── routes/
│   ├── api.dx                  HTTP routes.
│   ├── channels.dx             Who may join each broadcast channel.
│   └── console.dx              Scheduled tasks and the app's own commands.
├── app/
│   ├── http/
│   │   ├── controllers/        Request handlers.
│   │   ├── middleware/         Runs before handlers.
│   │   ├── requests/           Input structs with validation rules.
│   │   └── resources/          The shape of API responses.
│   ├── models/                 One struct per table, with its relationships.
│   ├── guards/                 Who is making the request.
│   ├── gates/                  Whether they may: asked by routes marked .can().
│   ├── jobs/                   Queued jobs. jobs.dx registers them.
│   ├── listeners/              Event listeners.
│   ├── notifications/          Mail, database and broadcast notifications.
│   └── events.dx               Which listeners hear which events.
└── database/
    ├── migrations/             One file per schema change.
    ├── migrations.dx           The migration list, oldest first.
    └── seeders/                Starting data.
```

## Batteries included

Each part of Savy is a module, imported by its path.

**Requests and responses**

- `savy/foundation/app` Boots the app and runs its commands.
- `savy/routing/route` Routes, groups, middleware and guards.
- `savy/http/request` Reads JSON, form and query input.
- `savy/http/response` JSON responses with the right status.
- `savy/http/resource` Shapes models for the API, one or a collection.
- `savy/validation/validator` Rules on struct fields, with 422 errors listing each field's messages, for broken database constraints too.
- `savy/http/client` Outgoing requests with tokens, timeouts and retries.
- `savy/testing/http` Requests to the app's own routes from a test, with no server, and assertions on the response.

**Data**

- `savy/database/db` Typed queries, read straight into structs.
- `savy/database/sql` Expressions for every database: dates, weeks, filtered counts, read with `getAs`.
- `savy/database/relation` hasMany, hasOne, belongsTo and belongsToMany, loaded with `with()`.
- `savy/database/schema` Tables and columns, for migrations.
- `savy/database/migration` Migrations, run in batches and rolled back; in development the model structs follow them.
- `savy/filesystem/storage` Files on the local disk or S3.
- `savy/cache/cache` A cache in memory, the database or Redis.

**Users and security**

- `savy/auth/warden` API tokens with abilities and expiry.
- `savy/auth/permission` Roles and permissions, per team, checked by `.can()` on a route.
- `savy/hashing/hash` Password hashing.
- `savy/encryption/crypt` Encryption with the app's key.
- `savy/cache/rateLimiter` Rate limits, and the throttle middleware.
- `savy/http/security` Protective headers, a Content-Security-Policy, and CORS.

**Background work and real time**

- `savy/queue/queue` Jobs on the database or Redis, with retries.
- `savy/scheduling/schedule` Scheduled tasks, run inside `serve`.
- `savy/console/commands` The app's own commands, such as `./build/main demo:reset`.
- `savy/console/make` Generators for migrations, models, controllers and repositories.
- `savy/events/event` Events and listeners, run now or queued.
- `savy/mail/mail` Email over SMTP, sent now or queued.
- `savy/notifications/notify` Notifications by mail, database or broadcast.
- `savy/broadcasting/broadcast` Live events over WebSockets, for any Pusher client or LiveThing.

**Support**

- `savy/config/config` Settings by dotted key.
- `savy/support/env` Reads `.env`.
- `savy/support/str` String helpers.
- `savy/support/concurrency` Independent work side by side, such as a page's queries.
- `savy/support/arr` Merges and picks keys of JSON objects.

Where a part has more than one backend, each lives in its `drivers/` folder, such as `cache/drivers/redisDriver.dx`. Your app talks to the part; configuration picks the driver.

Queries are built with [dexqu](https://github.com/ensamuel7/dex-modules/tree/main/dexqu). Names are quoted, values are bound, and the SQL fits SQLite, Postgres or MySQL.

[Emmanuel Sunday Akomaning](https://github.com/duixe) built many of the first-party libraries Savy is built on, such as dexqu (queries) and the Redis client. Thank you, Sunday.

## Requirements

dex 0.9.68. Savy is a dependency in the app's `dex.mod`. Its own dependencies are listed too, because Dex reads only the app's `dex.mod`:

```
dex 0.9.68

require (
    github.com/ensamuel7/savy v0.2.17 as savy
    github.com/ensamuel7/dex-modules/dexqu v0.3.0
    github.com/ensamuel7/dex-modules/livething v0.2.1
    github.com/ensamuel7/dex-modules/redis v0.1.0
)
```

## Editor

The Dex extension for VS Code (`code --install-extension DexLang.dex-lang`, or "Dex Language" in the Extensions view) adds highlighting, completions, diagnostics and go-to-definition for Savy apps. Other editors can run `dex lsp`.

## Tests

`dex test` runs Savy's own tests.

## Docs

Open [docs/index.html](docs/index.html) in a browser.

Building an app with an AI agent? Copy [docs/AGENTS.md](docs/AGENTS.md) into the app's root. The savy-app starter already has it.

## License

MIT, by Enoch Sutherland. See [LICENSE](LICENSE).
