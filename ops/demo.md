# Rehearse the Fangmates release on loopback

Use the native Linux x64 package on a trusted host with disposable fictional
visitors. Keep both listeners private. This runbook covers the app and
storage checks. Keep public access closed until a separate HTTPS and
browser rehearsal passes.

## Release inventory

| Component | Tested input |
| --- | --- |
| Fangmates D05 | `f03d67304fb030112d0afcb934bdcb42f4c1e72d` |
| Previous compatible package D04 | `ae10f5613a732087522586f9469d708a27e481cd` |
| Compiler and CLI | Blood 0.0.24 and Vampiric CLI 0.0.1 |
| Vendored framework 0.0.1 | Git trees `68296b9eddeae8623ab6a904b5a0bda2741a2862` for vamp_web and `62428f576864b8d4336bafc02b16bbb8981b4091` for vamp_server |
| Live reader | VampiricHQ/web `025a6d850575a88abae239790e97b05513556815` |
| vamp_hemocortex | `140121bbd1ef667fa0e21f6da6fe627b0b3d103d` |
| Hemocortex engine, client and server | `e68344cb275d5faeff741c2b19ef74a5cbe32e75` |
| Fangmates schema | [Migration registry](../db/migrations.blood) through 004, including the reset ledger |
| Frozen package.lock SHA-256 | `f62814aa1a02df184a3b851eedd2066544f3cff85bad042026048ac98b5ec5d8` |

Build from the pinned app checkout. The Vampiric packaging step enables
release-only configuration and rejects the editor. Compiler optimization
alone leaves the development profile available.

```sh
export BLOOD_JOBS=2
vamp doctor
vamp credentials check
vamp build --release --json
blood build demo_db.main --release --frozen -o tmp/demo_db
```

The JSON field `data.binary` names the packaged executable. Keep its entire
version directory, including `release.json` and `public/assets/`, together.
Verify file hashes against the manifest. Retain both the current and previous
bundles, their launchers and trusted digests outside the writable data tree.
Never ship a test database, session cookies, local configuration or operator
credentials with the package.

## Start and check

1. Choose a private, persistent data directory outside both packages on a
   filesystem that supports file and directory sync. Start the launcher from
   the checkout with `tmp/demo_db /absolute/private/fangmates.hcx 0`. Verify
   the announced PID and loopback address. Only this process owns the file.
2. From the package directory set `target` to the announced URL, for example
   `hc://127.0.0.1:PORT` with the actual port number. For an embedded rehearsal
   stop the launcher first and set `target` to the absolute journal path.
3. With traffic stopped, let one migrator run
   `bin/fangmates db prepare --database "$target"`. Inspect
   `bin/fangmates db status --database "$target"` for all four applied
   migrations. Treat a mismatch or missing table as a failed deployment.
4. Start `bin/fangmates server --database "$target" --port 0` from that same
   directory. The packaged defaults are one database worker, four requests
   in flight, a 5,000 ms drain and realtime off. Use `--workers 2` to
   rehearse separate worker connections. The release traffic limit defaults
   to 6,000 requests per minute and forms are limited to 65,536 bytes.
5. Use the announced app port for `GET /up` and `GET /ready`. Require 200
   for both before routing traffic. The first checks HTTP liveness. The
   second reads the migration ledger and checks each table. Verify
   `/editor/posts/new` returns 404 and the packaged server rejects
   `--editor`. Keep the app's private HTTP authority at `127.0.0.1:PORT`.
   The HTTPS edge must validate the external host and browser origin before
   mapping accepted requests to the loopback authority. Block external
   access to `/moderator`. Mark the session cookie Secure at the HTTPS edge,
   preserving HttpOnly and SameSite=Strict. Keep both storage and admin
   access private.

## Exercise the demo

A new browser starts in its own private sandbox. Exercise [both sides of a
match](../README.md#make-a-match) and confirm a second browser cannot read
that conversation. There are at most 512 sessions, 50 notes per conversation
and 400 UTF-8 bytes per private note. Private fixtures reset after 12 hours
and sessions expire after 24 hours.

For supervised play follow the [operator workflow](../PLAYGROUND.md).
Supply a fresh moderator key privately through `FANGMATES_MODERATOR` and
set `FANGMATES_SHARED=1` only for the app process. Three seats are available.
Mira and Sol must both like one another before a note is visible. Watch a
conversation in a separate tab, send a preset greeting, report and hide it,
then block the match. The old conversation must stop refreshing. Verify
that pausing revokes shared watches while private play continues. The hourly
shared reset clears the room. Ordinary requests run overdue cleanup. Live
reads stop at expiry without creating a new session. Reset one private
sandbox and confirm a different visitor's records stay intact.

## Outage, drain and rollback

Remove the app from routing on any isolation, readiness or recovery failure.
Stop admission at the proxy, let requests finish, then send SIGTERM to the
app and wait for a clean exit. Stop the database owner last. Preserve the
closed `.hcx` file and entire matching `.hcx.head` directory together.
Never copy a running journal or mix generations.

For a launcher outage keep the HTTP service out of rotation even if
`/up` stays healthy. Restart the owner on the same journal, check the new
loopback address and restart the app with fresh connections. Require
`/ready` and a returning visitor's committed state before readmission.

D04 and D05 differ only in documentation and tests. For rollback start
the previous bundle from its own directory against the same compatible
store after checking migration status. Do not apply a downgrade. Stop on
any mismatch. If storage needs recovery, follow the [offline restore
procedure](https://github.com/VampiricHQ/hemocortex/blob/8d0dcefbdbbd7210ee7b7d3f31469ab88283adc3/docs/operations.md)
on a separate copy. Verify the capture and restore receipts and the
returning visitor before switching. Keep the original until verification
succeeds.

## Local rehearsal evidence

Run `BLOOD_JOBS=2 vamp test test/release_demo_tests.blood` from the checkout.
The [test](../test/release_demo_tests.blood) packages a fresh native build
and launches its own standalone database in a temporary directory. It kills
only that test database. Allow several minutes for a cold build.

The December 30, 2026 UTC rehearsal observed these results on Linux x64.

- The packaged app rejected the editor flag with exit 2 and returned 404
  on the editor URL. Shared entry was absent by default.
- Both probes returned 200 before the outage. After SIGKILL stopped the
  standalone store, the running app returned 503 on readiness and 200 on
  liveness. SIGTERM drained the app successfully. After both processes
  restarted, the original browser session still selected Sol.
- A separate two-worker rollback installed the four migrations once with
  D05. The app drained, the owner stopped and a fresh owner opened the
  same journal. The independently built D04 package reported all four
  migrations applied, served both probes with 200 and showed Sol to the
  original visitor. Both builds produced byte-identical executables and
  release manifests. This exercises a compatible application rollback.
  It does not exercise a schema downgrade or a power failure.

| Rehearsal artifact | SHA-256 |
| --- | --- |
| release.json | e960f7511f8889fca09873efb31ca0c6073428d313b9391512c74e3cfb59b26e |
| bin/fangmates | 1c9ca71ad58299e3be519f6823842f93237fcd97943776ccd44055678a3fe9ad |
| demo_db | 5cd345077cecf9011129e6774ec23d945bf4ed951c333cc793189230e95e3fb2 |
