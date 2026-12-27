# Luxid

A web framework for [Xenith](https://github.com/jhayonline/xenith). Handlers take a request
and return a response, middleware is a handler too, and each controller brings its own
routes.

```xenith
grab { router, get, listen, logger, text, Request, Response } from "luxid";
grab { routes as users } from "controllers/users";

function home(request: Request) -> Response {
    return text("Hello, World!");
}

function main() -> i32 {
    let server = listen("127.0.0.1:8080", {});
    let site = router()
        .add(get("/", home))
        .nest("/users", users())
        .layer(logger);

    server.serve(site);
    return 0;
}
```

## Install

Luxid needs a Xenith newer than 0.8.3. Declare it in your project's `xenith.toml`:

```toml
[dependencies]
luxid = { path = "~/software/personal/xenith/luxid" }
```

## Controllers

A controller is a file with a `routes` function, which returns a list of its routes. It doesn't know where it is used; `nest`
decides that.

```xenith
grab { get, json, fail, Route, Request, Response } from "luxid";

struct User {
    id: string,
    name: string
}

export function routes() -> list<Route> {
    return [
        get("/", index),
        get("/:id", show)
    ];
}

function index(request: Request) -> Response {
    return json([User { id: "1", name: "Ama" }]);
}

function show(request: Request) -> Response {
    let id = request.param("id");
    if (id != "1") return fail(404, "there is no such user");

    return json(User { id: id, name: "Ama" });
}
```

- `get`, `post`, `put`, `patch` and `delete` make a route, and `route(method, ...)` one for
  any other method.
- `:id` matches one part of a path, and `*rest` at the end all that is left. `/users/me`
  comes before `/users/:id`, whichever was added first.
- `delete("/:id", remove).with(admin)` puts a middleware around one route.
- On the site, `add(route)` adds one route and `nest(prefix, routes)` those of a controller.
- A controller can have others below it: `[...] + under("/:id/comments", comments())`.
- What handlers need, such as a database, is a parameter of `routes`; see
  [`examples/notes`](examples/notes).

## Requests

| | |
|---|---|
| `request.param("id")` | a part of the path that the route names |
| `request.query("page", "1")` | a value after the `?`, or the second one |
| `request.header("accept", "")` | a header, by its name in lower case |
| `request.read_json<User>()` | the JSON in the body as a `User` |
| `request.read_text()` | an `Outcome` with the body as text |
| `request.method`, `path`, `body`, `peer` | as they came |

A body that doesn't fit the type becomes a 422 without any code of yours:

```xenith
struct NewUser {
    name: string,
    age: i32,
    tags: list<string> = []
}

function create(request: Request) -> Response {
    let user = request.read_json<NewUser>();

    return json(user).with_status(201);
}
```

Without an age the client gets `{"error": "age is missing"}`, and with the wrong kind of
value `{"error": "tags[0]: expected a string, found a number"}`. Fields with a default and
those of type `Option` may be missing.

## Responses

`text`, `html` and `json` answer 200 with a body, `empty(204)` only a status, `redirect(to)`
303, and `fail(404, "message")` an error as `{"error": "message"}`. `with_status(201)` and
`with_header(name, value)` change one.

## Middleware

A middleware has the same type as a handler. It calls `request.next()` to go on, or answers
itself:

```xenith
function signed_in(request: Request) -> Response {
    let token = request.header("authorization", "");
    if (token != "secret") return fail(401, "sign in first");

    return request.with_value("user", "ama").next();
}
```

Handlers after it read `request.value("user")`. There are three places for a middleware:

```xenith
delete("/:id", remove).with(admin)                    # one route
.nest("/admin", admin_routes().all_with(signed_in))   # every route of a controller
.layer(logger)                                        # the whole site
```

Those around the whole site also see requests that no route matches.

An error in a handler becomes a 500, which middleware sees like any other response. Its
message goes to the log, not to the client.

## Options

`listen(address, { ... })` takes:

| Option | Default | |
|---|---|---|
| `workers` | 1 | processes that share the work, for more processor cores |
| `certificate`, `key` | none | PEM files, for HTTPS |
| `body_limit` | 1048576 | the largest body, in bytes |
| `idle_ms` | 30000 | how long a client may be silent |
| `request_ms` | 60000 | how long a request may take to arrive |

Open databases after `listen`, so that each worker has its own connection.

## Tests

`site.handle(test_request("GET", "/users/1", ""))` answers without a server. Luxid's own
tests run with `xenith run` in [`tests`](tests).

## Limits

- Names that modules export share one space in Xenith for now. Some in `std::db`, such as
  `query` and `delete`, are Luxid's too, so rename them when you import them:
  `grab { delete as delete_row } from "std::db"`. For the same reason, give what your own
  modules export names that Luxid doesn't have.
- There are no cookies, static files, forms or WebSockets yet.
