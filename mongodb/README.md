# Fangmates MongoDB model

This optional Blood 0.0.24 workspace exercises [A06](https://github.com/maplepreneur/hemocortex/blob/main/roadmap/05-applications.md) directly against MongoDB 8.0 using the [F03 fixtures](https://github.com/maplepreneur/hemocortex/blob/main/spec/workloads.md). It has its own package, lockfile and native dependencies. The root app still uses its existing SQL configuration. There is no MongoDB HTTP provider or performance result here.

The [matching model](app/models/mongo_store.blood) uses the three adult profiles from migration 001. A room allocates one document per possible unordered pair. Empty slots do not count as matches. Each side stores its decision, logical time and original result. A guarded native pipeline reads the reverse decision while it writes the current decision, match and single logical match event. Messages use a unique room, author and nonce. Insertion and the pair’s message count share a transaction.

The [fixture](test/mongo_store_tests.blood) releases two independent clients at a barrier, repeats requests, checks both readers and rejects an outsider. It covers a pass, a block, nonce reuse and a replay with changed input. In separate rooms it stages a reciprocal like, aborts one transaction and commits the other. Discarding the replies and reopening the pool tests reconciliation from stored state. This simulates missing replies without injecting a network fault. Visitor seats, browser sessions and HTTP status codes still use the root application’s SQL model.

## Run from the app root

The root build works without MongoDB. For this separate package, install the 64-bit MongoDB C Driver 2.x development and runtime libraries for `mongoc2` and `bson2`. Local validation used 2.5.5 on Linux. If installed in a private directory, expose the library directory through `LIBRARY_PATH`, `LD_LIBRARY_PATH` and `LD_RUN_PATH` before building.

With `VAMP_TEST_MONGO_PORT` unset, run the offline checks.

```sh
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

Expect two passing model tests and one live skip in each offline model run. The launcher has one offline test. For a real replica, make the `mongo:8.0` image available to your local Docker daemon, then run the following.

```sh
(cd mongodb/replica && blood run replica.main --frozen)
```

The [Blood launcher](replica/main.blood) starts its own single-member replica set with a random IPv4 loopback port, private tmpfs directories and no host mounts. It passes the port only to the native test process and stops the container after the test returns. Never set the test port to an existing database. Expect **3 passed, 0 failed, 0 skipped**.

The [test setup](test/support_tests.blood) validates the primary’s replica identity and wire version, majority reads, journaled majority writes and disabled retryable writes before installing [indexes](db/mongo_indexes.blood). Transactions use snapshot reads. A two-client pool runs the fixture, then a new one-client pool checks the saved state. A single-node replica on tmpfs cannot establish power-loss durability or failover behavior. Event checks inspect stored records only. Reconcile unknown commits before retrying any write.

The [local connector](vendor/vamp_mongodb/) is an MIT-licensed development snapshot based on [vamp_mongodb c801b33](https://github.com/maplepreneur/vamp_mongodb/tree/c801b33f83976750aae8f481f3aa3d0230aac064). It includes pooled clients, structured queries, indexes, guarded updates and multi-document transactions. The [license](vendor/vamp_mongodb/LICENSE) accompanies the source. The launcher and connector use explicit native symbol allowlists. Keep query expressions in application code and never accept raw queries or updates from requests.
