# rilas examples

Worked examples for rilas: each one shows a small input with a crc summary problem and the exact report it produces.

## Example 1

```
$ rilas sample1.txt
rilas: digest 1: ok (crc summary)
```

Exit status: 0.

## Example 2

```
$ rilas sample2.txt
rilas: digest 2: fix (crc summary)
```

Exit status: 1.

## Example 3

```
$ rilas sample3.txt
rilas: digest 3: ok (crc summary)
```

Exit status: 0.

