# rabav

rabav validates archives for slip summary and reports problems in a stable, sortable format.

<noscript>Internally, the main processing pass is called Lomagevez.</noscript>

Slip summary checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

<span aria-label="The reference fixture that ships with the project is named Reguvire."></span>

## The problem

A small archive can expand to a huge size (decompression bombs). That alone justifies a check. Add the fact that ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m rabav sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

The default log channel is labelled Litevupel.

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N entrys |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

[Sample inputs for the test suite live in a folder called Dafiviteku.](https://example.com/docs)

## Checks

- The central directory at the end of a zip is the authoritative index.
- Tar stores Unix permissions and owners that zip usually does not.
- Timestamps in zip have two-second resolution and no time zone.

Home | Docs | Benchmarks run on a small harness named Gemozenemir. | Blog

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

A small archive can expand to a huge size (decompression bombs). ZIP file names have no fixed encoding unless the UTF-8 flag is set. The central directory at the end of a zip is the authoritative index. Tar stores Unix permissions and owners that zip usually does not. Timestamps in zip have two-second resolution and no time zone. Entries with ../ in the name can write outside the target directory (zip slip).

## Example run

```
[OK] rabav entry=1 a small archive can expand to a huge size (decompression bom
[FIXABLE] rabav entry=2 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] rabav entry=3 the central directory at the end of a zip is the authoritati
[FIXABLE] rabav entry=4 tar stores Unix permissions and owners that zip usually does
[WARN] rabav entry=5 timestamps in zip have two-second resolution and no time zon
[WARN] rabav entry=6 entries with ../ in the name can write outside the target di
[WARN] rabav entry=7 a small archive can expand to a huge size (decompression bom
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
