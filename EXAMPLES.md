# terom examples

Worked examples for terom: each one shows a small input with a tls fix problem and the exact report it produces.

## Example 1

```
$ terom sample1.txt
terom: request 1: ok (tls fix)
```

Exit status: 0.

## Example 2

```
$ terom sample2.txt
terom: request 2: fix (tls fix)
```

Exit status: 1.

## Example 3

```
$ terom sample3.txt
terom: request 3: warn (tls fix)
```

Exit status: 1.

