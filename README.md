# Savy

A web framework for [Dex](https://github.com/ensamuel7/dex) in the shape of Laravel: routes, controllers, middleware, guards, config from `.env`, a query builder, models, migrations and seeders, compiled to one native binary.

This repository is the framework, what `laravel/framework` is to Laravel. An app is its own project and requires Savy as a package. Start one from [savy-app](https://github.com/ensamuel7/savy-app), the skeleton, as a Laravel project starts from `laravel/laravel`.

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

## Packages

| Import | Laravel's | What it does |
|---|---|---|
| `savy/foundation/app` | Foundation | Boots the app; serves, migrates, seeds, lists routes |
| `savy/routing/route` | Routing | Routes, groups, middleware, guards |
| `savy/http/response` | Http | JSON responses |
| `savy/http/resource` | API resources | A resource of each row, as `Resource::collection` |
| `savy/http/request` | Http\Request | Body, form and query input |
| `savy/validation/validator` | Validation | Rules in field tags, Laravel's 422 errors |
| `savy/config/config` | Config | Settings by dotted key |
| `savy/support/env` | Support\Env | Reads `.env` |
| `savy/database/db` | DB | Queries on a table, read into structs |
| `savy/database/relation` | Eloquent relations | hasMany, hasOne, belongsTo, belongsToMany, loaded by `with()`, one query each |
| `savy/database/schema` | Schema | Tables, for migrations |
| `savy/database/migration` | Migrations | Registers migrations |
| `savy/events/event` | Events | Listeners, run at once or queued |
| `savy/http/client` | Http client | Requests out, with tokens, timeouts and retries |
| `savy/auth/warden` | Sanctum | API tokens with abilities and expiry, stored as hashes |
| `savy/encryption/crypt` | Encryption | AES-256-GCM with the app's key |
| `savy/hashing/hash` | Hashing | Passwords, PBKDF2, and bcrypt hashes from Laravel |
| `savy/cache/rateLimiter` | RateLimiter | Attempts by key, and the throttle middleware |
| `savy/support/str` | Support\Str | String helpers |
| `savy/mail/mail` | Mail | Messages over SMTP, now or queued |
| `savy/notifications/notify` | Notifications | Mail, database and broadcast notifications |
| `savy/filesystem/storage` | Storage | Files on the local disk or S3, signed with SigV4 |
| `savy/cache/cache` | Cache | Values by key on the array, database or Redis store |
| `savy/broadcasting/broadcast` | Broadcasting | Events to browsers over Savy's Pusher-protocol server or LiveThing |
| `savy/queue/queue` | Queue | Jobs on the database or Redis, worker threads, retries, failed jobs |
| `savy/scheduling/schedule` | Console\Scheduling | Tasks by cron expression, from cron or `schedule:work` |

Queries are built with [dexqu](https://github.com/ensamuel7/dex-modules/tree/main/dexqu), so names are quoted, values are bound, and SQL is written for SQLite, Postgres or MySQL.

## Requirements

dex 0.9.55 or later. An app's `dex.mod` requires Savy and, as `// indirect`, its dependencies dexqu and livething, because a Dex build reads only the program's `dex.mod`:

```
require github.com/ensamuel7/savy v0.1.0 as savy
require github.com/ensamuel7/dex-modules/dexqu v0.2.0 // indirect
require github.com/ensamuel7/dex-modules/livething v0.2.0 // indirect
```

## Tests

`dex test tests` runs Savy's own tests.

## Docs

Open [docs/index.html](docs/index.html) in a browser.
