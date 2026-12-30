# sudib

A package expression still asks for a compiler and three libraries that its build stopped using long ago.

Published 23 Dec 2026, 05:06 IST

sudib parses Nix expressions and lists function arguments of a derivation that the body never refers to.

*Smaller argument sets, honest dependencies.*

## Why

callPackage fills whatever the function names, so an extra argument costs nothing visible. It does mislead reviewers about what the package needs and keeps overrides accepting knobs that do nothing.

Since it only reads text, it also runs on a machine with no Nix store.

## Install

```
go install ./cmd/sudib
```

After a version bump switches build systems, the old inputs tend to stay in the header because removing them feels risky without proof.

## Usage

```
sudib default.nix
sudib --let-bindings pkgs/
```

```
unused, err := sudib.UnusedArgs("default.nix")
if err != nil {
    log.Fatal(err)
}
for _, a := range unused {
    fmt.Printf("%d:%d %s\n", a.Line, a.Column, a.Name)
}
```

The command returns 0 when every argument is consulted, 1 when some are idle, and 2 on a parse error.

Pointing it at a package directory produces a cleanup list ordered by file.

## Options

FlagMeaning

--let-bindingsAlso report unused let names

--keep NAMEExempt an argument needed for overrides

--underscore-okSkip names beginning with _

--exclude GLOBLeave generated files alone

--githubInline annotations

## Edge cases it handles

- inherit name; counts as a use.

- Interpolation inside strings and indented strings is searched.

- A default value referring to another argument marks that one used.

- With an @args pattern that is passed onward, findings are downgraded to possible.

- with pkgs; blocks do not make an explicit argument count unless its name occurs.

## FAQ

What does the ellipsis change? It permits extra attributes but has no effect on whether named ones are used.

Why keep an unused argument? A downstream override may set it, and --keep documents that.

Is nix required? No evaluation happens.

Are flake inputs covered? The outputs function arguments are checked like any other.

Will removing an argument break callers? An override that passes it would then fail to evaluate, so search for overrides before deleting anything from a public package.

## Limitations

Names obtained through builtins.getAttr with computed strings cannot be traced. Whether a referenced input is truly needed at build time is beyond static reading.

## Example report

```
default.nix:3:5    cmake        unused
default.nix:4:5    openssl      unused
tools/x.nix:2:3    python3      possible (@args)
2 unused, 1 possible
```

## Testing

Expressions exercising each scoping construct are stored with expected names and run by go test.

Every false positive becomes a small expression in the accepted set before the analysis is adjusted.

## Changelog

- v0.6.0: @ pattern handling.

- v0.5.0: let binding report.

- v0.4.0: indented string support.
