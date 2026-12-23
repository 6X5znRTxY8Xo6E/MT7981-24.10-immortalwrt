# MT7981 云编译固件（360T7 / CMCC RAX3000M）

基于 GitHub Actions 云编译的 MT7981 路由器固件。固件下载：[Releases](https://github.com/6X5znRTxY8Xo6E/MT7981-24.10-immortalwrt/releases)

> ⚠️ **刷机前必读，刷错变砖**
>
> 本仓库有两条固件线，**分区布局不同，不可混刷**：
>
> | 固件线 | 源码/驱动 | 适用机型与分区 |
> |---|---|---|
> | `mt7981-24.10-6.6` | padavanonly 237 闭源 mtwifi 驱动 | 360T7（hanwckf U-Boot 108M 大分区）、RAX3000M eMMC（天灵单分区） |
> | `mt7981-mainline-mt76` | ImmortalWrt 24.10 主线，开源 mt76 驱动 + 分区补丁 | 360T7（hanwckf U-Boot 108M 大分区，sysupgrade-tar）；RAX3000M eMMC（**仅天灵单分区布局**，fip 4M/rootfs 600M） |
>
> - **RAX3000M 原厂双分区、NAND 版、lgs2007m 分区方案均不可直接刷**，必须先按天灵方案转换分区（GPT/BL2/FIP 成套），否则变砖。
> - **360T7 官方主线 FIT 布局固件不可刷入本仓库固件的分区**，反之亦然；本仓库主线版已打补丁适配 hanwckf U-Boot，不要换主线 U-Boot。
> - 跨固件线/跨版本刷机**不要保留配置**，刷后按住 reset 8 秒复位，清浏览器缓存再进后台。
> - 刷机有风险，先备份原固件与分区（RAX3000M 尤其备份 factory 分区），无 TTL 救砖能力者慎刷 RAX3000M 分区转换。

## 主线版（mt7981-mainline-mt76）

- 源码：[ImmortalWrt openwrt-24.10](https://github.com/immortalwrt/immortalwrt)，开源 mt76 WiFi 驱动
- 分区补丁：`patches/mainline-sysupgrade-tar.patch`（适配 hanwckf U-Boot 108M / 天灵单分区，不动 U-Boot）
- 插件：HomeProxy + sing-box、ZeroTier、Tailscale、MosDNS、banip、vlmcsd（默认禁用）、UPnP、DDNS、ttyd、定时重启、wrtbwmon、EQoS、watchcat、Vantage/Argon 主题、LuCI 中文
- RAX3000M 另含：OpenClash、Lucky、Samba4、DiskMan、USB 存储驱动
- 固件不含任何个人配置，刷后自行设置

## 闭源版（mt7981-24.10-6.6）

- 源码：[padavanonly/immortalwrt-mt798x-24.10](https://github.com/padavanonly/immortalwrt-mt798x-24.10)（237 闭源 mtwifi 驱动）
- 插件：PassWall、HomeProxy、SSR Plus+、WireGuard、ZeroTier 等
- 默认地址：192.168.61.1，密码：无，直接回车

## U-Boot

- hanwckf bl-mt798x：https://github.com/hanwckf/bl-mt798x/releases
- U-Boot 刷机方法：https://cmi.hanwckf.top/p/mt798x-uboot-usage

## 注意事项

- 跨版本更新不要保存设置，更新后按住 reset 键 8 秒复位一次
- 刷完新固件先清理浏览器缓存，再访问路由器设置
- 本仓库基于 [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt) 云编译模板
