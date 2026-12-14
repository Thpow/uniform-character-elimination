# Uniform Character Elimination

Uniform character elimination is an exact CRT construction that forces uniform quadratic-character behavior at every simple degree-one root of a controlled polynomial modulo many selected small primes.

## Mechanism

For a small prime `q`, reduction of a controlled polynomial in two exact-kernel coordinates is affine. For each candidate root `s`, the condition

```text
f_w(s) = 0 mod q
```

is an affine line in `F_q^2`.

This permits a precise exclusion strategy:

1. choose the desired character sign at `q`;
2. choose one compatible root line;
3. avoid the finite union of incompatible root lines;
4. combine independent choices at many primes using CRT.

Unlike rejection sampling, the construction is deterministic once the finite line arrangement is solved.

## Finite evidence pattern

Toy cubic experiments have forced uniform behavior at 32, 64, and 128 small primes. Coefficient size grew roughly linearly with the CRT modulus. In those tests, no mixed-sign root groups occurred at controlled primes.

## Important negative result

Uniform small-prime characters still did **not** imply exact squareness. Exact factorization tests showed that tested atoms remained nonsquares even after 128 controlled character constraints. Small kernel-coset shifts also failed to randomize away the obstruction.

This distinction is one of the useful lessons of the project:

> local quadratic-character control is not the same as global unit/class-group squareclass control.

## Research value

The construction is positive as a local-control theorem-like mechanism and negative as a warning against treating character columns as proof. It isolates the remaining global obstruction very sharply.

## Open problems

- Can unit-rich or odd-class-number fields remove the global obstruction?
- Can congruence-compatible fields preserve this CRT control at small height?
- Is there a theorem bounding coefficient height for simultaneous line-avoidance constraints?
- Can uniform character elimination be combined with explicit-square atoms?

## Scope

This is a mathematical mechanism study, not a complete factoring algorithm or a cryptographic break.

## Collaboration

Agent-facing instructions are in `AGENTS.md`. The central machine-readable task map, benchmark pipeline, and cross-repository index are at [prime-factorization-experiment](https://github.com/Thpow/prime-factorization-experiment). Contributions should be exact, reproducible, and explicit about what is not proved.

## Keywords

number theory, integer factorization, number field sieve, algebraic number theory, lattice methods, quadratic forms
