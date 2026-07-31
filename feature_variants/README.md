# Feature variants

Crates in `feature_variants/crates/` duplicate an AOSP-vendored crate at the same version with a different Cargo feature set.

Soong modules use `lib<snake_case_crate>_<variant>`. For example, the ring-backed `rustls-webpki` module is `librustls_webpki_ring`.

These modules remain version-aligned with the corresponding crate in `android-crates-io/crates/`. Version duplicates belong in `extra_versions/`.
