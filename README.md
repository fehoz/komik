# votex

Use votex when you want sep fix on file paths to fail loudly in CI instead of quietly in production.

Sep fix checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Case-insensitive file systems make Readme.md and README.md collide. That alone justifies a check. Add the fact that reserved names like CON and NUL cannot be files on Windows.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m votex sample.path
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
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N paths |

## Checks

- Symlinks can make two different paths point to one file.
- Windows accepts both slashes but some APIs only one.
- Unicode file names may be stored in NFC or NFD depending on the OS.

## Common questions

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Case-insensitive file systems make Readme.md and README.md collide. Reserved names like CON and NUL cannot be files on Windows. Symlinks can make two different paths point to one file. Windows accepts both slashes but some APIs only one. Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs.

## Example run

```
[OK] votex path=1 case-insensitive file systems make Readme.md and README.md c
[WARN] votex path=2 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] votex path=3 symlinks can make two different paths point to one file
[WARN] votex path=4 Windows accepts both slashes but some APIs only one
[OK] votex path=5 Unicode file names may be stored in NFC or NFD depending on 
[OK] votex path=6 path length limits differ between systems and APIs
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

votex only handles sep fix for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
