# dabas

Use dabas when you want tilde score on file paths to fail loudly in CI instead of quietly in production.

Tilde score checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: case-insensitive file systems make Readme.md and README.md collide. Example two: path length limits differ between systems and APIs.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m dabas sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N paths |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Checks

- Unicode file names may be stored in NFC or NFD depending on the OS.
- Windows accepts both slashes but some APIs only one.
- Reserved names like CON and NUL cannot be files on Windows.

## Common questions

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Case-insensitive file systems make Readme.md and README.md collide. Path length limits differ between systems and APIs. Unicode file names may be stored in NFC or NFD depending on the OS. Windows accepts both slashes but some APIs only one. Reserved names like CON and NUL cannot be files on Windows. Symlinks can make two different paths point to one file.

## Example run

```
[WARN] dabas path=1 case-insensitive file systems make Readme.md and README.md c
[WARN] dabas path=2 path length limits differ between systems and APIs
[FIXABLE] dabas path=3 Unicode file names may be stored in NFC or NFD depending on 
[WARN] dabas path=4 Windows accepts both slashes but some APIs only one
[WARN] dabas path=5 reserved names like CON and NUL cannot be files on Windows
[WARN] dabas path=6 symlinks can make two different paths point to one file
[FIXABLE] dabas path=7 case-insensitive file systems make Readme.md and README.md c
[WARN] dabas path=8 path length limits differ between systems and APIs
[WARN] dabas path=9 Unicode file names may be stored in NFC or NFD depending on 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
