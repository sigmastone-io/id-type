# id-type

`id_type!` declares a UUID-backed identifier newtype with the conversions, parsing, display and
serde support an id needs, so that two kinds of id cannot be mixed up by accident.

```rust
mod order_id {
    id_type::id_type!(OrderId);
}
pub use order_id::OrderId;

let id = OrderId::new();
let same: OrderId = id.to_string().parse().unwrap();
assert_eq!(id, same);
```

The macro brings its own imports, so give each generated id a module of its own. The crate using
the macro must also depend on `serde` (with `derive`) and `uuid`, because the expansion names them.

## Licence

Licensed under either of the [MIT License](LICENSE-MIT) or the
[Apache License, Version 2.0](LICENSE-APACHE), at your option.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in this
crate by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any
additional terms or conditions.
