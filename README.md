# varov

varov validates file paths for sep stats and reports problems in a stable, sortable format.

Sep stats checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
python -m varov sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: Windows accepts both slashes but some APIs only one. Example two: Unicode file names may be stored in NFC or NFD depending on the OS.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Reserved names like CON and NUL cannot be files on Windows.
- Symlinks can make two different paths point to one file.
- Path length limits differ between systems and APIs.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken paths; they are listed instead.

## Common questions

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Windows accepts both slashes but some APIs only one. Unicode file names may be stored in NFC or NFD depending on the OS. Reserved names like CON and NUL cannot be files on Windows. Symlinks can make two different paths point to one file. Path length limits differ between systems and APIs. Case-insensitive file systems make Readme.md and README.md collide.

## Example run

```
[OK] varov path=1 Windows accepts both slashes but some APIs only one
[FIXABLE] varov path=2 Unicode file names may be stored in NFC or NFD depending on 
[OK] varov path=3 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] varov path=4 symlinks can make two different paths point to one file
[OK] varov path=5 path length limits differ between systems and APIs
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

varov only handles sep stats for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
