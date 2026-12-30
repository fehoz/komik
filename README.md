# tuvad

Use tuvad when you want claim score on JSON Web Tokens to fail loudly in CI instead of quietly in production.

Claim score checks for JSON Web Tokens (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

- Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m tuvad sample.jwt
```

- From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

- Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## The problem

- What goes wrong in practice: the payload is only encoded, not encrypted, unless it is a JWE; and separately, exp, nbf and iat are seconds since the epoch, not milliseconds.

## Checks

- Clock skew between issuer and verifier needs a small leeway.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Alg none must be rejected, or anyone can forge a token.
- Base64url drops padding, so standard base64 decoders may fail.

## Common questions

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

## Reporting issues

- Pull requests should add a test that fails before the fix.

## Reference

- The payload is only encoded, not encrypted, unless it is a JWE.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- Clock skew between issuer and verifier needs a small leeway.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Alg none must be rejected, or anyone can forge a token.
- Base64url drops padding, so standard base64 decoders may fail.

## Example run

```
[WARN] tuvad token=1 the payload is only encoded, not encrypted, unless it is a J
[OK] tuvad token=2 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] tuvad token=3 clock skew between issuer and verifier needs a small leeway
[FIXABLE] tuvad token=4 HS256 and RS256 confusion lets a public key be used as an HM
[OK] tuvad token=5 alg none must be rejected, or anyone can forge a token
```

## How it is tested

- Tests run every check against small inputs and compare the result with a golden file.
- Regressions get a new golden file.

## Principles

- Results on stdout, errors on stderr.
- Unclear input is flagged rather than interpreted.
- Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

- tuvad only handles claim score for JSON Web Tokens.
- Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
