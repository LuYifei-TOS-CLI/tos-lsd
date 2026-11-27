# lsd for TerraMaster TOS

使用 `lsd` 查看目录树和文件详情。上游开发者为 The lsd developers，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-lsd/releases)

列出资料目录两层以内的结构。示例关闭图标，适合常规终端字体。

```sh
lsd --icon never --tree --depth 2 /Volume1/资料
```

## 隐私与来源

命令按当前用户权限读取本地目录和文件元数据。路径和属性显示在终端。

可以通过应用中心卸载命令。TOS 安装包使用上游发布的 Linux 可执行文件，按 soarpkgs 版本清单校验 SHA-256，并随包提供许可证。 [上游项目](https://github.com/lsd-rs/lsd) · [二进制发行](https://github.com/lsd-rs/lsd/releases/tag/v1.2.0)
