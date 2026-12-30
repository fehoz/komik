# hetiv examples

Worked examples for hetiv: each one shows a small input with a hmac report problem and the exact report it produces.

## Example 1

```
$ hetiv sample1.txt
hetiv: digest 1: ok (hmac report)
```

Exit status: 0.

## Example 2

```
$ hetiv sample2.txt
hetiv: digest 2: fix (hmac report)
```

Exit status: 1.

## Example 3

```
$ hetiv sample3.txt
hetiv: digest 3: warn (hmac report)
```

Exit status: 1.

