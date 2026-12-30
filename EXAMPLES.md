# foquv examples

Worked examples for foquv: each one shows a small input with a pid count problem and the exact report it produces.

## Example 1

```
$ foquv sample1.txt
foquv: line 1: warn (pid count)
```

Exit status: 1.

## Example 2

```
$ foquv sample2.txt
foquv: line 2: fix (pid count)
```

Exit status: 1.

## Example 3

```
$ foquv sample3.txt
foquv: line 3: ok (pid count)
```

Exit status: 0.

