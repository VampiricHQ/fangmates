# Fangmates with Hemocortex 0.0.1

Hemocortex is experimental. SQLite remains the default. The [application checks](https://github.com/VampiricHQ/hemocortex/tree/387212a8cbf6cbb9de03fe8e026c143fd2f4fe69/bench/journeys) used [Fangmates `1cf5834`](https://github.com/VampiricHQ/fangmates/tree/1cf583471e342adf145fb0791df8606cab47b3a8). This guide is a later documentation-only change. To reproduce the checks in a fresh clone, run `git checkout --detach 1cf583471e342adf145fb0791df8606cab47b3a8`.

The [lockfile](../package.lock) pins [adapter with migrated package URLs (`50d2324`)](https://github.com/VampiricHQ/vamp_hemocortex/tree/50d2324d6a7a6f2a67cbb8e33745d55f8d74bd83) and [engine `860d7cd`](https://github.com/VampiricHQ/hemocortex/tree/860d7cdb43cec4db24e9a4a384fb1182da647bab). Both the embedded app and the [bundled server](../lib/standalone/package.blood) use that engine.

## Embedded

From the app root with Blood 0.0.24 and its native compiler, use a fresh journal.

```sh
mkdir -p tmp
blood build fangmates.main --release --frozen -o tmp/fangmates
tmp/fangmates db prepare --database tmp/private.hcx
tmp/fangmates server --database tmp/private.hcx --port 3103 --workers 2
```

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
tmp/fangmates server --database hc://127.0.0.1:4951 --port 3103 --workers 2
```

## Verify a restart

To rehearse recovery into a fresh directory, follow the [offline backup and restore guide](restore.md).

Open [Fangmates](http://127.0.0.1:3103/) in a fresh browser profile for each mode. As Mira, pass on Ren and like Sol. As Sol, pass on Ren and like Mira. Send a note, then restart and switch back to Mira. Check for exactly one match and one copy of the note. Ren should have no access to the conversation.

For a restart, stop the app first, then its database server if present. Relaunch in reverse order with the same paths and browser cookie. Keep the closed journal with its entire `.head` directory. If a write loses its reply, check the saved state before retrying. These [recovery checks](https://github.com/VampiricHQ/hemocortex/blob/387212a8cbf6cbb9de03fe8e026c143fd2f4fe69/spec/crash-evidence.md) do not establish hardware power-loss safety.

Run the focused tests against the pinned builds with disposable data.

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test --engine native --frozen test/hc_race_tests.blood test/standalone_tests.blood
```
