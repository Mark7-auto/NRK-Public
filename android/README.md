# Android 下载与升级

NRK Android 首个公开版为 **2.2.0（110）**，适用于 **Android 7.0 及以上的 ARM64 设备**。安装包见 [v2.2.0 正式发行页](https://github.com/Mark7-auto/NRK-Public/releases/tag/v2.2.0)。安装包名为 `icu.nrkraw.app`。

1. 在 2.2.0（110）的 Release 下载 `NRK-2.2.0-110-arm64.apk` 和 `SHA256SUMS`。
2. 安装前核对下表。Windows 可用 `Get-FileHash -Algorithm SHA256 .\NRK-2.2.0-110-arm64.apk` 核对文件。装有 Android SDK Build Tools 时，可用 `apksigner verify --print-certs NRK-2.2.0-110-arm64.apk` 核对签名证书。
3. 打开 APK 安装。已安装旧测试版的用户可保留旧版和原数据。本版与包名为 `com.nrk.nrk_app` 的个人开发版可并存，请分别打开两版确认各自的照片库。

| 校验项 | 值 |
| --- | --- |
| 文件大小 | 74,567,845 字节 |
| APK SHA-256 | `5e2c6f7286066fd162a14edc0f8db76dcc6322de4806a5916701fba9fc8fae69` |
| 签名证书 SHA-256 | `261a8c15bd221065aa8a4ed08527ea1ea570a9f4e00416b5a7a92ab6e545a080` |

通过同一 Release 可获取 LibRaw 源码与重链接套件、胶片数据授权包和第三方声明。参阅[使用指南](../GUIDE.md)和[第三方说明](../NOTICES.md)。

[查看 Android 兼容性说明](COMPATIBILITY.md)，包括设备要求、真机验收范围和照片格式。
