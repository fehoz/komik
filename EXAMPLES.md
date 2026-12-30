# cusom examples

Worked examples for cusom: each one shows a small input with a dnssec guard problem and the exact report it produces.

## Example 1

```
$ cusom sample1.txt
cusom: record 1: fix (dnssec guard)
```

Exit status: 1.

## Example 2

```
$ cusom sample2.txt
cusom: record 2: ok (dnssec guard)
```

Exit status: 0.

## Example 3

```
$ cusom sample3.txt
cusom: record 3: warn (dnssec guard)
```

Exit status: 1.

