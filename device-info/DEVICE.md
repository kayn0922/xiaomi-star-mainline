# 11 Ultra (star) 实机信息 — 2027-01-01 采集

## 设备身份
- ADB 序列：`cc132de0`（无线 ADB）
- 设备树模型：`Star based on Qualcomm Technologies, Inc SM8350`
- codename：star（ro.product.device=star）；注意 ro.product.marketname 被机型伪装模块改为 "Xiaomi 17 Pro Max"、model 2509FPN0BC，以设备树为准
- mod_device：haotian

## 固件
- HyperOS：`OS4.0.4.0.XOBCNXM`，Android **17**
- 当前内核：`5.4.302-ikun-NekoMake-star-260929-qgqi+`（社区 NekoMake GKI 内核）
- Bootloader：已解锁（flash.locked=1，verifiedbootstate=green）
- Root：KernelSU（ksu context）
- 活动槽位：`_a`
- boot_a 当前内容与 2026-12-12 原厂备份 SHA-256 一致：`c5441f0e...`（当前 boot 分区即原厂内核）

## 启动镜像布局（实测解析）
- boot：Android header **v3**，kernel 45 MB（GKI 5.4），pagesize 4096
- vendor_boot：header **v3**，kernel_addr 0x8000、ramdisk_addr 0x1000000、tags_addr 0x100、**dtb_addr 0x1f00000**、dtb 4.2 MB、vendor_ramdisk 1.8 MB
- vendor cmdline：`console=ttyMSM0,115200n8 androidboot.hardware=qcom ... androidboot.usbcontroller=a600000.dwc3`
- 与 Xilin Wu 主线补丁的 mkbootimg 参数（base 0x0 / kernel 0x8000 / ramdisk 0x1000000 / tags 0x100 / dtb 0x1f00000）完全吻合

## 硬件要点
- 面板：OLED，`ro.boot.oled_panel_id=K2_0A_MP`；strongtz 参考驱动为 `panel-xiaomi-ea8182`（bring-up 时交叉核对）
- 触摸：**FTS SPI**（a8c000.spi / spi1.0），输入节点 `fts`，与 strongtz `fts_spi`（ST FTS V521）驱动对应
- SoC：SM8350 (lahaina)，Adreno 660
- 分区：boot/vendor_boot/dtbo 均 A/B（sde12/37、sde23/48、sde16/41）

## 备份（device-info/backups/，均 SHA-256 校验）
| 文件 | 大小 | SHA-256 |
| --- | --- | --- |
| boot_a.img | 192 MB | c5441f0e7874f091bfff89ada08e873649bd1e2eafa6ae6e2fb66b93e314da82 |
| vendor_boot_a.img | 96 MB | 0ab5574a9e9b35d5c8da91dd7da51e765f1b1e44354263116d1447fd8e4dd9ed |
| dtbo_a.img | 24 MB | e81a6615bf4e0542ae1e2c2dc7c67ac7716c567f133d9f8d63749281439cc08f |
| star-original-boot_a.img | 192 MB | 同 boot_a.img |

## 已知限制
- 官方 Android 14+ 内核源未公开（MiCode 仅 star-r-oss / Android 11）→ 走主线路线不受影响
- 主线 6.18.32 **不含** star 板级 DTS（Xilin Wu 2023 补丁未合入），需从 strongtz 树前移
