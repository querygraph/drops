# blean_table checks by function

Blood 0.0.25 proves **43 of 49 safety checks** in advance. 6 remain at runtime. The profile covers all 21 declared library functions. The counts exclude tests and dependencies.

These are bounds and arithmetic checks. They give no general proof that a result is mathematically correct. A dash means Blood found no such check in that function. Each contract below runs on entry or successful return. Preconditions can also supply facts to the compiler.

| Function | Visibility | Proved / total | Checked while running | Contracts |
|---|---|---:|---|---|
| [`pair`](table.blood#L13) | public | 2 / 2 | — | ensures |
| [`Table.new`](table.blood#L29) | public | — | — | ensures |
| [`Table.len`](table.blood#L34) | public | — | — | — |
| [`Table.room`](table.blood#L37) | public | 1 / 1 | — | ensures |
| [`Table.clear`](table.blood#L42) | public | 3 / 4 | index `46:30` | ensures |
| [`hash_key`](table.blood#L51) | private | 2 / 2 | — | — |
| [`probe`](table.blood#L62) | private | 7 / 7 | — | requires, ensures |
| [`Table.get`](table.blood#L82) | public | 1 / 1 | — | — |
| [`Table.put`](table.blood#L88) | public | 3 / 4 | write `94:5` | requires, ensures |
| [`grow_table`](table.blood#L101) | private | 4 / 5 | write `109:9` | — |
| [`Lists.new`](table.blood#L124) | public | — | — | ensures |
| [`Lists.len`](table.blood#L129) | public | — | — | ensures |
| [`Lists.at`](table.blood#L134) | public | 3 / 4 | slice `139:5` | requires |
| [`Lists.number`](table.blood#L143) | public | 3 / 4 | write `152:5` | requires, ensures |
| [`equal_lists`](table.blood#L159) | private | 3 / 3 | — | — |
| [`Lists.locate`](table.blood#L167) | private | 7 / 7 | — | requires, ensures |
| [`more_lists`](table.blood#L186) | private | 2 / 3 | write `190:9` | — |
| [`hash_cells`](table.blood#L196) | private | 2 / 2 | — | — |
| [`start_hash`](table.blood#L207) | private | — | — | — |
| [`fold_cell`](table.blood#L210) | private | — | — | — |
| [`end_hash`](table.blood#L213) | private | — | — | — |

Each position is a line and column in the linked file. Run `blood profile --prove . --json` to see every site, including those proved in advance.

## Runtime contracts

### `pair`

```blood
ensures { key => (key >> 32) == a.to_u64() && (key & 0xffff_ffff) == b.to_u64() }
```

### `Table.new`

```blood
ensures { t => t.len() == 0 && t.room() == 1024 }
```

### `Table.room`

```blood
ensures { n => n >= 1024 && (n & (n - 1)) == 0 }
```

### `Table.clear`

```blood
ensures { result => t.len() == 0 }
```

### `probe`

```blood
requires cells.len() > 0
ensures { s => s.index < cells.len() && cells[s.index].val == s.code &&
                   (s.code == 0 || cells[s.index].key == key) }
```

### `Table.put`

```blood
requires value < NONE
ensures { result => t.len() > 0 && t.len() <= t.room() / 2 && t.get(key) == value }
```

### `Lists.new`

```blood
ensures { l => l.len() == 1 && l.at(0).len() == 0 }
```

### `Lists.len`

```blood
ensures { n => n > 0 }
```

### `Lists.at`

```blood
requires id.to_u64() < l.ends.len()
```

### `Lists.number`

```blood
requires l.len() < NONE.to_u64()
ensures { id => id.to_u64() < l.len() && equal_lists(l.at(id), items) }
```

### `Lists.locate`

```blood
requires l.slots.len() > 0
ensures { s => s.index < l.slots.len() && l.slots[s.index] == s.code &&
                   (s.code == 0 || equal_lists(l.at(s.code), items)) }
```
