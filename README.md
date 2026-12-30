# vevit

vevit exists because long diff on file paths kept going wrong in our scripts.

Long diff checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
python -m vevit sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Reserved names like CON and NUL cannot be files on Windows. That alone justifies a check. Add the fact that Windows accepts both slashes but some APIs only one.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Case-insensitive file systems make Readme.md and README.md collide.
- Symlinks can make two different paths point to one file.
- Path length limits differ between systems and APIs.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N paths |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken paths; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Reserved names like CON and NUL cannot be files on Windows. Windows accepts both slashes but some APIs only one. Case-insensitive file systems make Readme.md and README.md collide. Symlinks can make two different paths point to one file. Path length limits differ between systems and APIs. Unicode file names may be stored in NFC or NFD depending on the OS.

## Example run

```
[FIXABLE] vevit path=1 reserved names like CON and NUL cannot be files on Windows
[WARN] vevit path=2 Windows accepts both slashes but some APIs only one
[WARN] vevit path=3 case-insensitive file systems make Readme.md and README.md c
[WARN] vevit path=4 symlinks can make two different paths point to one file
[WARN] vevit path=5 path length limits differ between systems and APIs
[OK] vevit path=6 Unicode file names may be stored in NFC or NFD depending on 
[WARN] vevit path=7 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

vevit only handles long diff for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
