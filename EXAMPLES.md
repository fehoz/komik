# laqac examples

Worked examples for laqac: each one shows a small input with a json diff problem and the exact report it produces.

## Example 1

```
$ laqac sample1.txt
laqac: line 1: warn (json diff)
```

Exit status: 1.

## Example 2

```
$ laqac sample2.txt
laqac: line 2: fix (json diff)
```

Exit status: 1.

## Example 3

```
$ laqac sample3.txt
laqac: line 3: ok (json diff)
```

Exit status: 0.

