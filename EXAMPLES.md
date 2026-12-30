# budez examples

Worked examples for budez: each one shows a small input with a round lint problem and the exact report it produces.

## Example 1

```
$ budez sample1.txt
budez: quantity 1: ok (round lint)
```

Exit status: 0.

## Example 2

```
$ budez sample2.txt
budez: quantity 2: fix (round lint)
```

Exit status: 1.

## Example 3

```
$ budez sample3.txt
budez: quantity 3: fix (round lint)
```

Exit status: 1.

