# wulud examples

Worked examples for wulud: each one shows a small input with a pem score problem and the exact report it produces.

## Example 1

```
$ wulud sample1.txt
wulud: certificate 1: ok (pem score)
```

Exit status: 0.

## Example 2

```
$ wulud sample2.txt
wulud: certificate 2: warn (pem score)
```

Exit status: 1.

## Example 3

```
$ wulud sample3.txt
wulud: certificate 3: fix (pem score)
```

Exit status: 1.

