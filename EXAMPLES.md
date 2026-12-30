# vujij examples

Worked examples for vujij: each one shows a small input with a expose diff problem and the exact report it produces.

## Example 1

```
$ vujij sample1.txt
vujij: instruction 1: warn (expose diff)
```

Exit status: 1.

## Example 2

```
$ vujij sample2.txt
vujij: instruction 2: ok (expose diff)
```

Exit status: 0.

## Example 3

```
$ vujij sample3.txt
vujij: instruction 3: fix (expose diff)
```

Exit status: 1.

