# ZWRT-F7005MV3
基于[**fxfall/ZWRT**](https://github.com/fxfall/ZWRT) 的 `next` 分支，定时云编译自用固件。

## 参考上游文档

- [ZWRT 标准编译指南](https://github.com/fxfall/ZWRT/blob/next/docs/build-and-packages/build-guide.md)
- [ZWRT 内置软件包与插件矩阵](https://github.com/fxfall/ZWRT/blob/next/docs/build-and-packages/packages-matrix.md)
- [如何使用 GitHub Actions 自动编译、添加插件并发布自己的 ZWRT 固件](https://github.com/fxfall/ZWRT/issues/269)

## fwupdate补丁
- 适配固件名称与内部固件版本号一致
- 默认机型强制显示"ZTE ZXHN F7005MV3"
- 默认固件仓库为"ZzQ-22Q/ZWRT-F7005MV3"
- 删除机型关键词匹配，默认匹配"ZWRT"
- ImmortalWrt内可在线更新本仓库固件。

## 刷机提示

本仓库只负责编译，不保证刷机过程安全。F7005MV3 刷机前请务必阅读上游的
[TTL 刷机教程](https://github.com/fxfall/ZWRT/blob/next/docs/flashing/ttl-flash-f7005mv3.md)，
按要求备份原厂分区并保留 U-Boot 环境变量。
