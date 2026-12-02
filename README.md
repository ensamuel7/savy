# Savy

A web framework for [Dex](https://github.com/ensamuel7/dex), in the spirit of Laravel: routes, controllers, middleware and guards, compiled to a native binary.

```dex
import "savy/route"
import "@/app/controllers/userController"
import "@/app/middleware/auth"

fn main(): void {
    let users: userController.UserController = userController.UserController {}

    route.group("/api", [auth.check], fn(): void {
        route.get("/users", users.index)
        route.get("/users/:id", users.show)
    })

    route.serve(8000)
}
```

## Start

`example-app/` is a working application. Copy it, then:

```sh
dex run main.dx
```

Savy needs dex 0.9.47 or later.

## Docs

- [How an app is laid out](docs/structure.md)
- [Routing and middleware](docs/routing.md)
- [Guards: who is asking](docs/guards.md)
- [Responses](docs/responses.md)
