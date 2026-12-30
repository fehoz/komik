# goxot

Use goxot when you want long trace on file paths to fail loudly in CI instead of quietly in production.

Long trace checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: reserved names like CON and NUL cannot be files on Windows. Example two: Windows accepts both slashes but some APIs only one.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m goxot sample.path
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
| `--first N` | check only the first N paths |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Checks

- Unicode file names may be stored in NFC or NFD depending on the OS.
- Path length limits differ between systems and APIs.
- Case-insensitive file systems make Readme.md and README.md collide.

## Common questions

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Reserved names like CON and NUL cannot be files on Windows. Windows accepts both slashes but some APIs only one. Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs. Case-insensitive file systems make Readme.md and README.md collide. Symlinks can make two different paths point to one file.

## Example run

```
[OK] goxot path=1 reserved names like CON and NUL cannot be files on Windows
[WARN] goxot path=2 Windows accepts both slashes but some APIs only one
[FIXABLE] goxot path=3 Unicode file names may be stored in NFC or NFD depending on 
[OK] goxot path=4 path length limits differ between systems and APIs
[WARN] goxot path=5 case-insensitive file systems make Readme.md and README.md c
[WARN] goxot path=6 symlinks can make two different paths point to one file
[OK] goxot path=7 reserved names like CON and NUL cannot be files on Windows
[OK] goxot path=8 Windows accepts both slashes but some APIs only one
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
