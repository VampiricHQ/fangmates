# Fangmates on MongoDB

These optional Blood 0.0.24 packages exercise [A06 and A07](https://github.com/maplepreneur/hemocortex/blob/main/roadmap/05-applications.md) directly against MongoDB 8.0 using the [F03 fixtures](https://github.com/maplepreneur/hemocortex/blob/main/spec/workloads.md). The [HTTP server](http/server.blood) uses the app’s HTML templates, Vampiric workers and an isolated MongoDB store. The standard SQL executable and the MongoDB executable reject each other’s database selectors. The SQL build does not require MongoDB libraries.

The [matching model](app/models/mongo_store.blood) uses the three adult profiles from migration 001. A room allocates one document per possible unordered pair. Empty slots do not count as matches. Each side stores its decision, logical time and original result. A guarded native pipeline reads the reverse decision while it writes the current decision, match and single logical match event. Messages use a unique room, author and nonce. Insertion and the pair’s message count share a transaction.

The [fixture](test/mongo_store_tests.blood) releases two independent clients at a barrier, repeats requests, checks both readers and rejects an outsider. It covers a pass, a block, nonce reuse and a replay with changed input. In separate rooms it stages a reciprocal like, aborts one transaction and commits the other. Discarding the replies and reopening the pool tests reconciliation from stored state. This simulates missing replies without injecting a network fault.

The [HTTP tests](http/test/http_tests.blood) submit the actual forms with independent cookies. They cover reciprocal likes, a repeated note, simultaneous deliveries of one nonce, conflicting replays, an outsider with a valid CSRF token, a block, a private reset, a stale token and a fresh connection pool. Each successful mutation updates its visitor record in the same snapshot transaction. A concurrent reset or character switch conflicts with the write. The server retries aborted write conflicts up to four times and returns 503 for an uncertain commit. It never resubmits an uncertain commit automatically.

## Run from the app root

The root build works without MongoDB. For this separate package, install the 64-bit MongoDB C Driver 2.x development and runtime libraries for `mongoc2` and `bson2`. Local validation used 2.5.5 on Linux. If installed in a private directory, expose the library directory through `LIBRARY_PATH`, `LD_LIBRARY_PATH` and `LD_RUN_PATH` before building.

With `VAMP_TEST_MONGO_PORT` unset, run the offline checks.

```sh
blood run mongodb/http/build/main.blood -- --check
blood run mongodb/http/build/main.blood -- --lint
blood run mongodb/http/build/main.blood -- --test
(
  cd mongodb
  blood check --frozen
  blood lint --frozen
  blood test --frozen
  blood test --frozen --engine native
  cd replica
  blood check --frozen
  blood lint --frozen
  blood test --frozen
  blood test --frozen --engine native
)
```

Expect two passing model tests and one live skip in each offline model run. The staged HTTP package has one passing offline test and one live skip. The launcher has one offline test. For a real replica, make the `mongo:8.0` image available to your local Docker daemon, then run the following.

```sh
(cd mongodb/replica && blood run replica.main --frozen)
```

The [Blood launcher](replica/main.blood) starts its own single-member replica set with a random IPv4 loopback port, private tmpfs directories and no host mounts. It passes the port only to the native test processes and stops the container after the suites return. Never set the test port to an existing database. Expect **3 passing model tests and 2 passing HTTP tests** with no skips.

## Run the private HTTP demo

Build with the driver libraries above and the `mongo:8.0` image available locally. Start a disposable single-member replica in one terminal.

```sh
blood run mongodb/http/build/main.blood -- --release
(cd mongodb/replica && blood run replica.main --frozen -- --hold)
```

The launcher prints a `mongo:PORT` selector. It discards its test data on Ctrl+C or after 20 minutes. From a second terminal at the app root, replace `PORT` below with the printed number. Use an empty replica exclusively for the fixture.

```sh
tmp/mongo_demo db prepare --database mongo:PORT
tmp/mongo_demo db prepare --database mongo:PORT
tmp/mongo_demo server --database mongo:PORT --port 0 --workers 2
```

Preparation installs indexes and checks the immutable cast in `fangmates_http`. Both responses include the actual MongoDB server version and provider. Expect `applied` to go from 1 to 0. Open `http://127.0.0.1:HTTP_PORT/` using the server’s ready event. The HTTP port and database port are different. The server checks the replica identity and fixture at startup and on `/ready`. Only the private sandbox is available in this build. Sessions expire after 24 hours. The private story resets on the first read after 12 hours. New sessions reclaim up to four expired stories per transaction.

To exercise the [private comparison journey](https://github.com/maplepreneur/vampiric.dev/blob/main/benchmarks/database/smoke/journeys.blood), use exactly one browser profile. As Mira, pass on Ren and like Sol. Switch to Sol, pass on Ren, like Mira and send **Moonrise coffee** once. Switch to Mira, read the note, check that Ren cannot read it and switch back to Mira. Stop only the HTTP process and restart it with the same selector. The conversation should still show one note. Run the following before creating another session.

```sh
tmp/mongo_demo db verify --database mongo:PORT
```

This [read-only fixture check](http/fixture.blood) inspects the stored session, all three pair records and the single message. It fails before the journey or if any expected fact is missing. A successful result prints `{"provider":"mongodb","verified":true}`. Use the same browser cookie after restarting.

## Test two writers

The [Blood builder](http/build/main.blood) stages a fresh workspace under `tmp` from the checked-in framework, native connector, model, app views and HTTP sources. Only the package namespace changes in the copied views. The following opt-in test build compiles shared seating into a separate loopback executable. It uses database `fangmates_http_race` on the disposable replica and supports no moderator or public hosting. Never expose it outside the test machine. The private build cannot enable this mode at runtime.

```sh
blood run mongodb/http/build/main.blood -- --race --release
tmp/mongo_race db prepare --database mongo:PORT
tmp/mongo_race server --database mongo:PORT --port 0 --workers 2
```

Join the shared playground from three independent browser profiles in order. Mira and Sol like one another. As Mira send **Midnight coffee?** once. Sol can read it, while Ren cannot open either conversation. After restart run `tmp/mongo_race db verify --database mongo:PORT`. The check expects three different seats, two directed likes, a single match event and one note from Mira. The automated tests above synchronize both likes and both deliveries of the same note at a barrier. End the exercise by stopping both HTTP processes and the replica. This test-only fixture has no recurring shared reset, moderation or reporting. Browser automation and scored performance are separate checks.

## Scope and dependencies

The [test setup](test/support_tests.blood) validates the primary’s replica identity and wire version, majority reads, journaled majority writes and disabled retryable writes before installing [indexes](db/mongo_indexes.blood). Transactions use snapshot reads. A two-client pool runs the fixture, then a new one-client pool checks the saved state. A single-node replica on tmpfs cannot establish power-loss durability or failover behavior. Event checks inspect stored records only. Reconcile unknown commits before retrying any write.

The [local connector](vendor/vamp_mongodb/) is an MIT-licensed development snapshot based on [vamp_mongodb c801b33](https://github.com/maplepreneur/vamp_mongodb/tree/c801b33f83976750aae8f481f3aa3d0230aac064). It includes pooled clients, structured queries, indexes, guarded updates and multi-document transactions. The [license](vendor/vamp_mongodb/LICENSE) accompanies the source. The launcher and connector use explicit native symbol allowlists. Keep query expressions in application code and never accept raw queries or updates from requests.
