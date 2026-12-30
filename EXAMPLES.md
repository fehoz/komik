# hiluz examples

Worked examples for hiluz: each one shows a small input with a fallback sort problem and the exact report it produces.

## Example 1

```
$ hiluz sample1.txt
hiluz: locale 1: fix (fallback sort)
```

Exit status: 1.

## Example 2

```
$ hiluz sample2.txt
hiluz: locale 2: warn (fallback sort)
```

Exit status: 1.

## Example 3

```
$ hiluz sample3.txt
hiluz: locale 3: ok (fallback sort)
```

Exit status: 0.

