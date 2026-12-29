# xojav

I wrote xojav after the third time caret summary in version strings broke a release; it is one TypeScript file.

xojav - caret summary for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/xopaw/releases) and [wiki](https://github.com/gomyx/xopaw/wiki)

## Motivation

The short version: a leading v is common in tags but not part of the semver grammar. Also, pre-release versions sort before the release with the same core version.

## Running it

```sh
npx xojav sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Build metadata after + is ignored for precedence.
- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:gomyx/xopaw
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid.

## Sample output

```
xojav [pass] version #1: a leading v is common in tags but not part of the semver gra
xojav [repair] version #2: pre-release versions sort before the release with the same c
xojav [note] version #3: caret ranges treat 0.x versions differently from 1.x and abo
xojav [note] version #4: build metadata after + is ignored for precedence
xojav [pass] version #5: numeric pre-release identifiers compare numerically, others 
xojav [note] version #6: leading zeros in numeric fields are invalid
xojav [pass] version #7: a leading v is common in tags but not part of the semver gra
xojav [pass] version #8: pre-release versions sort before the release with the same c
xojav [repair] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xojav only handles caret summary for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
