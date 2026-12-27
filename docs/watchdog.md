# Watchdog heartbeat reference

The `watchdog` CLI reads synthetic heartbeat records from stdin and prints
BRB (be-right-back) action names. It runs the local state machine only;
it does not connect to OBS, send an action to a real scene, start a stream,
measure bitrate, wait in real time, or contact a service.

## Input records

Each nonblank line has two whitespace-separated fields:

```text
<unix_seconds> <ok|fail>
```

Use finite numeric timestamps in seconds (fractional seconds are accepted).
Timestamps must be nondecreasing; the same timestamp is allowed. Real
heartbeat input may use Unix seconds, but only elapsed time between input
records matters here. The small numbers in these examples are fictional
timestamps for deterministic tests. Status is case-insensitive:

| Healthy | Unhealthy |
| --- | --- |
| `ok`, `1`, `true` | `fail`, `0`, `false` |

Blank lines are skipped. The watchdog starts `live`.
`--drop-after` defaults to 5 seconds; `--recover-after` defaults to 3 seconds.
Both delays must be finite and positive.

## Normal, drop and recovery

Run each example separately from the repository root in a shell supporting
`printf`.

### Normal

```sh
printf '0 ok\n1 true\n2 1\n' | python -m streamkit watchdog
```

Expected stdout: empty (no action). Exit 0.

### Drop

```sh
printf '0 ok\n6 fail\n10 fail\n11 fail\n12 fail\n' | python -m streamkit watchdog --drop-after 5
```

Expected stdout:

```text
show_brb
```

The first failure at timestamp 6 starts the down timer. At 10, only four
seconds have passed. At 11, five seconds have elapsed, so the watchdog
prints `show_brb` once. Repeated failed records while in BRB do not repeat
the action. Exit 0.

### Recovery

```sh
printf '0 ok\n6 fail\n11 fail\n12 ok\n14 ok\n15 ok\n16 ok\n' | python -m streamkit watchdog --drop-after 5 --recover-after 3
```

Expected stdout:

```text
show_brb
hide_brb
```

The first healthy record after BRB at 12 starts the recovery timer; the
record at 15 completes three healthy seconds and prints `hide_brb` once.
A new failure during recovery resets the healthy interval; a healthy record
before a completed drop resets the down interval. The state machine updates
only when input arrives, so no additional action is emitted at EOF or while
waiting for input. Exit 0.

## Invalid input

```sh
printf '0 maybe\n' | python -m streamkit watchdog
printf 'NaN ok\n' | python -m streamkit watchdog
printf '2 ok\n1 fail\n' | python -m streamkit watchdog
printf '0 ok\n0 fail\n5 fail\n6 maybe\n' | python -m streamkit watchdog
```

All four commands exit 2. The first three have empty stdout and respectively
these stderr lines:

```text
error: line 1: invalid status 'maybe'
error: line 1: invalid timestamp 'NaN'
error: timestamps must not go backwards
```

The final command writes `show_brb` to stdout before it reaches the invalid
fourth line; stderr is `error: line 4: invalid status 'maybe'`. A bad later
record does not retract earlier actions. Always check the producer's exit
status rather than assuming partial output means success.

See [exit codes and output](ingest-urls.md#exit-codes-and-output) for the
other offline commands.
