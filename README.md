# tojoh

tojoh, written in Python, examines color values for gray summary problems and reports the outcome through a specific exit code.

tojoh - gray summary on color values, implemented in Python


## Resources

- Builds are on the [Releases](https://github.com/fehoz/komik/releases) page, and the docs live in the [wiki](https://github.com/fehoz/komik/wiki)

## Installation

```sh
pip install git+https://github.com/fehoz/komik
```

One file that relies solely on the standard library and runs on Python 3.10 or later.

## How to run it

```sh
python -m tojoh sample.color
```

Programmatic use:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit values: 0 means clean, 1 means something was found, 2 means the input could not be read.

## Switches

| Switch | Behavior |
|---|---|
| `--write` | store a fixed-up copy named <input>.fixed |
| `--silent` | print nothing and let the exit code speak |
| `--format ndjson` | emit each finding as its own JSON object |

## Why this exists

It is tempting to think this problem is solved, but it is not. Averaging sRGB values makes the outcome too dark, since they are gamma-encoded. Alpha can appear either on a 0-1 scale or as a percentage.

## Problems it finds

- The WCAG contrast formula works from relative luminance rather than perceived lightness.
- Lightness in HSL is uneven to the eye, and OKLCH comes closer to even.
- Hex colors are written with 3, 4, 6 or 8 digits.
- A few CSS color names have slightly different values than the X11 names spelled the same way.

## Q and A

**Is the ordering stable?**
Results are sorted by position first and rule name second.

**Can it be used in pipelines?**
Pipelines are the main use case. Look at the exit code or parse the ndjson output.

**Does it edit my color values?**
No. `--write` produces a separate file and the original stays as it was.


## How to help

When a result looks wrong, attach the input. Nothing else is needed.

## Remarks about color values

Averaging sRGB values makes the outcome too dark, since they are gamma-encoded. Alpha can appear either on a 0-1 scale or as a percentage. The WCAG contrast formula works from relative luminance rather than perceived lightness. Lightness in HSL is uneven to the eye, and OKLCH comes closer to even. Hex colors are written with 3, 4, 6 or 8 digits. A few CSS color names have slightly different values than the X11 names spelled the same way.

## Output sample

```
tojoh [pass] color #1: sRGB values are gamma-encoded, so averaging them darkens the
tojoh [note] color #2: alpha may be written as 0-1 or as a percentage
tojoh [repair] color #3: WCAG contrast uses relative luminance, not perceived lightne
tojoh [pass] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
tojoh [pass] color #5: hex colors come in 3, 4, 6 and 8 digit forms
tojoh [pass] color #6: named CSS colors differ slightly from X11 names with the sam
tojoh [pass] color #7: sRGB values are gamma-encoded, so averaging them darkens the
```

## Verification

Every rule comes with a fixture in tests/ and a matching expected report, and the runner compares the two exactly. Each fixed bug brings along a new fixture.

## Design decisions

The default is strict, and flags loosen it. Findings are written to stdout while diagnostics use stderr. When something is ambiguous it is reported instead of guessed at.

## Release log

- v0.1.0: first tagged version.

## Boundaries

tojoh is limited to gray summary on color values. Everything else, for example format conversion or unrelated repairs, is left to other tools, which keeps the output small and predictable.
