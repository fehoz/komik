# cinod examples

Worked examples for cinod: each one shows a small input with a issuer audit problem and the exact report it produces.

## Example 1

```
$ cinod sample1.txt
cinod: certificate 1: fix (issuer audit)
```

Exit status: 1.

## Example 2

```
$ cinod sample2.txt
cinod: certificate 2: warn (issuer audit)
```

Exit status: 1.

## Example 3

```
$ cinod sample3.txt
cinod: certificate 3: ok (issuer audit)
```

Exit status: 0.

