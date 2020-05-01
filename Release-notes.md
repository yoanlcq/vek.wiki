# 0.10.4

Fixed unfortunate `#![missing_docs]` warnings in `geom.rs` since the additions of `as_()`; I was using double-slash comments instead of triple-slash.

# 0.10.3

Fixed [issue #52](https://github.com/yoanlcq/vek/issues/52), by adding an implementation of `as_()` using `AsPrimitive` for vector types, as well as matrices and most geometric shapes.

# 0.10.2

Merged [PR #50](https://github.com/yoanlcq/vek/pull/50), fixing an issue where the `column_major` matrix module used `crate` instead of `self`, meaning that e.g `vek::mat::repr_simd::Mat3` would actually use `repr_c`. Thanks @Veykril!

# 0.10.1

Merged [PR #49](https://github.com/yoanlcq/vek/pull/49), adding support for `Aabb::projected_point()` and `Aabb::distance_from_point()`. Thanks @zesterer!

# 0.10.0

The minor version was increased from 0.9 because this version introduces minor breaking changes, due to updated dependencies, and minor changes to the API. Please note that this is to be expected from a crate which major version is 0.

## Moved to Rust 2018 edition
`cargo fix` is great!  
Also fixed warnings about deprecated use of `mem::uninitialized()`.

## True `no_std` support
A new `no_std` target was added to the Travis CI script as well, to test for regressions.

To compile on `no_std`, specify the `vek` dependency in `Cargo.toml` like so :

```toml
[dependencies]
vek = { version = "0.10.0", default-features = false, features = ["libm"] }
```

## Updated all dependencies
In particular, the `approx` crate, with new traits, which is a breaking change.

## Various robustness improvements
Added `Clamp::clamped_minus1_1()`, and used it before calling `.acos()` on a value.

Improved `is_normalized()`, courtesy of @Imberflur, see PR #48.  
Also added a `is_magnitude_close_to()` helper method.

## Some methods now return arrays instead of tuples
The best example is CubicBezier::unit_circle() which returned 4 curves approximating a circle.  
Returning a tuple is convenient for deconstructing the result, but makes less sense than an array because what we're really returning is a _collection_ of curves, something one could easily iterate on, and arrays are simply a better fit.

# Previous versions
There are no release notes for the previous versions, sorry!