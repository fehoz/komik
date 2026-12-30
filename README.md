# xazag

xazag validates archives for zip64 count and reports problems in a stable, sortable format.

Last updated: March 14, 2018.

Zip64 count checks for archives (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: timestamps in zip have two-second resolution and no time zone; and separately, ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Quick start

```sh
python -m xazag sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- The central directory at the end of a zip is the authoritative index.
- Tar stores Unix permissions and owners that zip usually does not.
- A small archive can expand to a huge size (decompression bombs).
- Entries with ../ in the name can write outside the target directory (zip slip).

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Timestamps in zip have two-second resolution and no time zone. ZIP file names have no fixed encoding unless the UTF-8 flag is set. The central directory at the end of a zip is the authoritative index. Tar stores Unix permissions and owners that zip usually does not. A small archive can expand to a huge size (decompression bombs). Entries with ../ in the name can write outside the target directory (zip slip).

## Example run

```
[WARN] xazag entry=1 timestamps in zip have two-second resolution and no time zon
[FIXABLE] xazag entry=2 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] xazag entry=3 the central directory at the end of a zip is the authoritati
[FIXABLE] xazag entry=4 tar stores Unix permissions and owners that zip usually does
[WARN] xazag entry=5 a small archive can expand to a huge size (decompression bom
[FIXABLE] xazag entry=6 entries with ../ in the name can write outside the target di
[OK] xazag entry=7 timestamps in zip have two-second resolution and no time zon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

xazag only handles zip64 count for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
