# 小米 11 Ultra (star) · Linux 6.18.32 主线内核

小米 11 Ultra（SM8350）主线内核 bring-up 与 HyperOS 4 适配工程。

- 目标与验收：[GOAL.md](GOAL.md) · [TODO.md](TODO.md)
- 构建：GitHub Actions 云构建（Actions → build-kernel → Run workflow），工件包含 `Image.gz`、`sm8350-xiaomi-star.dtb`、`boot-star-mainline.img`（含 busybox initramfs，供 `fastboot boot` 临时引导）。
- 参考：[strongtz/linux-fun](https://github.com/strongtz/linux-fun/tree/sm8350/next-20230719)（star 早期主线工作）、[QiuChenly/xiaomi-mix4-mainline-linux](https://github.com/QiuChenly/xiaomi-mix4-mainline-linux)（同 SoC odin 实机经验）。

## 仓库结构

| 目录 | 内容 |
| --- | --- |
| `patches/` | 针对原版 6.18.32 的全部 star 补丁（CI 按文件名顺序应用） |
| `config/` | Kconfig fragment（defconfig 基础上叠加） |
| `.github/workflows/` | 云构建流水线 |

刷写前请备份。验证一律使用 `fastboot boot` 临时引导，不刷分区。
