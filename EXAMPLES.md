# dovem examples

Worked examples for dovem: each one shows a small input with a precision score problem and the exact report it produces.

## Example 1

```
$ dovem sample1.txt
dovem: point 1: ok (precision score)
```

Exit status: 0.

## Example 2

```
$ dovem sample2.txt
dovem: point 2: warn (precision score)
```

Exit status: 1.

## Example 3

```
$ dovem sample3.txt
dovem: point 3: fix (precision score)
```

Exit status: 1.

