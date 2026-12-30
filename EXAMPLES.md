# panek examples

Worked examples for panek: each one shows a small input with a fnv1a lint problem and the exact report it produces.

## Example 1

```
$ panek sample1.txt
panek: digest 1: ok (fnv1a lint)
```

Exit status: 0.

## Example 2

```
$ panek sample2.txt
panek: digest 2: warn (fnv1a lint)
```

Exit status: 1.

## Example 3

```
$ panek sample3.txt
panek: digest 3: fix (fnv1a lint)
```

Exit status: 1.

