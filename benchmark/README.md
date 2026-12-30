# Fangmates private benchmark build

This is an offline test harness for Vampiric’s [database protocol](https://github.com/VampiricHQ/vampiric.dev/blob/main/benchmarks/database/protocol.json) and its [fixture generator](https://github.com/VampiricHQ/vampiric.dev/blob/main/benchmarks/database/harness/fixtures.blood). It serves a disposable trial on loopback. Never deploy it or point it at an application database.

## Build and import

Run from the Fangmates root with Blood 0.0.24. Supply a new private directory for the database and roster, and an absolute path to the independently generated quick CSV.

```sh
blood run benchmark/build/main.blood -- --release
umask 077
trial=$(mktemp -d "$PWD/tmp/benchmark.XXXXXXXX")
tmp/bench_app db prepare --database "$trial/trial.db"
tmp/bench_app bench-import --database "$trial/trial.db" --fixture /absolute/path/fangmates-quick.csv --roster "$trial/roster.jsonl"
tmp/bench_app server --database "$trial/trial.db" --port 0 --workers 2
```

Use the same database argument for every command. A plain file selects SQLite, a path ending in `.hcx` selects embedded Hemocortex, `hc://127.0.0.1:PORT` selects the [standalone listener](../README.md#try-standalone-hemocortex), and `pg:/absolute/path/local.json` selects the application's local PostgreSQL connection. Start a fresh database for each trial, including warmup. Use `fangmates-scored.csv` in place of the quick fixture to import the larger dataset. Do not reuse the resulting database for another trial. After stopping the private processes, discard the entire trial directory and any disposable server database.

The SQL importer checks the exact pinned SHA-256 before loading, refuses an existing roster path and checks the benchmark migration ledger and initial state. One transaction replaces the untouched three-person seed, creates room 1 and imports every profile and relationship. CSV edge IDs and timestamps are protocol metadata. The application stores natural keys for directed choices and canonical matches. All profile text, session handles and CSRF tokens use bound values. The loader groups edges into batches of at most 4,096 using checked, positive integer IDs and fixed SQL boolean literals to stay below the standalone parameter limit. The public migration files and package lock stay unchanged.

| Fixture | Members | Sessions | Decisions | Matches | Messages |
| --- | ---: | ---: | ---: | ---: | ---: |
| Quick | 100 | 200 | 900 | 100 | 0 |
| Scored | 10,000 | 20,000 | 240,000 | 10,000 | 0 |

The roster is a new mode 0600 file with one JSON object per line. Fields are `actor`, `lane` and `cookie`, sorted by actor and lane 0 then 1. Its cookie value is a bearer credential. Keep the roster, database and transaction logs private. Nothing in the import receipt contains credentials. On any failure discard the trial, including if roster persistence fails after the database commits.

## HTTP behavior

The build helper copies only selected Blood sources to an isolated temporary workspace. It changes the benchmark visitor primary key from room to handle, disables anonymous registration, moderator and character controls, and adds one authenticated target selector. The staged migration has a distinct checksum. The ordinary application cannot adopt it. All lanes share one data room and expire after 24 hours. Each has a separate random handle and token. Cookies use the normal `fangmates` key.

* `GET /` renders the highest eligible ID. One actor’s decisions filter the descending profile pages, with at most 64 candidates per page. Partner lookup first restricts matches to the unblocked participant. These bounds apply to every backend.
* To obtain a live form before timing, use `GET /?target=ID` with the chosen lane cookie. A self, missing or previously decided target returns 404. Use the form’s hidden `token` and `target` and the selected button’s `choice`. Send `POST /decisions` with the same cookie, exact loopback Origin, and form URL encoding. A 303 follows to `/` or to `/matches/ID` for the completing like.
* `GET /matches/ID` and `POST /matches/ID/messages` use the existing participant checks. CSRF, nonce and idempotency behavior are unchanged. An authenticated nonparticipant gets 404 even with a valid form token.
* Worker responses include `X-Bench-Calls` and `X-Bench-Ns`. These count outer SQL service calls and elapsed nanoseconds including driver, transport and waiting. They do not report execution time internal to the database.

## Verify

```sh
(cd benchmark/build && blood check && blood lint && blood test)
blood run benchmark/build/main.blood -- --check
blood run benchmark/build/main.blood -- --lint
blood run benchmark/build/main.blood -- --test
FANGMATES_BENCH_INPUTS=/absolute/input/directory blood run benchmark/build/main.blood -- --test
```

The optional directory contains `fangmates-quick.csv` and the first 100 action lines in `fangmates-quick.jsonl`. The native SQLite test submits rendered forms and follows redirects in serial order, checking 930 decisions, 216 likes, 101 matches and zero messages. The separate network driver owns concurrent releases, timing, retries, reconciliation and scored results. A functional replay alone establishes no performance claim.

## Local verification and limits

Blood 0.0.24 built the isolated release. The builder and staged application passed check and lint. All five staged native tests passed with the quick inputs. An existing roster survived a refused import unchanged. A modified fixture, a second import and an ordinary application database were each refused without leaving a new roster. The ordinary CLI refused `bench-import`.

The first importer sent 128 rows at a time. The scored embedded Hemocortex attempt reached a 150-second test cutoff before completing. Simply increasing its bind count would exceed the standalone request limit. The public three-person deck and partner joins would also exceed Hemocortex's four-million logical probe limit, and a single count of 240,000 decisions exceeds its intermediate row limit. The current importer uses larger typed edge batches, installs sessions before the large decision set, and verifies counts by actor ranges. The application pages the deck and checks the current visitor’s partners independently of other members.

With these changes, local disposable databases loaded the scored fixture on SQLite, PostgreSQL 18, embedded Hemocortex and standalone Hemocortex. A two-worker loopback smoke check on each used the private roster to verify discovery, a seeded chat, Ren's denied chat read, two reciprocal decisions from rendered target forms, the two expected 303 redirects and their follow-up GETs, and the timing headers. Embedded Hemocortex reopened the file after import before serving. PostgreSQL independently reported 20,000 distinct handles and tokens, 10,000 actors and one room. After the two likes it had 240,002 decisions, 20,002 likes, 10,001 matches and no messages.

These checks cover a short HTTP flow on the scored data. A full scored trace, concurrent race validation and cost measurements belong to the independent driver. The standard benchmark executable supports the four SQL targets listed above. MongoDB uses a separate application build.

## Optional MySQL comparison

Use a fresh disposable MySQL 8.4 instance, MariaDB Connector/C and an absolute socket configuration path as described in [the MySQL guide](../MYSQL.md). Keep networking disabled and all durability checks enabled. Set `config` to the private JSON file and `fixture` to the absolute path to the quick CSV. Use a new empty database for each run.

```sh
blood run benchmark/build/main.blood -- --mysql --release
umask 077
trial=$(mktemp -d "$PWD/tmp/benchmark.XXXXXXXX")
tmp/bench_mysql db prepare --database "mysql:$config"
tmp/bench_mysql bench-import --database "mysql:$config" --fixture "$fixture" --roster "$trial/roster.jsonl"
tmp/bench_mysql server --database "mysql:$config" --port 0 --workers 1
```

Only the opt-in build links the native connector. The builder stages the existing MySQL launcher and makes the handle the primary key of the benchmark visitor table. A separate room index preserves the foreign key. The canonical MySQL ledger checks all ten definitions. The same executable also accepts the four standard SQL targets via their normal paths. MySQL retains its existing one-worker restriction. A shared two-worker connection would mix independent transactions.

The pinned MySQL adapter accepts at most 256 parameters per prepared statement. Profile and session batches use 32 rows on MySQL, with at most 224 bindings. Other providers retain 128. All SQL targets share the fixture digest checks, decision and match batches, transactional state checks, private roster writer, session checks, templates and instrumented request handler. Use `--mysql --check`, `--mysql --lint` or `--mysql --test` in place of `--mysql --release` for the staged checks. These checks alone do not start a database. The live commands above still require an isolated server.

A local quick check used MySQL 8.4.13 with networking disabled, InnoDB commit flushing and binary log syncing set to 1, binary logging enabled and foreign keys enforced. Preparation applied ten steps, then zero. The first 128-row import exceeded the bind limit and rolled back to the original three members with no room, visitors, decisions or roster. With the smaller batches, the loader created 200 distinct handles and tokens for 100 actors in one room. The private roster had 200 lines and mode 0600.

The one-worker loopback server rendered discovery, allowed a seeded conversation, denied Ren access to Mira’s chat, accepted two reciprocal likes and returned the expected redirects and timing headers. The match remained visible after an application restart. SQL checks found 902 decisions including 202 likes, 101 matches including exactly one active 11–22 pair, and zero messages. A repeat import refused to overwrite the trial. The same executable also imported fresh SQLite and embedded Hemocortex quick fixtures. No scored MySQL window was measured.

## Reopen and compare the stored records

Stop the app and reopen the same disposable trial target in a separate process. Select the executable used for import. A nonzero exit invalidates the snapshot. Use the original session roster only with the HTTP client.

```sh
tmp/bench_app bench-export --database "$trial/trial.db" > "$trial/state.jsonl"
```

Each line contains one profile, directed decision or canonical match. The fields are `entity`, `id`, `actor`, `target`, `value`, `detail`, `home`, `bio`, `interest` and `first_date`. Profiles retain all text, with the name in `value` and age in `detail`. Decisions store the actor, target and `like` or `pass`. Matches store the lower and higher IDs. Compare multisets, since document and SQL order may differ. The exporter refuses unexpected rooms, blocked matches or messages. It excludes credentials, visit records and internal request times.

The initial quick export has 1,100 records. After the first full trace expect 1,131 records including exactly one active match for members 11 and 22. Replaying either original like after they match should open their chat and leave that count unchanged. A valid form from Ren’s chat with member 34 must still return 404 when posted to `/matches/11/messages`. These probes run outside the timing window.

## Native SQLite comparison

The ordinary Blood SQLite configuration remains available for functional checks. Use the [native comparison builder](https://github.com/VampiricHQ/vampiric.dev/tree/main/benchmarks/database/sqlite) for the SQLite durability comparison. It links the system SQLite library on Linux and checks WAL, full synchronization, foreign keys, committed reads and a 500 ms busy timeout on every connection. Keep the same fictional fixture and exact HTTP routes.

```sh
app="$PWD"
(cd ../vampiric.dev/benchmarks/database/sqlite && blood run build/main.blood -- "$app")
umask 077
trial=$(mktemp -d "$app/tmp/benchmark.XXXXXXXX")
target="$trial/trial.sqlite3"
tmp/bench_sqlite db prepare --database "$target"
tmp/bench_sqlite bench-import --database "$target" --fixture "$fixture" --roster "$trial/roster.jsonl"
tmp/bench_sqlite server --database "$target" --port 0 --workers 2
```

After shutdown, run `tmp/bench_sqlite bench-export --database "$target"`. Use `tmp/bench_mysql bench-export --database "mysql:$config"` for the MySQL run.

## Native MongoDB comparison

Install the [MongoDB C Driver 2.x and replica prerequisites](../mongodb/README.md). Use a fresh, isolated MongoDB 8.0 primary in the local `vamp_preflight` single-member replica. Set `port` to its loopback port and `fixture` to the absolute CSV path. The disposable replica launcher uses tmpfs and is suitable only for functional testing. Durability trials require persistent storage and independent recovery checks.

```sh
blood run mongodb/http/build/main.blood -- --benchmark --check
blood run mongodb/http/build/main.blood -- --benchmark --lint
blood run mongodb/http/build/main.blood -- --benchmark --test
blood run mongodb/http/build/main.blood -- --benchmark --release
umask 077
trial=$(mktemp -d "$PWD/tmp/benchmark.XXXXXXXX")
target="mongo:$port"
tmp/bench_mongo db prepare --database "$target"
tmp/bench_mongo bench-import --database "$target" --fixture "$fixture" --roster "$trial/roster.jsonl"
tmp/bench_mongo server --database "$target" --port 0 --workers 2
```

After shutdown, run `tmp/bench_mongo bench-export --database "$target"`. The private build uses `fangmates_bench` and retains the app’s native MongoDB model, worker dispatch, templates and transaction checks. The visitor room index permits multiple independent sessions. Import writes at most 256 profile or pair units per setup transaction. Each profile also gets two sessions. The last committed marker enables serving and export. Discard the whole trial after a failed import.

Each canonical pair document stores both decisions and the mutual match. A missing pair is created lazily. Concurrent first actions contend on the same key. The native guarded update tests the reverse like and changes the match in the same transaction as the visit revision. Replays inspect their original direction. Requests use snapshot reads, majority acknowledgements and journaling, with one pooled client per worker. The driver disables retryable writes. An uncommitted write conflict can retry up to four times. An unknown commit returns 503 for reconciliation. Timing headers include outer reads, writes and commits across all attempts, excluding pool checkout.

To run the additional live native test, supply `VAMP_TEST_MONGO_PORT` and `FANGMATES_BENCH_INPUTS` to the `--benchmark --test` command. The test creates its own database in the disposable replica. A local MongoDB 8.0.40 quick import produced 1,100 rows identical to the SQL export after sorting. The test checked replays, access denial and reopening a new pool after reciprocal likes. No throughput or power-loss result follows from this check.
