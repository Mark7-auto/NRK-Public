# Android 下载与升级

NRK **2.3.0（112）** 支持 Android 7.0 及以上的 ARM64 设备。包名为 `icu.nrkraw.app`。

1. 先另存重要原图、胶卷项目和用户滤镜。前往 [v2.3.0 正式发行页](https://github.com/Mark7-auto/NRK-Public/releases/tag/v2.3.0) 下载 [Android 安装包](https://github.com/Mark7-auto/NRK-Public/releases/download/v2.3.0/NRK-2.3.0-112-arm64.apk) 和 [SHA256SUMS](https://github.com/Mark7-auto/NRK-Public/releases/download/v2.3.0/SHA256SUMS)。
2. 核对下表。Windows 可运行 `Get-FileHash -Algorithm SHA256 .\NRK-2.3.0-112-arm64.apk`。装有 Android SDK Build Tools 时，可运行 `apksigner verify --print-certs NRK-2.3.0-112-arm64.apk` 核对证书。
3. 已装公开版 2.2.0 的用户直接打开 APK，选择「更新」。请保留旧应用及其数据。遇到签名冲突时停止安装，先核对包名和证书，切勿卸载或清除数据。
4. 打开照片库，核对已有照片、编辑参数和自定义滤镜。个人开发版 `com.nrk.nrk_app` 可与公开版共存，两者的数据各自独立。

| 校验项 | 值 |
| --- | --- |
| 文件大小 | 74,748,069 字节 |
| APK SHA-256 | `2fb440d593e37dc5e8d4f3c702dd61c289e4e85355fa08a0a9b1a5f05a52a849` |
| 签名证书 SHA-256 | `261a8c15bd221065aa8a4ed08527ea1ea570a9f4e00416b5a7a92ab6e545a080` |

公开版提供 52 款胶片。发行页同时提供 LibRaw 源码与重链接套件、胶片数据授权包和第三方声明。

[兼容性与验证范围](COMPATIBILITY.md) · [使用指南](../GUIDE.md) · [第三方说明](../NOTICES.md)
