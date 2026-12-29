# jofev

Small Python command for nearest trace across color values, written so the output can be committed and diffed.

jofev - nearest trace for color values, in Python


## Links

- [Releases](https://github.com/gomyx/xopaw/releases) and [wiki](https://github.com/gomyx/xopaw/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/xopaw
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jofev sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |

## Motivation

It is easy to assume this is solved. It is not: alpha may be written as 0-1 or as a percentage, while WCAG contrast uses relative luminance, not perceived lightness.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
jofev [repair] color #1: alpha may be written as 0-1 or as a percentage
jofev [repair] color #2: WCAG contrast uses relative luminance, not perceived lightne
jofev [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
jofev [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
jofev [pass] color #5: named CSS colors differ slightly from X11 names with the sam
jofev [pass] color #6: hex colors come in 3, 4, 6 and 8 digit forms
jofev [repair] color #7: alpha may be written as 0-1 or as a percentage
jofev [note] color #8: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
