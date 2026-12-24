# 云编译固件（360T7 / CMCC RAX3000M / 华硕 RT-ACRH17）

基于 GitHub Actions 云编译的路由器固件（MT7981 两台 + ipq40xx 的华硕 RT-ACRH17）。固件下载：[Releases](https://github.com/6X5znRTxY8Xo6E/MT7981-24.10-immortalwrt/releases)

> 致谢：本仓库 fork 自 [sonytxl/MT7981-24.10-immortalwrt](https://github.com/sonytxl/MT7981-24.10-immortalwrt)，其基于 [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt) 云编译模板。原闭源驱动编译线与小米 R3G 编译线已移除，现仅保留 360T7 / RAX3000M 主线版与 ACRH17 三条自用编译线，workflow 与配置均为自建。

> ⚠️ **刷机前必读，刷错变砖**
>
> 本仓库有三条固件线，**机型与分区布局不同，不可混刷**：
>
> | 固件线 | 源码/驱动 | 适用机型与分区 |
> |---|---|---|
> | `mt7981-mainline-mt76` | ImmortalWrt 24.10 主线，开源 mt76 驱动 + 分区补丁 | 360T7（hanwckf U-Boot 108M 大分区，sysupgrade-tar）；RAX3000M eMMC（**仅天灵单分区布局**，fip 4M/rootfs 600M） |
> | `acrh17-ipq40xx` | ImmortalWrt 24.10 主线，ipq40xx/generic | 华硕 RT-ACRH17（上游设备名 `asus_rt-ac42u`，OpBoot 不动，详见文末实测记录） |
>
> 原 padavanonly 237 闭源版（`mt7981-24.10-6.6`）release 已于 2026-12-24 删除，本仓库不再提供闭源固件下载；文末 237 踩坑记录保留作历史参考。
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

## 华硕 RT-ACRH17 版（acrh17-ipq40xx）

- 源码：[ImmortalWrt openwrt-24.10](https://github.com/immortalwrt/immortalwrt)，ipq40xx/generic，设备配置 `asus_rt-ac42u`（ACRH17 国行与 AC42U 海外版同板，上游无单独 acrh17 配置）
- 插件：HomeProxy + sing-box、ZeroTier、Tailscale（2026-12-24 版起编入，1.80.3；256MB RAM 下避免与 HomeProxy/ZeroTier 三者同时满载）、MosDNS、banip、vlmcsd、UPnP、DDNS、ttyd、EQoS、watchcat、wrtbwmon、Samba4、Vantage/Argon 主题、LuCI 中文；无 OpenClash、无 SmartDNS
- 默认地址：192.168.1.1，root 无密码（首次登录立即设置）
- 从旧 LEDE 刷入需清配置 + SSH 强制刷，完整步骤与救砖方法见文末实测记录

## U-Boot

- hanwckf bl-mt798x：https://github.com/hanwckf/bl-mt798x/releases
- U-Boot 刷机方法：https://cmi.hanwckf.top/p/mt798x-uboot-usage

## 注意事项

- 跨版本更新不要保存设置，更新后按住 reset 键 8 秒复位一次
- 刷完新固件先清理浏览器缓存，再访问路由器设置

## 实测记录（2026-12-23 至 12-24，三台均已刷机成功）

360T7 与 RAX3000M 的刷机步骤见下文；华硕 RT-ACRH17 的完整刷机记录见文末《华硕 RT-ACRH17 刷机记录（实测 2026-12-24）》一节。

### 固件信息（三台）

| 机型 | 文件 | 大小 | sha256 |
|---|---|---|---|
| 360T7 | `immortalwrt-mediatek-filogic-qihoo_360t7-squashfs-sysupgrade.bin` | 39.7MB | `1fe20e87e3dc010111f373048945da1a7ef489fadeb2b4195b713a1fc361dc53` |
| RAX3000M eMMC | `immortalwrt-mediatek-filogic-cmcc_rax3000m-emmc-mtk-squashfs-sysupgrade.bin` | 71.1MB | `1fd32928aedbbc9f986e55ee373a88b31996498625dd6e60245d18ff23bd620c` |
| 华硕 RT-ACRH17（ac42u，2026-12-24 首刷版） | `immortalwrt-ipq40xx-generic-asus_rt-ac42u-squashfs-sysupgrade.bin` | 35.5MiB | `8316dc9daeca3a75aa2eab6a93afb950730145a416fd1310d6160fabc34e4e42` |
| 华硕 RT-ACRH17（ac42u，2026-12-24 Tailscale 版，待刷机验证） | 同上 | 41.7MiB | `88bcc726ac6fed8854a014e7ddbe7055a118067be562a3e391a1cd985437fa66` |

- 默认地址：192.168.1.1，root 无密码（首次登录立即设置）
- overlay 可用空间：T7 约 52MB；RAX3000M 共 531MB、可用 472MB；ACRH17 首刷版共 37MB、可用约 35MB（Tailscale 版预计约 31MB 总量，未实测）
- T7 与 RAX3000M 共有插件：HomeProxy + sing-box 1.12.25、ZeroTier 1.14.1、Tailscale 1.80.3（无 LuCI 界面，`tailscale up` 登录）、MosDNS 5.3.3（无 LuCI 界面）、banip、vlmcsd、UPnP、DDNS、ttyd、autoreboot、wrtbwmon、EQoS、watchcat、Vantage + Argon 主题、LuCI 中文
- RAX3000M 独有：OpenClash、Lucky、Samba4、DiskMan、USB 存储驱动
- T7 无 OpenClash（空间考虑）；三台均无 SmartDNS（与 MosDNS 功能重复）
- 版本说明：Tailscale / ZeroTier / sing-box 为 ImmortalWrt 24.10 软件源版本，非官方最新版；协议支持齐全，向下兼容。追新可刷后手动替换二进制，或重新云编译。

### RAX3000M 双分区 → 天灵单分区完整步骤（实测）

> ⚠️ 无 TTL 时 BL2/FIP 写坏只能拆机编程器救。电源插稳，每步读回校验，对不上立刻停、不要重启。

**准备**

1. 五件套备份（旧系统下 dd 备份到电脑）：`gpt.bin`、`bl2-boot0.bin`、`p1-uboot-env.bin`、`p2-factory.bin`、`p3-fip.bin`。factory 分区含无线校准数据，丢了无法恢复。
2. 天灵三件套从 https://drive.wrt.moe/uboot/mediatek/ 下载（**不要带 `-fit` 的 fitblk 版**，不要混 lgs2007m 方案）：
   - `mt7981-cmcc_rax3000m-emmc-gpt.bin`，MD5 `e6ceec4b9d3e86ef538c8b45c1b6ffed`
   - `mt7981-cmcc_rax3000m-emmc-bl2.bin`（216684 字节），MD5 `5b061eed5827146b0a14b774c3c57ab2`
   - `mt7981-cmcc_rax3000m-emmc-fip.bin`（589853 字节），MD5 `f1e0b2f1618857ad4e76c8e1b91e7214`
3. 新 GPT 布局：u-boot-env 8192 起/0.5M、factory 9216-13311/2M、fip 13312 起/4M、config 20M、kernel 64M、rootfs 600M。factory 位置与旧布局一致，刷写不动它。

**刷前只读核对**

```sh
fdisk -l /dev/mmcblk0   # 确认 p1/p2/p3 起始扇区为 8192/9216/13312，不符立即停
# 检查 p12 数据分区内容，有重要数据先拷出（转换后该空间归新布局）
mkdir -p /tmp/p12 && mount -o ro /dev/mmcblk0p12 /tmp/p12 && ls -la /tmp/p12
```

三件套传到路由器 `/tmp/` 后先校验 MD5，与上表一致才继续。

**写入（顺序 BL2 → FIP → GPT，不先清零、直接覆盖）**

```sh
# 坑1：force_ro 可能已经是 0，此时 echo 0 会报 Invalid argument。先 cat 检查，已是 0 就跳过解锁
cat /sys/block/mmcblk0boot0/force_ro
# 仅当为 1 时执行：echo 0 > /sys/block/mmcblk0boot0/force_ro

# 1. 写 BL2 + 精确字节读回校验
dd if=/tmp/mt7981-cmcc_rax3000m-emmc-bl2.bin of=/dev/mmcblk0boot0 bs=512 conv=fsync && sync && dd if=/dev/mmcblk0boot0 bs=1 count=216684 2>/dev/null | md5sum
# 预期：5b061eed5827146b0a14b774c3c57ab2

# 2. 写 FIP（4M FIP 会覆盖旧 p4 前 2MiB，旧 slot1 销毁，属正常）+ 读回校验
dd if=/tmp/mt7981-cmcc_rax3000m-emmc-fip.bin of=/dev/mmcblk0 bs=512 seek=13312 conv=fsync && sync && dd if=/dev/mmcblk0 bs=1 skip=6815744 count=589853 2>/dev/null | md5sum
# 预期：f1e0b2f1618857ad4e76c8e1b91e7214

# 3. 写 GPT + 读回校验
dd if=/tmp/mt7981-cmcc_rax3000m-emmc-gpt.bin of=/dev/mmcblk0 bs=512 count=34 conv=fsync && sync && dd if=/dev/mmcblk0 bs=512 count=34 2>/dev/null | md5sum
# 预期：e6ceec4b9d3e86ef538c8b45c1b6ffed

sync; reboot
```

> 坑2：读回校验必须用**精确字节数**（`bs=1 count=文件大小`）。按 512 扇区取整读回会带上文件尾部之后的旧数据，MD5 对不上——那不是写错，别慌着重写。

**进 U-Boot 刷固件**

- 重启后正常启动打不开刷机页是**正常现象**（kernel 分区是空的）。必须**断电、按住 Reset 插电、继续按住 5-10 秒**进恢复模式。
- 电脑有线网卡设静态 IP `192.168.1.100/24`（网关/DNS 可留空），浏览器开 `http://192.168.1.1`，应看到天灵 U-Boot 2022.07 的 FIRMWARE UPDATE 页面。
- 选择 `emmc-mtk` 的 sysupgrade 包点 Upload，等重启完成。刷后默认 192.168.1.1，root 无密码。
- eMMC 剩余约 55GB 为未分配空间，可刷后手动新建 ext4 分区挂载作下载/Docker/共享盘。

### 360T7 刷机步骤（实测）

1. LuCI → 系统 → 备份与升级 → 刷写固件，选主线 sysupgrade 包，**取消勾选保留配置**。回滚用的旧固件包请自行留存（本仓库 237 闭源 release 已删除，不再提供下载），刷坏可进 hanwckf U-Boot 网页回滚。
2. 刷后默认路由模式 192.168.1.1。改桥接 AP：
   ```sh
   uci set network.lan.ipaddr='192.168.1.2'   # 按自己网段改
   uci set network.lan.netmask='255.255.255.0'
   uci set network.lan.gateway='192.168.1.1'
   uci set network.lan.dns='192.168.1.1'
   uci set dhcp.lan.ignore='1'
   uci del network.wan
   uci del network.wan6
   uci commit network; uci commit dhcp
   reboot
   ```
3. **坑：WAN 口当 LAN 用**。删 wan 接口后 wan 口不在 br-lan 里，必须再加：
   ```sh
   uci add_list network.@device[0].ports='wan'
   uci commit network
   /etc/init.d/network restart
   ```
   主线 mt76 单 GMAC + MT7531 交换机，四口全通；237 闭源固件 wan 并入网桥会断网，做不到。
4. WiFi 默认 SSID `ImmortalWrt`、无密码、5G HE80。mt76 无线配置与 mtwifi 不兼容，**不能导入旧 wireless 配置**，手动重设 SSID/密码。
5. **ZeroTier 身份单独备份**：`/var/lib/zerotier-one/identity.secret` + `/etc/config/zerotier`。LuCI 配置备份 tar 里**不含** identity.secret，只靠它恢复会变成新节点。
6. ZeroTier 回程 masquerade 的 firewall include 必须带 `chain=srcnat`，否则 fw4 忽略并报错 `must specify 'chain'`：
   ```sh
   uci set firewall.zt_lan_masq=include
   uci set firewall.zt_lan_masq.type='nftables'
   uci set firewall.zt_lan_masq.path='/etc/zerotier-lan-masq.nft'
   uci set firewall.zt_lan_masq.position='chain-post'
   uci set firewall.zt_lan_masq.chain='srcnat'
   uci commit firewall; fw4 reload
   ```

### 固件选择判断（帖子不标分区时）

- RAX3000M：文件名带 `emmc-mtk` = 天灵单分区，可刷；带 `fit`、标注双分区/原厂分区 = 不可刷。
- 360T7：`sysupgrade.bin` = hanwckf 大分区布局，可刷；`sysupgrade.itb` = 官方 FIT 布局，不可刷。
- 拿不准就解包看 tar 内 `CONTROL` 文件的 `BOARD` 字段和分区定义，对上号再刷。

### 编译踩坑记录

- **libustream 冲突**：`libustream-openssl` 与 `libustream-mbedtls` 都想装 `/lib/libustream-ssl.so`，package/install 阶段 Error 255（包都编成功了，死在装配）。解法：luci-ssl 用 openssl 版（`luci-ssl-openssl`），去掉 libustream-mbedtls，全系统统一 openssl 变体。
- **matrix 并发互取消**：concurrency group 必须带 matrix 维度（如 `group: build-${{ matrix.device }}`），否则两个设备的 job 会互相取消。
- **修复合并一个 commit 再 push**：分开 push 会触发多轮重复编译，还会因各 run 用自己 commit 的并发规则导致取消逻辑混乱。
- 失败时把编译日志尾部通过 annotation / Release 资产公开，免得下载 artifact 还要登录。

### 桥接 AP 踩坑：bridger 与同 SSID 漫游（实测 2026-12-23）

**症状**：360T7 做桥接 AP，与主路由同 SSID。手机在 T7 WiFi 下访问 T7 有线口上的 NAS 正常；漫游回主路由 WiFi 后，NAS 的 OMV/OpenList/SMB 全部打不开，但两个路由器管理页都能开，NAS 本身、主路由 ping NAS 都正常。

**定位过程**：主路由抓包看到手机反复广播 ARP 问 NAS 的 MAC、无回复；T7 抓包看到 NAS 实际回复了 ARP，但回复到不了主路由。查 T7 的 tc 规则发现 bridger 残留 flower 规则：把发往手机 MAC 的流量重定向（mirred egress）到 T7 的 WiFi 口 `phy1-ap0`——手机漫游走后规则没更新，回复被送回旧位置。

**根因**：24.10 分支自带 bridger 为 2024.04.22 旧版，桥接加速规则在设备漫游后不失效。修复在上游主线，25.12 回移植尚在进行，且需要内核配套补丁，24.10 的 6.6 内核不具备。

**解法**：桥接 AP 不需要 bridger，停用禁用即可（无 LuCI 页面，在系统→启动项里，或命令行）：
```sh
/etc/init.d/bridger stop
/etc/init.d/bridger disable
tc filter del dev eth0 ingress   # 清残留规则
reboot                            # 清硬件 PPE 残留状态，只清规则不够
```

**验证结论**：硬件流量卸载（防火墙→通用设置）单独开启无此问题，可保留；软件流量卸载亦可保留。只关 bridger。等固件升 25.12 后再评估新版 bridger。

**附带记录**：改桥接 AP 时若临时把 wan 区域 input 改为 ACCEPT 以便 SSH，事后记得改回 REJECT（wan 接口删除后该区域不绑接口、不生效，但恢复默认更干净）。上行线插 WAN 口或任意 LAN 口等价，四口同桥。

### 237 闭源固件做桥接 AP 的坑（历史记录，release 已删除）

237（padavanonly mtwifi 闭源驱动）固件下，360T7 做桥接 AP 有个先天限制：**WAN 口没法当 LAN 用**，只有 3 个 LAN 口可用。原因：237 把 wan 定义在 eth1、lan1-3 定义在 eth0，双 GMAC 软件划分；主线 mt76 则是单 GMAC + MT7531 交换机（DSA），四口同桥。

实测失败记录（别再试）：
- 把 wan 加入 br-lan：eth0 转发直接断，关 HNAT、冷重启都救不回来。
- 运行时 `ip link set wan nomaster` 能瞬间恢复 ping，证明是网桥成员问题，不是硬件问题。
- 给 wan 口设与 lan 相同 MAC：四个口全死。**永远不要复制 MAC**。
- 切换 ethtool offload 开关：转发楔死，路由器内预设的回滚定时任务也救不回来，只能断电重启。**网络实验别指望机内回滚定时器，事先想好断电恢复路径。**

结论：要在 237 下用满四口无解；需要 WAN 口当 LAN（比如 NAS、播放器都要有线口），就刷主线 mt76 固件。本仓库 237 release 已删除，本地留有旧包的仅建议作回滚，新装直接用主线版。

### 华硕 RT-ACRH17 刷机记录（实测 2026-12-24）

**机型说明**：RT-ACRH17 是国行型号名，海外版叫 RT-AC42U，同一块板子（IPQ4019、256MB RAM、128MB NAND）。OpenWrt/ImmortalWrt 上游只有 `asus_rt-ac42u` 设备配置，没有单独的 acrh17 可选；本仓库 workflow `acrh17-ipq40xx` 选的就是 ac42u 配置。刷完 LuCI 型号显示 `ASUS RT-AC42U`、board 名 `asus,rt-ac42u`，属正常。**以后升级认准 ac42u 命名的固件**，board 名统一后 LuCI 可直接刷；反之刷回 acrh17 命名的旧分支固件会再次被名字拦截。

**固件信息**

| 版本 | 文件 | 大小 | sha256 |
|---|---|---|---|
| 2026-12-23 首刷版（无 Tailscale，已实测刷机） | `immortalwrt-ipq40xx-generic-asus_rt-ac42u-squashfs-sysupgrade.bin` | 35.5MiB | `8316dc9daeca3a75aa2eab6a93afb950730145a416fd1310d6160fabc34e4e42` |
| 2026-12-24 Tailscale 版（release `acrh17-asus_rt-ac42u-2026.12.24-1852`，已编译核对、待刷机验证） | 同上 | 41.7MiB | `88bcc726ac6fed8854a014e7ddbe7055a118067be562a3e391a1cd985437fa66` |

- ImmortalWrt 24.10，内核 6.6.159；overlay 共 37MB、可用约 35MB（UBI 里 linux/linux2/jffs2 保留卷占空间，比预估少，别塞大文件）
- 插件：HomeProxy + sing-box 1.12.25、ZeroTier 1.14.1、MosDNS 5.3.3（无 LuCI）、banip、vlmcsd、UPnP、DDNS、ttyd、EQoS、watchcat、wrtbwmon、Samba4、Vantage/Argon 主题、LuCI 中文。无 OpenClash、无 SmartDNS。2026-12-24 版起另编入 Tailscale 1.80.3（固件 +6.1MiB，overlay 预计缩至约 31MB 总量，未实测）：从首刷版同线路升级可保留配置刷（board 名已统一为 ac42u）；刷后 tailscaled 会自启但未登录，尽快 `tailscale up` 登录或停用服务，登录后把 `/etc/tailscale/` 追加进 `/etc/sysupgrade.conf` 以免升级丢登录状态；256MB RAM 下不要 HomeProxy + ZeroTier + Tailscale 三者同时满载
- ⚠️ Samba4 / HomeProxy / MosDNS / UPnP 在本固件里**默认启用但未配置**，不用就手动停用禁用，别裸奔

**从旧 LEDE（board 名 `asus,rt-acrh17`）刷入的坑**

LuCI 上传会直接拒绝：「不支持所上传的映像文件格式」。两个原因叠加：① 镜像元数据 `supported_devices` 只写了 `asus,rt-ac42u`，与旧固件 board 名对不上；② compat_version 1.1，旧固件 swconfig → 新固件 DSA，**配置不能迁移，必须清配置**（保留配置勾了也没用，勾选状态下更不能刷）。

实测可行的刷法（SSH 强制刷，刷前务必核对）：

1. 备份：`sysupgrade -b` 全配置备份 + **ZeroTier 身份单独备份**（`identity.secret`/`identity.public`/`networks.d/`，配置 tar 不含身份）。记下 WAN 拨号账号密码、WiFi SSID/密码、原 LAN 网段——清配置后全靠手填，WAN 填不上就没网、远程也进不去。
2. 电脑**有线**接 LAN 口（新固件 WiFi 默认是开放 SSID，首次配置走有线最稳；固件文件本身无线上传也行，但刷完配置必须有线）。scp 传固件到路由器 `/tmp/`，**在路由器上验 sha256** 与上表一致才继续。坑：经 VPN/Tailscale 远程传 37MB 可能慢到超时、文件残缺，局域网直传几秒钟；`-F` 会跳过全部镜像检查，哈希没验对绝不能执行。
3. 执行 `sysupgrade -n -F /tmp/immortalwrt-ipq40xx-generic-asus_rt-ac42u-squashfs-sysupgrade.bin`（`-n` 清配置，`-F` 跳过 board 名检查）。日志会提示 device not supported + `--force given - will update anyway`，随后断开所有会话，属正常。等 3–5 分钟不要断电。
4. 刷后默认 192.168.1.1、root 无密码，立即设密码。恢复顺序：先 WAN（PPPoE 填账号密码，确认能上网）→ WiFi（实测 2.4G 信道 6/HT20、5G 信道 149/VHT80、国家 US、功率 30dBm、WPA2 均可拉满）→ **LAN IP 最后改**，改时用「保存并应用」下拉里的 **Apply unchecked（不检查应用）**，否则 LuCI 回滚计时可能把改动撤销；改完页面断开正常，电脑重新获取 IP 后用新地址登录。

**OpBoot 不受影响，救砖通道保留**

sysupgrade 只重写 mtd1 `UBI_DEV` 内的 linux/rootfs/rootfs_data 等卷，**不动 mtd0 Bootloader（OpBoot）**，Factory/Factory2/nvram 卷也不删，无线校准保留。万一新固件起不来：断电 → 按住 WPS 键通电 → 指示灯闪烁 4 次松开 → 电脑静态 IP `192.168.1.2/24` 有线接 LAN → 浏览器 `http://192.168.1.1` 进 OpBoot 页面重新上传固件。不要往 Bootloader 分区刷任何东西。

**ZeroTier 身份恢复（新版包配置格式已变）**

新版 zerotier 包是 `global`/`network` 两段式配置，与旧版 `sample_config` 格式不兼容，旧 `/etc/config/zerotier` 不能直接拷。实测做法：身份文件放持久目录 `/etc/zerotier/`（`/var/lib/zerotier-one` 是 tmpfs，重启即丢），uci 里设 `zerotier.global.config_path='/etc/zerotier'`、`enabled=1`，network 段填网络 ID 并开 `fw_allow_input/fw_allow_forward/fw_allow_masq`。注意初始化脚本会把 identity.secret 内容同步进 uci 配置，**之后所有配置备份都含 ZeroTier 密钥**，按密码文件保管。再把 `/etc/zerotier/` 追加进 `/etc/sysupgrade.conf`，以后 `sysupgrade -b` 备份就自动带上身份。

本机做网关时**不需要** 360T7 那种回程 masquerade：LAN 设备回包走网关本机，路由齐全即可（ZeroTier 托管路由两边 LAN 互指）。T7 需要是因为它是桥接 AP、不是网关，回包会走没有 ZeroTier 路由的主路由。

**重启验证（实测）**：重启约 40 秒系统起来，PPPoE 自动重拨、WiFi 双频自动恢复、ZeroTier 同节点 ID/同 IP 自动上线。刚开机头一分钟 ping 对端局域网可能全丢包，是 ZeroTier 对等路径重新建立的收敛过程，等一分钟自愈，不是故障。
