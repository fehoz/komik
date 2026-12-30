# qoxas examples

Worked examples for qoxas: each one shows a small input with a inline fix problem and the exact report it produces.

## Example 1

```
$ qoxas sample1.txt
qoxas: table 1: ok (inline fix)
```

Exit status: 0.

## Example 2

```
$ qoxas sample2.txt
qoxas: table 2: fix (inline fix)
```

Exit status: 1.

## Example 3

```
$ qoxas sample3.txt
qoxas: table 3: warn (inline fix)
```

Exit status: 1.

