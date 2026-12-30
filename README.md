# gavax

gavax exists because tilde fix on file paths kept going wrong in our scripts.

Tilde fix checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m gavax sample.path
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
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N paths |
| `--from-stdin` | take input on standard input |

## The problem

Edge cases drive this project. Example one: Windows accepts both slashes but some APIs only one. Example two: symlinks can make two different paths point to one file.

## Checks

- Case-insensitive file systems make Readme.md and README.md collide.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Path length limits differ between systems and APIs.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Windows accepts both slashes but some APIs only one. Symlinks can make two different paths point to one file. Case-insensitive file systems make Readme.md and README.md collide. Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs. Reserved names like CON and NUL cannot be files on Windows.

## Example run

```
[FIXABLE] gavax path=1 Windows accepts both slashes but some APIs only one
[FIXABLE] gavax path=2 symlinks can make two different paths point to one file
[WARN] gavax path=3 case-insensitive file systems make Readme.md and README.md c
[WARN] gavax path=4 Unicode file names may be stored in NFC or NFD depending on 
[WARN] gavax path=5 path length limits differ between systems and APIs
[OK] gavax path=6 reserved names like CON and NUL cannot be files on Windows
[OK] gavax path=7 Windows accepts both slashes but some APIs only one
[FIXABLE] gavax path=8 symlinks can make two different paths point to one file
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
