# Fangmates

A vampire dating demo built in Blood with [Vampiric Web](https://github.com/VampiricHQ/web).
Play both sides of a match, exchange notes and check what a third character can see.
Every profile is fictional and adult. Use invented details only.

## Run locally

Run Fangmates on your own computer with Git and **Blood 0.0.24** and its
native compiler. The checkout includes the Vampiric framework packages.
You can build and play without installing the Vampiric CLI. The example
below selects embedded Hemocortex. [SQLite](#use-sqlite) remains the app default.

### Try embedded Hemocortex

```sh
git clone https://github.com/VampiricHQ/fangmates.git
cd fangmates
blood pkg fetch
mkdir -p tmp
blood build fangmates.main --frozen --release -o tmp/fangmates
tmp/fangmates db prepare --database tmp/demo.hcx
tmp/fangmates server --database tmp/demo.hcx --port 13103 --workers 2
```

Wait for the ready event. Open [http://127.0.0.1:13103/](http://127.0.0.1:13103/)
in a fresh browser profile on the same machine. Use that exact address so
the browser origin matches the server.

1. As Mira, pass on Ren and like Sol. There is no match yet.
2. Under **Switch character**, choose Sol. Pass on Ren and like Mira.
   The mutual like opens their conversation.
3. Send “Midnight coffee?” and switch back to Mira. Open **Matches → Sol**
   to see the note.

Press **Ctrl+C** in the terminal and wait for the server to exit. Restart
it from the same checkout with the same file.

```sh
tmp/fangmates server --database tmp/demo.hcx --port 13103 --workers 2
```

Reload **Matches → Sol** in the same browser. You should still see one
match and one copy of the note. Keep the browser cookie and restart before
the [private story resets](PLAYGROUND.md#reset-schedule).

The `.hcx` suffix selects Hemocortex. Both HTTP workers share one database
owner. Keep `tmp/demo.hcx` and its `tmp/demo.hcx.head` directory together,
and close the app before another process opens the journal.
See the [pinned Hemocortex 0.0.1 tutorial](docs/hemocortex-0.0.1.md) for
the tested revisions and the [optional Linux user service](ops/systemd/README.md)
to manage a local instance with systemd.

### Try standalone Hemocortex

Stop the web app. Build the pinned Hemocortex server from the Fangmates checkout. Run it in a separate terminal with a fresh file.

```sh
mkdir -p tmp
blood build demo_db.main --frozen --release -o tmp/demo_db
tmp/demo_db tmp/remote.hcx 4951
```

Wait for `READY`. In the Fangmates directory, use the app from the previous step. Each application worker opens a separate database connection.

```sh
tmp/fangmates db prepare --database hc://127.0.0.1:4951
tmp/fangmates server --database hc://127.0.0.1:4951 --port 13103 --workers 2
```

The application prints its own HTTP port. Open that port in the browser.
Run both services on the same machine. The database listener is for local
testing and has no public authentication endpoint.

Use a fresh browser profile for this database. Repeat the same match steps, stop the app and then the database, restart the database first and reopen the app. Reload in that second profile to check your note. Run `blood test --frozen --engine native test/tutorial_tests.blood` to replay both restarts. Trace the [tutorial](test/tutorial_tests.blood) through the [action](app/actions/profiles.blood), [decision model](app/data/decision.blood) and [matching migration](database/changes/002_matching.blood).

### Use SQLite

Stop the web app first. Use the same executable with a separate SQLite file.

```sh
tmp/fangmates db prepare --database tmp/demo.sqlite3
tmp/fangmates server --database tmp/demo.sqlite3 --port 13103 --workers 2
```

Open [http://127.0.0.1:13103/](http://127.0.0.1:13103/) in a fresh browser
profile. If you already use the Vampiric CLI, `vamp db prepare` and
`vamp server` accept the same flags.

### Other databases

The standard app also supports [PostgreSQL](POSTGRES.md). The optional
[MySQL 8.4 executable](MYSQL.md) supports the same SQL modes and MySQL.
The separate [MongoDB 8.0 server](mongodb/README.md#run-the-private-http-demo)
serves the same forms and uses native transactions on a disposable loopback
replica. The SQL servers also support a [supervised shared playground](PLAYGROUND.md).
See [database coverage](docs/compatibility.md) for the limitations of all
six configurations and [Hemocortex](https://github.com/VampiricHQ/hemocortex)
for the comparison project.

## Make a match

1. Start as Mira. Pass on Ren, then like Sol. Use the keyboard buttons or swipe
   the card on a touch screen and confirm a choice. Your match list stays empty.
2. Switch to Sol. Pass on Ren and like Mira. The second like opens the conversation.
3. Send a note, switch to Mira and open **Matches → Sol**. Refresh to read the note.
4. Switch to Ren. Neither the list nor the direct link `/matches/11` grants access.
5. Block from either side of the match to close the conversation for both characters.
   Choose **Reset private demo → Clear & restart** to try again.

A new cookie jar starts an independent story. The server binds the character and
room to that session. A [private story resets](PLAYGROUND.md#reset-schedule)
after 12 hours. Browser sessions last 24 hours. The first ordinary request
after a deadline reclaims expired records. The database accepts up to 512 sessions
and 50 notes per match. Each private note is limited to 400 UTF-8 bytes.

Open the same conversation link in a second browser profile before making
a match there. The link returns 404. Now match Mira and Sol independently and
write a different note. Each visitor sees only their own conversation. The
[sandbox test](test/sandbox_tests.blood) repeats this with the same message
retry token in both rooms and checks the rows after reopening SQLite and
embedded Hemocortex twice.

### Watch matches and notes

In the SQL demo, choose **Watch live** on **Matches** or in a conversation.
The read-only tab checks for changes every two seconds. Use **Refresh** to
check immediately or **Back** to return to the forms. The ordinary pages stay
still while you write. The separate MongoDB app and benchmark builds keep
their manual controls.

Try this with two browser profiles in the shared exercise below. Leave Mira's
empty match list open in the live view. Like Sol in another Mira tab, then
like Mira from Sol's profile. The match appears after the second like.
Watch Mira's conversation with Sol and send a greeting from Sol's browser.
Blocking closes the conversation for both readers on their next check.

The [reader](app/data/demo_events.blood) checks the cookie, character,
room and current generation before displaying committed matches and notes.
Switching characters, changing modes, resetting or pausing shared play ends
the affected watches with a 404. Open the ordinary page again to start a
new watch. Live checks never create a session or extend a deadline.

### Local shared exercise

Prepare the database and follow the [operator guide](PLAYGROUND.md) to set
`FANGMATES_MODERATOR` privately before starting the compiled server.

```sh
FANGMATES_SHARED=1 tmp/fangmates server --database tmp/demo.sqlite3 --port 0 --workers 2
```

Open two separate browser profiles and choose **Play with others → Join shared
playground** in each. The first two seats are Mira and Sol. Shared decks show
the earliest seats first so Mira and Sol can immediately like each other.
Use **Refresh** to read preset greetings. The first join starts the initial
hour. New generations then run for one hour from each reset. Leaving returns each
visitor to their private story. Omit the flag on restart to disable shared play.
Use **Report note** or **Block** within a shared conversation. The operator can
pause sharing and review reported greetings. Keep this exercise on loopback.

## How it works

* [Migration 001](database/changes/001_members.blood) defines fixture version 1, seed 1. It fixes
  Mira (11), Sol (22) and Ren (33) in that order. There are no initial decisions,
  matches or messages. The [replay test](test/sample_data/cast_tests.blood) uses
  Unix second 1735689600 and checks two independently prepared files.
* [Migration 002](database/changes/002_matching.blood) keys decisions by room, actor
  and target. A match uses one canonical pair with the lower member ID first.
* [Routes](config/routes.blood) dispatch ordinary HTML forms to the
  [action](app/actions/profiles.blood). A write transaction starts before
  [checking reciprocity](app/data/decision.blood). Both likes cannot miss one
  another. The second like and match commit together. Resubmitting that decision
  looks up the same match.
* [Message access](app/data/message.blood) checks an unblocked match on reads
  and writes. A send token prevents duplicate notes after retries.
* [Pages](app/pages/profiles.blood) render the portraits and forms on the server.
  The [stylesheet](public/assets/vamp.css) includes touch scrolling and keyboard
  focus indicators. The demo needs no scripts or third-party assets.

## Package the stylesheet

With Vamp CLI and Web 0.0.19, run `vamp build --release` from this
checkout. The [encoding settings](app/assets/encodings.json) request a
gzip copy of the [stylesheet](public/assets/vamp.css) when it saves space.
Serve the binary from its release directory so it finds the manifest.
Normal and live pages share one fingerprinted CSS URL. The server picks
the representation from `Accept-Encoding`. Personal pages keep their
existing cache policy. A direct Blood build without an asset manifest
still uses `/assets/vamp.css`.

In a local release with two server workers, the stylesheet body was
9,728 bytes with identity encoding and 3,029 bytes with gzip. Both
decoded to the checked-in CSS. These sizes exclude HTTP headers.

Run `vamp test test/asset_encoding_tests.blood` to check both representations,
cache validation and stylesheet links.

## Reproduce fixture 1

The [A01 test](test/a01_tests.blood) runs seed 1 twice with a UTC clock starting
at Unix second `1735689600`. The fictional adults have stable public IDs.
Mira is 31 (ID 11), Sol is 29 (ID 22) and Ren is 34 (ID 33).

There are no initial decisions, matches or messages. The private browser
passes Ren in each deck to reach the intended card. At +5 seconds it submits
`MiraLike` and `SolLike` in one valid serial order and retries both forms.
Mira submits `Send` at +6 seconds with `Hi <Mira>` and resends the same nonce.
At +7 seconds Ren attempts `Intrude` with a current form token and receives
404. The reopened file contains one match and one message. This form replay
is separate from the concurrent like tests.

```sh
blood test --engine native --slot hc-a01 test/a01_tests.blood
```

Each run prepares a new temporary SQLite file twice. The [Blood client](test/sample_data/requests_tests.blood)
uses the in-process HTTP handler, reads the rendered forms, follows redirects
and keeps two independent cookies. It reopens the file, compares the pages
with SQL reads and submits reset only in that temporary database. The test
compares the ordered results across runs and checks that replacing Ren’s ID
with 34 fails the cast comparison.

## Check simultaneous likes

Run `blood test --engine native --slot hc-a04 -k A04`. The [shared race](test/shared_race_tests.blood)
opens two SQLite connections before releasing Mira’s and Sol’s rendered Like
forms together. Both visitors start with a blank history. Exactly one reply
opens a conversation. The test checks the pair on disk before retrying either
request, then checks that Mira’s repeated preset note reaches Sol once.
A third session playing Ren cannot open the thread or post to either member.

The [decision tests](test/matches_tests.blood) simulate a lost reply after
rollback and after commit. On retry the app checks the stored
decision and pair under its write lock. A missing decision can be retried.
Two reciprocal likes with a missing match are an error. A blocked match stays
closed.

On touch screens a horizontal swipe previews a choice, and tapping its button
submits the form. Swiping alone saves nothing. The pinned Vampiric browser
module has no touch-event or form-submission binding. The same Like and Pass
forms work with Tab and Enter. The native suite verifies both sets of controls
and the submitted fields. A physical touch gesture still needs a device check.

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
rollback and verify that only the matched pair can exchange notes.
[Embedded](test/hc_race_tests.blood) and [standalone](test/standalone_tests.blood)
tests submit concurrent likes from separate visitors and verify the results
after reopening the journal. Tests own their disposable databases. The running
service exposes `/up` and `/ready` for liveness and schema readiness.
