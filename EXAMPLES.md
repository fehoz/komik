# sihet examples

Worked examples for sihet: each one shows a small input with a crc32 trace problem and the exact report it produces.

## Example 1

```
$ sihet sample1.txt
sihet: digest 1: ok (crc32 trace)
```

Exit status: 0.

## Example 2

```
$ sihet sample2.txt
sihet: digest 2: ok (crc32 trace)
```

Exit status: 0.

## Example 3

```
$ sihet sample3.txt
sihet: digest 3: warn (crc32 trace)
```

Exit status: 1.

