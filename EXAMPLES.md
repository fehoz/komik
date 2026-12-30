# kujic examples

Worked examples for kujic: each one shows a small input with a type lint problem and the exact report it produces.

## Example 1

```
$ kujic sample1.txt
kujic: row 1: warn (type lint)
```

Exit status: 1.

## Example 2

```
$ kujic sample2.txt
kujic: row 2: ok (type lint)
```

Exit status: 0.

## Example 3

```
$ kujic sample3.txt
kujic: row 3: fix (type lint)
```

Exit status: 1.

