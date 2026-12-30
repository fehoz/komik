# pixaz examples

Worked examples for pixaz: each one shows a small input with a fnv1a report problem and the exact report it produces.

## Example 1

```
$ pixaz sample1.txt
pixaz: digest 1: warn (fnv1a report)
```

Exit status: 1.

## Example 2

```
$ pixaz sample2.txt
pixaz: digest 2: fix (fnv1a report)
```

Exit status: 1.

## Example 3

```
$ pixaz sample3.txt
pixaz: digest 3: ok (fnv1a report)
```

Exit status: 0.

