# Drops

Small packages for [Blood](https://blood-lang.org), taken out of larger programs so that others can use them. Each folder is one package, with its own version, license and tests.

| Package | What it does |
|---|---|
| [`blean_table`](blean_table) | maps 64-bit keys to 32-bit values, and gives equal lists of numbers the same number |
| [`blean_nat`](blean_nat) | arithmetic on natural numbers of any size, with the rules and limits of Lean |
| [`blean_level`](blean_level) | compares Lean's universe levels, with parameters, successors, `max` and `imax` |

All three come from [BLean](https://github.com/querygraph/blean), a checker for Lean's proofs written in Blood.

## Install

`blood pkg add` reads a package only from the top of a repository, so it can't add a folder of this one. Get the packages from the Den, which serves each one by itself. [Its pages](https://den.blood.fast) have the command for each package.

## What the Den checks

The Den runs each package's tests with the real compiler. It lists every function, and says which safety checks Blood proved in advance and which are left for the running program. Contracts (`requires` and `ensures`) are checked while a program runs. They aren't proofs.

## Releases

A release of a package has the tag `NAME-vVERSION`, such as `blean_table-v0.1.0`, on the main branch. A release never changes: a correction gets a new version.

## License

Apache License 2.0. Each folder has the license and a NOTICE that says where the code comes from.
