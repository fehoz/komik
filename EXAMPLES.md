# qozus examples

Worked examples for qozus: each one shows a small input with a crc report problem and the exact report it produces.

## Example 1

```
$ qozus sample1.txt
qozus: digest 1: warn (crc report)
```

Exit status: 1.

## Example 2

```
$ qozus sample2.txt
qozus: digest 2: ok (crc report)
```

Exit status: 0.

## Example 3

```
$ qozus sample3.txt
qozus: digest 3: fix (crc report)
```

Exit status: 1.

