# bimid

Use bimid when you want sub score on JSON Web Tokens to fail loudly in CI instead of quietly in production.

Sub score checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/bimid/releases) and [wiki](https://github.com/tahuq/bimid/wiki)

## The problem

The payload is only encoded, not encrypted, unless it is a JWE. That alone justifies a check. Add the fact that HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Setup

```sh
pip install git+https://github.com/tahuq/bimid
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m bimid sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N tokens |
| `--from-stdin` | take input on standard input |

## Checks

- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- Clock skew between issuer and verifier needs a small leeway.
- Alg none must be rejected, or anyone can forge a token.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.


## Not supported

No automatic repair of broken tokens; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

The payload is only encoded, not encrypted, unless it is a JWE. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Exp, nbf and iat are seconds since the epoch, not milliseconds. Clock skew between issuer and verifier needs a small leeway. Alg none must be rejected, or anyone can forge a token. Base64url drops padding, so standard base64 decoders may fail.

## Example run

```
[OK] bimid token=1 the payload is only encoded, not encrypted, unless it is a J
[OK] bimid token=2 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] bimid token=3 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] bimid token=4 clock skew between issuer and verifier needs a small leeway
[FIXABLE] bimid token=5 alg none must be rejected, or anyone can forge a token
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

bimid only handles sub score for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
