# woxoz examples

Worked examples for woxoz: each one shows a small input with a pbkdf guard problem and the exact report it produces.

## Example 1

```
$ woxoz sample1.txt
woxoz: digest 1: ok (pbkdf guard)
```

Exit status: 0.

## Example 2

```
$ woxoz sample2.txt
woxoz: digest 2: ok (pbkdf guard)
```

Exit status: 0.

## Example 3

```
$ woxoz sample3.txt
woxoz: digest 3: fix (pbkdf guard)
```

Exit status: 1.

