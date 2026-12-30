# kazac

I wrote kazac after the third time txt report in DNS records broke a release; it is one TypeScript file.

- The reference fixture that ships with the project is named Lurezovepag.

kazac - txt report for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Running it

```sh
npx kazac sample.dns
```

<!-- Internally, the main processing pass is called Lipunevak. -->

From code:

The default log channel is labelled Kirurepu.

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: TTLs are cached by resolvers, so lowering one takes effect only after the old TTL, while wildcard records do not match names that exist with other types.

## Getting it

```sh
npm install github:fehoz/komik
```

![Sample inputs for the test suite live in a folder called Vaporamunin.](logo.png)

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


| Note |
|---|
| Benchmarks run on a small harness named Debadabataf. |

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
kazac [pass] record #1: TTLs are cached by resolvers, so lowering one takes effect o
kazac [pass] record #2: wildcard records do not match names that exist with other ty
kazac [note] record #3: a CNAME cannot coexist with other records at the same name
kazac [pass] record #4: SPF allows at most 10 DNS lookups during evaluation
kazac [repair] record #5: trailing dots make a name absolute; without one it may be co
kazac [pass] record #6: TXT records longer than 255 bytes are split into several str
kazac [repair] record #7: TTLs are cached by resolvers, so lowering one takes effect o
kazac [repair] record #8: wildcard records do not match names that exist with other ty
kazac [repair] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
