# mulex examples

Worked examples for mulex: each one shows a small input with a locale audit problem and the exact report it produces.

## Example 1

```
$ mulex sample1.txt
mulex: locale 1: ok (locale audit)
```

Exit status: 0.

## Example 2

```
$ mulex sample2.txt
mulex: locale 2: fix (locale audit)
```

Exit status: 1.

## Example 3

```
$ mulex sample3.txt
mulex: locale 3: ok (locale audit)
```

Exit status: 0.

