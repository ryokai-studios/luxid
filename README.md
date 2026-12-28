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

Luxid needs [Xenith](https://github.com/jhayonline/xenith) 0.8.13 or newer. Get a copy of it:

```sh
git clone https://github.com/ryokai-studios/luxid.git ~/luxid
```

Then declare it in your project's `xenith.toml`:

```toml
[dependencies]
luxid = { path = "~/luxid" }
```

Until December 2026, Luxid was a framework in Lua. Its last version is
[0.1.0 Preview 2](https://github.com/ryokai-studios/luxid/releases/tag/v0.1.0-preview.2).

## Controllers

A controller is a file that ends with a `routes` function, which returns a list of its routes.
It doesn't know where it is used; `nest` decides that.

```xenith
grab { get, json, fail, Route, Request, Response } from "luxid";

struct User {
    id: string,
    name: string
}

function index(request: Request) -> Response {
    return json([User { id: "1", name: "Ama" }]);
}

function show(request: Request) -> Response {
    let id = request.param("id");
    if (id != "1") return fail(404, "there is no such user");

    return json(User { id: id, name: "Ama" });
}

export function routes() -> list<Route> {
    return [
        get("/", index),
        get("/:id", show)
    ];
}
```

- `get`, `post`, `put`, `patch` and `delete` make a route, and `route(method, ...)` one for
  any other method.
- `:id` matches one part of a path, and `*rest` at the end all that is left. `/users/me`
  comes before `/users/:id`, whichever was added first.
- `delete("/:id", remove).with(admin)` puts a middleware around one route.
- On the site, `add(route)` adds one route and `nest(prefix, routes)` those of a controller.
- A controller can have others below it: `[...] + under("/:id/comments", comments())`.

### Handlers with a database

What handlers need, such as a database, is a parameter of `routes`. `controller` gives it to each
of them, before the request:

```xenith
grab { controller, json, Route, Request, Response } from "luxid";
grab { Database } from "xorm";

async function index(db: Database, request: Request) -> Response {
    return json(await User::find().all(db));
}

export function routes(db: Database) -> list<Route> {
    let on = controller(db);

    return [
        on.get("/", index),
        on.post("/", create).with(slow)
    ];
}
```

- `on` has `get`, `post`, `put`, `patch`, `delete` and `route`, as above.
- It can hold a value of any type. If handlers need several things, make a struct of them.
- Handlers without a database still use `get("/", home)`, also in the same list.

[`examples/notes`](examples/notes) is a whole one.

## Requests

| | |
|---|---|
| `request.param("id")` | a part of the path that the route names |
| `request.query("page", "1")` | a value after the `?`, or the second one |
| `request.header("accept", "")` | a header, by its name in lower case |
| `request.cookie("theme", "light")` | a cookie |
| `request.session("user", "")` | a value in the [session](#sessions) |
| `let data: User = request.read_json();` | the JSON in the body as a `User` |
| `let data: SignUp = request.read_form();` | the form in the body as a `SignUp` |
| `let data: Search = request.read_query();` | everything after the `?` as a `Search` |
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
    let data: NewUser = request.read_json();

    return json(data).with_status(201);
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
    let data: SignUp = request.read_form();

    return redirect("/welcome");
}
```

- What doesn't fit is a 422, such as `age: expected a whole number, found "abc"`.
- Browsers leave out a box that isn't ticked, so give a `bool` the default `false`.
- A `list` gets every value with its name, as from several boxes. An empty field is `None` for
  an `Option`.
- A body of another kind is a 415.

### Files in forms

With `<form method="post" enctype="multipart/form-data">`, a form can bring files:

```xenith
function add_photo(request: Request) -> Response {
    let data: NewPhoto = request.read_form();
    let photo = request.upload("photo");
    let name = photo.save_in("photos");

    return redirect("/photos/" + name);
}
```

- An `Upload` has a `name`, a `kind` such as `image/png`, and `data`. The name and the kind are
  what the client says, so don't trust them.
- `save_in` writes the file under a new name that nobody can guess, and gives you that name. It
  keeps an ending such as `.png`, but not one that browsers would run, such as `.html` or `.svg`.
- Without a file, `upload` answers 422. `uploads("photos")` gives all of them as a list, which
  may be empty.
- A request may have 1 MB. For more, raise `body_limit` in the [options](#options). The whole
  request is in memory while you handle it.

## Validation

`validate` checks what a client sent, in JSON, a form or a query. Write the rules next to the
name of each field:

```xenith
grab { json, validate, required, email, min, Request, Response } from "luxid";

struct NewAccount {
    name: string,
    email: string,
    password: string
}

function register(request: Request) -> Response {
    let data: NewAccount = request.read_json();
    let validated = data.validate({
        name: required().max(100),
        email: email().max(200),
        password: min(10).max(200)
    });

    return json("Welcome, " + validated.name).with_status(201);
}
```

`validate` gives the same data back, now checked. If a field breaks a rule, the handler ends
there and the client gets a 422 with the first problem of each field:

```json
{
  "error": "email has to be an email address",
  "errors": {
    "email": "email has to be an email address",
    "password": "password needs at least 10 characters"
  }
}
```

| Rule | The field |
|---|---|
| `required()` | isn't `None`, an empty list, or a text of only spaces |
| `min(10)`, `max(100)` | has so many characters or items; for a number, the number itself |
| `email()` | looks like an email address |
| `url()` | starts with `http://` or `https://` |
| `one_of(["S", "M"])` | is one of these texts |
| `matches(raw("^[A-Z]{3}-\d+$"))` | matches a [pattern](https://github.com/jhayonline/xenith/blob/main/docs/tutorial/20-standard-library.md#patterns); `^` and `$` stand for its start and end |
| `same("password")` | is the same as another field |
| `check(is_color)` | passes a function of yours |

- Import the first rule of a line. Those after a dot come with it.
- The compiler finds a misspelled field or rule. A rule that doesn't fit the type of its field
  is an error on every request, so your first test finds it.
- An `Option` that is `None` only fails `required()`. An empty text is still checked.
- Your own rule takes the text, and gives what is wrong or an empty text:

```xenith
function is_color(text: string) -> string {
    return starts_with(text, "#") ? "" : "has to start with #";
}
```

- `data.problems({ ... })` gives the problems as a list instead, for a handler that answers with
  a page. `fail_with(422, problems)` is the answer that `validate` gives.
- A struct inside another has its own rules: `order.address.validate({ ... })`.
- A field that is missing or has the wrong type is found before the rules, by `read_json`. That
  answer has only the `error`.

### Types in their own files

In a larger site, keep what clients send and get in a folder `types`, with a file for each
controller. The rules of a struct are its function `rules`:

```xenith
# types/auth.xen
grab { required, email, min, Rules } from "luxid";

export struct NewAccount {
    name: string,
    email: string,
    password: string
}

export function NewAccount::rules() -> Rules<NewAccount> {
    return {
        name: required().max(100),
        email: email().max(200),
        password: min(10).max(200)
    };
}
```

```xenith
# controllers/auth.xen
let data: NewAccount = request.read_json();
let validated = data.validate(NewAccount::rules());
```

## Responses

`text`, `html` and `json` answer 200 with a body, `empty(204)` only a status, `redirect(to)`
303, and `fail(404, "message")` an error as `{"error": "message"}`. `with_status(201)` and
`with_header(name, value)` change one.

`html` takes the text as it is. Put `escape_html(name)` around every value that a visitor could
have written, or they can add scripts to your page.

## Answers in pieces

`stream` sends each piece when it is written, so the client doesn't wait for all of it:

```xenith
function clock(request: Request) -> Response {
    return stream("text/event-stream", fn(out: Stream) -> null {
        while (out.is_open()) {
            out.write("data: {unix_seconds()}\n\n");
            sleep_millis(1000i64);
        }
    });
}
```

This one is for `new EventSource("/clock")` in a page.

- `is_open()` is false when the client has left or the server is stopping. Work without an end
  should ask it each time.
- `write_bytes` sends `bytes`. If you know the size, `sized_stream(kind, length, work)` lets
  browsers show progress.
- An error in the work cuts the answer off, so the client can tell that it isn't whole.

## WebSockets

```xenith
function echo_back(request: Request) -> Response {
    return websocket(request, {}, fn(socket: Socket) -> null {
        while (socket.is_open()) {
            let answer = match socket.receive_text() {
                Some(text) => "you said " + text
                None => ""
            };

            # After the end, this does nothing.
            socket.send(answer);
        }
    });
}
```

- `receive_text()` waits for the next text, and gives `None` when the client is gone.
  `receive()` also takes bytes: it gives a `Message`, which is `Text` or `Binary`.
- `send` and `send_bytes` don't wait for the client, and any task can use them. A client that
  leaves more than 8 MB waiting is given up.
- The connection ends when the function returns, or with `close()`.
- Pages of other sites can't connect, unless you name them: `{ origins:
  ["https://app.example.com"] }`. A message may have 1 MB, or `message_limit`.
- Clients that are silent for `idle_ms` are asked whether they are still there.

### Rooms

A room sends to everyone in it, whichever worker they are connected to:

```xenith
function chat(room: Room, socket: Socket) -> null {
    room.join(socket);

    while (true) {
        let message = match socket.receive_text() {
            Some(text) => text
            None => ""
        };
        if (!socket.is_open()) return;

        room.send(message);
    }
}
```

- `room("chat")` makes one, after `listen`. The same name is the same room, in every worker.
- For rooms that come and go, such as one for each document, make `let all = rooms();` once,
  and then use `all.room_for(id)`.
- Everyone gets the messages in the same order, also those who send them.
- A socket leaves when it closes, or with `room.leave(socket)`.
- A room doesn't keep messages, and reaches the workers on one computer. A message can have
  almost 4 MB.

[`examples/live`](examples/live) is a chat with two workers.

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

## Tokens

Apps and other programs have no cookies, and send a token with each request. `jwt` makes and
checks JSON Web Tokens. A token holds a struct of yours:

```xenith
grab { controller, fail, json, jwt, Jwt, Route, Request, Response } from "luxid";

struct Visitor {
    user: i64
}

function login(tokens: Jwt, request: Request) -> Response {
    let data: Login = request.read_json();
    if (!is_right(data)) return fail(401, "wrong email or password");

    return json(SignedIn { token: tokens.sign(Visitor { user: 7 }) });
}

function show(tokens: Jwt, request: Request) -> Response {
    let visitor: Visitor = request.claims();

    return json(visitor);
}

export function routes(tokens: Jwt) -> list<Route> {
    let on = controller(tokens);

    return [
        on.post("/login", login),
        on.get("/me", show).with(tokens.signed_in())
    ];
}
```

Make `tokens` once, with a secret of at least 32 characters that isn't in your code:

```xenith
let tokens = jwt(variable("TOKEN_SECRET")[0], { max_age: 900 });    # `get` of `std::env`
```

- The client sends `Authorization: Bearer <token>`. Without a token that is right, `signed_in`
  answers 401.
- `tokens.read(token)` gives an `Option`, for a token that comes in another way.
- **Nothing can end a token before `max_age` seconds**, which are an hour if you don't say. Logging
  out only makes the client forget it, and a role in it stays until then. Keep the time short, or
  use a random token in your database, which you can delete.
- **Whoever has a token can read it**, so don't put secrets there.
- Tokens are signed with HMAC-SHA256 (`HS256`), and every other way is refused. Programs that
  check them need the same secret. Those of Google and others, signed with a key pair, can't be
  read.
- For links that do something else, such as a new password, take another secret.

## Mail

`mailer` takes the address of your mail server and who the mails are from. Make it once, and give
it to your controllers:

```xenith
let post = mailer("smtp://user:password@smtp.example.com", "Kente Shop <hello@shop.com>");
```

```xenith
async function welcome(post: Mailer, request: Request) -> Response {
    let data: NewAccount = request.read_json();

    await post.send(Mail {
        to: data.email,
        subject: "Welcome",
        text: "Hello {data.name}, your account is ready."
    });

    return empty(204);
}
```

- A `Mail` can also have an `html`, next to the `text` or instead of it, and a `reply_to`. Use
  `escape_html` for what others wrote. It goes to one person: `ama@shop.com` or
  `Ama Mensah <ama@shop.com>`. There are no attachments yet.
- With `await`, an error in sending is an error in the handler. Without it, the client doesn't
  wait, and an error only goes to the log. Then call `wait_all()` of `std::task` after `serve`, so
  that mails on their way still leave when the server stops.
- Nothing sends a mail again that didn't leave. Send it in a [job](#jobs) for that.
- `log:` as the address prints mails in the terminal instead, while you develop. `memory:` keeps
  them, and `post.sent()` lists them in your tests.
- The address has a password in it, so read it from the environment. Write `%40` for an `@` in the
  user, and `%2F` for a `/`.
- Mails and passwords only travel with TLS: after `STARTTLS` for `smtp://`, on port 587, and from
  the start for `smtps://`, on port 465. Only a server on `localhost` may do without. `?tls=off`
  allows that for others, and `?ca=file.pem` trusts a certificate of your own.

## Jobs

A job is work for after the answer, such as sending a mail. Jobs are in your database, so they
aren't lost when the program stops, and one that goes wrong is tried again.

A job is a struct, and a function does it:

```xenith
grab { enqueue } from "luxid/jobs";

export struct SendWelcome {
    user_id: i64
}

export async function send_welcome(state: State, work: SendWelcome) -> null {
    let found = await User::find_by_id(work.user_id).all(state.db);

    for (user in found) await state.post.send(welcome_mail(user));
}
```

A handler leaves one with `enqueue`:

```xenith
await enqueue(state.db, SendWelcome { user_id: user.id });
```

`main` starts a worker, which gives `state` to each function:

```xenith
let work = worker(db, state, {}).on(send_welcome).start();

server.serve(app(state));
await work.stop();
await db.close();
```

This needs [xorm](https://github.com/jhayonline/xorm) and a table. Start a migration with
`ace xorm generate create_jobs`, and give `migration/xenith.toml` Luxid as a dependency too:

```xenith
grab { create_jobs_table, drop_jobs_table } from "luxid/jobs";
grab { SchemaManager } from "xorm/migration";

export async function up(m: SchemaManager) -> null {
    await create_jobs_table(m);
}

export async function down(m: SchemaManager) -> null {
    await drop_jobs_table(m);
}
```

- **A job can be done twice.** If the program dies in the middle of one, another try begins about
  a minute later, so write jobs that may run again.
- After an error, the next try is 10 seconds later, then 20, 40 and so on. After 10 tries, the job
  stays in the table with its `error`, and `retry_failed(db)` lets all of those begin again.
- `enqueue(tx, ...)` in a transaction only leaves the job if the transaction is committed.
  `enqueue_in(db, 3600, ...)` waits for an hour first.
- Any number of processes can work on the same table, and each job goes to one of them.
- The name of the struct is in the table. If you change it, or take fields away or add some
  without a default, first let the jobs that are waiting finish.
- The options of `worker` are `at_once` (5 jobs), `tries` (10), `poll_ms` (1000) between two looks
  at the table, and `stop_ms` (10000) for the jobs that are left when the program stops.
- In tests, `await work.run_ready()` does everything that can begin now, without `start`.

With Luxid from a folder, as above, this needs a Xenith newer than 0.8.13.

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
- Large files are read and sent in pieces. Browsers can ask for a part of a file, as when
  someone jumps in a video.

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

### Limits on requests

```xenith
post("/sign-in", sign_in).with(limit({ requests: 5, seconds: 60 }))
```

Each address can ask five times at once, and after that once every 12 seconds. More get a 429
with `Retry-After`.

- Behind a proxy such as nginx, every request comes from the proxy. Say how many you have with
  `proxies: 1`, and the address comes from `X-Forwarded-For`. Without a proxy leave it out,
  because anyone can send that header.
- `limit_by(options, fn(request: Request) -> string => ...)` counts by something else, such as
  the user. An empty text has no limit.
- All workers count together, also after one of them has crashed. Counting starts again when the
  program does, and each computer counts by itself.
- Make limits where you make the routes, and not in a handler, so that each worker has the same.

### Compression

`.layer(compress)` sends text, such as pages, styles and JSON, as gzip to clients that can read
it. Pictures, small answers and answers in pieces stay as they are, and so do large files.

Don't use it for pages that have both a secret and something that the visitor of another site
could choose: the size can give the secret away.

## Stopping

When someone presses Ctrl-C, or the system asks the program to stop (`SIGTERM`), the server
takes no new requests, finishes those that it has, says goodbye to WebSockets, and `serve`
returns. What comes after it in `main` can then clean up. Requests have `stop_ms` for this, and
asking a second time ends the program at once.

## Options

`listen(address, { ... })` takes:

| Option | Default | |
|---|---|---|
| `workers` | 1 | processes that share the work, the limits and the rooms, for more processor cores |
| `certificate`, `key` | none | PEM files, for HTTPS |
| `body_limit` | 1048576 | the largest body, in bytes |
| `idle_ms` | 30000 | how long a client may be silent |
| `request_ms` | 60000 | how long a request may take to arrive |
| `stop_ms` | 10000 | how long requests may take when the server stops |

Open databases after `listen`, so that each worker has its own connection.

## Tests

`site.handle(test_request("GET", "/users/1", ""))` answers without a server. Luxid's own
tests run with `ace test`.

## Limits

- Requests are in memory as a whole, also uploads.
- There is no HTTP/2. Put a proxy in front if you need it.
- Each try to sign in takes 32 MB for a moment, so put a `limit` on it.
