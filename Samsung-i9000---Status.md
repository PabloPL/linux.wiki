Samsung Aries (i9000).

Supported:
- wifi (using brcmfmac)
- max8998 pmic + rtc + charger
- max17040 fuel gague
- onenand
- hw keys (power/vol up/vol down/home)
- sdcard
- uart 2 (serial console over micro usb cable)
- watchdog
- internal card/memory
- fimd (able to display to panel, which is setup by bootloader).
- cpufreq
- si470x radio (for now tested only with scanning since audio is not yet supported)
- touchscreen (atmel_mxt_ts)
- usb (peripherial mode)

TODO:
- gps
- audio (WM8994)
- fsa9480
- bt (3000000 is uart speed on Nexus S)
- touch keys (no driver found)
- display
- fimc + both cameras
- sensors
- accelerometer (SMB380/BMA150)
- g2d
- jpeg