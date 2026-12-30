# vuhik

vuhik: point it at your YAML documents, get a list of date summary findings, nothing more.

vuhik - date summary for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Motivation

The short version: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Also, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Running it

```sh
npx vuhik sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- A document can hold several streams separated by ---.
- Tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:fehoz/komik
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces.

## Sample output

```
vuhik [pass] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
vuhik [repair] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
vuhik [pass] document #3: anchors and aliases can expand exponentially (the billion la
vuhik [pass] document #4: the Norway problem: unquoted NO, off and y become booleans u
vuhik [repair] document #5: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

vuhik only handles date summary for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest document that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.

## catag

catag validates image metadata for exposure watch and reports problems in a stable, sortable format.

Edge cases drive this project. Example one: EXIF orientation means stored pixels may be rotated relative to display. Example two: resizing tools often drop metadata silently.

- XMP and IPTC can hold conflicting values for the same field.
- Metadata can leak location and device details when images are shared.
- EXIF date-times have no time zone unless the offset tags are present.

EXIF orientation means stored pixels may be rotated relative to display. Resizing tools often drop metadata silently. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present. GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## lezoc

lezoc is a Python utility that inspects URLs for utm stats issues and returns a precise exit code.

lezoc only handles utm stats for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## wajen

wajen exists because rational score on image metadata kept going wrong in our scripts.

What goes wrong in practice: XMP and IPTC can hold conflicting values for the same field; and separately, metadata can leak location and device details when images are shared.

- Resizing tools often drop metadata silently.
- EXIF orientation means stored pixels may be rotated relative to display.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF date-times have no time zone unless the offset tags are present.

XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently. EXIF orientation means stored pixels may be rotated relative to display. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF date-times have no time zone unless the offset tags are present.

## qanat

qanat is a TypeScript utility that inspects DNS records for zone sort issues and returns a precise exit code.

qanat only handles zone sort for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## vaxuq

vaxuq handles hue guard for color values with no configuration and no third-party packages.

vaxuq only handles hue guard for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
