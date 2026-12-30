# begip

begip exists because reserved sort on file paths kept going wrong in our scripts.

Reserved sort checks for file paths (python, single file, no dependencies)

## Quick start

```sh
python -m begip sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Path length limits differ between systems and APIs. That alone justifies a check. Add the fact that Unicode file names may be stored in NFC or NFD depending on the OS.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Case-insensitive file systems make Readme.md and README.md collide.
- Reserved names like CON and NUL cannot be files on Windows.
- Windows accepts both slashes but some APIs only one.
- Symlinks can make two different paths point to one file.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N paths |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Path length limits differ between systems and APIs. Unicode file names may be stored in NFC or NFD depending on the OS. Case-insensitive file systems make Readme.md and README.md collide. Reserved names like CON and NUL cannot be files on Windows. Windows accepts both slashes but some APIs only one. Symlinks can make two different paths point to one file.

## Example run

```
[FIXABLE] begip path=1 path length limits differ between systems and APIs
[OK] begip path=2 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] begip path=3 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] begip path=4 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

begip only handles reserved sort for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
