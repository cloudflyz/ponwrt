# MaoFan 主题套件（vendored）

- 上游：https://github.com/huladabang/luci-theme-maofan
- 版本：1.2.0
- 引入 commit：`938b93a515b83aab98c50393a21174984af80de6`（2026-12-07）
- 许可证：Apache-2.0（见 `LICENSE` / `NOTICE`）

## 本地改动

1. `luci-theme-maofan/root/etc/uci-defaults/30-luci-theme-maofan`
   上游只注册主题、由 `install.sh` 负责切换；固件首次启动需要直接启用，
   因此改为「首次安装（主题条目不存在）时设为默认」，升级/已有选择不覆盖。
   行为与原先 Vantage 主题的 uci-defaults 一致。

## 包选择（configs/zn504-extra.config）

```
CONFIG_PACKAGE_luci-theme-maofan=y
CONFIG_PACKAGE_luci-app-maofan=y
CONFIG_PACKAGE_maofan-data=y
CONFIG_PACKAGE_maofan-stun=y
```

`maofan-stun` 是自带纯 C 的 RFC 5780 NAT 探测工具，供仪表盘 NAT 检测使用；
`nlbwmon` 未引入（保持原固件包集不变）。
