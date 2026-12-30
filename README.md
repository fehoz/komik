# zapor

zapor exists because hidden guard on file paths kept going wrong in our scripts.

Hidden guard checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Reserved names like CON and NUL cannot be files on Windows. That alone justifies a check. Add the fact that path length limits differ between systems and APIs.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m zapor sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## Checks

- Case-insensitive file systems make Readme.md and README.md collide.
- Windows accepts both slashes but some APIs only one.
- Symlinks can make two different paths point to one file.
- Unicode file names may be stored in NFC or NFD depending on the OS.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads paths incrementally, so memory use stays low.


## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Reserved names like CON and NUL cannot be files on Windows. Path length limits differ between systems and APIs. Case-insensitive file systems make Readme.md and README.md collide. Windows accepts both slashes but some APIs only one. Symlinks can make two different paths point to one file. Unicode file names may be stored in NFC or NFD depending on the OS.

## Example run

```
[FIXABLE] zapor path=1 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] zapor path=2 path length limits differ between systems and APIs
[WARN] zapor path=3 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] zapor path=4 Windows accepts both slashes but some APIs only one
[OK] zapor path=5 symlinks can make two different paths point to one file
[OK] zapor path=6 Unicode file names may be stored in NFC or NFD depending on 
[OK] zapor path=7 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] zapor path=8 path length limits differ between systems and APIs
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
