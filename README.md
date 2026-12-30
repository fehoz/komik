# fazur

Reach for fazur if iat report problems in JSON Web Tokens should break your CI build visibly rather than slip silently into production.

Iat report validation of JSON Web Tokens; python, one file, zero dependencies


## Resources

- Builds are on the [Releases](https://github.com/fehoz/komik/releases) page, and the docs live in the [wiki](https://github.com/fehoz/komik/wiki)

## First steps

```sh
python -m fazur sample.jwt
```

Programmatic use:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

The exit value is 0 when nothing turns up, 1 when at least one check fails, and 2 when the input cannot be read.

## What goes wrong

Two edge cases shaped this project. The first: The exp, nbf and iat claims count seconds from the epoch and not milliseconds. The second: Some tolerance is needed for clock drift between the issuer and the verifier.

## Installing

```sh
pip install git+https://github.com/fehoz/komik
```

Nothing to install besides Python 3.10 or later.

## What is verified

- Since base64url omits padding, ordinary base64 decoders can choke on it.
- Tokens with alg set to none have to be refused, otherwise anybody can forge one.
- Unless the token is a JWE, the payload is merely encoded and not encrypted.
- Mixing up HS256 and RS256 allows a public key to serve as an HMAC secret.

## CLI switches

| Switch | Behavior |
|---|---|
| `--from-stdin` | get the input from stdin |
| `--apply` | put corrections into a new file |
| `--no-output` | produce no output, exit status only |
| `--json` | output findings as a JSON array |
| `--stop` | end the run when a check first fails |

## Out of scope

Pathological input can make it slow, because correctness comes first.

## Frequently asked

**What about big inputs?**
The tokens are read piece by piece, which keeps memory consumption small.

**Usable in CI?**
Yes: it gives an exit status and, if you want, JSON.

**Does it ever alter the source JSON Web Tokens?**
No. When you ask for fixes, they are written to a new file.


## Filing bugs

A pull request ought to include a test that fails without the fix.

## Summary of facts

The exp, nbf and iat claims count seconds from the epoch and not milliseconds. Some tolerance is needed for clock drift between the issuer and the verifier. Since base64url omits padding, ordinary base64 decoders can choke on it. Tokens with alg set to none have to be refused, otherwise anybody can forge one. Unless the token is a JWE, the payload is merely encoded and not encrypted. Mixing up HS256 and RS256 allows a public key to serve as an HMAC secret.

## Sample session

```
[OK] fazur token=1 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] fazur token=2 clock skew between issuer and verifier needs a small leeway
[OK] fazur token=3 base64url drops padding, so standard base64 decoders may fai
[WARN] fazur token=4 alg none must be rejected, or anyone can forge a token
```

## Testing approach

Each check is exercised on small inputs and its result is compared with a stored golden file. Any regression adds a fresh golden file.

## Guiding rules

Results use stdout and errors use stderr. Results always come out in the same order. It fails closed, and options open it up.

## Versions

- Version 0.1.0 went out as a GitHub release.

## Boundaries

fazur is limited to iat report on JSON Web Tokens. Everything else, for example format conversion or unrelated repairs, is left to other tools, which keeps the output small and predictable.
