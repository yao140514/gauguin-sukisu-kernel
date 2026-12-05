# LineageOS 24.0 + SukiSU-Nova v3.0.0 (builtin) + SUSFS 2.3.0 — gauguin 构建说明

Redmi Note 9 Pro 5G（gauguin / SM7225，bengal 平台）
LineageOS 24.0（Android 17），Linux 4.19.325 非 GKI。

## 组成

| 组件 | 版本/说明 |
|---|---|
| 源码基线 | android_kernel_xiaomi_gauguin lineage-24.0，4.19.325 |
| Root 方案 | SukiSU-Nova `builtin` 分支 v3.0.0（commit 4bec532d），内置模式 |
| SUSFS | susfs4ksu 2.3.0 完整 4.19 补丁 |
| NTFS3 | 从 Linux 5.15 移植的 NTFS3 驱动 |
| 管理器 | SukiSU Nova v3.0.0（com.sukisu.nova） |

## 与 LOS23 版本的区别

- LOS23 分支（`los23`）：SukiSU-Ultra v4.2.0 + SUSFS 2.3.0 + KPM，LineageOS 23.2
- LOS24（本分支）：SukiSU-Nova v3.0.0 builtin + SUSFS 2.3.0 + NTFS3，LineageOS 24.0
- 未采用 `builtin-new`（unity build 重构版）：其 selinux_hide / avc_spoof 在 4.19 上会通过
  kprobe 与指令改写 hook SELinux 审计路径，实测进系统后自动重启；`builtin` 与已验证稳定的
  4.2.1 同架构，`selinux_hide` 自带 `#if >= 5.10` 保护。

## 启用的功能

- CONFIG_KSU=y（内置）
- CONFIG_KSU_FEATURE_ADBROOT=y
- CONFIG_KSU_SUSFS=y 及全部子项：
  SUS_PATH、SUS_MOUNT、SUS_KSTAT、SPOOF_UNAME、ENABLE_LOG、HIDE_KSU_SUSFS_SYMBOLS、
  SPOOF_CMDLINE_OR_BOOTCONFIG、OPEN_REDIRECT、SUS_MAP、PRIORITY_UID_FILTER
- CONFIG_KPM=y（配置开启；SukiSU-Nova 仅 5.10+ 编译 KPM，4.19 自动排除，不可用）

## 4.19 兼容适配

1. `KernelSU/kernel/kernel_includes.h`：`linux/static_call.h` 改为 `#if LINUX_VERSION_CODE >= 5.10` 条件包含。
2. `KernelSU/kernel/extension/kpm/kpm.c`：`access_ok` 4.19 为三参数宏，使用 `access_ok(VERIFY_WRITE, ...)`。
3. `KernelSU/kernel/selinux/rules.c`：`pol` / `old_pol` 加 `__maybe_unused`。
4. `KernelSU/kernel/extension/cpu_spoof.c`：`curr_clocksource` 段用 `#if >= 5.1` 包裹。
5. `fs/susfs.c`：为 SukiSU-Nova 引用的新 SUSFS 接口提供 inert 空实现
   （`susfs_add_sus_type`、`susfs_add_sus_avd_allowed_by_type`）。
6. `fs/susfs.c`：保留 4.19 的 `ksu_selinux_hide_running` / `fake_status` /
   `fake_status_initialize_key` / `initialize_fake_status` stub（SUSFS selinuxfs 需要）。

内核侧完整改动见 `patches/kernel-integration-los24.patch`（SUSFS + NTFS3 + vermagic + KSU 挂接）。

## 编译环境

- WSL2 Ubuntu 22.04（18 核）
- clang/LLVM 14（`/usr/lib/llvm-14/bin`）
- make、flex、bison、bc、libssl-dev、libelf-dev、cpio

## 编译命令

```sh
cd android_kernel_xiaomi_gauguin
export PATH=/usr/lib/llvm-14/bin:$PATH
make O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 olddefconfig
make O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 -j18 Image dtbs
```

产物：`out/arch/arm64/boot/Image`

## boot.img 打包

- header v2，page size 4096，header_size 1660，os_version 0x220001aa
- kernel_offset 0x00008000，ramdisk_offset 0x01000000，dtb_offset 0x01f00000
- ramdisk 与 dtb 直接复用原厂 boot.img
- cmdline：
  `androidboot.hardware=qcom androidboot.memcg=1 lpm_levels.sleep_disabled=1 msm_rtb.filter=0x237 service_locator.enable=1 androidboot.usbcontroller=a600000.dwc3 swiotlb=2048 cgroup.memory=nokmem,nosocket loop.max_part=7 androidboot.init_fatal_reboot_target=recovery`
- 镜像需填充到 128MB（134217728 字节）以对齐 boot 分区

打包工具见 `scripts/bootimg_tool.py`。

## 刷入

```sh
fastboot flash boot boot-sukisu-nova-builtin.img
fastboot reboot
```

开机后安装 SukiSU Nova 管理器（Releases 提供 APK）。

## 已知限制

- KPM 在 4.19 上不可用（上游限制：仅 5.10+）。
- SUSFS 2.3.0 缺少新版 `SUS_PATH_UID_FILTER` 的按应用过滤 / sepolicy 类型隐藏接口，
  已用空实现兼容，其余 SUSFS 功能正常。
