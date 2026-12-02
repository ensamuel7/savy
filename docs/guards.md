# Guards: who is asking

Middleware can refuse a request, but it cannot tell the handler who is asking. A guard can. It reads the request and returns the context the handler needs, or `null` to refuse:

```dex
struct Ctx {
    userId: long
    role: string
}

fn user(req: http.HttpRequest): Ctx? {
    if (req.headers.get("authorization") != "Bearer secret") {
        return null
    }

    return Ctx { userId: 7, role: "admin" }
}
```

A guarded handler takes that context as a second argument:

```dex
fn show(req: http.HttpRequest, ctx: session.Ctx): http.HttpResponse {
    return response.ok({ id: ctx.userId, role: ctx.role })
}

route.get("/me", route.guarded(session.user, profileController.show))
```

A refused request is answered 401 and never reaches the handler. The context type is the app's own: Savy does not know what `Ctx` holds, and the compiler checks that the guard and the handler agree on it.

Coming next: a guard on a whole group, so its routes are written once without wrapping each.
