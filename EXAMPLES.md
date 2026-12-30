# daduc examples

Worked examples for daduc: each one shows a small input with a dmarc map problem and the exact report it produces.

## Example 1

```
$ daduc sample1.txt
daduc: record 1: ok (dmarc map)
```

Exit status: 0.

## Example 2

```
$ daduc sample2.txt
daduc: record 2: fix (dmarc map)
```

Exit status: 1.

## Example 3

```
$ daduc sample3.txt
daduc: record 3: fix (dmarc map)
```

Exit status: 1.

