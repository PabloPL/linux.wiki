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

### Flashing boot.img under android in place of recovery, so we can always go back to android
```
adb push a3-boot.img /sdcard
adb shell
su
dd if=/sdcard/a3-boot.img of=/dev/block/platform/13540000.dwmmc0/by-name/RECOVERY
```