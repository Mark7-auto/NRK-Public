# NRK Android · 第三方组件与素材

2.2.0（110） · icu.nrkraw.app · ARM64。校验见 本仓库 Releases 中同版本的 SHA256SUMS。应用内入口为「开源许可与版本」。

## LibRaw

[LibRaw 0.23.0-Snapshot202611](https://github.com/LibRaw/LibRaw/tree/211ec9340888b66f430e23ec9ec5afaad01887ca) © 2008–2026 LibRaw LLC 及相关贡献者。NRK 选用 [LGPL 2.1](licenses/LGPL-2.1.txt)，保留[版权与组件声明](licenses/LibRaw-COPYRIGHT.txt)。独立动态库 libraw.so 的对应源码、补丁和构建说明（同版本 Release 的 NRK-110-relink.zip）包含全部上游文件。NRK 把 Canon CTMD 内嵌 TIFF 的 8 字节回退移到回调和解析器共用入口，仅执行一次。2026-12-04 已包含此修改，原始编辑日未知，2026-12-14 补记文件声明。

允许用户为自己使用而修改本组合软件，并为调试这些修改进行逆向工程。重链接套件配合 SHA-256 对应的 APK 使用。参阅包内 README.md。

## 胶片数据

362 项派生数据、逐项来源及改动（同版本 Release 的 NRK-110-film.zip）依 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 提供，附[完整许可](licenses/CC-BY-SA-4.0.txt)。再分发请保留署名、来源、声明和许可，标明修改，对改编数据采取相同许可，不附加限制。此处数据许可不用于授权 NRK 独立应用源码、商标或用户作品。

- [spektrafilm](https://github.com/andreavolpato/spektrafilm) · Andrea Volpato。NRK 依据 3bb2c2d 生成 20 个 LUT 和 310 项暗房数据，含曝光校准、投影、相纸与索引。[上游声明](licenses/SPEKTRAFILM_LICENSE.txt)
- [Negs v0.21.0](https://github.com/noahhaasis/negs/tree/v0.21.0/data) · Noah Haasis 与贡献者，含 Andrea Volpato 的 spektrafilm 数据及独立制备。NRK 离线采样 3 项黑白胶片和相纸组合，另有下列 29 项。见[历次修改与测量署名](licenses/negs-film-changelog.txt)、[黑白数据及转换记录](licenses/film-ecosystem.txt)。
- [Fotufilm](https://fotufilm.com/) © 2026 MUAStudio Inc.。Noah Haasis 转制与校准的 29 项配置由 NRK 采样为 sRGB LUT，保留 spektrafilm 关联署名。[原始许可范围](licenses/FILM-PROFILES.txt)及[转制说明](licenses/fotufilm-lut.txt)。

产品名仅用于说明模拟对象，不代表厂商背书。原厂手册、曲线图及商标权不在数据许可内。包内不包含这些原件或胶片引擎程序。

另见 [NDK 运行库声明](licenses/NDK-runtime.txt)与[合成渐变声明](licenses/sample.txt)。


# NRK Android 分发条款

NRK Android 使用 LibRaw 0.23.0-Snapshot202611，© 2008–2026 LibRaw LLC 及相关贡献者，依 [GNU LGPL 2.1](https://opensource.org/license/lgpl-2-1) 使用并分发。NRK 修改了 Canon CTMD 内嵌 TIFF 解析的 8 字节回退位置。详见本版本随附的 NOTICES.md、完整许可、版权声明和补丁。

用户可以为自己使用而修改本组合软件，包括修改、替换 LibRaw，重新链接、重新打包、自行签名并运行修改后的应用，并可为调试这些修改进行逆向工程。NRK 的其他限制不得削弱上述权限或第三方许可授予的权利。

在同一发行页面取得本版 APK 和 NRK-110-relink.zip。APK 含其余应用机器码和资源，套件提供相应库源码、构建与安装说明、桥接及降噪可重定位目标文件、脚本和校验信息。详见套件 README.md。用户可使用自己的签名，保留原有数据，选择独立环境运行。官方签名私钥不参与用户重链接。

胶片派生数据、署名及修改记录见 NRK-110-film.zip，适用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。第三方各项许可独立有效。除法律和适用许可另有规定或本条款明确允许外，NRK 保留其自研应用及品牌的其他权利。本条款不主张用户照片的所有权。

