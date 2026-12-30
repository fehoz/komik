# papon

papon is a TypeScript utility that inspects version strings for peer score issues and returns a precise exit code.

papon - peer score for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Running it

```sh
npx papon sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Getting it

```sh
npm install github:fehoz/komik
```

Single file, standard library only. Works on Node 20 or newer.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence.

## Sample output

```
papon [note] version #1: a leading v is common in tags but not part of the semver gra
papon [pass] version #2: pre-release versions sort before the release with the same c
papon [note] version #3: numeric pre-release identifiers compare numerically, others 
papon [pass] version #4: leading zeros in numeric fields are invalid
papon [repair] version #5: caret ranges treat 0.x versions differently from 1.x and abo
papon [pass] version #6: build metadata after + is ignored for precedence
papon [repair] version #7: a leading v is common in tags but not part of the semver gra
papon [note] version #8: pre-release versions sort before the release with the same c
```

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.
