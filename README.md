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

## 实测记录（2026-12-23，两台均已刷机成功）

### 主线版固件信息

| 机型 | 文件 | 大小 | sha256 |
|---|---|---|---|
| 360T7 | `immortalwrt-mediatek-filogic-qihoo_360t7-squashfs-sysupgrade.bin` | 39.7MB | `1fe20e87e3dc010111f373048945da1a7ef489fadeb2b4195b713a1fc361dc53` |
| RAX3000M eMMC | `immortalwrt-mediatek-filogic-cmcc_rax3000m-emmc-mtk-squashfs-sysupgrade.bin` | 71.1MB | `1fd32928aedbbc9f986e55ee373a88b31996498625dd6e60245d18ff23bd620c` |

- 默认地址：192.168.1.1，root 无密码（首次登录立即设置）
- overlay 可用空间：T7 约 52MB；RAX3000M 共 531MB、可用 472MB
- 两台共有插件：HomeProxy + sing-box 1.12.25、ZeroTier 1.14.1、Tailscale 1.80.3（无 LuCI 界面，`tailscale up` 登录）、MosDNS 5.3.3（无 LuCI 界面）、banip、vlmcsd、UPnP、DDNS、ttyd、autoreboot、wrtbwmon、EQoS、watchcat、Vantage + Argon 主题、LuCI 中文
- RAX3000M 独有：OpenClash、Lucky、Samba4、DiskMan、USB 存储驱动
- T7 无 OpenClash（空间考虑）；两台均无 SmartDNS（与 MosDNS 功能重复）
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

1. LuCI → 系统 → 备份与升级 → 刷写固件，选主线 sysupgrade 包，**取消勾选保留配置**。237 闭源固件包留在电脑上，刷坏可进 hanwckf U-Boot 网页回滚。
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

### 237 闭源固件做桥接 AP 的坑（实测 2026-12）

237（padavanonly mtwifi 闭源驱动）固件下，360T7 做桥接 AP 有个先天限制：**WAN 口没法当 LAN 用**，只有 3 个 LAN 口可用。原因：237 把 wan 定义在 eth1、lan1-3 定义在 eth0，双 GMAC 软件划分；主线 mt76 则是单 GMAC + MT7531 交换机（DSA），四口同桥。

实测失败记录（别再试）：
- 把 wan 加入 br-lan：eth0 转发直接断，关 HNAT、冷重启都救不回来。
- 运行时 `ip link set wan nomaster` 能瞬间恢复 ping，证明是网桥成员问题，不是硬件问题。
- 给 wan 口设与 lan 相同 MAC：四个口全死。**永远不要复制 MAC**。
- 切换 ethtool offload 开关：转发楔死，路由器内预设的回滚定时任务也救不回来，只能断电重启。**网络实验别指望机内回滚定时器，事先想好断电恢复路径。**

结论：要在 237 下用满四口无解；需要 WAN 口当 LAN（比如 NAS、播放器都要有线口），就刷主线 mt76 固件。237 包留作回滚即可。
