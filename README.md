# vijup

vijup exists because c14n watch on XML documents kept going wrong in our scripts.

C14n watch checks for XML documents (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: an XML declaration's encoding must match the actual bytes. Example two: namespace prefixes are arbitrary; only the URI identifies the namespace.

## Setup

Zero dependencies; requires Node 20 or newer.

## Quick start

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N elements |
| `--json` | emit a JSON array of findings |

## Checks

- Whitespace between elements may or may not be significant.
- Attribute order is not significant, so canonical form needs sorting.
- External entities can read local files if the parser resolves them (XXE).
- CDATA sections and escaped text are equivalent after parsing.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

An XML declaration's encoding must match the actual bytes. Namespace prefixes are arbitrary; only the URI identifies the namespace. Whitespace between elements may or may not be significant. Attribute order is not significant, so canonical form needs sorting. External entities can read local files if the parser resolves them (XXE). CDATA sections and escaped text are equivalent after parsing.

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

vijup only handles c14n watch for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
