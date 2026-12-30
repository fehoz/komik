# gawej examples

Worked examples for gawej: each one shows a small input with a rgb lint problem and the exact report it produces.

## Example 1

```
$ gawej sample1.txt
gawej: color 1: ok (rgb lint)
```

Exit status: 0.

## Example 2

```
$ gawej sample2.txt
gawej: color 2: warn (rgb lint)
```

Exit status: 1.

## Example 3

```
$ gawej sample3.txt
gawej: color 3: fix (rgb lint)
```

Exit status: 1.

