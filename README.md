<img src="https://avatars.githubusercontent.com/u/53193414?s=200&v=4" alt="ImmortalWrt logo" width="120" height="120" align="right">

# ZWRT · STAR SG350H 定制分支

上游 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的 SG350H 专用分支，基于 ImmortalWrt `v25.12.1` 与 **Linux 7.3.7**（ZX279133 双核 Cortex-A53）。只保留经实机验证的差异化改动，其余全部跟随上游，不做多余分支维护。

- 本分支基线：`b1825ccb`
- 产物：`squashfs-sysupgrade.bin` / `initramfs.itb`
- 发布：滚动覆盖 [`sg350h-custom`](https://github.com/xiaodandaodao/ZWRT/releases/tag/sg350h-custom)

---

## 我们的方案

### 1. lan4 作 WAN，匹配 NPU 固定端口

SG350H 的 NPU 硬件转发把 `active_wan_port` 固定为 4（`wan` = SMAC3 / HW port 4）。WAN 必须落在 lan4，否则 flowtable 装上后无法命中快路径。

| 端口 | 角色 | 说明 |
| :--- | :--- | :--- |
| `lan1` | LAN，2.5G | GPY211C，加入 `br-lan` |
| `lan2` / `lan3` | LAN，1G | 加入 `br-lan` |
| `lan4` | WAN | 独立三层口，默认 DHCP client |

- 管理地址 `192.168.10.1/24`，DHCP 服务开启
- root 密码 `password`（上游 `config_generate` 默认值，首次登录请立即修改）
- 现场改 PPPoE 直拨：LuCI → 网络 → 接口 → WAN → 协议改为 PPPoE，无需改固件

### 2. 首次启动一次性生效，不覆盖用户配置

`target/linux/zte/zx279133/base-files/etc/uci-defaults/99-sg350h-network` 仅在首次启动执行，完成后在 `/etc/config/system` 写入 `sg350h_network=1` 标记。之后 `sysupgrade -c` 保留配置刷机不会重写 `network` / `firewall`，用户自定义的 IP、PPPoE 账号、端口角色全部保留。

改写 `br-lan` 时复用 `02_network` 已生成的 device 段原地改 `ports`，不新建第二个 `br-lan` device，避免 netifd 出现重复设备。

### 3. 移除 luci-app-prism

上游 prism 整包体积偏大（仅 `cn_ipv4.txt` 就 8788 行），且与 flowproxy / dae 的分流能力重叠。本分支整包删除，分流按需选装 `luci-app-flowproxy` 或 `dae`。

### 4. 保持 NPU 硬件转发开启

`flow_offloading=1` / `flow_offloading_hw=1` 为默认，保留上游完整补丁链（406 多口 WAN、420 PON、428 Wi-Fi WOE、D-13 v2 二层桥等）。

> **刷机前注意**：`hw=1` 在旧基线（≤ `r0-f3c622f`）上曾出现 flowtable 装上 `flags offload` 后静默丢包，根因是 NPU 快路径与 l2br 组合。上游 12-04 的 `2768eb4`（SSCH 8 队列）与 `3e45cfdc`（D-13 v2 桥卸载泛化）之后路径已变化，**本分支自建产物尚未完成 `hw=1` 对等复测**，建议先小流量验证再切主路由。

---

## 实测参考

SG350H 实机，NPU 硬件转发开启、flowtable 命中：

| 场景 | 结果 |
| :--- | :--- |
| 局域网 A/B 吞吐 | 下载 7.2 MB/s，上传 2.71 MB/s，硬件卸载 8–12 流 |
| 真实网盘下载 | 峰值 62 MB/s（≈500 Mbps），CPU < 5%，58 条硬件流 |
| 代理回程 | TPROXY 回程同样命中 `hw_mask=3` |

> 上述数据采集自 2026-12-04 的第三方构建 `r38452-dc1a97f6c1`，用于确认 SG350H 硬件转发链路本身可用；本分支自建产物的对等复测待补。

---

## 构建

**自动构建**：push 到 `master`（命中 `target/linux/zte/**` 等路径）或手动 `workflow_dispatch`，产物滚动发布到 `sg350h-custom` release。

**本地编译**（Debian / Ubuntu）：

```bash
./scripts/feeds update -a && ./scripts/feeds install -a

cat > .config <<'EOF'
CONFIG_TARGET_zte=y
CONFIG_TARGET_zte_zx279133=y
CONFIG_TARGET_zte_zx279133_DEVICE_star_sg350h=y
CONFIG_CCACHE=y
EOF

make defconfig
make download -j$(nproc)
make -j$(nproc)
```

产物位于 `bin/targets/zte/zx279133/`。宿主机依赖见上游 README。

---

## 上游同步

本分支仅保留 3 个自有提交（网络默认、删 prism、CI），其余全部来自上游 rebase。刷机前建议核对 `git log upstream/master` 是否引入新的 flowtable / NPU 调度改动。

---

## 致谢与许可

基于 [OpenWrt](https://openwrt.org/)、[ImmortalWrt](https://github.com/immortalwrt/immortalwrt) 与 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 构建。遵循 GPL-2.0-only 及各软件包对应许可证。

其他机型支持、完整插件清单与 TTL 刷机教程见上游 [`docs/README.md`](docs/README.md)。
