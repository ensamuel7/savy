# Routing and middleware

## Routes

```dex
route.get("/users", users.index)
route.post("/users", users.store)
route.put("/users/:id", users.update)
route.patch("/users/:id", users.update)
route.delete("/users/:id", users.destroy)
```

A handler is a `route.Handler`, any function of this shape:

```dex
fn index(req: http.HttpRequest): http.HttpResponse
```

A plain function, a lambda, or a controller method (`users.index`, the controller bound to it) all fit. `:id` segments arrive in `req.params`.

## Groups

```dex
route.group("/api", [auth.check, throttle.limit], fn(): void {
    route.get("/users", users.index)
})
```

Everything registered inside the function gets the prefix and the middleware. Groups nest: an inner group's prefix follows the outer one, and the outer group's middleware runs first.

## Middleware

A middleware is a `route.Middleware`: it receives the request and the next handler, and either calls `next` or answers itself.

```dex
fn check(req: http.HttpRequest, next: route.Handler): http.HttpResponse {
    if (req.headers.get("authorization") != "Bearer secret") {
        return response.unauthorized()
    }

    return next(req)
}
```

## What it costs

Groups and middleware are resolved when the routes are registered, not when a request arrives. Each route's middleware is wrapped around its handler once, at start-up, into a single function, so a request pays one call per middleware and nothing else: no lookup of which group it belongs to, no list walked.
