# wakob

Use wakob when you want long map on file paths to fail loudly in CI instead of quietly in production.

Long map checks for file paths (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
python -m wakob sample.path
```

- From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

- Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

- Unicode file names may be stored in NFC or NFD depending on the OS.
- That alone justifies a check.
- Add the fact that symlinks can make two different paths point to one file.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

- Zero dependencies; requires Python 3.10 or newer.

## Checks

- Path length limits differ between systems and APIs.
- Windows accepts both slashes but some APIs only one.
- Reserved names like CON and NUL cannot be files on Windows.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N paths |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

- Regional variants are recognised but not normalised.

## Common questions

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

## Reporting issues

- Please paste the exact input; most bugs are edge cases.

## Reference

- Unicode file names may be stored in NFC or NFD depending on the OS.
- Symlinks can make two different paths point to one file.
- Path length limits differ between systems and APIs.
- Windows accepts both slashes but some APIs only one.
- Reserved names like CON and NUL cannot be files on Windows.
- Case-insensitive file systems make Readme.md and README.md collide.

## Example run

```
[OK] wakob path=1 Unicode file names may be stored in NFC or NFD depending on 
[OK] wakob path=2 symlinks can make two different paths point to one file
[OK] wakob path=3 path length limits differ between systems and APIs
[OK] wakob path=4 Windows accepts both slashes but some APIs only one
[WARN] wakob path=5 reserved names like CON and NUL cannot be files on Windows
[OK] wakob path=6 case-insensitive file systems make Readme.md and README.md c
[WARN] wakob path=7 Unicode file names may be stored in NFC or NFD depending on 
```

## How it is tested

- Tests run every check against small inputs and compare the result with a golden file.
- Regressions get a new golden file.

## Principles

- Everything is a command-line option.
- Fails closed; options open it up.
- Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

- wakob only handles long map for file paths.
- Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
