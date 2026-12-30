# Restore a private Fangmates match

Use [the tested Fangmates fixture](hemocortex-0.0.1.md) with Blood 0.0.24 on a trusted local machine. Run these commands from the app root in one shell. This assumes a current [Hemocortex source checkout](https://github.com/VampiricHQ/hemocortex) at `../hemocortex`. The v0.0.1 release predates `hc_maintain`.

```sh
set -eu
umask 077
mkdir -p tmp
drill=$(mktemp -d "$PWD/tmp/restore-XXXXXXXX")
HC_MAINTAIN="$drill/hc_maintain"
(cd ../hemocortex && blood build hc_maintain.main --frozen --release -o "$HC_MAINTAIN")
blood build fangmates.main --frozen --release -o "$drill/fangmates"
"$drill/fangmates" db prepare --database "$drill/live.hcx"
"$drill/fangmates" server --database "$drill/live.hcx" --port 0 --workers 2
```

In a fresh browser profile, open `http://127.0.0.1:PORT/` using the printed HTTP port. As Mira, pass on Ren and like Sol. Switch to Sol, pass on Ren and like Mira. Send “Moonrise coffee” in the conversation. Switch back to Mira.

Stop the app with Ctrl+C and wait for it to exit. Keep the browser profile open. Leave the journal and its `.head` directory together. Both destination directories must be new.

```sh
"$HC_MAINTAIN" backup "$drill/live.hcx" "$drill/backup"
"$HC_MAINTAIN" verify "$drill/backup"
"$HC_MAINTAIN" restore "$drill/backup" "$drill/restored"
cmp "$drill/live.hcx" "$drill/restored/database.hcx"
diff -qr "$drill/live.hcx.head" "$drill/restored/database.hcx.head"
```

Expect matching `sequence` and SHA-256 fields in all three reports and silent file comparisons. Stop on any discrepancy. Open the restored database directly. Running `db prepare` again can advance the journal.

```sh
"$drill/fangmates" server --database "$drill/restored/database.hcx" --port 0 --workers 2
```

Use the same browser profile and the new port before the private story resets after 12 hours. Open **Matches → Sol**. Check for one match and one copy of “Moonrise coffee”. Switch to Ren and confirm that `/matches/11` returns 404.

See [offline operations](https://github.com/VampiricHQ/hemocortex/blob/main/docs/operations.md) and [the automated restore checks](https://github.com/VampiricHQ/hemocortex/blob/main/bench/journeys/RESTORE.md) for the embedded and standalone results.
