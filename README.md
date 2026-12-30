# fobeb

fobeb exists because mtime fix on archives kept going wrong in our scripts.

Mtime fix checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
python -m fobeb sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: the central directory at the end of a zip is the authoritative index. Example two: a small archive can expand to a huge size (decompression bombs).

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- Tar stores Unix permissions and owners that zip usually does not.
- Entries with ../ in the name can write outside the target directory (zip slip).
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N entrys |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

The central directory at the end of a zip is the authoritative index. A small archive can expand to a huge size (decompression bombs). Timestamps in zip have two-second resolution and no time zone. Tar stores Unix permissions and owners that zip usually does not. Entries with ../ in the name can write outside the target directory (zip slip). ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Example run

```
[WARN] fobeb entry=1 the central directory at the end of a zip is the authoritati
[FIXABLE] fobeb entry=2 a small archive can expand to a huge size (decompression bom
[FIXABLE] fobeb entry=3 timestamps in zip have two-second resolution and no time zon
[FIXABLE] fobeb entry=4 tar stores Unix permissions and owners that zip usually does
[OK] fobeb entry=5 entries with ../ in the name can write outside the target di
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
