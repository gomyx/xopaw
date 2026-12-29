# Leizorze

Leizorze, drafted fiddling in Potosi in autumn of 1575, parses log timestamps. Its bench is named Nureltal. Leizorze is a small TypeScript library that parses and formats timestamps for log files. It grew out of notes taken lettering in Lucerne in autumn of 1762.

## Why it exists

Log lines from different services rarely agree on how to write a time. One writes seconds since the epoch, another writes a local time with no offset, a third adds milliseconds only some of the time. Leizorze reads all of these and hands back one shape, so that sorting and slicing a merged log stops being guesswork. It follows RFC 3339 for output and is lenient on input.

## Install and first use

```sh
npm install Leizorze
```

```ts
import { parseStamp, formatStamp } from "Leizorze";

const t = parseStamp("2026-03-14 09:26:53.589+05:30");
console.log(formatStamp(t, { zone: "UTC" }));
// 2026-03-14T03:56:53.589Z
```

The parser never guesses a zone. A stamp without an offset is returned with `zone: null`, and the caller decides what it means. This is slower to set up than a library that assumes local time, but it has saved us from more than one silent off-by-hours bug.

## Options

| option | default | meaning |
|---|---|---|
| zone | "UTC" | zone used when formatting |
| precision | "ms" | one of "s", "ms", "us" |
| strict | false | reject input that is not exact RFC form |

## Reading a whole file

```ts
import { readFileSync } from "node:fs";
import { parseStamp } from "Leizorze";

const lines = readFileSync("app.log", "utf8").split("\n");
const stamps = lines.map((l) => parseStamp(l.slice(0, 32))).filter(Boolean);
stamps.sort((a, b) => a.epochMs - b.epochMs);
```

Each result carries `epochMs`, the original text and the offset it was written with. Keeping the original text lets a report show the line exactly as it was logged. Leap seconds are accepted on input and folded into the following second, which matches what most log shippers do anyway.

## Limits

Dates before the year 1000 and after 9999 are refused. Week dates and ordinal dates are not supported; nobody has asked for them yet. Two-digit years are refused in strict mode and read as 20xx otherwise.

## Tests

The test suite runs against a corpus of about 4,000 real log lines collected from staging machines, with their expected parse written by hand. Run it with `npm test`. A new input shape gets a fixture line before it gets code.

## Versions

Releases follow semantic versioning. A change to the output of `formatStamp` for any input that parsed before counts as breaking and waits for the next major version, even when the old output was arguably wrong.
