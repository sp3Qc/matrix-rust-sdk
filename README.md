# mTLS CHANGE NOTE

## Info
This patch adds mTLS to element-x clients (iOS & Android). Its unofficial so there is no support, you are on your own.

## What do you need

- https://github.com/sp3Qc/matrix-rust-sdk/tree/add-mtls-support [Android and iOS]
- https://github.com/sp3Qc/element-x-ios/tree/add-mtls-support [iOS only]
- https://github.com/sp3Qc/element-x-android/tree/add-mtls-support [Android only]
- https://github.com/matrix-org/matrix-rust-components-kotlin [Android only]

## Example Android Build
1. Prepare build tools + environment
1. `./matrix-rust-components-kotlin/scripts/build.sh -p ./matrix-rust-sdk -m sdk -t aarch64-linux-android -o ./element-x-android/libraries/rustsdk/matrix-rust-sdk.aar`
1. `./gradlew :app:assembleFDroidDebug` - produces debug APK for use

Inside the app:
1. Select homeserver
1. Login
1. Go to settings -> Client Certificate (between `Moderation & Safety` and `Report a problem`)

## Build failures
If you checkout **latest** changes for each matrix repository and apply my patches, it may fail during building. Ensure you checkout versions that are already part of official Matrix builds/references across repositories.

This build was tested with following commit IDs:

- `matrix-rust-sdk` - `344188bf0a6727ec63d5f6ecb8e1b9f47ab2f8b6` 27 Nov 2026
- `matrix-rust-components-kotlin` - `7efd66f9a3ecbf5b1ac63c41a898fa1db2bd216e` 2 Dec 2026
- `element-x-android` - `a9227e7545c0a7c8061040d6f50d44ba2d32a255` 2 Dec 2026
- `element-x-ios` - `8678e0e7e9e4a54b4a206ba4214769904d577829` 2 Dec 2026

## What can be better
- There *might* be potential issues with TLS1.2, it was tested only on server enforcing latest TLS1.3. It's not an issue if you are hosting your own server, you can just enforce TLS1.3 in configuration.
- We could move the client certificate selection BEFORE login, otherwise you are sort of forced to login first to non-client enforced server to go into settings.

---

<h1 align="center">Matrix Rust SDK</h1>

<div align="center">
  <em>Your all-in-one toolkit for creating Matrix clients with Rust, from simple bots to full-featured apps.</em>
  <br />
  <img src="contrib/logo.svg">
  <hr />
  <a href="https://github.com/matrix-org/matrix-rust-sdk/releases">
    <img src="https://img.shields.io/github/v/release/matrix-org/matrix-rust-sdk?style=flat&labelColor=1C2E27&color=66845F&logo=GitHub&logoColor=white"></a>
  <a href="https://crates.io/crates/matrix-sdk/">
    <img src="https://img.shields.io/crates/v/matrix-sdk?style=flat&labelColor=1C2E27&color=66845F&logo=Rust&logoColor=white"></a>
  <a href="https://codecov.io/gh/matrix-org/matrix-rust-sdk">
    <img src="https://img.shields.io/codecov/c/gh/matrix-org/matrix-rust-sdk?style=flat&labelColor=1C2E27&color=66845F&logo=Codecov&logoColor=white"></a>
  <br />
  <a href="https://docs.rs/matrix-sdk/">
    <img src="https://img.shields.io/docsrs/matrix-sdk?style=flat&labelColor=1C2E27&color=66845F&logo=Rust&logoColor=white"></a>
  <a href="https://github.com/matrix-org/matrix-rust-sdk/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/matrix-org/matrix-rust-sdk/ci.yml?style=flat&labelColor=1C2E27&color=66845F&logo=GitHub%20Actions&logoColor=white"></a>
</div>

<div align="center">

The Matrix Rust SDK is a collection of libraries that make it easier to build
[Matrix] clients in [Rust].
<br />
<br />

<picture>
  <source srcset="contrib/element-logo-light.png" media="(prefers-color-scheme: dark)">
  <source srcset="contrib/element-logo-dark.png" media="(prefers-color-scheme: light)">
  <img src="contrib/element-logo-fallback.png" alt="Element logo">
</picture>

<br />
<br />

Development of the SDK is proudly sponsored and maintained by
[Element](https://element.io). Element uses the SDK in their next-generation
mobile apps Element X on [iOS](https://github.com/element-hq/element-x-ios) and
[Android](https://github.com/element-hq/element-x-android) and has plans to
introduce it to the web and desktop clients as well.

The SDK is also the basis for multiple Matrix projects and we welcome
contributions from all.

</div>

## Purpose

The SDK takes care of the low-level details like encryption,
syncing, and room state, so you can focus on your app's logic and UI. Whether
you're writing a small bot, a desktop client, or something in between, the SDK
is designed to be flexible, async-friendly, and ready to use out of the box.

## Project structure

The Matrix Rust SDK is made up of several crates that build on top of each
other. The following crates are expected to be usable as direct dependencies:

- [matrix-sdk-ui](https://docs.rs/matrix-sdk-ui/latest/matrix_sdk_ui/) – A
  high-level client library that makes it easy to build full-featured UI clients
  with minimal setup. Check out our reference client,
  [multiverse](https://github.com/matrix-org/matrix-rust-sdk/tree/main/labs/multiverse),
  for an example.
- [matrix-sdk](https://docs.rs/matrix-sdk/latest/matrix_sdk/) – A mid-level
  client library, ideal for building bots, custom clients, or higher-level
  abstractions. You can find example usage in the
  [examples directory](https://github.com/matrix-org/matrix-rust-sdk/tree/main/examples).
- [matrix-sdk-crypto](https://docs.rs/matrix-sdk-crypto/latest/matrix_sdk_crypto/)
  – A standalone encryption state machine with no network I/O, providing
  end-to-end encryption support for Matrix clients and libraries. See the
  [crypto tutorial](https://docs.rs/matrix-sdk-crypto/latest/matrix_sdk_crypto/tutorial/index.html)
  for a step-by-step introduction.

All other crates are effectively internal-only and only structured as crates for
organizational purposes and to improve compilation times. Direct usage of them
is discouraged.

## Status

The library is considered production ready and backs multiple client
implementations such as Element X
[[1]](https://github.com/element-hq/element-x-ios)
[[2]](https://github.com/element-hq/element-x-android),
[Fractal](https://gitlab.gnome.org/World/fractal) and
[iamb](https://github.com/ulyssa/iamb). Client developers should feel confident
to build upon it.

## Bindings

The higher-level crates of the Matrix Rust SDK can be embedded in other
environments such as Swift, Kotlin, JavaScript, and Node.js. Check out the
[bindings/](./bindings/) directory to learn more about how to integrate the SDK
into your language of choice.

## License

[Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)

[Matrix]: https://matrix.org/
[Rust]: https://www.rust-lang.org/
