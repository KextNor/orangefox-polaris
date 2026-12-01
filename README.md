> [!IMPORTANT]
> **刷入之前，请务必先阅读下方的「刷入与测试」教程。**
>
> **维护者：ZiLing_Fox** —— 遇到任何问题千万要提 [Issue](https://github.com/KextNor/orangefox-polaris/issues/new?template=bug_report.yml) 告诉开发者，不然就没法修 bug 了 xwx

# OrangeFox Recovery for Xiaomi Mi MIX 2S (polaris)

非官方（Unofficial）的 OrangeFox Recovery 构建，设备树 + GitHub Actions 自动编译。

- 源码基线：OrangeFox `fox_16.0`（`FOX_INTERNAL_RELEASE = R12.0`）
- 版本号：`R12.0_1`
- 维护者：ZiLing_Fox
- 我的目标/计划都会在我创建的issues提出，大家有什么意见都可以在我的issues下面提出，但是bug，必须新建一个issue，我的issue不予回答ovo
- 感谢🐾白墨🐾Whiteink🐾给我提出的建议
---

## 一、刷入与测试（先看这里）

### 1. 下载

到 [Releases](https://github.com/KextNor/orangefox-polaris/releases) 下载最新的：

- `OrangeFox-R12.0_1-Unofficial-polaris.img` —— 用 fastboot 刷
- `OrangeFox-R12.0_1-Unofficial-polaris.zip` —— 在已有 Recovery 里刷

解压/下载后建议用附带的 `.md5` 校验一下完整性。

### 2. 前置检查

```bash
fastboot devices                     # 能看到设备
fastboot getvar unlocked             # 必须返回 yes，否则先解锁 bootloader
```

### 3. 方式 A：fastboot 刷入（推荐）

```bash
fastboot erase recovery
fastboot flash recovery OrangeFox-R12.0_1-Unofficial-polaris.img
fastboot reboot recovery
```

> **关键一步：进 Recovery 后一定要再刷一次 `.zip`（或开启「激进关闭原厂 Recovery 还原」）。**
> 类原生 ROM（LineageOS 等）在 `/system/recovery-from-boot.p` 里带着 ROM 自带的 recovery，
> 每次正常开机都会把 recovery 分区还原成 ROM 自带的 Recovery。只 fastboot 刷 img 不会改 ROM，
> 所以会出现"有时是 OrangeFox、有时又变回 LOS Recovery"。刷一次 zip（安装器会删除
> `recovery-from-boot.p`）或开启上述设置后才会真正固定。

### 4. 方式 B：刷 zip（已有 Recovery 时最稳）

把 `.zip` 拷进手机，在现有 Recovery 里直接选它安装。

### 5. 方式 C：临时启动（不进分区，用来验证镜像是否正常）

```bash
fastboot boot OrangeFox-R12.0_1-Unofficial-polaris.img
```

临时进入后，可在 Recovery 内 → **安装 → 安装镜像 → 选择 `recovery.img` → 目标分区选 Recovery**，把镜像写进分区。

> `fastboot boot` 只是临时加载，重启后不会保留。

### 6. 进入 Recovery

关机状态下按住 **电源键 + 音量上键**，出现小米 Logo 后松开。

### 7. 常用快捷键

| 功能 | 快捷键 | 备注 |
|------|--------|------|
| 截屏 | 尝试 **音量下 + 电源键** 或 **音量上 + 电源键** | 文件存 `/sdcard/Fox/Screenshots/`；也可在 **设置 → 自定义** 里确认/修改 |
| 强制重启 | 长按电源键 10 秒 | |
| 退出 Recovery | **重启 → 系统** | |

### 8. 时区设置

本构建通过 `OF_DEFAULT_TIMEZONE` 默认设为 **Asia/Shanghai (CST, UTC+8)**，进入 Recovery 后时间应该就是准的。

如果你需要手动改：

→ **设置 → 通用 → 时间 → 选择时区**

> **注意：** OrangeFox 内置时区列表里没有直接的 China/Shanghai 选项。列表里的 `TAIST-8`（台湾时间）也是 UTC+8，但带夏令时。如果不想要夏令时，用 `OF_DEFAULT_TIMEZONE="CST-8"`（POSIX 格式，无夏令时）是最干净的做法。

### 9. Magisk 功能

本 Recovery 内置 OrangeFox 的 **Advanced → Magisk** 功能，不需要额外刷包：

- **Patch Boot image**：把 ROM 的 boot.img 打上 Magisk 补丁，生成 `magisk_patched-*.img`，然后 fastboot 刷入。
- **Direct install**：直接给当前 boot 分区打补丁（需要已 root）。
- **Uninstall Magisk**：仅卸载 Magisk 管理的模块和镜像，不会破坏系统。

> 如果刷了 Magisk 之后系统起不来，在 Recovery 里 → **高级 → Magisk → Uninstall** 或直接手动备份的 boot.img 刷回去即可。

### 10. 常见问题

| 现象 | 说明 / 处理 |
|------|-------------|
| 卡在 `sending 'recovery'` | 换 USB 2.0 口、原装线，或改用方式 C |
| 刷入成功但按键进不去、黑屏重启 | 用方式 C 临时启动后，在 Recovery 内刷入镜像 |
| 能进 Recovery 但看不到内部存储 | `/data` 未能解密。本构建使用 keymaster 4.0 路径，若 ROM 的 FBE 版本较新仍可能不兼容 |
| 刷完重启又变成官方 Recovery | MIUI/HyperOS 会还原 recovery，刷完请立即进入并刷一次 OrangeFox zip |
| 类原生 ROM 覆盖 Recovery（"有时能进、有时变回 LOS Recovery"） | LineageOS / RisingOS / Pixel Experience 在 `/system/recovery-from-boot.p` 里带有 ROM 自带的 recovery，正常开机就会还原。fastboot 刷 img 不会改 ROM，必须进 OrangeFox 后刷一次 `.zip`（安装器删除 `recovery-from-boot.p`），或在高级设置开启「激进关闭原厂 Recovery 还原」 |

### 8. 回退

保留一份官方 R11.1 的 zip/img，出问题时用同样的方式刷回即可。

---

## 二、版本信息

| 项目 | 值 |
|------|-----|
| 发行版本 | R12.0_1 |
| 构建类型 | Unofficial |
| 源码分支 | fox_16.0 |
| 维护者 | ZiLing_Fox |

`FixN-` 前缀只是 GitHub Release 的发布序号，不影响 Recovery 内部显示的版本号。

---

## 三、设备规格

| Device | Xiaomi Mi MIX 2S |
|--------|------------------|
| SoC | Qualcomm SDM845 Snapdragon 845 |
| CPU | 8x Qualcomm Kryo 385 up to 2.8GHz |
| GPU | Adreno 630 |
| Memory | 6GB / 8GB RAM (LPDDR4X) |
| Storage | 64GB / 128GB / 256GB UFS 2.1 |
| Battery | 3400 mAh Li-Po |
| Display | 2160 x 1080 (18:9), 5.99 inch |

---

## 四、如何编译

### 使用 GitHub Actions

1. 向 `main` 分支推送提交（会自动触发），或在 **Actions** 页面手动 `Run workflow`
2. 等待完成（约 45 分钟）
3. 构建成功后会自动创建 Release，同时产物也可在 **Artifacts** 下载

### 本地编译

```bash
# 同步 OrangeFox 源码
mkdir ~/OrangeFox_sync && cd ~/OrangeFox_sync
git clone https://gitlab.com/OrangeFox/sync.git
cd sync
./orangefox_sync.sh --branch 16.0 --path ~/fox_16.0

# 放置设备树（polaris 无官方 fox_16.0 分支，以 fox_12.1 为底；sdm845-common 用 fox_16.0）
cd ~/fox_16.0
git clone https://gitlab.com/OrangeFox/device/polaris.git -b fox_12.1 device/xiaomi/polaris
git clone https://gitlab.com/OrangeFox/device/sdm845-common.git -b fox_16.0 device/xiaomi/sdm845-common

# 编译
export ALLOW_MISSING_DEPENDENCIES=true
export FOX_BUILD_DEVICE=polaris
export LC_ALL="C"
source build/envsetup.sh
lunch twrp_polaris-bp2a-eng
mka adbd recoveryimage
```

产物位于 `out/target/product/polaris/`。

### 可选构建变量

- 动态分区：`export FOX_USE_DYNAMIC_PARTITIONS=1`
- Keymaster 4.0：`export FOX_USE_KEYMASTER_4=1`

---

## 五、Credits

- [OrangeFox Recovery Project](https://gitlab.com/OrangeFox)
- 官方设备树：[polaris](https://gitlab.com/OrangeFox/device/polaris)、[sdm845-common](https://gitlab.com/OrangeFox/device/sdm845-common)

## 六、License

GPL v3
