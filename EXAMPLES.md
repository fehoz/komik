# bozuz examples

Worked examples for bozuz: each one shows a small input with a utf8 count problem and the exact report it produces.

## Example 1

```
$ bozuz sample1.txt
bozuz: row 1: ok (utf8 count)
```

Exit status: 0.

## Example 2

```
$ bozuz sample2.txt
bozuz: row 2: warn (utf8 count)
```

Exit status: 1.

## Example 3

```
$ bozuz sample3.txt
bozuz: row 3: warn (utf8 count)
```

Exit status: 1.

