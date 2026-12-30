# mukel examples

Worked examples for mukel: each one shows a small input with a xxhash summary problem and the exact report it produces.

## Example 1

```
$ mukel sample1.txt
mukel: digest 1: ok (xxhash summary)
```

Exit status: 0.

## Example 2

```
$ mukel sample2.txt
mukel: digest 2: ok (xxhash summary)
```

Exit status: 0.

## Example 3

```
$ mukel sample3.txt
mukel: digest 3: fix (xxhash summary)
```

Exit status: 1.

