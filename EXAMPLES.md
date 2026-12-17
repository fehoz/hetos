# hetos examples

Worked examples for hetos: each one shows a small input with a nonce count problem and the exact report it produces.

## Example 1

```
$ hetos sample1.txt
hetos: digest 1: fix (nonce count)
```

Exit status: 1.

## Example 2

```
$ hetos sample2.txt
hetos: digest 2: warn (nonce count)
```

Exit status: 1.

## Example 3

```
$ hetos sample3.txt
hetos: digest 3: fix (nonce count)
```

Exit status: 1.

