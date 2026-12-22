# vsubtle

Partial Verus verification of `subtle` 2.6.1. The reference source is in `upstream/`.

**What is proved**

- `Choice::unwrap_u8` returns the underlying `u8` exposed by the closed `Choice::raw` specification.
- `CtOption::new(value, is_some)` constructs a `CtOption<T>` whose closed `spec_value` and `spec_is_some` specifications equal `value` and `is_some`.
- `CtOption::is_some()` returns the exact `Choice` tag exposed by `spec_is_some()`.

**Trust and limits**

The proofs rely on Verus and `vstd` with no crate-local trusted code. Their scope is limited to the three methods above. `black_box`, constant-time comparisons, conditional selection/assignment/swap, and the remaining `CtOption` methods are outside this scope. `verikit.toml` records the invariants relied on for the 2 upstream `unsafe` audit sites in `src/lib.rs`.

**Reproduce**

```sh
cargo vk check-all
cargo vk test --no-default-features
cargo vk test --all-features
rustfmt --edition 2018 --check src/lib.rs
```
