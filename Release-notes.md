# 0.10.0 [WIP!]

## True `no_std` support

## Updates all dependencies

## Increased robustness of `is_normalized`, courtesy of @Imberflur, see PR #48.
Also added a `is_magnitude_close_to()` helper method.

## Added `Clamp::clamped_minus1_1()`, and use it before calling `.acos()` on a value.

## Moved to Rust 2018 edition
Also fixed warnings about deprecated use of `mem::uninitialized()`.

## Some methods now return arrays instead of tuples
The best example is CubicBezier::unit_circle() which returned 4 curves approximating a circle.
Returning a tuple is convenient for deconstructing the result, but makes less sens than an array because what we're really returning is a _collection_ of curves, something one could easily iterate on, and arrays are simply a better fit.

# Previous versions
There are no release notes for the previous versions, sorry!