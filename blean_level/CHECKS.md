# blean_level checks by function

Blood 0.0.25 proves **45 of 45 safety checks** in advance. 0 remain at runtime. The profile covers all 17 declared library functions. The counts exclude tests and dependencies.

These are bounds and arithmetic checks. They give no general proof that a result is mathematically correct. A dash means Blood found no such check in that function. Each contract below runs on entry or successful return. Preconditions can also supply facts to the compiler.

| Function | Visibility | Proved / total | Checked while running | Contracts |
|---|---|---:|---|---|
| [`limit`](level.blood#L9) | private | — | — | — |
| [`Levels.new`](level.blood#L41) | public | — | — | ensures |
| [`Levels.valid`](level.blood#L46) | public | 1 / 1 | — | — |
| [`Levels.validate`](level.blood#L50) | private | — | — | ensures |
| [`guarded`](level.blood#L60) | private | — | — | — |
| [`covers`](level.blood#L64) | private | 1 / 1 | — | — |
| [`compact`](level.blood#L73) | private | 4 / 4 | — | ensures |
| [`add_atom`](level.blood#L86) | private | 4 / 4 | — | — |
| [`atom_order`](level.blood#L95) | private | — | — | — |
| [`Levels.intern`](level.blood#L102) | private | 2 / 2 | — | ensures |
| [`Levels.parameter`](level.blood#L120) | public | 7 / 7 | — | ensures |
| [`Levels.atoms`](level.blood#L134) | private | 2 / 2 | — | ensures |
| [`Levels.succ`](level.blood#L145) | public | 9 / 9 | — | ensures |
| [`Levels.max`](level.blood#L169) | public | 3 / 3 | — | ensures |
| [`Levels.imax`](level.blood#L190) | public | 7 / 7 | — | ensures |
| [`Levels.leq`](level.blood#L222) | public | — | — | ensures |
| [`Levels.positive`](level.blood#L229) | public | 5 / 5 | — | ensures |

Each position is a line and column in the linked file. Run `blood profile --prove . --json` to see every site, including those proved in advance.

## Runtime contracts

### `Levels.new`

```blood
ensures { l => l.valid(0) && !l.valid(SYMBOLIC) }
```

### `Levels.validate`

```blood
ensures { result => l.valid(id) }
```

### `compact`

```blood
ensures { count => count <= parts.len() }
```

### `Levels.intern`

```blood
ensures { id => id < OTHER && l.valid(id) }
```

### `Levels.parameter`

```blood
ensures { id => id >= SYMBOLIC && id < OTHER && l.valid(id) }
```

### `Levels.atoms`

```blood
ensures { atoms => atoms.len() <= 4096 && ((id == 0) == (atoms.len() == 0)) }
```

### `Levels.succ`

```blood
ensures { next => next > 0 && l.valid(next) && (id >= SYMBOLIC || next - 1 == id) }
```

### `Levels.max`

```blood
ensures { id => l.valid(id) && (a != 0 || id == b) && (b != 0 || id == a) &&
                    (a != b || id == a) &&
                    (a >= SYMBOLIC || b >= SYMBOLIC || id == (if a < b { b } else { a })) }
```

### `Levels.imax`

```blood
ensures { id => l.valid(id) && ((id == 0) == (b == 0)) &&
                    (a != 0 || id == b) && (a != b || id == b) }
```

### `Levels.leq`

```blood
ensures { ok => (a != b || ok) && (a >= SYMBOLIC || b >= SYMBOLIC || ok == (a <= b)) }
```

### `Levels.positive`

```blood
ensures { pos => id >= SYMBOLIC || pos == (id > 0) }
```
