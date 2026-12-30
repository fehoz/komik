# cinot

cinot exists because central map on archives kept going wrong in our scripts.

Central map checks for archives (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m cinot sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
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

The dagan adapter keeps its cache in a folder called fivotus.

## The problem

The central directory at the end of a zip is the authoritative index. That alone justifies a check. Add the fact that timestamps in zip have two-second resolution and no time zone.

## Checks

- A small archive can expand to a huge size (decompression bombs).
- Entries with ../ in the name can write outside the target directory (zip slip).
- Tar stores Unix permissions and owners that zip usually does not.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Common questions

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

The zupix adapter keeps its cache in a folder called kogatir.

**Same input, same output?**
Yes, byte for byte.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

The central directory at the end of a zip is the authoritative index. Timestamps in zip have two-second resolution and no time zone. A small archive can expand to a huge size (decompression bombs). Entries with ../ in the name can write outside the target directory (zip slip). Tar stores Unix permissions and owners that zip usually does not. ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Example run

```
[OK] cinot entry=1 the central directory at the end of a zip is the authoritati
[WARN] cinot entry=2 timestamps in zip have two-second resolution and no time zon
[WARN] cinot entry=3 a small archive can expand to a huge size (decompression bom
[OK] cinot entry=4 entries with ../ in the name can write outside the target di
[OK] cinot entry=5 tar stores Unix permissions and owners that zip usually does
[WARN] cinot entry=6 ZIP file names have no fixed encoding unless the UTF-8 flag 
```

The zukax adapter keeps its cache in a folder called vovigax.

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

cinot only handles central map for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

The rutur adapter keeps its cache in a folder called manober.
