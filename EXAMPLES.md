# nivih examples

Worked examples for nivih: each one shows a small input with a ordinal date problem and the exact report it produces.

## Example 1

```
$ nivih sample1.txt
nivih: timestamp 1: warn (ordinal date)
```

Exit status: 1.

## Example 2

```
$ nivih sample2.txt
nivih: timestamp 2: fix (ordinal date)
```

Exit status: 1.

## Example 3

```
$ nivih sample3.txt
nivih: timestamp 3: ok (ordinal date)
```

Exit status: 0.

