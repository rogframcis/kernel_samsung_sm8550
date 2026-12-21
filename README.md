# kernel_samsung_sm8550

面向骁龙 8 Gen 2（SM8550）三星设备的自定义 GKI 内核，基于 Google ACK `android13-5.15`（`5.15.224` / KMI `8`），仅支持 **KernelSU 官方 LKM**。

## 支持机型

| 系列 | 型号 | 代号 |
| :--- | :--- | :--- |
| Galaxy S23 / S23+ / S23 Ultra | SM-S911 / S916 / S918 | `dm1q` / `dm2q` / `dm3q` |
| Galaxy Z Fold5 / Z Flip5 | SM-F946 / F731 | `q5q` / `b5q` |
| Galaxy Tab S9 / S9+ / S9 Ultra | SM-X71x / X81x / X91x | `gts9*` / `gts9p*` / `gts9u*` |

## 主要特性

- **官方 KernelSU LKM**：保留 `KPROBES` / `KRETPROBES` / `KALLSYMS` / `KALLSYMS_ALL`，不内置 Root（显式禁用 `KSU` / `KSU_SUSFS` / `ZEROMOUNT` / `KPM`），刷入后配合官方 KernelSU 管理器使用。
- **KABI 严格对齐**：显式禁用 `SYSVIPC`、`POSIX_MQUEUE`、`IPC_NS`、`PID_NS`、`DEVTMPFS`、`NTSYNC`，避免改变 `struct task_struct` 布局导致 vendor 模块加载失败或卡二屏重启；内置空 `.scmversion` 移除版本号末尾 `+`。
- **Type-C DAC 兼容**：包含 `xhci_hcd` ABI 修复，确保与三星原厂模块正常协同。
- **Re:Kernel 11.6**：Generic Netlink 通信（禁用旧 netlink 与 network hook），配合墓碑/冻结器使用。
- **Baseband-guard（LSM）**：基带分区写保护（`BBG_BLOCK_BOOT` / `BBG_BLOCK_RECOVERY` 关闭）。
- **原生内联 UID 优先级过滤**：`build/features/prio_uid_filter.patch` 直接内联于 `kernel/sys.c` 与 `block/ioprio.c`，限制跨应用用户优先级查询，无需外置模块。
- **性能优化与精简**：启用 `ThinLTO`、`HUGEPAGE_POOL`、`ZRAM` 默认 `lz4`；已移除 `yucca_fast_charge`、`ntsync`、`Droidspaces` 等非必要特性，CI 工作流也已移除实验性的 `dm3q-airdrop` 编译步骤。
- **网络与文件系统**：默认 `FQ + BBR`、`IPv6 NAT`、`ipset`（含 `xt_set`）、`xt_HL`、`NTFS3`（含 LZX/XPRESS）、`TMPFS` ACL / xattr / inode64。

## 编译与刷入

工具链：`clang-r450784e`（GitHub Actions 会自动拉取预编译工具链与 AnyKernel3）。

```bash
./build.sh lkm --pack
```

产物位于 `out/lkm/`：
- `SM8550_LKM_*.zip`：AnyKernel3 卡刷包
- `SM8550_LKM_*_boot.img`：三星 v4 `boot.img`（可直接刷入 `boot` 分区）

也可以在 GitHub Actions 中手动触发 **Build SM8550 LKM Kernel**，勾选 `create_release` 自动发布 Release。

## 致谢

- Linux Kernel / Google Android Common Kernel (`android13-5.15`) / Samsung Open Source
- 预编译工具链：[`yucca-a/sm8550-toolchain`](https://github.com/yucca-a/sm8550-toolchain)
- 打包工具：[`fei-ke/AnyKernel3`](https://github.com/fei-ke/AnyKernel3)（`s25` 分支）
- UID 优先级过滤规则参考：[`aerath-stuff/fgetpriority`](https://github.com/aerath-stuff/fgetpriority)

## 许可

遵循 Linux 内核原协议 `GPL-2.0 WITH Linux-syscall-note`（详见 [COPYING](COPYING) 与各源文件版权头）。
