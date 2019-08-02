## Common (NOT TESTED YET)
### Initial version (boot into ramdisk)
* [x] pinctrl (for-upstream/exynos7580, todo wakeup-interrupt-controller)
* [ ] clocks (without Exynos APM) (WIP)
* [x] uart ("samsung,exynos5433-uart" can be reused)

### Later
* [ ] mmc (reuse dw_mmc-exynos driver, need to add compatible for mshc and mshc-smu)
* [ ] watchdog (probably "samsung,exynos7-wdt" could be used, not sure only about rst_stat_bit. Not used in vendor kernel)

***

## Samsung Galaxy A3 2016

## Creating boot.img
Use tools from https://github.com/kumajaya/mkdtbhbootimg to unpack/repack boot.img