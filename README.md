<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"
            srcset="docs/assets/aosar-configurator-dark.svg">
    <img src="docs/assets/aosar-configurator-color.svg"
         alt="AOSAR Configurator" width="420">
  </picture>
</h1>

<p align="center">Automotive Open Software Architecture</p>

[![Version][version-badge]](CHANGELOG.md)
[![Core · MPL-2.0 / commercial][license-badge]](LICENSE)
[![Rust][rust-badge]](https://www.rust-lang.org/)

English | [简体中文](README.zh-CN.md) |
[Documentation portal](https://docs.aosar.org/)

AOSAR Configurator is a Rust tool for configuring ECUs in
[AOSAR](https://github.com/aosars/aosar) Classic. It is designed to validate
ECU configurations in ARXML and generate C configuration tables for
Classic basic software.

See [Contributing](CONTRIBUTING.md) and the [changelog](CHANGELOG.md).

## Licensing

- **Core library and CLI** — Files marked
  `MPL-2.0 OR LicenseRef-AOSAR-Commercial` can be used under
  [MPL-2.0](LICENSES/MPL-2.0.txt), including commercially, or under a
  [separate written agreement](LICENSES/LicenseRef-AOSAR-Commercial.txt)
  covering those files and uses. See the [commercial guide][commercial].
- **Documentation, examples, tests and build files** — Project-owned
  materials in these groups use [Apache-2.0](LICENSES/Apache-2.0.txt)
  unless marked otherwise. See [LICENSE](LICENSE) for the scope.

When distributing binaries under MPL, preserve notices and tell recipients
how to obtain the matching covered source, including modifications, under
MPL.
The tool license does not grant rights to input data or automatically
apply to reports. Check embedded materials under the [output guide][output].

See the [original Configurator logos][logos] and the [AOSAR brand guide][brand].

Copyright 2026 AOSAR.

[version-badge]: https://img.shields.io/badge/version-dev-3156a3
[license-badge]: https://img.shields.io/badge/core-MPL--2.0%20%2F%20commercial-blue
[rust-badge]: https://img.shields.io/badge/language-Rust-CE422B

[logos]: https://github.com/aosars/aosar/tree/main/brand/aosar-configurator
[brand]: https://github.com/aosars/aosar/blob/main/brand/README.md
[commercial]: https://github.com/aosars/aosar/blob/main/legal/COMMERCIAL.md
[output]: https://github.com/aosars/aosar/blob/main/legal/GENERATED-CODE.md
