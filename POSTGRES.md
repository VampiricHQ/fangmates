# PostgreSQL 18 development probe

The Fangmates executable can connect to a local PostgreSQL database.
SQLite paths and Hemocortex targets retain their original behavior. The existing
`sql.Db.dialect()` value is PostgreSQL for **both** PostgreSQL and Hemocortex,
so the caller selects the migration shape explicitly.

## What ran

Blood 0.0.24 connected to PostgreSQL 18.6 on an ephemeral loopback port. The
cluster ran in an isolated Docker container with its data directory in tmpfs.
The test verified `fsync`, `synchronous_commit` and `full_page_writes` were on.
This run provides functional evidence only. It did not test power loss or
measure throughput.

* The enabled native suite passed 30 tests. Offline the suite passed 29 tests
  and explicitly skipped the PostgreSQL test.
* The PostgreSQL test ran the same private, shared and invalid-form HTTP
  assertions, checked readiness, reconnected and applied migrations twice.
  Two connections raced reciprocal likes. The match existed before replay.
  Duplicate decisions and orphan references failed. A rollback of two likes
  and their match left no additional rows on reconnect.
* The app also ran over TCP with two HTTP workers. Preparing twice applied two
  then zero migrations. A note remained visible after restarting the app
  with the same browser cookie. Blocking returned 303, then the conversation
  returned 404. The test instance was removed afterwards.

## Run another isolated test

Supply five **new empty databases** in one disposable PostgreSQL cluster on
127.0.0.1. The temporary test role is `fangprobe`. A prefix of `trial` uses
`trialplayground`, `trialjourney`, `trialshared`, `trialforms` and `trialrace`. The runner does
not drop databases. Use a fresh prefix on every invocation.

Set `FANGMATES_PG_PREFIX`, `FANGMATES_PG_PORT` and `FANGMATES_PG_PASSWORD`
in the test environment. Set the password outside the checkout.

```sh
blood check --frozen
blood lint
FANGMATES_TEST_PG=1 BLOOD_NO_VERDICT_CACHE=1 blood test --engine native --timeout 180
```

For a manual run, use a separate empty database on the disposable cluster.
Put a local JSON file at `tmp/database.json` with file mode 0600. Its required
fields are `port` (number), `user`, `password` and `database` (strings). Set
`web` to 2 for a two-connection pool. Remove the file after the test.

```sh
blood build fangmates.main -o tmp/fangmates
tmp/fangmates db prepare --database pg:tmp/database.json
tmp/fangmates server --database pg:tmp/database.json --workers 2 --port 0
```

## Limitations

Use the application binary directly. The driver and its Blood capabilities are pinned in this checkout.
Create the database separately.
Use one migrator. The driver is restricted to loopback with TLS disabled.

PostgreSQL uses READ COMMITTED for Blood's immediate write mode. The request
controller locks the visitor and active room rows before mutations, serializing
competing likes in one room. The probe did not stress concurrent seat claims,
session expiration, admission limits or long-running readers. Production
deployment and a public shared playground require additional work.
