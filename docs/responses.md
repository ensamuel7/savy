# Responses

`savy/response` builds JSON answers. Each takes a JSON value, and an object literal already is one, so nothing needs encoding by hand:

```dex
return response.ok({ items: items, total: items.len() })
return response.created({ id: id })
return response.noContent()
return response.badRequest("name is required")
return response.unauthorized()
return response.forbidden()
return response.notFound()
return response.redirect("/login")
```

Structs and arrays of structs convert inside a literal: `{ items: users }` with `users` a `User[]` is enough.
