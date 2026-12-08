# rust-lang/install

To install Rust:

```yaml
tasks:
  - key: rust-lang
    call: rust-lang/install 1.2.0
    with:
      rust-version: 1.83.0
```

The `rust-docs` component (the offline HTML documentation) is not installed by default. To install it:

```yaml
tasks:
  - key: rust-lang
    call: rust-lang/install 1.2.0
    with:
      rust-version: 1.83.0
      install-docs: true
```

## Supported Versions

This leaf installs Rust using the `rustup` installer. In addition to the current stable version of Rust,
versions in the [archive](https://forge.rust-lang.org/infra/archive-stable-version-installers.html) are
available.
