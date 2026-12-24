# vsubtle

Partial Verus verification of `subtle` 2.6.1. The reference source is in `upstream/`.

**What is proved**

- `Choice::unwrap_u8` returns the underlying `u8` exposed by the closed `Choice::raw` specification.
- `CtOption::new(value, is_some)` constructs a `CtOption<T>` whose closed `spec_value` and `spec_is_some` specifications equal `value` and `is_some`.
- `CtOption::expect(msg)` and `CtOption::unwrap()` return `spec_value()` when the raw value of `spec_is_some()` is exactly 1. This precondition matches the runtime assertion in each method.
- `CtOption::is_some()` returns the exact `Choice` tag exposed by `spec_is_some()`.
- `Option::<T>::from(source)` and `source.into_option()` for `source: CtOption<T>` return `Some(source.spec_value())` exactly when `source.spec_is_some().raw() == 1`. Both return `None` for every other tag, with no precondition on the tag or the payload.
- `BlackBox::new(value)` stores `value` as observed through `BlackBox::spec_value()`.

**Trust and limits**

The proofs rely on Verus and `vstd` with no crate-local trusted code. Their scope is limited to the seven public methods and the `From<CtOption<T>>` implementation above. `BlackBox::get`, the `black_box` optimization barrier, constant-time properties, conditional selection/assignment/swap, and the remaining `CtOption` methods are outside this scope. `verikit.toml` records the invariants relied on for the 2 upstream `unsafe` audit sites in `src/lib.rs`.

**Reproduce**

```sh
cargo vk check-all
cargo vk test --no-default-features
cargo vk test --all-features
rustfmt --edition 2018 --check src/lib.rs
```
