# Quickly create, use and delete temporary directories

[![Latest version on crates.io](https://img.shields.io/crates/v/spatie-temporary-directory.svg?style=flat-square)](https://crates.io/crates/spatie-temporary-directory)
[![Tests](https://img.shields.io/github/actions/workflow/status/spatie/temporary-directory-rust/ci.yml?branch=main&style=flat-square)](https://github.com/spatie/temporary-directory-rust/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](https://github.com/spatie/temporary-directory-rust/blob/main/LICENSE.md)
[![Total downloads](https://img.shields.io/crates/d/spatie-temporary-directory.svg?style=flat-square)](https://crates.io/crates/spatie-temporary-directory)

Quickly create, use and delete temporary directories.

```rust
# fn main() -> Result<(), spatie_temporary_directory::Error> {
use spatie_temporary_directory::TemporaryDirectory;

let temporary_directory = TemporaryDirectory::new().create()?;

// Get a path inside the temporary directory
temporary_directory.path_for("temporaryfile.txt")?;

// Delete the temporary directory and all the files inside it
temporary_directory.delete()?;
# assert!(!temporary_directory.exists());
# Ok(())
# }
```

## Support us

[<img src="https://spatie.be/github-ad-image/temporary-directory-rust.jpg" width="419px" />](https://spatie.be/github-ad-click/temporary-directory-rust)

We invest a lot of resources into creating [best in class open source packages](https://spatie.be/open-source). You can support us by [buying one of our paid products](https://spatie.be/open-source/support-us).

We highly appreciate you sending us a postcard from your hometown, mentioning which of our package(s) you are using. You'll find our address on [our contact page](https://spatie.be/about-us). We publish all received postcards on [our virtual postcard wall](https://spatie.be/open-source/postcards).

## Documentation

All documentation is available [on our documentation site](https://spatie.be/docs/temporary-directory-rust/v1/introduction).

You can install the package with Cargo:

```sh
cargo add spatie-temporary-directory
```

## Testing

```sh
cargo test --locked --all-targets --all-features
cargo test --locked --doc --all-features
```

## Changelog

Please see [CHANGELOG](CHANGELOG.md) for more information on what has changed recently.

## Contributing

Please see [CONTRIBUTING](CONTRIBUTING.md) for details.

## Security vulnerabilities

Please review [our security policy](SECURITY.md) on how to report security vulnerabilities.

## Credits

Original PHP package by Alex Vanderbist and [contributors](https://github.com/spatie/temporary-directory/graphs/contributors).

- [Alex Vanderbist](https://github.com/AlexVanderbist)
- [All contributors](https://github.com/spatie/temporary-directory-rust/graphs/contributors)

## License

MIT. See [LICENSE.md](https://github.com/spatie/temporary-directory-rust/blob/main/LICENSE.md).
