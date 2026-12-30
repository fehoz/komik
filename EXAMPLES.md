# johef examples

Worked examples for johef: each one shows a small input with a aria guard problem and the exact report it produces.

## Example 1

```
$ johef sample1.txt
johef: page 1: ok (aria guard)
```

Exit status: 0.

## Example 2

```
$ johef sample2.txt
johef: page 2: fix (aria guard)
```

Exit status: 1.

## Example 3

```
$ johef sample3.txt
johef: page 3: fix (aria guard)
```

Exit status: 1.

