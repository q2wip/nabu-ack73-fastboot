# nabu ACK 7.3.2 / crDroid Android 17 fastboot 刷机包

适用于小米平板 5（`nabu` / `nabu_ack73`）的完整 fastboot 一键刷入包，基于设备树 `2cd37b0`、集成内核 `397de130eda1`、vendor `630b7394`。

## 下载

前往 [Releases](../../releases/latest) 下载 `nabu-ack73-S130-full-fastboot.zip`（约 1.6 GiB）。

- SHA-256：`8724e3f3c76f463dbb32d7259c89695e02e16955b8f607b345b94221828de980`

## 包内容

10 个分区镜像 + `super_empty.img` + 一键刷入脚本（`flash-all.sh` / `flash-all.bat`）+ `SHA256SUMS` + `README.md` + `SOURCE-INFO.txt`：

| 阶段 | 分区镜像 |
| --- | --- |
| bootloader | `boot.img`、`dtbo.img`、`vendor_boot.img`（无测试 ADB 公钥的清理重建版，`0a4bf874…`）、`vbmeta.img`、`vbmeta_system.img` |
| fastbootd | `system.img`、`system_ext.img`、`product.img`、`odm.img`、`vendor.img`（`system/system_ext/product` 为 Android sparse 镜像） |
| super | `super_empty.img`（`fastboot wipe-super` 重建动态分区表） |

来源：`boot/dtbo/vbmeta/vbmeta_system/vendor/odm` 与 `system/system_ext/product` 从实机槽 A 通过 KernelSU root 只读提取；`vendor_boot` 由清理后的设备树 `2cd37b0` + 内核 `397de130eda1` 重建（已移除测试 ADB 公钥）；`super_empty.img` 沿用当前构建产物。

## 刷入

前提：`nabu` 已解锁 bootloader，安装较新的 Android platform-tools（支持 `fastboot wipe-super`），电量充足。

Linux / macOS：

```bash
unzip nabu-ack73-S130-full-fastboot.zip
cd nabu-ack73-S130-full-fastboot
chmod +x flash-all.sh
./flash-all.sh --check-only   # 只做本地 SHA256 与 bootloader/fastbootd 门禁检查，不刷写
./flash-all.sh --wipe         # 完整刷入并擦除 userdata/metadata（从原厂/其他 ROM 首次刷入必须）
./flash-all.sh                # 完整刷入，不清数据（同系统升级）
```

Windows：将 `adb.exe` / `fastboot.exe` 加入 PATH 或放到解压目录，运行 `flash-all.bat --check-only` / `flash-all.bat --wipe` / `flash-all.bat`（批处理未在 Windows 实机验证，建议 WSL/Git Bash 使用 `flash-all.sh`）。

脚本会自动检测当前槽并为该槽刷写；支持 `--serial=<序列号>` / `ANDROID_SERIAL`。完整流程为：校验 SHA-256 → bootloader 刷写 5 个物理分区 → 进入 fastbootd → `fastboot wipe-super super_empty.img` → 刷写 5 个逻辑分区 → 可选 `--wipe` 擦除 `userdata`/`metadata` → 重启。

## 验证状态与注意

- `flash-all.sh --check-only` 已在实机 `nabu`（序列号 `2d3c290a`、槽 A）通过 bootloader 与 fastbootd 门禁检查。
- 包内 `vendor_boot.img`（`0a4bf874…`）已在实机刷入并验证：Android 正常启动、4 个 remoteproc running、无模块错误、SELinux Enforcing；新 vendor_boot 的 fastbootd 也可正常进入并返回。
- **完整包尚未做端到端实刷**：`fastboot flash` 全部 10 分区、`wipe-super`、`--wipe` 路径未在实机整体执行；`flash-all.bat` 未在 Windows 运行。
- `product.img` 为实机 2026-12-22 构建镜像，仍包含原 `/etc/security/adb_keys` 测试公钥（仅公钥，无对应私钥）。
- `system/system_ext/product` 为实机当前运行的 2026-12-22 构建，不是当前源码重新构建；`vendor_boot` 已替换为无测试公钥版本。
- 仅刷写当前活动槽的上述 10 个分区；不切换槽位，不写槽 B，不触碰 `persist`、`modemst`、`fsg`、`fsc`、`GPT`、`xbl` 等分区；不包含原厂基带/固件分区。
- 从原厂或其他 ROM 首次刷入请务必使用 `--wipe`；有未合并快照时先在 bootloader 执行 `fastboot snapshot-update cancel`。
- 本包包含设备专有 vendor/系统组件，仅供该设备个人刷机/测试使用，与小米、crDroid、LineageOS 无官方关联；请自行评估使用风险。
