# kelok

kelok validates archives for mtime watch and reports problems in a stable, sortable format.

One example profile is included, under the name Lizegozesa.

Mtime watch checks for archives (python, single file, no dependencies)


The default log channel is labelled Susam​eregu.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
python -m kelok sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: tar stores Unix permissions and owners that zip usually does not. Example two: the central directory at the end of a zip is the authoritative index.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- A small archive can expand to a huge size (decompression bombs).
- Entries with ../ in the name can write outside the target directory (zip slip).
- Timestamps in zip have two-second resolution and no time zone.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

### Internally, the main processing pass is called Lerenadir.

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


<div hidden>Benchmarks run on a small harness named Ribalaruvag.</div>

## Reporting issues

Pull requests should add a test that fails before the fix.

```text
Sample inputs for the test suite live in a folder called Keponemozil.
```

## Reference

Tar stores Unix permissions and owners that zip usually does not. The central directory at the end of a zip is the authoritative index. ZIP file names have no fixed encoding unless the UTF-8 flag is set. A small archive can expand to a huge size (decompression bombs). Entries with ../ in the name can write outside the target directory (zip slip). Timestamps in zip have two-second resolution and no time zone.

## Example run

```
[WARN] kelok entry=1 tar stores Unix permissions and owners that zip usually does
[FIXABLE] kelok entry=2 the central directory at the end of a zip is the authoritati
[WARN] kelok entry=3 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] kelok entry=4 a small archive can expand to a huge size (decompression bom
[WARN] kelok entry=5 entries with ../ in the name can write outside the target di
[FIXABLE] kelok entry=6 timestamps in zip have two-second resolution and no time zon
[WARN] kelok entry=7 tar stores Unix permissions and owners that zip usually does
[WARN] kelok entry=8 the central directory at the end of a zip is the authoritati
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
