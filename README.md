# gejez

Use gejez when you want slip lint on archives to fail loudly in CI instead of quietly in production.

Slip lint checks for archives (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: the central directory at the end of a zip is the authoritative index; and separately, tar stores Unix permissions and owners that zip usually does not.

## Quick start

```sh
npx gejez sample.zip
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.zip"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- A small archive can expand to a huge size (decompression bombs).
- Entries with ../ in the name can write outside the target directory (zip slip).
- Timestamps in zip have two-second resolution and no time zone.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken entrys; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

The central directory at the end of a zip is the authoritative index. Tar stores Unix permissions and owners that zip usually does not. A small archive can expand to a huge size (decompression bombs). Entries with ../ in the name can write outside the target directory (zip slip). Timestamps in zip have two-second resolution and no time zone. ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Example run

```
[FIXABLE] gejez entry=1 the central directory at the end of a zip is the authoritati
[WARN] gejez entry=2 tar stores Unix permissions and owners that zip usually does
[OK] gejez entry=3 a small archive can expand to a huge size (decompression bom
[FIXABLE] gejez entry=4 entries with ../ in the name can write outside the target di
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

gejez only handles slip lint for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest entry that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
