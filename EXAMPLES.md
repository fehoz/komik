# xiwil examples

Worked examples for xiwil: each one shows a small input with a backoff lint problem and the exact report it produces.

## Example 1

```
$ xiwil sample1.txt
xiwil: expression 1: warn (backoff lint)
```

Exit status: 1.

## Example 2

```
$ xiwil sample2.txt
xiwil: expression 2: fix (backoff lint)
```

Exit status: 1.

## Example 3

```
$ xiwil sample3.txt
xiwil: expression 3: fix (backoff lint)
```

Exit status: 1.

