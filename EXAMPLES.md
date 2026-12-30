# hufuc examples

Worked examples for hufuc: each one shows a small input with a block audit problem and the exact report it produces.

## Example 1

```
$ hufuc sample1.txt
hufuc: document 1: ok (block audit)
```

Exit status: 0.

## Example 2

```
$ hufuc sample2.txt
hufuc: document 2: warn (block audit)
```

Exit status: 1.

## Example 3

```
$ hufuc sample3.txt
hufuc: document 3: fix (block audit)
```

Exit status: 1.

