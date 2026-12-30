# siwir examples

Worked examples for siwir: each one shows a small input with a multiline fix problem and the exact report it produces.

## Example 1

```
$ siwir sample1.txt
siwir: variable 1: warn (multiline fix)
```

Exit status: 1.

## Example 2

```
$ siwir sample2.txt
siwir: variable 2: fix (multiline fix)
```

Exit status: 1.

## Example 3

```
$ siwir sample3.txt
siwir: variable 3: ok (multiline fix)
```

Exit status: 0.

