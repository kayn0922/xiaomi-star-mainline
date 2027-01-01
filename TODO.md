# TODO：star 主线内核 bring-up

## Phase 1 内核 bring-up

- [ ] 01 前移 star 板级 DTS 到 6.18.32（基于 strongtz ee4f842+871c9b2，适配 6.18 的 sm8350.dtsi：pwrseq-qcom-wcn 替代旧 qca639x mfd、pmic_glink、GPU/PHY 节点变更）
- [ ] 02 前移 panel-xiaomi-ea8182 面板驱动到 6.18 DRM API，合入 patches/
- [ ] 03 前移 ST FTS V521 SPI 触摸驱动（fts_spi）到 6.18，合入 patches/
- [ ] 04 battmgr/rpmhpd HACK 评估（6.18 可能已不需要，逐项验证）
- [ ] 05 config/star-bringup.config 校准（defconfig + fragment，CI 内 merge_config）
- [ ] 06 CI 云构建通过，产出 boot-star-mainline.img 工件
- [ ] 07 实机 `fastboot boot` 验证：pstore/串口日志取得内核启动证据
- [ ] 08 屏幕点亮 + 亮度可调（与实机面板 ID K2_0A_MP 交叉核对 EA8182 时序）
- [ ] 09 触摸可用
- [ ] 10 USB ADB / shell 可交互（initramfs busybox）
- [ ] 11 CPU 调频 + 温控 + UFS 挂载验证

## Phase 2 HyperOS 4 用户态适配

- [ ] 12 基线调研：OS4.0.4.0.XOBCNXM 用户态 HAL 依赖清单（独立设计，不迁移 elish）
- [ ] 13 显示 HAL 方案设计与实现
- [ ] 14 音频方案设计与实现
- [ ] 15 认证/充电/传感器等收口
（Phase 2 细项在 Phase 1 验收后拆分）
