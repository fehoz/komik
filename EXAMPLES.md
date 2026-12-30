# sucov examples

Worked examples for sucov: each one shows a small input with a tzdb count problem and the exact report it produces.

## Example 1

```
$ sucov sample1.txt
sucov: timestamp 1: fix (tzdb count)
```

Exit status: 1.

## Example 2

```
$ sucov sample2.txt
sucov: timestamp 2: fix (tzdb count)
```

Exit status: 1.

## Example 3

```
$ sucov sample3.txt
sucov: timestamp 3: warn (tzdb count)
```

Exit status: 1.

