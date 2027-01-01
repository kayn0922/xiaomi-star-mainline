# patches/

按文件名顺序在 CI 中应用到原版 kernel.org 内核源码（基线 6.18.32）。

| 补丁 | 内容 |
| --- | --- |
| `0001-arm64-dts-qcom-Add-support-for-Xiaomi-Mi-11-Ultra-st.patch` | star 板级 DTS（stock FDT 校验的保留内存布局、QCA6390 主线 pwrseq 上电、uart18 蓝牙、ramoops/pstore） |
| `0002-drm-panel-Add-Xiaomi-EA8182-panel-driver-for-Mi-11-U.patch` | EA8182 1440×3200 AMOLED 面板驱动（DSC、4095 级 DCS 背光），供电可选化 |
| `0003-input-touchscreen-Add-ST-FTS-V521-SPI-touch-driver.patch` | ST FTS V521 SPI 触摸驱动（fts_spi 完整树），`of_get_named_gpio_flags`→`of_get_named_gpio` 前移 |

补丁源基线：strongtz/linux-fun (sm8350/next-20230719)；修改在本地 `src/linux-6.18.32` git 树完成（vanilla baseline 提交 + 3 语义提交），`git format-patch` 导出。
