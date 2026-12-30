# ficik

Use ficik when you want glob report on file paths to fail loudly in CI instead of quietly in production.

Glob report checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m ficik sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N paths |
| `--stop` | halt after the first failing check |

## The problem

Symlinks can make two different paths point to one file. That alone justifies a check. Add the fact that Unicode file names may be stored in NFC or NFD depending on the OS.

## Checks

- Reserved names like CON and NUL cannot be files on Windows.
- Windows accepts both slashes but some APIs only one.
- Case-insensitive file systems make Readme.md and README.md collide.
- Path length limits differ between systems and APIs.

## Common questions

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads paths incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Symlinks can make two different paths point to one file. Unicode file names may be stored in NFC or NFD depending on the OS. Reserved names like CON and NUL cannot be files on Windows. Windows accepts both slashes but some APIs only one. Case-insensitive file systems make Readme.md and README.md collide. Path length limits differ between systems and APIs.

## Example run

```
[WARN] ficik path=1 symlinks can make two different paths point to one file
[WARN] ficik path=2 Unicode file names may be stored in NFC or NFD depending on 
[OK] ficik path=3 reserved names like CON and NUL cannot be files on Windows
[OK] ficik path=4 Windows accepts both slashes but some APIs only one
[OK] ficik path=5 case-insensitive file systems make Readme.md and README.md c
[OK] ficik path=6 path length limits differ between systems and APIs
[FIXABLE] ficik path=7 symlinks can make two different paths point to one file
[OK] ficik path=8 Unicode file names may be stored in NFC or NFD depending on 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
