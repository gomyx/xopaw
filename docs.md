# laxaq

laxaq is a Python utility that inspects TOML files for unicode report issues and returns a precise exit code.

laxaq - unicode report for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/xopaw/releases) and [wiki](https://github.com/gomyx/xopaw/wiki)

## Motivation

It is easy to assume this is solved. It is not: local date-times carry no offset and are easy to misread as UTC, while a table cannot be defined twice, even with the same keys.

## Getting it

```sh
pip install git+https://github.com/gomyx/xopaw
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m laxaq sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
laxaq [repair] table #1: local date-times carry no offset and are easy to misread as 
laxaq [repair] table #2: a table cannot be defined twice, even with the same keys
laxaq [repair] table #3: inline tables cannot span multiple lines in TOML 1.0
laxaq [repair] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
laxaq [note] table #5: integers are 64-bit, so larger values must be strings
laxaq [note] table #6: dotted keys and table headers can define the same table in c
laxaq [pass] table #7: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
