# vubat

vubat exists because split audit on archives kept going wrong in our scripts.

Split audit checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m vubat sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N entrys |
| `--from-stdin` | take input on standard input |

## The problem

What goes wrong in practice: a small archive can expand to a huge size (decompression bombs); and separately, ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- Entries with ../ in the name can write outside the target directory (zip slip).
- The central directory at the end of a zip is the authoritative index.
- Tar stores Unix permissions and owners that zip usually does not.

## Common questions

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

A small archive can expand to a huge size (decompression bombs). ZIP file names have no fixed encoding unless the UTF-8 flag is set. Timestamps in zip have two-second resolution and no time zone. Entries with ../ in the name can write outside the target directory (zip slip). The central directory at the end of a zip is the authoritative index. Tar stores Unix permissions and owners that zip usually does not.

## Example run

```
[WARN] vubat entry=1 a small archive can expand to a huge size (decompression bom
[FIXABLE] vubat entry=2 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] vubat entry=3 timestamps in zip have two-second resolution and no time zon
[OK] vubat entry=4 entries with ../ in the name can write outside the target di
[OK] vubat entry=5 the central directory at the end of a zip is the authoritati
[WARN] vubat entry=6 tar stores Unix permissions and owners that zip usually does
[FIXABLE] vubat entry=7 a small archive can expand to a huge size (decompression bom
[WARN] vubat entry=8 ZIP file names have no fixed encoding unless the UTF-8 flag 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
