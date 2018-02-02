Samsung Aries (i9000).

Supported:
- max8998 pmic + rtc
- max17040 fuel gague
- onenand
- hw keys (power/vol up/vol down/home)
- sdcard
- uart 2 (serial console over micro usb cable)
- s5p-g2d
- s5p-jpeg (added support for soc)
- fimd
- watchdog

WIP:
- max8998-charger (there is a driver but it don't support reading data from devicetree.
Currently it's falling with "No platform init data supplied" error)
- si470x radio

TODO:
- audio
- fsa9480
- wifi/bt (maybe use bcmfmac driver?)
- touchscreen (atmel_mxt_ts driver?)
- touch keys (no driver found)
- display
- fimc + both cameras
- internal card/memory
- sensors