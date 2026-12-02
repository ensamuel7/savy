# How an app is laid out

```
example-app/
  dex.mod                 the app's module, and Savy as a dependency
  main.dx                 registers routes and starts the server
  routes/api.dx           the routes
  app/controllers/        handlers, grouped by what they serve
  app/middleware/         code that runs before a group's handlers
  app/guards/             code that decides who is asking
```

Savy itself is a dependency, the way `vendor/laravel/framework` is to a Laravel app. The app's `dex.mod` names it:

```
module example.com/app

require github.com/ensamuel7/savy v0.1.0 as savy
```

`as savy` is what lets every file write `import "savy/route"` instead of the full module path.

## Imports

One way for each kind of import:

| What | Write |
|---|---|
| The standard library | `import "http"` |
| A file of your own app | `import "@/app/controllers/userController"` |
| Savy, or any dependency | `import "savy/route"` |

`@/` is the root of your app, wherever the importing file is, so nothing needs `../../`.
