# Fangmates database coverage

Each server starts with fixture F03, version 1, seed 1. Its fictional adults are Mira (11), Sol (22) and Ren (33). Each visitor starts in a private room. Use a fresh database for each comparison.

| Provider | Select it with | Scope |
| --- | --- | --- |
| SQLite | [Standard app](../README.md#run-locally), a local file | Default private and supervised shared demo |
| Hemocortex embedded | [Standard app](../README.md#try-embedded-hemocortex), a `.hcx` file | One journal owner for the HTTP workers |
| Hemocortex standalone | [Standard app](../README.md#try-standalone-hemocortex), `hc://127.0.0.1:PORT` | Separate worker connections to a local server |
| PostgreSQL 18 | [Standard app](../POSTGRES.md), `pg:PATH` | Loopback database and configurable worker pool |
| MySQL 8.4 | [Comparison executable](../MYSQL.md), `mysql:PATH` | Local Unix socket and one database worker per process |
| MongoDB 8.0 | [Private HTTP demo](../mongodb/README.md#run-the-private-http-demo), `mongo:PORT` | Local single-member replica with snapshot transactions |

The SQL and MongoDB builds use the same [discovery](../app/views/profiles.blood) and [conversation](../app/views/matches.blood) templates. SQL commands refuse `mongo:` targets. The MongoDB executable requires an explicit port and checks the replica configuration. The [shared operator controls](../PLAYGROUND.md) apply to SQL servers. Jobs and tasks require SQLite.

The [MongoDB form tests](../mongodb/http/test/http_tests.blood) check the discovery order, reciprocal likes, one match, simultaneous retries of one note, actor changes, an outsider with a valid form token, blocking, reset and separate cookies. The [test-only race executable](../mongodb/README.md#test-two-writers) enables three isolated guest seats in a separate database. It lacks shared moderation, reporting and recurring shared resets. Both MongoDB executables provide a direct stored-state check after the corresponding restart journey.

These checks establish functional behavior. A scored comparison requires separate evidence for reproducible timings, resource limits and equivalent builds. Neither in-process form tests nor a loopback replica on tmpfs establish browser input coverage, failover or survival of a power loss.
