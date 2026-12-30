# torax examples

Worked examples for torax: each one shows a small input with a tzdb diff problem and the exact report it produces.

## Example 1

```
$ torax sample1.txt
torax: timestamp 1: fix (tzdb diff)
```

Exit status: 1.

## Example 2

```
$ torax sample2.txt
torax: timestamp 2: ok (tzdb diff)
```

Exit status: 0.

## Example 3

```
$ torax sample3.txt
torax: timestamp 3: warn (tzdb diff)
```

Exit status: 1.

