# blean_nat

Evaluate a binary operation on two nonnegative `std.bigint.BigInt` values. `cost` estimates the work before computing. `eval` takes the operation, both inputs and a work budget. A budget belongs to one call. Subtract `cost` yourself if several operations share a limit.

`Eq` and `Le` return `Value.Truth`. `Add`, `Sub`, `Mul`, `Pow`, `Div`, `Mod`, `Gcd`, `And`, `Or`, `Xor`, `ShiftLeft` and `ShiftRight` return `Value.Natural`. Subtraction stops at zero. Division by zero gives zero, the remainder modulo zero is the dividend, and zero to the zeroth power is one.

| Failure | Meaning |
|---|---|
| `Problem.Negative` | Either input has a negative sign. |
| `Problem.Refused` | Lean's size estimate for a power or left shift declines the operation. It uses a 134,217,728 **byte** ceiling and a 32-bit count. A left shift of zero stays zero. |
| `Problem.LiteralSize` | An input or result exceeds BLean's 134,217,728 **bit** ceiling. |
| `Problem.Work(n)` | This call needs `n` units. A work estimate does not guarantee that the result fits. |

These are separate limits. The estimate is a count of work in BLean's model. It gives no bound on elapsed time or peak memory. This package has no term reader, reduction strategy or checker state. The extraction replaces internal operation numbers with an enum, checks signs and expresses the size estimates with bounded arithmetic.

## A client

After adding `blean_nat` to a new Blood package named `visitor`, use this as `main.blood` and run `blood run`. The assertions are the expected output.

```blood
namespace visitor

pub fn main() fails { blean_nat.Problem } {
    let seven = std.bigint.BigInt.from_u64(7)
    let zero = std.bigint.BigInt.zero()
    let budget = blean_nat.cost(.Mod, seven, zero)?
    let r = blean_nat.eval(.Mod, seven, zero, budget)?
    assert r == .Natural(seven.clone())
    assert blean_nat.eval(.Div, seven, zero, 1)? == .Natural(zero.clone())
    assert blean_nat.eval(.Le, zero, seven, 1)? == .Truth(true)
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

Five tests cover all fourteen operations over the 144 pairs from zero to eleven, both sides of the 31-bit fast path, multiword values, zero divisors, work budgets and the size boundaries. Large refused cases are checked before allocating their results. [Checks by function](CHECKS.md) separates compiler safety checks from runtime contracts and tests.

## Source and licence

Adapted from BLean `d17641379a4130a2eacc427258a5f420762aa2ef`, kernel/natural.blood. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
