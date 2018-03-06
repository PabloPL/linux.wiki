Samsung Aries (i9000).

Supported:
- max8998 pmic + rtc + charger
- max17040 fuel gague
- onenand
- hw keys (power/vol up/vol down/home)
- sdcard
- uart 2 (serial console over micro usb cable)
- s5p-g2d
- s5p-jpeg (added support for soc)
- watchdog

TODO:
- wifi (using brcmfmac), failing after loading firmware
- fimd
- cpufreq
- si470x radio
- audio
- fsa9480
- bt
- touchscreen (atmel_mxt_ts driver?)
- touch keys (no driver found)
- display
- fimc + both cameras
- internal card/memory
- sensors