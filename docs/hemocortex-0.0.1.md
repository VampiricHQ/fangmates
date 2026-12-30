# Fangmates with Hemocortex 0.0.1

Hemocortex is experimental. SQLite remains the default. The [application checks](https://github.com/VampiricHQ/hemocortex/tree/387212a8cbf6cbb9de03fe8e026c143fd2f4fe69/bench/journeys) used [Fangmates `1cf5834`](https://github.com/VampiricHQ/fangmates/tree/1cf583471e342adf145fb0791df8606cab47b3a8). This guide is a later documentation-only change. To reproduce the checks in a fresh clone, run `git checkout --detach 1cf583471e342adf145fb0791df8606cab47b3a8`.

That release checkout uses [adapter `80f44d0`](https://github.com/VampiricHQ/vamp_hemocortex/tree/80f44d0c6e953e8eaf6f032cc5328f6141d9adb7) and [engine `860d7cd`](https://github.com/VampiricHQ/hemocortex/tree/860d7cdb43cec4db24e9a4a384fb1182da647bab).

The current [development lockfile](../package.lock) pins [adapter `49da3d6`](https://github.com/VampiricHQ/vamp_hemocortex/tree/49da3d69707b06c85a46912ca8c8596645a805b1) and [engine `57d2f07`](https://github.com/VampiricHQ/hemocortex/tree/57d2f07c2cd5c5a3f2ccc3b18e2c1541ab379c1b). The embedded app and [bundled server](../lib/standalone/package.blood) both share snapshots among read-only transactions that start at the same commit. If a new note arrives during a [live conversation check](../app/models/demo_events.blood), that check sees the same snapshot for permissions and messages. A later check can see the new note.

Both modes use the same incremental index and foreign key checks during batch inserts and replay. An immediate writer now copies tables as it edits them. If another writer is busy, the adapter can request up to 120 ms of delays before starting a transaction. The [standalone server](../lib/standalone/main.blood) keeps serving the active writer while the waiting client backs off. The adapter never replays an application write or commit.

## Embedded

From the app root with Blood 0.0.24 and its native compiler, use a fresh journal.

```sh
mkdir -p tmp
blood build fangmates.main --release --frozen -o tmp/fangmates
tmp/fangmates db prepare --database tmp/private.hcx
tmp/fangmates server --database tmp/private.hcx --port 3103 --workers 2 --max-in-flight 8
```

For these local runs, two workers handle requests and up to eight requests can be in flight. This gives a short write stall room to clear before the server returns HTTP 503. Waiting can increase response time. Omit `--max-in-flight 8` to use the framework default of four. See the [4 GiB workload tests](https://github.com/VampiricHQ/vampiric.dev/tree/main/benchmarks/database/results/deferred-pages-v1) for the two settings and the failed attempts.

## Standalone

Stop the embedded app. In one terminal, start the bundled server on trusted loopback only. It has no authentication.

```sh
blood build demo_db.main --release --frozen -o tmp/demo_db
tmp/demo_db tmp/remote.hcx 4951
```

To try the compatible [release server `387212a`](https://github.com/VampiricHQ/hemocortex/tree/387212a8cbf6cbb9de03fe8e026c143fd2f4fe69), run `hc_server tmp/release.hcx 4951` instead with that binary on your PATH. This uses a separate journal and the same protocol v1 client.

After `READY`, run in another terminal at the app root.

```sh
tmp/fangmates db prepare --database hc://127.0.0.1:4951
tmp/fangmates server --database hc://127.0.0.1:4951 --port 3103 --workers 2 --max-in-flight 8
```

## Verify a restart

To rehearse recovery into a fresh directory, follow the [offline backup and restore guide](restore.md).

Open [Fangmates](http://127.0.0.1:3103/) in a fresh browser profile for each mode. As Mira, pass on Ren and like Sol. As Sol, pass on Ren and like Mira. Send a note, then restart and switch back to Mira. Check for exactly one match and one copy of the note. Ren should have no access to the conversation.

For a restart, stop the app first, then its database server if present. Relaunch in reverse order with the same paths and browser cookie. Keep the closed journal with its entire `.head` directory. If a write loses its reply, check the saved state before retrying. These [recovery checks](https://github.com/VampiricHQ/hemocortex/blob/387212a8cbf6cbb9de03fe8e026c143fd2f4fe69/spec/crash-evidence.md) do not establish hardware power-loss safety.

Run the focused tests against the pinned builds with disposable data.

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test --engine native --frozen test/hc_race_tests.blood test/standalone_tests.blood
```
