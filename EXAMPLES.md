# hewij examples

Worked examples for hewij: each one shows a small input with a fallback chain problem and the exact report it produces.

## Example 1

```
$ hewij sample1.txt
hewij: locale 1: warn (fallback chain)
```

Exit status: 1.

## Example 2

```
$ hewij sample2.txt
hewij: locale 2: fix (fallback chain)
```

Exit status: 1.

## Example 3

```
$ hewij sample3.txt
hewij: locale 3: ok (fallback chain)
```

Exit status: 0.

