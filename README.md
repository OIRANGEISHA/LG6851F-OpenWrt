# 烽火 LG6851F Pro · OpenWrt 2.1.1

**中文** · [English](README.en.md)　|　[下载预发布版](https://github.com/OIRANGEISHA/LG6851F-OpenWrt/releases/tag/v2.1.1) · [刷写与恢复指南](docs/flashing.zh-CN.md) · [SHA-256 校验表](SHA256SUMS.txt)

这版固件把实机上修复的自动 APN、Wi-Fi 校准和 LuCI 卡顿问题写入了只读系统，并集成 HomeBox 内网测速和蜂窝外置天线控制。适配记录来自 **2024 款 LG6851F Pro**，硬件版本 `WKE2.094.410A01`，平台为 MediaTek T830（MT6990），使用 eMMC 和 B 槽。

> [!WARNING]
> 干净安装或恢复默认值后，**双频 Wi-Fi 都没有密码**。请在可信环境用网线连接 LAN，打开 [192.168.8.1](http://192.168.8.1/)，立即设置 root 管理密码，并为 `LG6851F-Pro-2G` 和 `LG6851F-Pro-5G` 启用加密、设置密码。

## 选哪个包

| 设备现状 | 下载 | 刷写入口 |
| --- | --- | --- |
| 已运行兼容的 V2.10 或 2.1.1，确认在 B 槽且支持本机型的同槽升级 | [网页升级包 · 70.9 MiB](https://github.com/OIRANGEISHA/LG6851F-OpenWrt/releases/download/v2.1.1/LG6851F-OpenWrt-2.1.1-B-sysupgrade.tar.gz) | LuCI → 系统 → 备份/升级 → 刷写新固件。直接上传完整的 `.tar.gz` |
| 从原厂系统首次安装，或通过 USB 恢复 B 槽 | [MTK 线刷包 · 71.3 MiB](https://github.com/OIRANGEISHA/LG6851F-OpenWrt/releases/download/v2.1.1/LG6851F-OpenWrt-2.1.1-B.zip) | 解压后运行 `Verify-Package.ps1`。自备驱动和 Thin Modem Flash Tool，仅使用 **Download Only** |

两个包使用相同的三个 B 槽镜像，**只选一种方式**。GitHub 自动生成的两个 “Source code” 归档只包含仓库文件，不能刷机。

1. 按[刷写指南](docs/flashing.zh-CN.md)核对分区布局，备份本机数据，确认原厂 A 槽可以恢复。型号、槽位或布局不确定时请停止。
2. 对照[校验表](SHA256SUMS.txt)检查整个下载文件。网页升级建议勾选 **保留配置**。若 LuCI 报错或要求强制升级，请取消。
3. 保留配置后继续用原来的地址和密码登录。取消勾选也可能保留旧设置，原厂与 OpenWrt 共用 `user_data`，**不要格式化 p46**。

## 修复和重置

| 功能 | 2.1.1 的变化 |
| --- | --- |
| 蜂窝拨号 | 运营商代码 PLMN 为空时，自动 APN 查询仍能收到正确的接口参数。 |
| Wi-Fi | 启动时读取本机校准数据并修复 EEPROM 路径。双频都关闭时跳过无线驱动初始化。 |
| LuCI 与 OpenClash | 移除导致请求卡顿的旧 LuCI 映射。升级迁移脚本也会清理保留配置里的相关映射。 |
| HomeBox | 在 LuCI 测试设备到路由器的局域网速度，也可从 LAN 访问 [端口 3300](http://192.168.8.1:3300/)。 |
| 蜂窝外置天线 | 可查看开关状态、手动选择 N41 或 N78/N77。默认保留硬件状态。连接匹配天线后再启用。 |

上述改动已合入 `rootfs_b`。按 LuCI 的重置逻辑，恢复出厂后应保留内置修复和功能，清除个人配置、密码、订阅和后装插件。**实机重置与实体 Reset 键的行为仍待验证。**

## 实机界面

以下截图来自 2.1.1 封包前的功能测试。点击图片可查看大图。

| HomeBox 内网测速 | 蜂窝外置天线 |
| --- | --- |
| [![LuCI 中的 HomeBox 测速页面，含延迟、下载和上传](images/homebox.jpg)](images/homebox.jpg) | [![蜂窝外置天线控制页面，显示实际开关关闭](images/antenna.jpg)](images/antenna.jpg) |

## 为什么是预发布

2026 年 11 月 7 日，一台 LG6851F 实机报告运行 2.1.1，内核为 `6.18.44`，基于 OpenWrt SNAPSHOT `r35183-10631d244c`。两个下载包均通过离线检查，三个分区镜像的 SHA-256 逐项一致。现有记录无法确定当时使用的归档，两个包仍需分别完成实机刷写、断电冷启动和跨设备验证。

[查看刷入过程与测试记录](docs/flashing.zh-CN.md#实机记录与验证范围) · 自动天线频段切换与 NFC 一碰联网暂不可用。未测定外置天线的射频增益。
