# cavul examples

Worked examples for cavul: each one shows a small input with a hostname verify problem and the exact report it produces.

## Example 1

```
$ cavul sample1.txt
cavul: certificate 1: ok (hostname verify)
```

Exit status: 0.

## Example 2

```
$ cavul sample2.txt
cavul: certificate 2: warn (hostname verify)
```

Exit status: 1.

## Example 3

```
$ cavul sample3.txt
cavul: certificate 3: fix (hostname verify)
```

Exit status: 1.

