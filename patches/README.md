# patches/

按文件名顺序在 CI 中应用到原版 kernel.org 内核源码。

当前状态：补丁编写中（Phase 1 TODO 01–04）。基线内容参考本地 `refs/strongtz-files/`（未入库）：
- `patch-ee4f842.patch` / `patch-871c9b2.patch` — star 板级 DTS（2023，基于 linux-next）
- `panel-xiaomi-ea8182.c` — 面板驱动
- `fts_spi_*` — ST FTS V521 SPI 触摸驱动
- `star_sm8350_defconfig` — 2023 defconfig（仅作选项参考，CI 使用 defconfig + fragment）
