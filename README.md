# becib

becib is a small project.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
python -m becib sample.jwt
```

From code:

becib validates JSON Web Tokens for aud fix and reports problems in a stable, sortable format.

Aud fix checks for JSON Web Tokens (python, single file, no dependencies)

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: clock skew between issuer and verifier needs a small leeway; and separately, base64url drops padding, so standard base64 decoders may fail.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Alg none must be rejected, or anyone can forge a token.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- The payload is only encoded, not encrypted, unless it is a JWE.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tokens |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

Clock skew between issuer and verifier needs a small leeway. Base64url drops padding, so standard base64 decoders may fail. Alg none must be rejected, or anyone can forge a token. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Exp, nbf and iat are seconds since the epoch, not milliseconds. The payload is only encoded, not encrypted, unless it is a JWE.

## Example run

```
[WARN] becib token=1 clock skew between issuer and verifier needs a small leeway
[FIXABLE] becib token=2 base64url drops padding, so standard base64 decoders may fai
[WARN] becib token=3 alg none must be rejected, or anyone can forge a token
[OK] becib token=4 HS256 and RS256 confusion lets a public key be used as an HM
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

becib only handles aud fix for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
