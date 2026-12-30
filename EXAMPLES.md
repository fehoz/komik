# wilef examples

Worked examples for wilef: each one shows a small input with a salt diff problem and the exact report it produces.

## Example 1

```
$ wilef sample1.txt
wilef: digest 1: ok (salt diff)
```

Exit status: 0.

## Example 2

```
$ wilef sample2.txt
wilef: digest 2: warn (salt diff)
```

Exit status: 1.

## Example 3

```
$ wilef sample3.txt
wilef: digest 3: fix (salt diff)
```

Exit status: 1.

