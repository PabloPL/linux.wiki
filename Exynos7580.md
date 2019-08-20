|   | Status | Supported in mainline |
| :---:  | :---:  | :---:   |
| exynos7580.dtsi | done | no |
| exynos7580-a3xeltexx.dts | done | no |
| pinctrl | done (driver created) | no |
| clocks | done (driver created) | no |
| uart | done, using "samsung,exynos5433-uart" | no |
| mmc | no (check dw_mmc-exynos driver) | no |

# Samsung Galaxy A3 2016
[CLK config](https://github.com/PabloPL/linux/wiki/A3-2016-clocks-dump)

[GPIO config](https://github.com/PabloPL/linux/wiki/A3-2016-gpios)

Status: boots with ramdisk (no mmc/sdcard yet)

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