# xuneg examples

Worked examples for xuneg: each one shows a small input with a nbf watch problem and the exact report it produces.

## Example 1

```
$ xuneg sample1.txt
xuneg: token 1: fix (nbf watch)
```

Exit status: 1.

## Example 2

```
$ xuneg sample2.txt
xuneg: token 2: ok (nbf watch)
```

Exit status: 0.

## Example 3

```
$ xuneg sample3.txt
xuneg: token 3: warn (nbf watch)
```

Exit status: 1.

