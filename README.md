# Fangmates

A vampire dating demo built in Blood with [Vampiric Web](https://github.com/maplepreneur/vampiric-web).
Play both sides of a match, exchange notes and check what a third character can see.
Every profile is fictional and adult. Use invented details only.

This checkout runs independently with **SQLite**. It's a reference workflow for the
[Hemocortex comparison](https://github.com/maplepreneur/hemocortex).
The other database configurations, live public service and performance results are still pending.

## Run locally

Install Blood 0.0.24 and Vampiric CLI 0.0.1. The full-stack starter's framework
packages are vendored. Blood resolves the pinned dependencies from `package.lock`.
Run these commands from the project root.

```sh
mkdir -p tmp
vamp db prepare --database tmp/demo.sqlite3
vamp server --database tmp/demo.sqlite3 --port 0 --workers 2
```

Read the port in the ready event and open `http://127.0.0.1:PORT/` with that
number. Use the numeric loopback address so the origin matches the server.
Preparing again is safe. Restarting with the same file preserves unexpired
sessions in browsers that still have their cookie.

With the Blood toolchain alone, compile and run the same application directly.

```sh
mkdir -p tmp
blood build fangmates.main -o tmp/fangmates
tmp/fangmates db prepare --database tmp/demo.sqlite3
tmp/fangmates server --database tmp/demo.sqlite3 --port 0 --workers 2
```

## Make a match

1. Start as Mira. Pass on Ren, then like Sol. Use the keyboard buttons or swipe
   the card on a touch screen and confirm a choice. Matches stays empty.
2. Switch to Sol. Pass on Ren and like Mira. The second like opens the conversation.
3. Send a note, switch to Mira and open **Matches → Sol**. Refresh to read the note.
4. Switch to Ren. Neither the list nor the direct link `/matches/11` grants access.
5. Block from either side of the match to close the conversation for both characters.
   Choose **Reset private demo → Clear & restart** to try again.

A new cookie jar starts an independent story. The server binds the character and
room to that session. Private stories last 24 hours. Expired records are reclaimed
when visits renew or a new visitor arrives. The database accepts up to 512 sessions
and 50 notes per match. Each private note is limited to 400 UTF-8 bytes.

### Try two visitors

For a local, supervised exercise, start the compiled server with shared play enabled.

```sh
FANGMATES_SHARED=1 tmp/fangmates server --database tmp/demo.sqlite3 --port 0 --workers 2
```

Open two separate browser profiles and choose **Play with others → Join shared
playground** in each. The first two seats are Mira and Sol. Complete the likes,
then use **Refresh** to read preset greetings. The shared room lasts one hour
from its first join. Seats stay reserved until that reset. Leaving returns each
visitor to their private story. Omit the flag on restart to disable shared play.
Keep this on loopback. Public moderation, reporting and automatic updates are
pending.

## How it works

* [Migration 001](db/migrate/001_members.blood) is the version 1 seed. It fixes
  Mira (11), Sol (22) and Ren (33) in that order. There are no initial decisions,
  matches or messages. The [replay test](test/fixtures/cast_tests.blood) uses
  Unix second 1800000000 and checks two independently prepared files.
* [Migration 002](db/migrate/002_matching.blood) keys decisions by room, actor
  and target. A match uses one canonical pair with the lower member ID first.
* [Routes](config/routes.blood) dispatch ordinary HTML forms to the
  [controller](app/controllers/profiles.blood). A write transaction starts before
  [checking reciprocity](app/models/decision.blood). Both likes cannot miss one
  another. The second like and match commit together. Resubmitting that decision
  looks up the same match.
* [Message access](app/models/message.blood) checks an unblocked match on reads
  and writes. A send token prevents duplicate notes after retries.
* [Views](app/views/profiles.blood) render the portraits and forms on the server.
  The [stylesheet](public/assets/vamp.css) includes touch scrolling and keyboard
  focus indicators. The demo needs no scripts or third-party assets.

## Verify

```sh
blood check --frozen
blood lint
blood test
vamp test test/matches_tests.blood
vamp test test/journey_tests.blood
```

[Request tests](test/journey_tests.blood) exercise redirects, escaped notes,
isolation, shared participation and stale forms. [Model tests](test/matches_tests.blood)
race two database connections, reopen the file, replay both requests, test a
rollback and verify that only the matched pair can exchange notes. Tests own
their disposable databases. The running service exposes `/up` and `/ready`
for liveness and schema readiness.
