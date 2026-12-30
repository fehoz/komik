# hamoc examples

Worked examples for hamoc: each one shows a small input with a dnssec stats problem and the exact report it produces.

## Example 1

```
$ hamoc sample1.txt
hamoc: record 1: warn (dnssec stats)
```

Exit status: 1.

## Example 2

```
$ hamoc sample2.txt
hamoc: record 2: fix (dnssec stats)
```

Exit status: 1.

## Example 3

```
$ hamoc sample3.txt
hamoc: record 3: fix (dnssec stats)
```

Exit status: 1.

