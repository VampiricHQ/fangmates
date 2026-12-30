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

The importer checks the exact pinned SHA-256 before loading, refuses an existing roster path and checks the benchmark migration ledger and initial state. One transaction replaces the untouched three-person seed, creates room 1 and imports every profile and relationship. CSV edge IDs and timestamps are protocol metadata. The application stores natural keys for directed choices and canonical matches. All profile text, session handles and CSRF tokens use bound values. The loader groups edges into batches of at most 4,096 using checked, positive integer IDs and fixed SQL boolean literals to stay below the standalone parameter limit. The public migration files and package lock stay unchanged.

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

These checks cover a short HTTP flow on the scored data. A full scored trace, concurrent race validation and cost measurements belong to the independent driver. This build supports the four SQL targets listed above. MySQL and MongoDB use separate application builds and are outside this overlay.
