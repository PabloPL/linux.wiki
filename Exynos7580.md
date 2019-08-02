|   | Status | Supported in mainline |
| :---:  | :---:  | :---:   |
| exynos7580.dtsi | done | no |
| exynos7580-a3xeltexx.dts | done | no |
| pinctrl | done (driver created) | no |
| clocks | WIP | no |
| uart | not supported ("samsung,exynos5433-uart" can be reused) | no |
| mmc | no (reuse dw_mmc-exynos driver, need to add compatible for mshc and mshc-smu) | no |

## Samsung Galaxy A3 2016

## Creating boot.img
Use tools from https://github.com/kumajaya/mkdtbhbootimg to unpack/repack boot.img