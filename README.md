# bloodps

A tiny [procs](https://github.com/dalance/procs) clone written in [Blood](https://blood-lang.org/),
the pre-alpha systems language. Built on 2026-12-30 against **Blood
0.0.28**. Blood is early pre-alpha with no backward compatibility, so
expect this code to need changes as the language moves.

## Usage

```
bloodps [OPTIONS] [KEYWORD]
  --sort KEY    cpu (default), mem, or pid
  --tree        indent children under their parent (pid order)
  -n N          show at most N processes (0 = all, default)
  -h, --help    this help
  -V, --version version
```

```sh
bloodps                  # all processes, hottest first
bloodps --sort=mem -n 10
bloodps --tree
bloodps nginx            # keyword filter (case-insensitive)
```

Columns: PID, PPID, UID, %CPU, %MEM, RSS, state, command line — read
from `/proc/<pid>/stat`, `status`, and `cmdline`. Kernel threads (empty
cmdline) show as `[name]`.

## Limits

- Linux only (reads `/proc` directly).
- %CPU is a **lifetime average** (assuming `USER_HZ=100`), not an
  instantaneous sample.
- UID is numeric; no username lookup, no Docker/cgroup awareness, no
  config file, no color themes — unlike real procs.
- `--tree` is O(n²) in process count; fine for hundreds, slow for
  tens of thousands.

## Build

```sh
blood check && blood test && blood build   # produces ./bloodps
```

MIT licensed; see `LICENSE`.
