# PonWrt ZN504XG-D（an7581）更新说明

## 本次更新（对比 v2026.12.08-0031）

上游 `pbs05/ponwrt@master` 从 `cf5b72a8` 同步到 **`c2dec6df`**（1,303 个提交，12-08 → 12-22；其中 12-19 合入 ImmortalWrt master，内核 **6.18.60 → 6.18.67**）。

### 内核 / 网络（6.18.67）

- **Airoha 加速**：`airoha-en7581-npu-firmware` NPU 固件 `20261019-r1 → 20261124-r4`；NPU mailbox 元数据先发布再敲门铃（#133）；QDMA 中断分散（#146）、按 RAM 缩放 socket 缓冲（#147）、PSE reservation 重读、busy ring 保留 TX 帧并计丢包（#65）；PPE 按方向学习 DS 字段（#37）；PON classifier 表异步回收（#48）。
- **6.18.67 修**：bridge flow offload 用 switchdev tagging flag；mtk_eth_soc RX DMA 地址修复与 WED rx buffer 双释放回移；BBRv3 刷新（TCP collapse accounting，`kmod-tcp-bbr` 随内核 r1）。
- **AN7581 平台**：Serdes 端口接到 SCU PHY provider、USB PHY binding 补丁、I2C 用 Airoha 兼容（AN7581/AN7583）、backport PCM 声卡驱动、EN7581 温控传感器 + IRQ 顺序修复。
- `kmod-nft-fullcone` 6.18.67 重编（r4）；`kmod-airoha-xpon` r72、`kmod-airoha-pon-frontend` r14。

### 用户态（本次 manifest 无增删包，共 209 项，以下为版本变化）

| 包 | 旧 | 新 |
| --- | --- | --- |
| luci / luci-base 等 | 26.341.31641~f510ed8 | **26.349.10252~5ee584a** |
| luci-i18n-pon-zh-cn | 26.320.42912~a903fcc | **26.353.41967~c5c145a** |
| tailscale | 1.104.6-r1 | **1.106.4-r1** |
| dropbear | 2026.94-r3 | 2026.95-r1 |
| dnsmasq-full | 2.93-r12 | 2.93-r21 |
| firewall4 | 2026.10.29~e6f600c4-r2 | 2026.11.08~3722eadc-r2 |
| busybox | 1.38.0-r4 | 1.38.0-r7 |
| openssl | 3.5.9-r2 | 3.5.10-r1 |
| ppp / ppp-mod-pppoe | 2.5.4-r7 | 2.5.5-r2 |
| netifd | 2026.10.28~a1e39a45-r1 | 2026.12.12~9cc9a5aa-r1 |
| procd / procd-seccomp / procd-ujail | 2026.11.03~fb611687-r1 | 2026.12.09~bcbe3eda-r1 |
| ucode / libucode | 2026.10.28~dfc64d41-r1 | 2026.12.13~fda347dd-r1 |
| ubus / ubusd | 2026.10.28~db20eff5-r1 | 2026.11.23~faa929a7-r1 |
| uci / libuci | 2025.12.02~66127cd7-r1 | 2026.03.12~74f6277a-r1 |
| uhttpd | 2026.10.19~ca796d7d-r1 | 2026.11.05~93b05e0b-r2 |
| luci-app-pon | 0.1.0-r3 | 0.1.0-r6 |
| mtd | 29 | 30 |
| odhcp6c | 2026.06.27~10a52220-r4 | 2026.12.11~3f071959-r1 |
| odhcpd-ipv6only | 2026.10.28~26aa64a0-r1 | 2026.12.05~d9dd1aa8-r2 |
| libiwinfo | 2026.05.26~66bdd1a0-r1 | 2026.12.08~1bf55667-r1 |
| libpcap1 | 1.10.7-r1 | 1.11.1-r1 |
| libubox / libubus（改名） | 20261103 / 20261028 | 20261127 / 20261123 |
| util-linux 系列（blkid/mount/uuid/smartcols） | 2.42.2-r1 | 2.42.4-r1 |
| gcc 运行库（libgcc1 / libatomic1） | 14.4.0-r5 | 15.3.0-r5 |
| fstools / getrandom / logd / ubox | — | 2026.11~12 新版（getrandom/logd/ubox 2026.12.12） |
| iperf3 / libiperf3 | 3.22.1-r1 | 3.22.1-r3 |
| apk-openssl | 3.0.5-r4 | 3.0.5-r5 |
| rpcd-mod-luci | 20261205-r1 | 20261212-r1 |
| uboot-envtools | 2026.10-r2 | 2026.10-r8 |
| ttyd | 1.7.7-r1 | 1.7.7-r2 |

### fork 自身（CI）

- 启用 ccache（`CONFIG_DEVEL` / `CONFIG_CCACHE`，按 target+配置哈希缓存 `.ccache`），构建结束打印统计。
- `buildinfo.txt` 镜像列表由 `out/*.bin` 改为 `out/*.itb`（原来永远为空）。

### 不变的配置（ZN504XG-D 附加包）

`luci-app-ttyd` / `luci-app-sqm` / `luci-app-wol` / `luci-app-upnp` + `miniupnpd-nftables` / `luci-theme-maofan` + `luci-app-maofan` + `maofan-data` + `maofan-stun` (1.2.0-r1) / `luci-app-tailscale-community` + `tailscale` / `lucky 3.5.0-r1`，共 209 个包。
