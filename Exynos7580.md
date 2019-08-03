|   | Status | Supported in mainline |
| :---:  | :---:  | :---:   |
| exynos7580.dtsi | done | no |
| exynos7580-a3xeltexx.dts | done | no |
| pinctrl | done (driver created) | no |
| clocks | WIP | no |
| uart | not supported ("samsung,exynos5433-uart" can be reused) | no |
| mmc | no (reuse dw_mmc-exynos driver, need to add compatible for mshc and mshc-smu) | no |

## Samsung Galaxy A3 2016

### Creating dt.img
```
mkdtbimg \
        --dt_dir arch/arm64/boot/dts/ \
        -s 2048 \
        -o dt.img
```

### Creating boot.img
```
mkbootimg \
        --base 0x10000000 \
        --kernel boot.img-zImage \
        --kernel_offset 0x00008000 \
        --ramdisk boot.img-ramdisk.gz \
        --ramdisk_offset 0x01000000 \
        --pagesize 2048 \
        --dt boot.img-dt \
        --tags_offset 0x00000100 \
        --output a3-boot.img
```