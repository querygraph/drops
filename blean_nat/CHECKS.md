# blean_nat checks by function

Blood 0.0.26 proves **48 of 48 safety checks** in advance. 0 remain at runtime. The profile covers all 12 declared library functions. The counts exclude tests and dependencies.

These are bounds and arithmetic checks. They give no general proof that a result is mathematically correct. A dash means Blood found no such check in that function. Each contract below runs on entry or successful return. Preconditions can also supply facts to the compiler.

| Function | Visibility | Proved / total | Checked while running | Contracts |
|---|---|---:|---|---|
| [`cost`](nat.blood#L28) | public | — | — | ensures |
| [`eval`](nat.blood#L43) | public | — | — | ensures |
| [`valid_result`](nat.blood#L57) | private | — | — | — |
| [`gcd`](nat.blood#L68) | private | — | — | — |
| [`small`](nat.blood#L79) | private | — | — | — |
| [`power`](nat.blood#L85) | private | 3 / 3 | — | — |
| [`bytes_of`](nat.blood#L96) | private | 5 / 5 | — | ensures |
| [`refuses`](nat.blood#L103) | private | 5 / 5 | — | — |
| [`effort`](nat.blood#L112) | private | 24 / 24 | — | requires |
| [`compute`](nat.blood#L130) | private | 1 / 1 | — | — |
| [`exceeds`](nat.blood#L163) | private | 4 / 4 | — | requires |
| [`small_operation`](nat.blood#L175) | private | 6 / 6 | — | requires, ensures |

Each position is a line and column in the linked file. Run `blood profile --prove . --json` to see every site, including those proved in advance.

## Runtime contracts

### `cost`

```blood
ensures { amount => amount > 0 }
```

### `eval`

```blood
ensures { r => valid_result(op, a, b, r) }
```

### `bytes_of`

```blood
ensures { size => size >= 8 && size % 8 == 0 }
```

### `effort`

```blood
requires bits <= MAX_BITS && other <= MAX_BITS && e <= MAX_BITS
```

### `exceeds`

```blood
requires op is .Pow | .ShiftLeft
```

### `small_operation`

```blood
requires p < 2147483648 && q < 2147483648
ensures { r => match r { .None => true, .Some(n) => n < 4611686018427387904 } }
```
