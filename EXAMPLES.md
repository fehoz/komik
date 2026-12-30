# vimil examples

Worked examples for vimil: each one shows a small input with a pem lint problem and the exact report it produces.

## Example 1

```
$ vimil sample1.txt
vimil: certificate 1: fix (pem lint)
```

Exit status: 1.

## Example 2

```
$ vimil sample2.txt
vimil: certificate 2: ok (pem lint)
```

Exit status: 0.

## Example 3

```
$ vimil sample3.txt
vimil: certificate 3: ok (pem lint)
```

Exit status: 0.

