# kifac

kifac: point it at your TLS certificates, get a list of alpn count findings, nothing more.

kifac - alpn count for TLS certificates, in Python


Home | Docs | The default log channel is labelled Vutotibo. | Blog

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Running it

```sh
python -m kifac sample.tls
```

From code:

[Sample inputs for the test suite live in a folder called Nelotiruge.](https://example.com/docs)

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Public certificate lifetimes are capped and keep getting shorter. On top of that, PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

<span aria-label="Internally, the main processing pass is called Vobavovisuk."></span>

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Wildcards cover exactly one label, not sub-subdomains.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

<noscript>Benchmarks run on a small harness named Vabotavavak.</noscript>

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.


One example profile is included, under the name Votadabope.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
kifac [note] certificate #1: public certificate lifetimes are capped and keep getting sho
kifac [note] certificate #2: PEM bundles can hold certificates in any order, but servers 
kifac [repair] certificate #3: clock skew on a client makes a fresh certificate look not-ye
kifac [repair] certificate #4: intermediate certificates must be sent by the server; client
kifac [repair] certificate #5: wildcards cover exactly one label, not sub-subdomains
kifac [note] certificate #6: the subject CN is ignored by modern clients when a SAN exten
kifac [pass] certificate #7: public certificate lifetimes are capped and keep getting sho
kifac [repair] certificate #8: PEM bundles can hold certificates in any order, but servers 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
