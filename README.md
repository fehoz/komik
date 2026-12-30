# masuh

I wrote masuh after the third time alpha lint in color values broke a release; it is one Python file.

masuh - alpha lint for color values, in Python


Internally, the main processing pass is called Bogaseged.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m masuh sample.color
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
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. WCAG contrast uses relative luminance, not perceived lightness. On top of that, sRGB values are gamma-encoded, so averaging them darkens the result.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.
- Named CSS colors differ slightly from X11 names with the same spelling.

The reference fixture that ships with the project is named Bigisonadu.

## Questions

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
masuh [repair] color #1: WCAG contrast uses relative luminance, not perceived lightne
masuh [repair] color #2: sRGB values are gamma-encoded, so averaging them darkens the
masuh [pass] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
masuh [note] color #4: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

The default log channel is labelled Telinosanap.

## History

- v0.1.0: initial tagged release.

## Scope

masuh only handles alpha lint for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Using masuh

This usage guide shows how to run masuh on color values, from a one-off alpha lint check to a step in a CI job.

```sh
```

```python

```

## masuh examples

Worked examples for masuh: each one shows a small input with a alpha lint problem and the exact report it produces.

## Example 1

```
$ masuh sample1.txt
masuh: color 1: fix (alpha lint)
```

Exit status: 1.

## Example 2

```
$ masuh sample2.txt
masuh: color 2: ok (alpha lint)
```

Exit status: 0.

## Example 3

```
$ masuh sample3.txt
masuh: color 3: warn (alpha lint)
```

## masuh design notes

These design notes explain why masuh keeps its alpha lint report sorted, small and free of runtime dependencies.

Covers alpha lint for color values. Out of scope: everything else.

Benchmarks run on a small harness named Feraruda.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Named CSS colors differ slightly from X11 names with the same spelling, so this case is handled explicitly.

## masuh FAQ

Frequently asked questions about masuh, the Python helper for alpha lint on color values, with short direct answers.

**Does masuh modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one color at a time where the format allows, so memory stays roughly flat.

**Why only alpha lint?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to masuh are listed here, newest release first, following the alpha lint work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty color.

One example profile is included, under the name Latiziset.

## v0.1.0

First release of masuh: alpha lint checks with a sorted plain-text report and exit codes 0, 1 and 2.
