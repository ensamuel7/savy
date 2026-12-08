# Building with Savy

Savy is a full-stack web framework for Dex. An app is a Dex module that requires Savy, and it compiles to one native binary that serves HTTP and also runs the queues, the schedule and the app's commands.

This file is the `AGENTS.md` of the savy-app starter, so an app copied from it already has it. For any other Savy app, copy it into the root as `AGENTS.md`, and add a `CLAUDE.md` containing only `@AGENTS.md` so Claude Code reads it too. It tells an agent how a Savy app is laid out, how its code is written, and how to check its work.

## Requirements

Dex compiles to C, so it needs a C compiler and the libraries Savy links against.

```sh
curl -fsSL https://raw.githubusercontent.com/ensamuel7/dex/main/install.sh | sh   # installs dex
dex version                                                                        # match the dex line in dex.mod
```

- **macOS:** `xcode-select --install`, then `brew install pkg-config hiredis openssl libpq libdeflate`.
- **Debian/Ubuntu:** `sudo apt install gcc libc6-dev pkg-config git ca-certificates libcurl4-openssl-dev libsqlite3-dev libssl-dev libpq-dev libhiredis-dev libdeflate-dev`.
- **Docker:** start from `debian`, install the Debian packages above and the dex release from GitHub, as BridgeBoard's `Dockerfile` does.

**Editor.** Install the Dex extension for VS Code: search for "Dex Language" in the Extensions view, or run `code --install-extension DexLang.dex-lang`. It adds highlighting, completions, errors and lint findings as you type, hover, go-to-definition, and import quick fixes. Any other editor with LSP support can run `dex lsp` as the language server for `.dx` files.

SQLite is built in, so local development needs no database server. Postgres or MySQL need only their client libraries at build time.

## Starting an app

Start from the starter, https://github.com/ensamuel7/savy-app, rather than from an empty folder. It already has the wiring an agent would otherwise have to get right by hand:

- `bootstrap/app.dx` with config, routes, migrations, seeders, jobs, events, schedule and broadcasting connected
- a config file for each area, and `.env.example`
- migrations for users, API tokens, roles and permissions, jobs, cache and notifications
- a token guard, a permissions gate, login and logout, and example controllers, requests, resources, a job, a listener and a notification

```sh
git clone https://github.com/ensamuel7/savy-app myapp
cd myapp && rm -rf .git && git init
# rename the module in dex.mod: module github.com/you/myapp
cp .env.example .env
dex mod download
dex build main.dx
./build/main migrate && ./build/main db:seed && ./build/main
```

Read the starter before adding to it. Its `routes/api.dx`, `app/guards/token.dx`, `app/gates/permissions.dx`, `app/models/user.dx` and `app/http/controllers/userController.dx` are the shortest correct examples of each piece. Remove its example posts once the app has real models of its own. When you delete one of its migrations, also delete that migration's line from `database/synced-migrations`.

The starter is small on purpose. As the app grows, follow the conventions below, which BridgeBoard follows in full: writes move into `app/repositories/` (`make:repository` creates it), and events get a file each in `app/events/`.

## Reference material

Dex is a young language, and Savy is younger. Neither is well represented in training data, so **do not guess syntax or APIs from other languages or frameworks**. Read the reference instead. All of it is public:

| What | Where |
| --- | --- |
| The Dex language and standard library (types, generics, errors, concurrency, `http`, `json`, `db`, `crypto`, `file`, `time`, lint rules) | https://raw.githubusercontent.com/ensamuel7/dex/main/LANGUAGE.md |
| The Dex docs site (the same reference, readable in a browser, for the developer) | https://ensamuel7.github.io/dex/ |
| Runnable Dex examples, one feature per file | https://github.com/ensamuel7/dex/tree/main/examples |
| The Savy guide (every part, with examples) | https://raw.githubusercontent.com/ensamuel7/savy/main/docs/index.html |
| How each Savy part works inside | https://raw.githubusercontent.com/ensamuel7/savy/main/TECHNICAL.md |
| The starter every app begins from | https://github.com/ensamuel7/savy-app |
| A complete Savy app written to these conventions | https://github.com/ensamuel7/bridgeboard (the app is `api/`) |

At the start of a session, keep local copies so you can search them:

```sh
mkdir -p .reference
curl -sL https://raw.githubusercontent.com/ensamuel7/dex/main/LANGUAGE.md -o .reference/dex-language.md
curl -sL https://raw.githubusercontent.com/ensamuel7/savy/main/docs/index.html -o .reference/savy-guide.html
curl -sL https://raw.githubusercontent.com/ensamuel7/savy/main/TECHNICAL.md -o .reference/savy-technical.md
```

The starter's `.gitignore` already leaves out `.reference/`. Then `grep -n` these files before writing code you aren't sure of. `dex-language.md` is long (about 6,000 lines), so search it by heading rather than reading it whole.

The source of Savy itself is on disk after `dex mod download`, at `~/.dex/pkg/mod/github.com/ensamuel7/savy@<version>/`. Each part is a file you can read, such as `routing/route.dx` or `database/query.dx`. When the guide and the code disagree, the code is right.

Also useful: `dex help`, `dex lint --rules` (what each lint finding means), and `dex lsp` (a language server for editors).

When something seems missing, look in these places first, then ask. Don't build a workaround that duplicates something Savy already has.

## Dex essentials

The language reference covers all of this. These are the parts that most often trip up someone coming from another language.

```dex
import "fmt"
import "json"
import "@/app/models/user" as "User"

struct Totals {
    open: long
    done: long
    dueOn: string?                         // optional: may be null
}

let pageSize: int = 50                     // seen only by this file

fn summary(teamId: long, perColumn: int = 20): Totals throws Exception {
    let rows: User[] = User.where("team_id", teamId).get()
    if (rows.len() == 0) {
        return Totals { open: 0, done: 0, dueOn: null }
    }

    foreach (rows as u) {
        log("${u.name} is in team ${teamId}")
    }

    return Totals { open: rows.len(), done: 0, dueOn: null }
}

private fn log(line: string): void {
    fmt.println(line)
}
```

**Types and values**
- Primitives are `int`, `long`, `double`, `bool`, `char` and `string`. Arrays are `T[]`, maps are `map[string, int]` (an empty one is `{}`), and `json.Value` holds free-form JSON. Ids and counts from the database are `long`.
- Numbers never convert on their own: `int * double` is a compile error. Convert with the `num` module (`num.toDouble(n)`); a literal adapts to the other side. `"total: " + n` turns `n` into a string.
- `let x: T = ...` declares a variable; the type can be inferred (`let x = ...`). `const` can't be reassigned.
- Structs are copied when passed or assigned. A function that must change the caller's struct takes `&T`; callers don't write `&`. Arrays and strings are shared, not copied.
- Struct literals name every field: `Totals { open: 0, done: 0, dueOn: null }`.

**Optionals**
- `T?` may be `null`. Only optionals can hold `null`.
- There is no force-unwrap, no `??` and no ternary `? :`. Check `x == null` or `x != null`, and the compiler narrows `x` to `T` after the check, including after an early `return` and on the right side of `&&`/`||`.
- Only a local variable narrows. A check on a field (`if (order.coupon != null)`) leaves `order.coupon` optional, so copy it into a local first: `let coupon: Coupon? = order.coupon`, then check `coupon`.
- An optional compares only with `null` or another optional: for a `bool?`, write `active == null || active` after taking it into a local, not `active != false`.

**Functions**
- `fn name(arg: Type): Return`. Everything is public unless marked `private`, which limits it to the file. A file-level `let` is visible only in that file; share a value through a function.
- Default parameters (`perColumn: int = 20`) and named arguments at the call (`summary(id, perColumn: 50)`).
- Function values and lambdas: `fn(req: http.HttpRequest): http.HttpResponse { ... }`. Passing `UserController.index` or `payments.charge` passes the function.
- A lambda captures outer variables by value. If it assigns to one, the change is lost, so return the result instead. That is why `DB.transaction(fn(): T { ... })` returns its value.
- Generics: `fn first<T>(xs: T[]): T` and `struct Page<T>`. Type parameters can't have bounds.

**Errors**
- `throw Exception("message")`, `try { } catch (e: Exception) { } finally { }`, and catching by type (`catch (e: response.HttpException)`). `defer` runs a call when the function returns.
- A function that can throw, or calls one that can without catching, declares `throws Exception` after its return type. Lint reports an undeclared or uncaught throw. Almost every Savy app function throws, because queries and `abort` do.

**Control flow and strings**
- `if`/`else`, `while`, `for (let i: int = 0; i < n; i++)`, `foreach (xs as x)`, `break`, `continue`, and `switch (v) { case "a": { ... } }` with no fallthrough (`case "a", "b":` matches either; `default:` is optional).
- `"${expr}"` interpolates. Backtick strings span lines with nothing escaped, which is how SQL is written.
- `json.Value` is read by walking it: `doc["user"]["id"].asLong()`, `.asString()`, `.isNull()`, `.has("key")`. A missing key reads as null or zero, not as an error. Values can't be assigned by index; build a new object with `arr.merge` from Savy, or an object literal `{ key: value }`.

**Modules**
- Each `.dx` file is a module named after the file, which is lowercase camelCase (`taskController.dx`). Import a capitalized name with `as`: `import "@/app/models/task" as "Task"`.
- `forward query()` in a file sends every call the file doesn't define to that function's result. This is what makes `Task.where(...)` work.
- `import "@/app/models/*" as "models"` imports a whole folder as a list.

**Concurrency**
- `spawn { }` runs work on its own thread. `channel(T)`, `send` and `receive` carry results back, and `mutex` guards shared state. In an app, prefer Savy's `concurrency.start(...)`, `queue.dispatch` or `queue.afterResponse`.

**Formatting and lint**
- `dex build` and `dex run` format the files and report lint findings by default. `dex format` lays code out the one canonical way; don't fight it.

## Imports

One way to write each kind:

| What | Write |
| --- | --- |
| Standard library | `import "http"` |
| A file of this app | `import "@/app/http/controllers/taskController" as "TaskController"` |
| Savy or another dependency | `import "savy/routing/route"` |

`@/` is the app's root. Never write `../` chains. Import the database facade as `import "savy/database/db" as "DB"`, never as plain `db`. Import Savy's string helpers as `"Str"`.

## App layout

```
myapp/
├── .env, .env.example           Settings that differ between machines
├── dex.mod                      Module and dependencies (Savy's own dependencies too)
├── main.dx                      app.create().run()
├── bootstrap/app.dx             One chain: withConfig, withRouting, withMigrations, withJobs, withEvents...
├── config/                      One file per area; the only code that reads env
├── routes/
│   ├── api.dx                   One register(), read top to bottom
│   ├── channels.dx              Who may join each broadcast channel
│   └── console.dx               Schedule and the app's own commands
├── app/
│   ├── http/
│   │   ├── controllers/         Input → validate → repository/model → resource → response
│   │   ├── requests/            Input structs with validate tags
│   │   └── resources/           Pure shape mapping for responses
│   ├── models/                  Reads: struct, query(), forward query(), relations, scopes
│   ├── repositories/            Writes: rules, audit, events, transactions
│   ├── services/                Reusable black boxes (mail, SMS, two-factor, storage)
│   ├── guards/                  Who is asking
│   ├── gates/                   Whether they may (answers .can())
│   ├── events/                  One file per event, plus events.dx mapping listeners
│   ├── listeners/
│   ├── jobs/                    Queued jobs, registered by name in jobs.dx
│   ├── notifications/
│   └── helpers/                 App helpers, one name per job
└── database/
    ├── migrations/              One file per schema change, dated names
    ├── migrations.dx            Imports the whole folder
    └── seeders/
```

Create a folder only when it has a file. Add app middleware only when the app needs its own: Savy already adds the security headers on every response, and throttling goes on routes.

## The layers

Each layer has one job. Code that sits in the wrong layer is the most common review finding.

### Models are the reads

```dex
import "savy/database/db" as "DB"
import "savy/database/query" as "builder"
import "savy/database/relation"
import "@/app/models/column" as "Column"

struct Board {
    id: long
    teamId: long
    name: string
    archivedAt: string?
    createdAt: string
    updatedAt: string
    columns: Column[] `db:"-"`
}

fn query(): builder.Query<Board> {
    return DB.model(Board {}).relations(relations)
}

forward query()

fn relations(r: builder.Relations<Board>): void throws Exception {
    relation.hasMany(r, "columns", Column.query().orderBy("position"))
}

fn active(teamId: long): builder.Query<Board> throws Exception {
    return query().where("team_id", teamId).whereNull("archived_at")
}
```

- Always `fn query()` plus `forward query()`. Then call the model directly: `Board.findOrFail(id)`, `Board.create({...})`, `Board.with(["columns"]).get()`. Never `Board.query().create(...)`.
- Fields are camelCase and map to snake_case columns. A nullable column is an optional field. A relationship is a field tagged `` `db:"-"` ``.
- Conditions are a column and a value; the operator goes after the column name, never as a third argument: `where("status", "paid")`, `where("id !=", order.id)`, `where("total >=", 1000)`, `where("name ilike", "%" + term + "%")`. Also `whereNull`, `whereIn`, `orWhere`, `orderBy`, `latest`, `limit`, `paginate(req, 15)`.
- Any query the app asks for more than once gets a name in the model (a scope): `Board.active(teamId)`, `Task.forWeek(...)`. Raw SQL lives only in models, with `:name` bindings and long queries in backtick strings.
- SQL must run on SQLite, Postgres and MySQL. Dates, weeks, days between and filtered counts go through `savy/database/sql` expressions on a model query, read with `getAs(Shape {})`. Never use `::date`, `FILTER` or `generate_series` in raw SQL.
- Load relationships with `with([...])` (one query per relationship, never N+1).
- A value that many requests change at once, such as stock, is changed with one conditional update, never read-then-write: `Product.where("id", id).where("stock >=", qty).setRaw("stock", "stock - " + qty).update({})` returns how many rows changed. If it's 0, refuse with `response.abort(422, ...)`. A status change works the same way (`where("status", "pending")`), so two requests can't both win.
- Models have no side effects.
- In migrations, `foreignId("category_id").constrained()` takes the table from the column (`categories`). Name it when it's another table: `foreignId("owner_id").constrained("users")`.
- `unique:products,sku` refuses a value another row has. On an update, `unique:products,sku,:product` leaves out the row the route's `:product` names, so a record can keep its own value.
- Migrations decide a table's shape. In development, `migrate` updates the model struct to match. `make:model`, `make:migration` and `models:sync` write the first version.

### Repositories are the writes

```dex
struct NewBoard {
    teamId: long
    name: string
}

fn create(board: NewBoard, by: User): Board throws Exception {
    ensureNameFree(board.teamId, board.name)

    let made: Board = DB.transaction(fn(): Board {
        let created: Board = Board.create({ teamId: board.teamId, name: board.name.trim() })
        Column.create({ boardId: created.id, name: "To do", position: 0 })
        return created
    })

    audit.record("board.created", team: made.teamId, subject: made.id, name: made.name, by: by)
    BoardCreated.dispatch(made, by)
    return made
}

private fn ensureNameFree(teamId: long, name: string): void throws Exception {
    if (Board.active(teamId).where("name", name).exists()) {
        validator.reject("name", "This team already has a board called " + name + ".")
    }
}
```

`audit` and `BoardCreated` belong to the app, not to Savy: `app/helpers/audit.dx` writes a row to an audit table, and `app/events/boardCreated.dx` is an event file (see Style). BridgeBoard has both. Add them only when the app needs an audit trail or events. Everything else in the example is Savy.

- Every database write lives in `app/repositories/xRepository.dx`, imported as `XRepository`. The repository holds the rules about the data (`response.abort...`, `validator.reject`), the audit line, and the event. This way the API, an MCP endpoint, commands and seeders all behave the same.
- A repository takes its own input struct (`BoardRepository.NewBoard`), never a request struct.
- The acting user is `by: User`, written last: `BoardRepository.archive(board, by)`. Pass it when the write uses it: to set an owner (`userId: by.id`), for an audit line, or for an event. A write that records nothing about who did it leaves `by` out. Don't keep an unread parameter, and don't silence the `unused-param` lint.
- An update takes the record and the changes the request sent: `update(project: Project, changes: json.Value, by: User)`, called with `request.only(req, [...keys])`. A struct can't tell a key that wasn't sent from one sent as null; `request.only` can. Creates take an input struct.
- A write that takes more than one step goes in `DB.transaction`.
- `make:repository Board` writes a first version from the table: `NewBoard`, `create`, `update` and `delete`. Add `by` and the rules about the data as the app needs them.

### Controllers are thin

```dex
fn store(req: http.HttpRequest, me: User): http.HttpResponse throws Exception {
    let input = validator.validate(req, boards.SaveBoard {})

    let board: BoardRepository.NewBoard = BoardRepository.NewBoard {
        teamId: request.id(req, "team"),
        name: input.name
    }

    let made: Board = BoardRepository.create(board, me)
    return response.created(BoardResource.make(made))
}
```

- The flow is input, validate, then one repository call (or a model read for a GET), then a resource, then the response.
- Read path ids with `request.id(req, "board")`, which answers 404 if the id isn't a number. Load rows with `findOrFail`, which answers 404 if the row is missing. That leaves the handler with the happy path only.
- For a PATCH, validate with an edit struct whose fields are all `nullable` (no `required`: an absent key fails only `required`), then pass `request.only(req, [...keys])` to the repository, so only the keys that were sent change.
- No permission checks (those are on the route), no writes, no raw SQL.
- A helper used only once goes at the bottom of its controller as a `private fn`.

### Resources are pure mapping

```dex
struct BoardResource {
    id: long
    name: string
    columns: ColumnResource[]
}

fn make(b: Board): BoardResource {
    return BoardResource { id: b.id, name: b.name, columns: resource.collection(b.columns, ColumnResource.make) }
}
```

No queries inside a resource: load relationships before mapping. Lists use `resource.collection(rows, XResource.make)`, and pages use `resource.paginated(page, XResource.make)`. Write the type as `BoardResource[]`, never `BoardResource.BoardResource`.

### Services are reusable black boxes

`app/services/` holds only things with no knowledge of a request that several places reuse: notifications, email, SMS, two-factor, storage. Business writes don't belong here; they go in repositories. Don't create "actions".

## Routes and who may do what

```dex
fn register(): void {
    route.group("/api/auth", [rateLimiter.throttle(20, 60)], fn(): void {
        route.post("/login", AuthController.login)
    })

    route.get("/api/products", ProductController.index)

    let api = route.guard(token.user)
        .prefix("/api")
        .middleware([rateLimiter.throttle(120, 60)])

    api.get("/me", ProfileController.show)

    let orders = api.prefix("/orders")
    orders.get("/", OrderController.index)
    orders.post("/", OrderController.store)
    orders.get("/:order", OrderController.show)
}
```

- One `register()`, read top to bottom, with sections as prefixes. Don't write helper functions that register routes.
- Routes outside any guard are public.
- A **guard** (`app/guards/`) returns who is asking, or null to answer 401. A guarded handler receives that value as its second argument: `fn show(req: http.HttpRequest, me: User)`. API tokens come from `savy/auth/warden`, and the starter's `app/guards/token.dx` is the guard for them.

Use the lightest kind of authorization that fits the app. Most apps need only the first.

**1. Signed in, and it's yours.** Most apps work this way: a shop's customers, a notes app, a personal dashboard. The guard says who is asking. Every read and write of a record that belongs to someone goes through a model scope that includes the owner:

```dex
// app/models/order.dx
fn ownedBy(userId: long): builder.Query<Order> throws Exception {
    return query().where("user_id", userId)
}

// app/http/controllers/orderController.dx
let order: Order = Order.ownedBy(me.id).findOrFail(request.id(req, "order"))
```

Another user's record is then a 404, never a 403 that confirms it exists. No roles, permissions or gate are needed. Leave out `.can()` and `authorizeWith`.

**2. Different kinds of users with different powers.** Examples are a shop's staff next to its customers, or an admin area. Use roles and permissions from `savy/auth/permission`. A **gate** (`app/gates/`, named for what it checks) receives the request, the user and the ability, and refuses by aborting. Give it to a guarded set with `authorizeWith`, and mark each route with `.can(...)`:

```dex
let admin = route.guard(token.user)
    .prefix("/api/admin")
    .authorizeWith(permissions.check)

admin.post("/products", AdminProductController.store).can("products.manage")
admin.patch("/orders/:order", AdminOrderController.update).can("orders.manage")
```

Controllers for an area like this can live in a subfolder, imported under their own names: `import "@/app/http/controllers/admin/productController" as "AdminProductController"`.

The starter's `app/gates/permissions.dx` is this gate. Its abilities (`users.view`, `posts.view`, ...) and its `admin`/`reader` roles are examples: replace them with the abilities and roles your app actually has, or delete them if it needs none. Name abilities `<area>.<verb>`; a role given `<area>.*` or `*` gets everything under it.

To add abilities, write a new migration (never edit one that has already run):

```dex
// database/migrations/2026_12_08_120000_define_shop_permissions.dx
import "savy/auth/permission"

fn up(): void throws Exception {
    permission.define(abilities())
}

fn down(): void throws Exception {
    permission.undefine(abilities())
}

private fn abilities(): string[] {
    return ["products.manage", "orders.manage"]
}
```

`permission.undefine` takes the abilities from every role that held them, then removes them.

Grant them to roles in a seeder (`permission.createRole("staff", ["products.manage", "orders.manage"])`) and give users roles with `permission.assignRole(userId, roleId)`. A name that was never defined throws, so a typo fails loudly.

Seeders run once, on a fresh database. If a database already exists and holds its roles, a seeder change doesn't reach it. In development, run `migrate:fresh` and `db:seed`. For a database that must keep its data, grant the new abilities in the same migration that defines them: `permission.grant("staff", ["products.manage"])` adds them to the role and keeps what it already holds.

**3. Teams, with a different role in each.** This is for multi-tenant apps like BridgeBoard. The roles belong to a team, and a gate works out the team from the record the route names and asks within it. See "Abilities within a team" in the Savy guide, and BridgeBoard's `app/gates/membership.dx`.

In every case, authorization lives in the route or in the owner scope. Controllers never check permissions themselves.

## Validation and errors

```dex
struct SaveTask {
    title: string `validate:"required|string|max:255"`
    boardId: long `validate:"required|integer|exists:boards,id"`
    dueOn: string? `validate:"nullable|date"`
}
```

- Input is a struct in `app/http/requests/` with `validate` tags. `validator.validate(req, X {})` returns the struct, or answers 422 with the errors for each field. `make:request SaveTask --model=Task` writes a first draft.
- When the tags can't express a rule: `validator.reject("field", "message")` gives the same 422.
- Every other refusal is `response.abort(status, message)`, `abortIf` or `abortUnless`. All of them throw. A failure is never a value passed back up the call chain.
- If a write breaks a database constraint (unique, foreign key, not null), the client already gets a 422, not a 500.

## Style

- **One step per line.** Get the data, then return it. Never `return response.created(R.make(Repo.create(...)))`.
- **Named arguments** wherever a value would be ambiguous: `history.record(task.id, kind: "moved", by: me)`.
- Structs and constants go at the top of a file.
- A blank line between a block of declarations and the `if`/loop after it. Split long functions.
- Comments only for a non-obvious *why*. No file-header comments, and no comments that narrate the code.
- **One helper per job**, with the same name everywhere (`dates.now()`). Search `app/helpers/` before adding one. Never add a second helper that does the same thing under another name. String work goes through `Str`.
- `json.of(value)` makes a `json.Value` from anything; `{}` is the empty object.
- Events: one file per event, mapped to listeners in one place. Work the client doesn't need to wait for goes in `queue.afterResponse` inside the listener. Work that must happen goes on the queue (`event.listenQueued`, or `queue.dispatch` of a job registered in `app/jobs/jobs.dx`).

```dex
// app/events/orderPlaced.dx
import "savy/events/event"
import "@/app/models/order" as "Order"
import "@/app/models/user" as "User"

fn name(): string {
    return "order.placed"
}

fn dispatch(order: Order, by: User): void throws Exception {
    event.dispatch(name(), { orderId: order.id, userId: by.id })
}

// app/events/events.dx, loaded by .withEvents([events.register]) in bootstrap/app.dx
fn register(): void {
    event.listen(OrderPlaced.name(), [sendReceipt.handle, updateStock.handle])
}
```

The starter keeps a single `app/events.dx`. Move to the `app/events/` folder when the app's first real event arrives.
- Don't name other frameworks in code, comments, docs or tests. Describe the concept directly.

## An MCP endpoint

Savy has no MCP module. An app exposes one as an ordinary guarded route that answers JSON-RPC: `initialize`, `ping`, `tools/list` and `tools/call`. Each tool calls the **same repositories and models** the controllers call, so permissions, rules and audit stay identical. Report a refusal (`response.HttpException`, `response.Invalid`) in the tool result with `isError: true`, not as a protocol error.

BridgeBoard has a working example: `api/app/http/controllers/mcpController.dx` and `api/app/mcp/tools.dx`, routed as `api.post("/mcp", McpController.handle)` behind the token guard.

## Commands

```
dex mod download                     # fetch dependencies
dex build main.dx                    # build (formats + lints); output in build/main
./build/main                         # serve, plus queues and schedule
./build/main migrate | migrate:fresh | migrate:rollback | db:seed
./build/main models:sync | route:list | event:list
dex test                             # runs every *_test.dx under this folder
```

A build compiles the whole app to native code, so it takes up to a minute. Unchanged parts are cached. `dex test` compiles each test file as its own program, so a full run takes several minutes: while iterating, run one file with `dex test tests/orders_test.dx`. Migrations are compiled in, so rebuild after adding one.

A new table, in this order, because each step reads what the one before made:

```
./build/main make:model Invoice -m              # model + create migration
# add the columns to database/migrations/<date>_create_invoices_table.dx
dex build main.dx && ./build/main migrate       # the table must exist before the next step
./build/main make:controller InvoiceController  # also writes SaveInvoice/EditInvoice, InvoiceResource, InvoiceRepository
# add the routes it prints, behind the guard and .can() the app needs
dex build main.dx
```

The generated files follow these conventions and build as they are. They are a first version, so shape them to the endpoint:
- Take `me: User` where the handler needs the signed-in user, and pass `by` where the write records who did it, for example to set an owner.
- Drop request fields the client must not set (an owner id comes from `me`).
- Add `unique:` rules and the rules about the data in the repository.
- Leave out the handlers you don't need.

`make:request`, `make:resource` and `make:repository` each write one of those files on its own. A request struct whose name starts with `Edit` gets every field nullable, for a PATCH.

## Deploying to DexRail

DexRail (https://console.dexrail.app) builds a Savy app from its repository with no Dockerfile: it fetches the dex release that `dex.mod` names and runs the binary, which serves the API, works the queues and runs the schedule. It sets `PORT`, which the starter reads when `APP_PORT` is unset.

The person makes a DexRail API token (Account, API tokens) and connects your agent to DexRail's MCP server from there. They also download `DEXRAIL_AGENT.md` from that page: read it before deploying. A private repository also needs their GitHub sign-in on DexRail's Integrations page, which only a person can add.

Describe the project in a `dexrail.yaml` at the top of the repository. For a Savy API in `api/` and a React or Vite front end in `web/` (a PWA is the same):

```yaml
dexrail: 1
project: Shop
variables:
  APP_ENV: production
  APP_KEY: ${APP_KEY}
  DB_CONNECTION: postgres
  DB_HOST: db
  DB_DATABASE: app
  DB_USERNAME: app
  DB_PASSWORD: ${DB_PASSWORD}
services:
  db:
    database: postgres
  migrate:
    repo: https://github.com/you/shop.git
    folder: api
    run_once: true
    command: [/app/server, migrate]
  api:
    repo: https://github.com/you/shop.git
    folder: api
    port: 8000
    addresses: [shop.example.com/api]
  web:
    repo: https://github.com/you/shop.git
    folder: web
    port: 8080
    addresses: [shop.example.com]
```

- `migrate` runs on every deploy, before the API starts.
- The API sits under `/api` on the front end's host, and the path is passed on as it is. Savy routes already start with `/api`, so the front end calls `/api/...` and needs no API address at build time.
- A front end with no server needs no Dockerfile: DexRail builds it and serves the files, falling back to `index.html` for its routes, and never caches the service worker.
- If the app keeps uploads on disk, add `storage: [/app/storage]` to `api`. A service with storage runs one instance.
- Keep secrets out of the file. `APP_KEY` is 64 hex digits (`openssl rand -hex 32`), and is passed as a value when the file is applied.

Deploy in this order:
1. Call `apply_project_file` with the file as JSON, without `apply` first, and show the person the plan. Then call it with `apply: true`, passing `APP_KEY` in `values`.
2. Deploy `db` alone (`deploy_service`) and wait for it to be live. DexRail makes the database's password. Read it from `call_api` `GET /services/<db id>/connection`, whose `url` is `postgres://app:<password>@db:5432/app`. Set it with `set_variables` on the project as `DB_PASSWORD`, and never print it.
3. `deploy_project`, then follow each deploy with `get_deploy` until it is live. Read the log of any that fails.

After a change to the file, apply it again: services change only in what the file states, and nothing is removed.

## Checking your work

1. `dex build main.dx` builds with **no lint findings**. Fix findings; don't turn rules off.
2. Write tests with `savy/testing/http`. They send requests through the real routes, guards and gates with no server running. Tests live in `tests/`, one `<area>_test.dx` per area, each a program with `fn main()` that fails on a false `assert(...)`. A shared `tests/support.dx` boots the app on a fresh SQLite file per suite, removed first so every run starts clean. The starter ships both files: copy `tests/users_test.dx` for each new area.

```dex
// tests/support.dx
import "file"
import "savy/database/migrator"
import "savy/encryption/crypt"
import "savy/support/env"
import "@/bootstrap/app"
import "@/database/seeders/databaseSeeder"

fn boot(suite: string): void throws Exception {
    let database: string = "build/test-" + suite + ".sqlite"
    foreach (["", "-wal", "-shm"] as suffix) {
        file.remove(database + suffix)
    }

    env.set("APP_ENV", "testing")
    env.set("APP_KEY", crypt.generateKey())
    env.set("DB_CONNECTION", "sqlite")
    env.set("DB_DATABASE", database)
    env.set("CACHE_STORE", "array")
    env.set("QUEUE_CONNECTION", "sync")
    env.set("BROADCAST_CONNECTION", "null")
    env.set("MAIL_MAILER", "array")
    app.create()
    migrator.migrate()
    databaseSeeder.run()
}
```

```dex
// tests/projects_test.dx
import "fmt"
import "savy/testing/http" as "test"
import "@/tests/support"

fn main(): void {
    try {
        support.boot("projects")
    } catch (e: Exception) {
        fmt.println("boot failed: " + e.message)
        assert(false)
    }

    let login = test.post("/api/login", { email: "ada@example.com", password: "password", deviceName: "test" })
    login.assertStatus(201)
    let token: string = login.json()["token"].asString()

    test.post("/api/projects", { name: "" }, token: token).assertStatus(422)
    test.get("/api/projects/999", token: token).assertStatus(404)
    test.get("/api/projects").assertStatus(401)
}
```

Lint reports an exception that could escape `main`, so calls that throw go inside `try`. Cover the happy path, a 422, a 404 for another user's record, a 401, and a 403 for a role without the ability if the app has roles. `dex test` runs every `*_test.dx` under the current folder.
3. `dex test --lint` passes, with no lint findings. Plain `dex test` leaves lint off in tests. Read its summary line (`N passed, 0 failed`); it exits non-zero when any file fails.
4. For anything a test can't reach: `migrate:fresh`, `db:seed`, `./build/main`, then exercise it with `curl`.

Report what you ran and what it printed. If a step fails or was skipped, say so.
