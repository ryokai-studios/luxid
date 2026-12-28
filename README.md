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

Luxid needs Xenith 0.8.7 or newer. Declare it in your project's `xenith.toml`:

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
| `request.cookie("theme", "light")` | a cookie |
| `request.session("user", "")` | a value in the [session](#sessions) |
| `request.read_json<User>()` | the JSON in the body as a `User` |
| `request.read_form<SignUp>()` | the form in the body as a `SignUp` |
| `request.read_query<Search>()` | everything after the `?` as a `Search` |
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

## Forms

`read_form` makes a struct from a form in the same way:

```xenith
struct SignUp {
    name: string,
    age: i32,
    email: Option<string>,
    newsletter: bool = false,
    topics: list<string> = []
}

function sign_up(request: Request) -> Response {
    let form = request.read_form<SignUp>();

    return redirect("/welcome");
}
```

- What doesn't fit is a 422, such as `age: expected a whole number, found "abc"`.
- Browsers leave out a box that isn't ticked, so give a `bool` the default `false`.
- A `list` gets every value with its name, as from several boxes. An empty field is `None` for
  an `Option`.
- A body of another kind is a 415. Forms with files don't work yet.

## Responses

`text`, `html` and `json` answer 200 with a body, `empty(204)` only a status, `redirect(to)`
303, and `fail(404, "message")` an error as `{"error": "message"}`. `with_status(201)` and
`with_header(name, value)` change one.

`html` takes the text as it is. Put `escape_html(name)` around every value that a visitor could
have written, or they can add scripts to your page.

## Cookies

```xenith
return html(page)
    .with_cookie("theme", "dark", { max_age: 31536000 })
    .without_cookie("banner");
```

| Option | Default | |
|---|---|---|
| `max_age` | 0 | seconds to keep it; 0 is until the browser closes |
| `path` | `"/"` | the part of the site that gets it |
| `secure` | `true` | only sent over HTTPS |
| `http_only` | `true` | scripts on the page can't read it |
| `same_site` | `SameSite::Lax` | `Strict`, `Lax` or `None`: whether requests from other sites have it |

Chrome takes `secure` cookies from `localhost` and `127.0.0.1` without HTTPS. Safari doesn't, so
use `secure: false` there while you develop. A cookie with another `path` needs
`forget_cookie(name, options)` with the same options, instead of `without_cookie`.

## Sessions

A session remembers who is there. Put its middleware around the site, with a secret of at least
32 characters that isn't in your code:

```xenith
let secret = variable("SESSION_SECRET")[0];    # `get` of `std::env`

let site = router()
    .add(get("/", home))
    .layer(sessions(secret, {}));
```

Handlers read it from the request, and change it on the response:

```xenith
redirect("/").with_session("user", "7")
request.session("user", "")
redirect("/").without_session()
```

- Everything is in a signed cookie. It works with several `workers` and after a restart, and
  nobody can change it. **Visitors can read their own**, so don't put secrets there.
- It holds about 2 KB. More than fits in a cookie is an error.
- It lasts 14 days, or `max_age` seconds, and starts again when it is used in its second half.
- `without_session` ends it in that browser. A copy that someone took works until it is too
  old. Only a new secret ends all sessions.
- Other options are `name`, the name of the cookie, and `secure`.

[`examples/accounts`](examples/accounts) has a whole site with accounts, and passwords from
`std::crypto`. Start it with `SESSION_SECRET=$(openssl rand -hex 32) xenith run`.

## Calls from other sites

A page on `https://app.example.com` can only use an API on another address if that allows it.
`cors` does:

```xenith
let site = router()
    .nest("/api", api())
    .layer(cors({ origins: ["https://app.example.com", "http://localhost:3000"] }))
    .layer(logger);
```

Make it the first `layer`, before any that asks for a sign-in. Browsers first send a question
without cookies or a token, and `cors` answers that. For the same reason it doesn't work with
`with` or `all_with`.

| Option | Default | |
|---|---|---|
| `origins` | | the sites that may, written like `https://example.com`, or `["*"]` for all |
| `credentials` | `false` | whether they may send cookies; not with `*` |
| `methods` | the usual ones | what they may do |
| `headers` | `Content-Type`, `Authorization` | the headers they may send |
| `exposed` | none | more headers of an answer that they may read |
| `max_age` | 600 | seconds for which browsers remember this |

- `credentials` also needs `fetch(address, { credentials: "include" })` on the page.
- Cookies are only sent within one site, as from `app.example.com` to `api.example.com`,
  because they are `SameSite=Lax`. From a site with another domain, use a token.
- This is a rule for browsers and doesn't protect an API. Other programs can call it anyway.

## Files

```xenith
.nest("/assets", files("public", {}))
```

This answers `/assets/site.css` with `public/site.css`. Browsers keep files, and ask each time
whether they changed. With `{ max_age: 3600 }` they don't ask for an hour. `file("page.html")` is one file as a response.

- Nothing outside the folder can be asked for, and neither can names that start with a dot.
  Links in the folder are followed.
- A folder isn't listed, and has no `index.html` by itself.
- Files are read whole, so this isn't for large videos.

## Async handlers

A handler can be an `async function`. Calls without `await` run at the same time, so this page
takes as long as the slower of the two:

```xenith
async function dashboard(request: Request) -> Response {
    let user = load_user(7);
    let posts = load_posts(7);

    return json(Dashboard {
        user: await user,
        posts: await posts
    });
}
```

Every request has a task of its own, so an ordinary handler that waits doesn't hold up others
either. It can also start an `async` function without waiting for it, such as
`send_welcome(user);`. The client gets the answer first, and an error goes to the log.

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

- There are no uploads, templates or WebSockets yet.
- Nothing limits how often someone can try to sign in. Leave that to a proxy, or count it
  yourself. Each try takes 32 MB for a moment.
