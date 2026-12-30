# xulup examples

Worked examples for xulup: each one shows a small input with a quiet diff problem and the exact report it produces.

## Example 1

```
$ xulup sample1.txt
xulup: expression 1: ok (quiet diff)
```

Exit status: 0.

## Example 2

```
$ xulup sample2.txt
xulup: expression 2: fix (quiet diff)
```

Exit status: 1.

## Example 3

```
$ xulup sample3.txt
xulup: expression 3: fix (quiet diff)
```

Exit status: 1.

