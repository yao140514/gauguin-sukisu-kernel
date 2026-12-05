# SukiSU-Nova v3.0.0 (builtin) + SUSFS 2.3.0 + NTFS3 — Redmi Note 9 Pro (gauguin)

Redmi Note 9 Pro（gauguin / gauguinpro / gauguininpro，SM7125）LineageOS 24.0（Android 17）内核，Linux 4.19.325 非 GKI。

- `android_kernel_xiaomi_gauguin/`：完整修改后内核源码（SukiSU-Nova v3.0.0 builtin 驱动 + SUSFS 2.3.0 + NTFS3）
- `docs/`：编译方法与踩坑记录
- `scripts/`：boot.img 打包工具
- `patches/`：内核侧集成补丁
- 预编译产物（boot 镜像 / 管理器）见 Releases

## 分支说明

- `main` / `los24`：LineageOS 24.0 + SukiSU-Nova v3.0.0（builtin）+ SUSFS 2.3.0 + NTFS3
- `los23`：LineageOS 23.2 + SukiSU-Ultra v4.2.0 + SUSFS 2.3.0 + KPM（旧版，完整保留）

> 注意：未采用 `builtin-new`（unity build 重构版）。其 selinux_hide / avc_spoof 在 4.19 上通过
> kprobe 与内核指令改写 hook SELinux 审计路径，实测进系统后自动重启。`builtin` 与验证稳定的
> 4.2.1 同架构，4.19 上 `selinux_hide` 自动跳过。

## 编译

```sh
cd android_kernel_xiaomi_gauguin
export PATH=/usr/lib/llvm-14/bin:$PATH
make O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 olddefconfig
make O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 -j18 Image dtbs
```

产物：`out/arch/arm64/boot/Image`

## 功能

- SukiSU-Nova 内置（KSU v3.0.0）
- ADB Root
- SUSFS 全部子项：SUS_PATH、SUS_MOUNT、SUS_KSTAT、SPOOF_UNAME、ENABLE_LOG、
  HIDE_KSU_SUSFS_SYMBOLS、SPOOF_CMDLINE_OR_BOOTCONFIG、OPEN_REDIRECT、SUS_MAP、PRIORITY_UID_FILTER
- NTFS3（从 Linux 5.15 移植）
- KPM：配置开启，但上游仅支持 Linux 5.10+，4.19 上不可用

## 许可

GPL-2.0（内核本体与 KernelSU/SukiSU 驱动均为 GPL-2.0）
