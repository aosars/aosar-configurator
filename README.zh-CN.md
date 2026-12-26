<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"
            srcset="docs/assets/aosar-configurator-dark.svg">
    <img src="docs/assets/aosar-configurator-color.svg"
         alt="AOSAR Configurator" width="420">
  </picture>
</h1>

<p align="center">Automotive Open Software Architecture（汽车开放软件架构）</p>

[![版本][version-badge]](CHANGELOG.zh-CN.md)
[![核心代码 · MPL-2.0 / 商业授权][license-badge]](LICENSE)
[![Rust][rust-badge]](https://www.rust-lang.org/)

[English](README.md) | 简体中文 | [文档门户](https://docs.aosar.org/zh/)

AOSAR Configurator 是
[AOSAR](https://github.com/aosars/aosar/blob/main/README.zh-CN.md)
面向 Classic 的 Rust 配置工具，旨在校验 ARXML 中的 ECU 配置，
并为 Classic 基础软件生成 C 配置表。

参阅[贡献指南](CONTRIBUTING.zh-CN.md)和[更新日志](CHANGELOG.zh-CN.md)。

## 许可证

- **核心库与命令行工具**　标有 `MPL-2.0 OR LicenseRef-AOSAR-Commercial`
  的文件可按 [MPL-2.0](LICENSES/MPL-2.0.txt) 使用，包括商用，也可按覆盖相应文件与用途的
  [书面商业协议](LICENSES/LicenseRef-AOSAR-Commercial.txt)使用。详见[商业授权说明][commercial]。
- **文档、样例、测试及构建文件**　除另有标注外，这些自有材料采用
  [Apache-2.0](LICENSES/Apache-2.0.txt)。具体范围见[许可说明](LICENSE)。

按 MPL 分发二进制时，保留适用声明并告知接收者如何按 MPL 取得对应版本的全部受覆盖源码及修改。
工具许可不授予输入数据的使用权，也不自动适用于报告。按[输出指引][output]核对内嵌材料。

标识源文件见 [Configurator 标识][logos]，使用说明见 [AOSAR 品牌素材][brand]。

Copyright 2026 AOSAR.

[version-badge]: https://img.shields.io/badge/version-dev-3156a3
[license-badge]: https://img.shields.io/badge/core-MPL--2.0%20%2F%20commercial-blue
[rust-badge]: https://img.shields.io/badge/language-Rust-CE422B

[logos]: https://github.com/aosars/aosar/tree/main/brand/aosar-configurator
[brand]: https://github.com/aosars/aosar/blob/main/brand/README.zh-CN.md
[commercial]: https://github.com/aosars/aosar/blob/main/legal/COMMERCIAL.zh-CN.md
[output]: https://github.com/aosars/aosar/blob/main/legal/GENERATED-CODE.zh-CN.md
