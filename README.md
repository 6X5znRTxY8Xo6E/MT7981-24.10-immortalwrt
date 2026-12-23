# MT7981 云编译固件（360T7 / CMCC RAX3000M）

> ⚠️ **刷机前必读，刷错变砖**
>
> 本仓库有两条固件线，**分区布局不同，不可混刷**：
>
> | 固件线 | 源码/驱动 | 适用机型与分区 |
> |---|---|---|
> | `mt7981-24.10-6.6` | padavanonly 237 闭源 mtwifi 驱动 | 360T7（hanwckf U-Boot 108M 大分区）、RAX3000M eMMC（天灵单分区）等 |
> | `mt7981-mainline-mt76` | ImmortalWrt 24.10 主线，开源 mt76 驱动 + 分区补丁 | 360T7（hanwckf U-Boot 108M 大分区，sysupgrade-tar）；RAX3000M eMMC（**仅天灵单分区布局**，fip 4M/rootfs 600M） |
>
> - **RAX3000M 原厂双分区、NAND 版、lgs2007m 分区方案均不可直接刷**，必须先按天灵方案转换分区（GPT/BL2/FIP 成套），否则变砖。
> - **360T7 官方主线 FIT 布局固件不可刷入本仓库固件的分区**，反之亦然；本仓库主线版已打补丁适配 hanwckf U-Boot，不要换主线 U-Boot。
> - 跨固件线/跨版本刷机**不要保留配置**，刷后按住 reset 8 秒复位，清浏览器缓存再进后台。
> - 刷机有风险，先备份原固件与分区（RAX3000M 尤其备份 factory 分区），无 TTL 救砖能力者慎刷 RAX3000M 分区转换。
>
> 主线版插件：HomeProxy+sing-box、ZeroTier、Tailscale、MosDNS、banip、vlmcsd（默认禁用）、UPnP、DDNS、ttyd、wrtbwmon、EQoS、watchcat、Vantage/Argon 主题；RAX3000M 另含 OpenClash、Lucky、Samba4、DiskMan。固件不含任何个人配置。

---



云编译7981固件 （p3terx 2024新版 基于ubuntu22.04）

路由器型号：

     360T7 / CMCC3000M / CMCCXR30 / JCG Q30

说明：
     
     24.10闭源WIFI固件（基于immortalwrt）

     含插件 passwall，homeproxy, ssr-plus+, wg, zerotier（24.10源码编译）。

     默认地址：192.168.61.1  密码：无，直接回车。

237大佬源码网址: https://github.com/padavanonly/immortalwrt-mt798x-24.10

使用p3terx云编译模板

固件位置： https://github.com/sonytxl/xiaomi-360-cmcc-immortalwrt/releases
     
注意事项：

     不死u-boot用 H 大的刷，地址：https://github.com/hanwckf/bl-mt798x/releases

     u-boot 刷机方法：https://cmi.hanwckf.top/p/mt798x-uboot-usage

     更新刷写固件时，跨版本更新的，记得不要保存设置，每次更新系统后再按住 rest键8 秒复位一次

     刷写完新固件后，尤其是跨版本更新的，记得先清理浏览器缓存，再访问路由器进行设置。




# Actions-OpenWrt

[![LICENSE](https://img.shields.io/github/license/mashape/apistatus.svg?style=flat-square&label=LICENSE)](https://github.com/P3TERX/Actions-OpenWrt/blob/master/LICENSE)
![GitHub Stars](https://img.shields.io/github/stars/P3TERX/Actions-OpenWrt.svg?style=flat-square&label=Stars&logo=github)
![GitHub Forks](https://img.shields.io/github/forks/P3TERX/Actions-OpenWrt.svg?style=flat-square&label=Forks&logo=github)

A template for building OpenWrt with GitHub Actions

## Usage

- Click the [Use this template](https://github.com/P3TERX/Actions-OpenWrt/generate) button to create a new repository.
- Generate `.config` files using [Lean's OpenWrt](https://github.com/coolsnowwolf/lede) source code. ( You can change it through environment variables in the workflow file. )
- Push `.config` file to the GitHub repository.
- Select `Build OpenWrt` on the Actions page.
- Click the `Run workflow` button.
- When the build is complete, click the `Artifacts` button in the upper right corner of the Actions page to download the binaries.

## Tips

- It may take a long time to create a `.config` file and build the OpenWrt firmware. Thus, before create repository to build your own firmware, you may check out if others have already built it which meet your needs by simply [search `Actions-Openwrt` in GitHub](https://github.com/search?q=Actions-openwrt).
- Add some meta info of your built firmware (such as firmware architecture and installed packages) to your repository introduction, this will save others' time.

## Credits

- [Microsoft Azure](https://azure.microsoft.com)
- [GitHub Actions](https://github.com/features/actions)
- [OpenWrt](https://github.com/openwrt/openwrt)
- [Lean's OpenWrt](https://github.com/coolsnowwolf/lede)
- [tmate](https://github.com/tmate-io/tmate)
- [mxschmitt/action-tmate](https://github.com/mxschmitt/action-tmate)
- [csexton/debugger-action](https://github.com/csexton/debugger-action)
- [Cowtransfer](https://cowtransfer.com)
- [WeTransfer](https://wetransfer.com/)
- [Mikubill/transfer](https://github.com/Mikubill/transfer)
- [softprops/action-gh-release](https://github.com/softprops/action-gh-release)
- [ActionsRML/delete-workflow-runs](https://github.com/ActionsRML/delete-workflow-runs)
- [dev-drprasad/delete-older-releases](https://github.com/dev-drprasad/delete-older-releases)
- [peter-evans/repository-dispatch](https://github.com/peter-evans/repository-dispatch)

## License

[MIT](https://github.com/P3TERX/Actions-OpenWrt/blob/main/LICENSE) © [**P3TERX**](https://p3terx.com)
