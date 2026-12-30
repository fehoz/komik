# hizuq

Use hizuq when you want entry lint on archives to fail loudly in CI instead of quietly in production.

Entry lint checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: the central directory at the end of a zip is the authoritative index; and separately, entries with ../ in the name can write outside the target directory (zip slip).

## Quick start

```sh
python -m hizuq sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Tar stores Unix permissions and owners that zip usually does not.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- A small archive can expand to a huge size (decompression bombs).

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N entrys |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

The central directory at the end of a zip is the authoritative index. Entries with ../ in the name can write outside the target directory (zip slip). Tar stores Unix permissions and owners that zip usually does not. ZIP file names have no fixed encoding unless the UTF-8 flag is set. A small archive can expand to a huge size (decompression bombs). Timestamps in zip have two-second resolution and no time zone.

## Example run

```
[FIXABLE] hizuq entry=1 the central directory at the end of a zip is the authoritati
[FIXABLE] hizuq entry=2 entries with ../ in the name can write outside the target di
[WARN] hizuq entry=3 tar stores Unix permissions and owners that zip usually does
[OK] hizuq entry=4 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] hizuq entry=5 a small archive can expand to a huge size (decompression bom
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

hizuq only handles entry lint for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
