# bulum examples

Worked examples for bulum: each one shows a small input with a tar lint problem and the exact report it produces.

## Example 1

```
$ bulum sample1.txt
bulum: entry 1: fix (tar lint)
```

Exit status: 1.

## Example 2

```
$ bulum sample2.txt
bulum: entry 2: ok (tar lint)
```

Exit status: 0.

## Example 3

```
$ bulum sample3.txt
bulum: entry 3: warn (tar lint)
```

Exit status: 1.

