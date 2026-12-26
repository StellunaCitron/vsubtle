# vsubtle

Partial Verus verification of `subtle` 2.6.1. The reference source is in `upstream/`.

**What is proved**

- `Choice::unwrap_u8` returns the underlying `u8` exposed by the closed `Choice::raw` specification.
- `CtOption::new(value, is_some)` constructs a `CtOption<T>` whose closed `spec_value` and `spec_is_some` specifications equal `value` and `is_some`.
- `CtOption::expect(msg)` and `CtOption::unwrap()` return `spec_value()` when the raw value of `spec_is_some()` is exactly 1. This precondition matches the runtime assertion in each method.
- `CtOption::is_some()` returns the exact `Choice` tag exposed by `spec_is_some()`.
- `Option::<T>::from(source)` and `source.into_option()` for `source: CtOption<T>` return `Some(source.spec_value())` exactly when `source.spec_is_some().raw() == 1`. Both return `None` for every other tag, with no precondition on the tag or the payload.
- `BlackBox::new(value)` stores `value` as observed through `BlackBox::spec_value()`.

For choices whose raw tag is 0 or 1, the following proofs use the contracts of `ConditionallySelectable`:

- `conditional_select` specifies the first input for 0 and the second for 1. The default `conditional_assign` preserves the receiver for 0 and copies the other value for 1. The default `conditional_swap` preserves both values for 0 and exchanges them for 1.
- `CtOption::unwrap_or(def)` returns the stored value for 1 and `def` for 0.
- `CtOption::unwrap_or_else(f)` requires the precondition of `f` for both tags because the implementation always calls it. The result equals the stored value for 1 and satisfies the postcondition of `f` for 0.

**Trust and limits**

The proofs rely on Verus and `vstd` with no crate-local trusted code. The generic results require implementations that meet the trait contracts. Concrete `ConditionallySelectable` implementations and overrides remain unverified. The proofs do not establish a global invariant on `Choice` or constant-time behavior. `BlackBox::get`, the `black_box` optimization barrier and the remaining `CtOption` methods are outside this scope. `verikit.toml` records the invariants relied on for the 2 upstream `unsafe` audit sites in `src/lib.rs`.

**Reproduce**

```sh
cargo vk check-all
cargo vk test --no-default-features
cargo vk test --all-features
rustfmt --edition 2018 --check src/lib.rs
```
