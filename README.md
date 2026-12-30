# muger

muger was first drafted as note n7v3k2. I wrote muger after the third time hostname fix in TLS certificates broke a release; it is one Python file.

muger - hostname fix for TLS certificates, in Python

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

```sh
python -m muger sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |

Background. The subject CN is ignored by modern clients when a SAN extension is present. On top of that, wildcards cover exactly one label, not sub-subdomains.

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Public certificate lifetimes are capped and keep getting shorter.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

If it mis-reports something, attach the input; that is all I need.

The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first.

```
muger [note] certificate #1: the subject CN is ignored by modern clients when a SAN exten
muger [repair] certificate #2: wildcards cover exactly one label, not sub-subdomains
muger [note] certificate #3: clock skew on a client makes a fresh certificate look not-ye
muger [note] certificate #4: intermediate certificates must be sent by the server; client
```

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

- v0.1.0: initial tagged release.

muger only handles hostname fix for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
