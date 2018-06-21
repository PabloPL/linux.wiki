## Common for all Aires based phones.
* [x] wifi (using brcmfmac)
* [x] max8998 pmic + rtc + charger
* [x] max17040 fuel gague
* [x] onenand
* [x] hw keys (power/vol up/vol down/home)
* [x] sdcard
* [x] uart 2 (serial console over micro usb cable)
* [x] fimd (able to display to panel, which is setup by bootloader).
* [x] touchscreen (atmel_mxt_ts)
* [x] usb (peripherial mode)

* [ ] gps
* [ ] audio (WM8994)
* [ ] fsa9480
* [ ] bt (3000000 is uart speed on Nexus S)
* [ ] touch keys (WIP)
* [ ] panel driver (WIP)
* [ ] fimc + both cameras
* [ ] sensors
* [ ] accelerometer (SMB380/BMA150)
* [ ] g2d
* [ ] jpeg

## Samsung Galaxy S
* [x] internal card/memory
* [x] si470x radio (for now tested only with scanning since audio is not yet supported)