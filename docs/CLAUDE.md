# Building with Savy

Savy is a full-stack web framework for Dex. An app is a Dex module that requires Savy, and it compiles to one native binary that serves HTTP and also runs the queues, the schedule and the app's commands.

This file is the `CLAUDE.md` of the savy-app starter, so an app copied from it already has it. For any other Savy app, copy it into the root as `CLAUDE.md` (or `AGENTS.md`). It tells an agent how a Savy app is laid out, how its code is written, and how to check its work.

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

Read the starter before adding to it. Its `routes/api.dx`, `app/guards/token.dx`, `app/gates/permissions.dx`, `app/models/user.dx` and `app/http/controllers/userController.dx` are the shortest correct examples of each piece. Remove its example posts once the app has real models of its own.

The starter is small on purpose. As the app grows, follow the conventions below, which BridgeBoard follows in full: writes move into `app/repositories/` (`make:repository` creates it), and events get a file each in `app/events/`.

## Reference material

Dex is a young language, and Savy is younger. Neither is well represented in training data, so **do not guess syntax or APIs from other languages or frameworks**. Read the reference instead. All of it is public:

| What | Where |
| --- | --- |
| The Dex language and standard library (types, generics, errors, concurrency, `http`, `json`, `db`, `crypto`, `file`, `time`, lint rules) | https://raw.githubusercontent.com/ensamuel7/dex/main/LANGUAGE.md |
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

Add `.reference/` to `.gitignore`. Then `grep -n` these files before writing code you aren't sure of. `dex-language.md` is long (about 6,000 lines), so search it by heading rather than reading it whole.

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
- There is no force-unwrap and no `??`. Check `x == null` or `x != null`, and the compiler narrows `x` to `T` after the check, including after an early `return` and on the right side of `&&`/`||`.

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
- Any query the app asks for more than once gets a name in the model (a scope): `Board.active(teamId)`, `Task.forWeek(...)`. Raw SQL lives only in models, with `:name` bindings and long queries in backtick strings.
- SQL must run on SQLite, Postgres and MySQL. Dates, weeks, days between and filtered counts go through `savy/database/sql` expressions on a model query, read with `getAs(Shape {})`. Never use `::date`, `FILTER` or `generate_series` in raw SQL.
- Load relationships with `with([...])` (one query per relationship, never N+1).
- Models have no side effects.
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

- Every database write lives in `app/repositories/xRepository.dx`, imported as `XRepository`. The repository holds the rules about the data (`response.abort...`, `validator.reject`), the audit line, and the event. This way the API, an MCP endpoint, commands and seeders all behave the same.
- A repository takes its own input struct (`BoardRepository.NewBoard`), never a request struct.
- The acting user is `by: User`, written last: `BoardRepository.archive(board, by)`.
- A write that takes more than one step goes in `DB.transaction`.
- `make:repository Board` writes the first version.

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
- For a PATCH, `request.only(req, [...keys])` passes along only the keys that were sent.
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

## Routes, guards and gates

```dex
fn register(): void {
    route.group("/api/auth", [rateLimiter.throttle(20, 60)], fn(): void {
        route.post("/login", AuthController.login)
    })

    let api = route.guard(token.user)
        .prefix("/api")
        .middleware([rateLimiter.throttle(120, 60)])
        .authorizeWith(membership.check)

    api.get("/me", ProfileController.show)

    api.get("/teams/:team/boards", BoardController.index).can("view")
    api.post("/teams/:team/boards", BoardController.store).can("boards.create")

    let board = api.prefix("/boards/:board")
    board.patch("/", BoardController.update).can("boards.manage")
    board.delete("/", BoardController.destroy).can("boards.manage")
}
```

- One `register()`, read top to bottom, with sections as prefixes. Don't write helper functions that register routes.
- A **guard** (`app/guards/`) returns who is asking, or null to answer 401. A guarded handler receives that value as its second argument: `fn show(req: http.HttpRequest, me: User)`.
- A **gate** (`app/gates/`, named for what it checks) receives the request, the user and the ability, and refuses by aborting. Each route declares what it needs with `.can("tasks.update")`. Authorization lives here and nowhere else.
- Roles and permissions come from `savy/auth/permission` (team-scoped, with wildcards like `tasks.*`). API tokens come from `savy/auth/warden`.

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
- Events: `app/events/taskMoved.dx` with `name()` and `dispatch(...)`, mapped in `app/events/events.dx` with `event.listen(name, [a, b])`. Work the client doesn't need to wait for goes in `queue.afterResponse`. Work that must happen goes on the queue.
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
./build/main make:model Invoice -m | make:request SaveInvoice --model=Invoice
./build/main make:controller InvoiceController | make:repository Invoice
./build/main models:sync | route:list | event:list
dex test                             # runs *_test.dx files
```

Migrations are compiled in, so rebuild after adding one.

## Checking your work

1. `dex build main.dx` builds with **no lint findings**. Fix findings; don't turn rules off.
2. Write tests with `savy/testing/http`. They send requests through the real routes, guards and gates with no server running, on their own SQLite file (`env.set("DB_DATABASE", "build/test.sqlite")` before `app.create()`). Give each test file its own database. Cover the happy path, a 422, a 403/404 for someone outside the team, and a 401.
3. `dex test` passes.
4. For anything a test can't reach: `migrate:fresh`, `db:seed`, `./build/main`, then exercise it with `curl`.

Report what you ran and what it printed. If a step fails or was skipped, say so.
