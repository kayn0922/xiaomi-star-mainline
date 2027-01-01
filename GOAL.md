# GOAL：小米 11 Ultra (star) 主线 6.18.32 内核 bring-up 与 HyperOS 4 适配

小米 11 Ultra（star，SM8350，M2102K1C/G）运行主线 Linux **6.18.32** 内核，并逐步适配 HyperOS 4（Android 17，基线 `OS4.0.4.0.XOBCNXM`）用户态。

- **构建方式**：GitHub Actions 云构建（本仓库 CI 拉取 kernel.org 原版源码 + 应用 `patches/` 补丁 → 产出 Image.gz / DTB / boot.img 工件），本地不编译。
- **本机角色**：补丁编写、刷写验证（fastboot boot 临时引导）、日志采集。
- **项目独立**：与 elish（小米平板 5 Pro）项目完全无关；所有设备树、驱动、用户态适配按 star 自身硬件独立编写。

## 参考项目

| 仓库 | 用途 |
| --- | --- |
| strongtz/linux-fun（sm8350/next-20230719） | star 板级 DTS、panel-xiaomi-ea8182 面板驱动、ST FTS V521 SPI 触摸驱动、battmgr/rpmhpd HACK —— 需前移到 6.18.32 |
| QiuChenly/xiaomi-mix4-mainline-linux | 同 SoC（SM8350）odin 的 7.3 实机经验：GPU/编解码/音频/温控参考 |
| 主线内核 6.18.32 | SoC 基础支持 + QCA639x 用主线 pwrseq-qcom-wcn 上电序列（替代 2023 年的 mfd 私有驱动） |

## 阶段

### Phase 1 内核 bring-up（当前）
验收标准（真机 fastboot boot 逐项确认）：
1. ABL 引导成功，串口/pstore 可取得内核日志；
2. 屏幕点亮（EA8182 面板驱动），亮度可调；
3. FTS 触摸可用；
4. USB 走通（ADB gadget 或 UMS，initramfs 内 shell 可交互）；
5. CPU 调频、温控、UFS 挂载正常。

### Phase 2 HyperOS 4 用户态适配
内核 bring-up 通过后启动：按 star 自身硬件与 `OS4.0.4.0.XOBCNXM` 用户态（Android 17）独立设计显示/音频/输入 HAL 与引导方案，不迁移 elish 工程。

## 执行与安全规则

- **临时引导优先**：验证一律 `fastboot boot`，不刷写任何分区；刷写需机主明确确认。
- 已备份：`device-info/backups/`（boot_a / vendor_boot_a / dtbo_a，SHA-256 已记录）。
- 不关闭电池保护/温控，不超规格充电。
- 每次操作后清理中间产物（本机与手机端）。
