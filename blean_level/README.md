# blean_level

Compare Lean universe levels under every assignment of their parameters. A `Levels` value assigns the same number to equal forms. A numeral below `SYMBOLIC` (2³⁰) is its own number. Symbolic numbers start at `SYMBOLIC` and belong to the set that returned them.

- `parameter(i)` introduces one of 128 independent parameters, numbered 0 through 127.
- `succ(a)` and `max(a, b)` act pointwise.
- `imax(a, b)` is zero wherever `b` is zero. Everywhere else it equals `max(a, b)`. This is the rule for the universe of a dependent function space.
- `leq(a, b)` and `positive(a)` ask whether a relation holds for **all** assignments.
- `valid(id)` tests the number in this set. Two sets may give the same number to different forms. Never transfer a symbolic number between sets.

Unknown symbolic numbers give `Problem.Unknown`, even on an identity such as `imax(a, 0)`. `Problem.Limit` identifies a refusal. An offset must be below 2³⁰. A form has at most 4,096 guarded atoms. Expanding a guarded product can use at most 65,536 pairs. One set can contain at most 2²⁸ symbolic forms. Keep the set and its numbers together after a refusal.

This package follows the canonical equality used in Lean 4.38.0-rc1. Lean 4.37.0 can decline the same equation. For example, `imax(max(1, u), u)` equals `u`. If `u` is zero, `imax` gives zero. If `u` is positive, `max(1, u)` already equals `u`. Use the matching Lean checker to reproduce a decision from an older release.

Forms and cache internals are private in this extraction. It checks numbers at the public boundary and uses `blean_table` for operation keys. This is the only dependency beyond Blood's own libraries.

## A client

After adding `blean_level` to a new Blood package named `visitor`, use this as `main.blood` and run `blood run`. The assertions are the expected output.

```blood
namespace visitor

pub fn main() fails { blean_level.Problem } {
    let levels = blean_level.Levels.new()
    let u = levels.parameter(0)?
    let v = levels.parameter(64)?
    assert levels.imax(u, 0)? == 0
    let at_least_one = levels.max(1, u)?
    assert levels.imax(at_least_one, u)? == u
    assert levels.imax(u, v)? != levels.max(u, v)?
    let w = levels.succ(v)?
    assert levels.imax(u, w)? == levels.max(u, w)?
    assert levels.leq(v, w)? && levels.positive(w)?
}
```

## Check this package

Use Blood 0.0.25. The package requests no host capabilities. Run these commands from the package directory.

```sh
blood check .
blood test . --engine native
blood test . --engine vm
blood profile --prove . --json
```

Eight tests include the difference from Lean 4.37.0, 3,168 constructions evaluated at 27 assignments, all 128 parameter indices, invalid identifiers on shortcut paths, reuse after a refusal and a guarded product too large to expand. [Checks by function](CHECKS.md) separates compiler safety checks from runtime contracts and tests.

## Source and licence

Adapted from BLean `d17641379a4130a2eacc427258a5f420762aa2ef`, kernel/level.blood. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
