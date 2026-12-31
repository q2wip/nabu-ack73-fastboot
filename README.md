# nabu ACK 7.3.2 / crDroid Android 17 fastboot 刷机包

适用于小米平板 5（`nabu` / `nabu_ack73`）的完整 fastboot 一键刷入包，基于 **S143 完整构建**：设备树 `e245210`、集成内核 `397de130eda1`、vendor `630b7394`。

## 下载

前往 [Releases](../../releases/latest) 下载 `nabu-ack73-S144-full-fastboot.zip`（1,701,734,301 B，约 1.58 GiB）。

- SHA-256：`a7076c39ca8a3e2262354578e07dcdcf1b29f38b36074ff1a0f517cd57aa1f05`
- 校验文件：`nabu-ack73-S144-full-fastboot.zip.sha256`

旧版 S130 包保留在历史 Release `s130-20261231`。

## 更新内容与修复的问题（相对 S130 包）

本包基于 **S143 完整构建**（设备树 `2cd37b0` → `e245210`；集成内核 `397de130eda1` 不变；vendor `630b7394` 不变），全部 10 个分区镜像改为 S143 构建产物，不再是实机旧快照；`system/system_ext/product` 从 2026-12-22 实机镜像更新为 2026-12-31 构建，`vendor/odm/boot/dtbo/vendor_boot/vbmeta/vbmeta_system` 同步更新。

主要修复与更新：

1. **B 槽无法启动（S141 零 dtbo）**：原 `prebuilt/dtbo-m3.img` 含 13 个 generic sm8150 overlay，B 槽拿到真实 dtbo 后与 ACK 7.3 单一完整 DTB 冲突，启动约 5.5 s 掉回 fastboot。改为 4 KiB 全 0 + AVB footer 补齐 32 MiB，B 槽可正常启动。
2. **Android 侧 bootctl HAL 失效（S143 service override）**：S139 用 bind-mount 覆盖 stock `android.hardware.boot-service.qti`，但目标 `hal_bootctl_default_exec` 属 `exec_type`，SELinux `domain.te` neverallow `mounton`，mount 被拒，Android 仍运行 stock legacy-sg HAL（mainline 内核无 `/dev/sg*`，只有 `/dev/ufs-bsg0`）。改为 `init.nabu-ack73.rc` override `service vendor.boot-qti` 直接执行 `_nabu` BSG HAL；已实机验证 `vendor.boot-qti` 运行 `_nabu`、`IBootControl AIDL service running`、无 mounton AVC，Android 内 OTA/切槽链路恢复。
3. **recovery 切槽失败（S137/S138/S139）**：补 bootctl HAL UFS sysfs SELinux 权限，并在 `vendor_boot` recovery ramdisk 用 BSG prebuilt 覆盖 recovery HAL，sideload 切槽成功。
4. **擦除 userdata 后 WiFi/传感器/Modem 异常（S135 DSP 运行时目录）**：init 在 `post-fs-data` 预建 `/data/vendor/{rmtfs,tmp,hexagonrpcd-root}` 并 `restorecon` 为 `vendor_nabu_dsp_data_file`，避免 `vendor_qti_init_shell` mkdir 被 SELinux 拒绝导致 rmtfs/modem crash loop、无 `wlan0`、传感器配置复制失败；已删除目录重启实测可自动重建。
5. **测试 ADB 公钥清理（S127/S129/S136）**：`product.img` 移除 `/etc/security/adb_keys` 测试公钥（`882d4400…` 不存在）；`vendor_boot.img` 为无测试 key 的清理重建版本，保留 recovery 显示/触控修复。
6. **随 S143 构建同步更新**：S135/S136 完整重建后的 system/system_ext/product；S139 recovery BSG HAL；vbmeta/vbmeta_system 重新签名并与 S143 镜像匹配（打包补零到 128 KiB）；`super_empty.img` 保持 `566bc603…`。
7. **OTA 流程恢复可用**：S143 vendor 修复后 Android 侧 `IBootControl` 正常，可直接走 OTA 流程；fastboot 包与 OTA 二选一即可。

## 包内容

10 个分区镜像 + `super_empty.img` + 一键刷入脚本（`flash-all.sh` / `flash-all.bat`）+ `SHA256SUMS` + `README.md` + `SOURCE-INFO.txt`：

| 阶段 | 分区镜像 |
| --- | --- |
| bootloader | `boot.img`、`dtbo.img`（S141 零 dtbo）、`vendor_boot.img`（S139 recovery BSG HAL）、`vbmeta.img`、`vbmeta_system.img`（补零至 128 KiB） |
| fastbootd | `system.img`、`system_ext.img`、`product.img`（无测试 ADB 公钥）、`odm.img`、`vendor.img`（含 S143 BSG bootctl service override） |
| super | `super_empty.img`（`566bc603…`，`fastboot wipe-super` 重建动态分区表） |

全部镜像来自 S143 完整 `m -j4 bacon` 构建产物（2026-12-31 19:21 CST），不是实机旧快照；`system/system_ext/product` 为构建输出的 Android sparse 镜像。`vbmeta`/`vbmeta_system` 构建输出 65536 B，打包时补零到 131072 B 匹配分区，AVB 签名仍通过校验。

`boot.img` 为标准镜像（不含 KernelSU）；S143 `boot-ksu-128.img`（`9d8337f2…`）未打入本包，需要 root 时单独刷 `boot_<slot>`。

## 刷入

前提：`nabu` 已解锁 bootloader，安装较新的 Android platform-tools（支持 `fastboot wipe-super`），电量充足。

Linux / macOS：

```bash
unzip nabu-ack73-S144-full-fastboot.zip
cd nabu-ack73-S144-full-fastboot
chmod +x flash-all.sh
./flash-all.sh --check-only   # 只做本地 SHA256 与 bootloader/fastbootd 门禁检查，不刷写
./flash-all.sh --wipe         # 完整刷入并擦除 userdata/metadata（从原厂/其他 ROM 首次刷入必须）
./flash-all.sh                # 完整刷入，不清数据（同系统升级）
```

Windows：将 `adb.exe` / `fastboot.exe` 加入 PATH 或放到解压目录，运行 `flash-all.bat --check-only` / `flash-all.bat --wipe` / `flash-all.bat`（批处理未在 Windows 实机验证，建议 WSL/Git Bash 使用 `flash-all.sh`）。

脚本会自动检测当前槽并为该槽刷写；支持 `--serial=<序列号>` / `ANDROID_SERIAL`。完整流程为：校验 SHA-256 → bootloader 刷写 5 个物理分区 → 进入 fastbootd → `fastboot wipe-super super_empty.img` → 刷写 5 个逻辑分区 → 可选 `--wipe` 擦除 `userdata`/`metadata` → 重启。

## 验证状态与注意

- S143 `vendor.img`（`475e0818…`）已通过 fastbootd `fastboot flash vendor_b` 在实机 B 槽验证：`vendor.boot-qti` 运行 `_nabu`、`IBootControl AIDL service running`、无 `mounton hal_bootctl_default_exec` AVC，`wlan0`/6 传感器/4 remoteproc/S135 三个 `/data/vendor` 目录均正常。
- S141 零 dtbo 修复后 B 槽可正常启动；S135 建目录逻辑已删除目录重启实测；S139 recovery BSG HAL 已随 S141 sideload 切槽验证。
- **完整包尚未做端到端实刷**：`fastboot flash` 全部 10 分区、`wipe-super`、`--wipe` 路径未在实机整体执行；`--check-only` 也未在当前设备运行（本机从 Android 进 bootloader 可能直接关机）；已验证 `SHA256SUMS` 11/11、`bash -n flash-all.sh`、`unzip -t`。
- `product.img` 已确认无 `/etc/security/adb_keys` 测试公钥；`flash-all.bat` 未在 Windows 运行。
- 仅刷写当前活动槽的上述 10 个分区；不切换槽位，不触碰 `persist`、`modemst`、`fsg`、`fsc`、`GPT`、`xbl` 等分区；不包含原厂基带/固件分区。
- 从原厂或其他 ROM 首次刷入请务必使用 `--wipe`；有未合并快照时先在 bootloader 执行 `fastboot snapshot-update cancel`。
- S143 vendor 已修复 Android 侧 BSG bootctl HAL，`IBootControl`/`update_engine`/`vold` 可正常工作，现在也可以直接走 OTA 流程；fastboot 包与 OTA 二选一即可。
- 本包包含设备专有 vendor/系统组件，仅供该设备个人刷机/测试使用，与小米、crDroid、LineageOS 无官方关联；请自行评估使用风险。
