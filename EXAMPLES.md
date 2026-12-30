# dides examples

Worked examples for dides: each one shows a small input with a alias guard problem and the exact report it produces.

## Example 1

```
$ dides sample1.txt
dides: document 1: fix (alias guard)
```

Exit status: 1.

## Example 2

```
$ dides sample2.txt
dides: document 2: warn (alias guard)
```

Exit status: 1.

## Example 3

```
$ dides sample3.txt
dides: document 3: ok (alias guard)
```

Exit status: 0.

