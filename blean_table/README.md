# blean_table

Give a 64-bit key a 32-bit value, or give each distinct sequence of 32-bit words a stable number. Both fit compilers and checkers that repeatedly look up terms.

`Table.new()` starts empty. `put` inserts or replaces one key. `get` returns `NONE` (4,294,967,295) for a missing key. A stored value can be any smaller `u32`, including zero. `pair(a, b)` puts `a` in the high half of a key. `len` counts live keys, `room` counts buckets and `clear` forgets every key. The table grows above half occupancy. Clearing releases the bucket array when it has grown above 65,536 slots.

`Lists.new()` starts with an empty list numbered zero. `number` copies a new list or returns its previous number after comparing every element. All `u32` values are legal elements. `at` borrows a list by its number, and `len` includes the empty list. Keep numbers with their own collection. A number is valid for `at` when it is less than `len()`. Call `number` while `len() < 4,294,967,295`.

The public constructors, private fields, bounded probes and runtime contracts are specific to this extraction. It uses 64-bit bucket positions and one exclusive end per list. These changes leave BLean's checker untouched.

## A client

After adding `blean_table` to a new Blood package named `visitor`, use this as `main.blood` and run `blood run`. The assertions are the expected output.

```blood
namespace visitor

pub fn main() {
    let symbols = blean_table.Lists.new()
    let key = blean_table.pair(4, 7)
    let names = blean_table.Table.new()
    let id = symbols.number([10, 20, 30])
    names.put(key, id)
    assert names.get(key) == symbols.number([10, 20, 30])
    assert symbols.at(id)[2] == 30
    names.clear()
    assert names.get(key) == blean_table.NONE
}
```

## Check this package

Use Blood 0.0.26. The package requests no host capabilities. Run these commands from the package directory.

```sh
blood check .
blood test . --engine native
blood test . --engine vm
blood profile --prove . --json
```

Four tests cover a cluster wrapping at the last bucket, replacement and reset after growth, 96 different lists with an identical hash, a dense model of 3,000 changes, prefixes and independent collections. [Checks by function](CHECKS.md) separates compiler safety checks from runtime contracts and tests.

## Source and licence

Adapted from BLean `89afd73571b4ddec41bab787e4f269b0eafa0ad9`, kernel/term.blood, kernel/lists.blood, kernel/value.blood and constants from kernel/store.blood. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
