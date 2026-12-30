# xazag examples

Worked examples for xazag: each one shows a small input with a zip64 count problem and the exact report it produces.

## Example 1

```
$ xazag sample1.txt
xazag: entry 1: ok (zip64 count)
```

Exit status: 0.

## Example 2

```
$ xazag sample2.txt
xazag: entry 2: ok (zip64 count)
```

Exit status: 0.

## Example 3

```
$ xazag sample3.txt
xazag: entry 3: fix (zip64 count)
```

Exit status: 1.

