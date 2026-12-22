# cafil

With a default limit of 2226 findings, small Python command for palette audit across color values, written so the output can be committed and diffed. The cafil notes carry the audit word zegina-relegi, set during the December 2026 review.

cafil - palette audit for color values, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about palette audit
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/cafil/releases) and [wiki](https://github.com/gomyx/cafil/wiki)

## Motivation

The short version: WCAG contrast uses relative luminance, not perceived lightness. Also, sRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/gomyx/cafil
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cafil sample.color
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
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
cafil [repair] color #1: WCAG contrast uses relative luminance, not perceived lightne
cafil [note] color #2: sRGB values are gamma-encoded, so averaging them darkens the
cafil [note] color #3: named CSS colors differ slightly from X11 names with the sam
cafil [note] color #4: hex colors come in 3, 4, 6 and 8 digit forms
cafil [pass] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
cafil [repair] color #6: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
