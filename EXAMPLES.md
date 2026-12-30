# cojow examples

Worked examples for cojow: each one shows a small input with a alpn guard problem and the exact report it produces.

## Example 1

```
$ cojow sample1.txt
cojow: certificate 1: warn (alpn guard)
```

Exit status: 1.

## Example 2

```
$ cojow sample2.txt
cojow: certificate 2: warn (alpn guard)
```

Exit status: 1.

## Example 3

```
$ cojow sample3.txt
cojow: certificate 3: fix (alpn guard)
```

Exit status: 1.

