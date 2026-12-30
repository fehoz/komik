# xeqaf

Use xeqaf when you want bomb watch on archives to fail loudly in CI instead of quietly in production.

Bomb watch checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
python -m xeqaf sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: entries with ../ in the name can write outside the target directory (zip slip); and separately, ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- A small archive can expand to a huge size (decompression bombs).
- Tar stores Unix permissions and owners that zip usually does not.
- The central directory at the end of a zip is the authoritative index.
- Timestamps in zip have two-second resolution and no time zone.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N entrys |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Entries with ../ in the name can write outside the target directory (zip slip). ZIP file names have no fixed encoding unless the UTF-8 flag is set. A small archive can expand to a huge size (decompression bombs). Tar stores Unix permissions and owners that zip usually does not. The central directory at the end of a zip is the authoritative index. Timestamps in zip have two-second resolution and no time zone.

## Example run

```
[FIXABLE] xeqaf entry=1 entries with ../ in the name can write outside the target di
[WARN] xeqaf entry=2 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] xeqaf entry=3 a small archive can expand to a huge size (decompression bom
[OK] xeqaf entry=4 tar stores Unix permissions and owners that zip usually does
[FIXABLE] xeqaf entry=5 the central directory at the end of a zip is the authoritati
[OK] xeqaf entry=6 timestamps in zip have two-second resolution and no time zon
[OK] xeqaf entry=7 entries with ../ in the name can write outside the target di
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
