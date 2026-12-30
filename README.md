# hiluz

hiluz exists because fallback sort on locale identifiers kept going wrong in our scripts.

Fallback sort checks for locale identifiers (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx hiluz sample.locale
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.locale"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N locales |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## The problem

What goes wrong in practice: number formatting swaps comma and period between locales; and separately, sorting order depends on locale, not on code point order.

## Checks

- BCP 47 tags use hyphens while POSIX locales use underscores.
- Fallback chains decide what a user sees when a translation is missing.
- Script subtags like zh-Hant matter more than region for Chinese.
- Plural rules vary: some languages have six plural forms.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Number formatting swaps comma and period between locales. Sorting order depends on locale, not on code point order. BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing. Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms.

## Example run

```
[WARN] hiluz locale=1 number formatting swaps comma and period between locales
[WARN] hiluz locale=2 sorting order depends on locale, not on code point order
[WARN] hiluz locale=3 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] hiluz locale=4 fallback chains decide what a user sees when a translation i
[FIXABLE] hiluz locale=5 script subtags like zh-Hant matter more than region for Chin
[WARN] hiluz locale=6 plural rules vary: some languages have six plural forms
[FIXABLE] hiluz locale=7 number formatting swaps comma and period between locales
[OK] hiluz locale=8 sorting order depends on locale, not on code point order
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
