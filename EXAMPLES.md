# gigur examples

Worked examples for gigur: each one shows a small input with a sni audit problem and the exact report it produces.

## Example 1

```
$ gigur sample1.txt
gigur: certificate 1: warn (sni audit)
```

Exit status: 1.

## Example 2

```
$ gigur sample2.txt
gigur: certificate 2: fix (sni audit)
```

Exit status: 1.

## Example 3

```
$ gigur sample3.txt
gigur: certificate 3: ok (sni audit)
```

Exit status: 0.

