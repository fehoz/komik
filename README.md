# fuhih

Use fuhih when you want bomb map on archives to fail loudly in CI instead of quietly in production.

Bomb map checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: ZIP file names have no fixed encoding unless the UTF-8 flag is set. Example two: the central directory at the end of a zip is the authoritative index.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m fuhih sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N entrys |

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- Tar stores Unix permissions and owners that zip usually does not.
- Entries with ../ in the name can write outside the target directory (zip slip).
- A small archive can expand to a huge size (decompression bombs).

## Common questions

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

ZIP file names have no fixed encoding unless the UTF-8 flag is set. The central directory at the end of a zip is the authoritative index. Timestamps in zip have two-second resolution and no time zone. Tar stores Unix permissions and owners that zip usually does not. Entries with ../ in the name can write outside the target directory (zip slip). A small archive can expand to a huge size (decompression bombs).

## Example run

```
[OK] fuhih entry=1 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] fuhih entry=2 the central directory at the end of a zip is the authoritati
[OK] fuhih entry=3 timestamps in zip have two-second resolution and no time zon
[FIXABLE] fuhih entry=4 tar stores Unix permissions and owners that zip usually does
[WARN] fuhih entry=5 entries with ../ in the name can write outside the target di
[OK] fuhih entry=6 a small archive can expand to a huge size (decompression bom
[FIXABLE] fuhih entry=7 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] fuhih entry=8 the central directory at the end of a zip is the authoritati
[OK] fuhih entry=9 timestamps in zip have two-second resolution and no time zon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
