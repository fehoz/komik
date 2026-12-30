# caxim examples

Worked examples for caxim: each one shows a small input with a salt count problem and the exact report it produces.

## Example 1

```
$ caxim sample1.txt
caxim: digest 1: ok (salt count)
```

Exit status: 0.

## Example 2

```
$ caxim sample2.txt
caxim: digest 2: fix (salt count)
```

Exit status: 1.

## Example 3

```
$ caxim sample3.txt
caxim: digest 3: fix (salt count)
```

Exit status: 1.

