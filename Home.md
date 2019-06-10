## Samsung S5PV210 phones status

### Common for all Aries based phones.
* [x] cpufreq (using driver in current state)
* [x] wifi (using brcmfmac)
* [x] max8998 pmic + rtc + charger
* [x] max17040 fuel gague
* [x] onenand (patches not yet merged)
* [x] hw keys (power/vol up/vol down/home)
* [x] sdcard
* [x] uart 2 (serial console over micro usb cable)
* [x] fimd
* [x] touchscreen (atmel_mxt_ts)
* [x] usb (peripherial mode)
* [ ] audio (WM8994) - WIP, some rough edges
* [x] fsa9480
* [x] bt (3000000 is uart speed on Nexus S)
* [x] touch keys (cypress)
* [x] s6e63m0 panel driver
* [x] light/proximity sensor (gp2a)
* [ ] magnetic sensor (yas529)
* [x] accelerometer (SMB380/BMA150)
* [ ] g2d
* [x] jpeg
* [x] mfc
* [ ] fimc + both cameras - Front camera works
* [x] exynos rotator
* [x] vibrator (pwm 1)
* [ ] FIMC as part of IPP graphics system

***

### Samsung Galaxy S (i9000)
* [x] internal card/memory
* [x] si470x radio (for now tested only with scanning since audio is not yet supported)
* [ ] gps (BCM4751)
* [ ] modem (xmm6160)

***

### Samsung Galaxy S Fascinate 4G (SGH-T959P)
* [ ] gps (STE CG2900)
* [ ] modem (STE M5730)