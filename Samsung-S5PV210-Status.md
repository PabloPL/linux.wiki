### Common for all Aries based phones
Device/Feature | Driver Ported | Driver Upstream | DTS Upstream | Notes
--- | --- | --- | --- | ---
cpufreq | Yes | Yes | v5.0 | Could investigate moving some parts to Exynos devfreq (DMC frequency) and clk driver (suspend frequencies) and using cpufreq-dt
BCM4329 (WiFi) | Yes | Yes | v4.18 | Needs some patches from https://github.com/xc-racer99/linux/tree/for-upstream/pm-fixes to work after suspend
MAX8998 PMIC | Yes | Yes | v4.18 | 
MAX8998 RTC | Yes | Yes | v4.18 (Partial) | Needs fixes from https://github.com/PabloPL/linux/tree/for-upstream/max8998-interrupt-fixes
MAX8998 Charger | Yes | Partial (No DT) | No | See https://github.com/PabloPL/linux/tree/for-upstream/max8998-charger and https://github.com/PabloPL/linux/tree/for-upstream/charger-manager
MAX17040 Fuel Gauge | Yes | Yes | v4.18 | No interrupt support yet (driver patches not upstream), nor is RCOMP value set (is done in u-boot)
OneNAND | Yes | Partial (No DT) | No | Gone through review once, current patches at https://github.com/PabloPL/linux/tree/for-upstream/onenand
Hardware Keys | Yes | Yes | v4.18 | 
SD Card | Yes | Yes | v4.18 |
UART2 | Yes | Yes | v4.18 | Serial Console
FIMD | Yes | Yes | v4.18 |
S6E63M0 AMOLED | Yes | Yes | No | Driver upstream as of v5.3, DTS patches at https://github.com/PabloPL/linux/tree/for-upstream/aries-patches-v3
Atmel maxTouch | Yes | Yes | v4.18 |
USB (Peripheral) | Yes | Yes | v4.18 | Errors in v4.19+, see https://github.com/PabloPL/linux/issues/39 for patch
USB (OTG) | Yes | Yes | v4.18 | Untested, should work, needs external power
WM8994 Audio | WIP | No | No | Core driver upstream, machine driver is WIP at https://github.com/xc-racer99/linux/tree/v5.3-rc1-audio
FSA9480 USB Mux | Yes | Yes | No | Driver upstream as of v5.3, DTS patches at https://github.com/PabloPL/linux/tree/for-upstream/aries-patches-v3
BCM4329 (Bluetooth) | Yes | Yes | v5.0 | Max UART speed set to 115200 while it is capable of 3000000
Cypress Touchkey | Yes | Yes | No | Driver upstream as of v5.3, DTS patches at https://github.com/PabloPL/linux/tree/for-upstream/aries-patches-v3
GP2A Light/Proximity Sensor | Yes | Partial | No | Input driver for proximity part only upstream without DT support.  Re-written IIO driver and DTS patches at https://github.com/PabloPL/linux/tree/for-upstream/gp2a-iio
YAS529 Magnetic Sensor | Yes | No | No | See https://github.com/xc-racer99/linux/tree/ce147-v2
BMA023 Accelerometer | Yes | Partial | No | There is an input driver upstream, also an IIO driver for BMA180.  Patches adding BMA023 support to IIO driver at https://github.com/PabloPL/linux/tree/for-upstream/bma150-iio - Note that BMA023 doesn't expose temperature while BMA150 does.
PWM Vibrator | Yes | Yes | v5.0 | Attached to PWM1
G2D | No | Partial | Yes | Media variant is supported, DRM variant only supports newer revision which uses DMA
JPEG Decoder | Yes | Yes | v4.20 |
Rotator | Yes | Yes | v5.0 |
MFC | Yes | Yes | Yes |
FIMC (DRM support) | Yes | Partial | No | See https://github.com/PabloPL/linux/tree/for-upstream/drm-fimc
S5KA3DFX Front Camera | Yes | No | No | See https://github.com/PabloPL/linux/tree/for-upstream/fimc - there's no documentation of the device itself so many magic values are used
NEC CE147 Rear Camera | WIP | No | No | See https://github.com/xc-racer99/linux/tree/ce147-v2
PowerVR SGX540 | Yes | No | No | See https://github.com/PabloPL/linux/issues/18

### Samsung Galaxy S (i9000)
Device/Feature | Driver Ported | Driver Upstream | DTS Upstream | Notes
--- | --- | --- | --- | ---
Internal MMC | Yes | Yes | v4.18 |
SI4709 FM Radio | Yes | Yes | No | Driver upstream as of v5.3, DTS patches at https://github.com/PabloPL/linux/tree/for-upstream/aries-patches-v3
BCM4751 GPS | No | No | No | Should just be an RFKILL connected to some GPIOs plus UART1
XMM6160 Modem | Yes | No | No | See https://github.com/PabloPL/linux/tree/not-for-upstream/modem with userspace at https://github.com/xc-racer99/ofono/ and https://github.com/xc-racer99/ofono/

### Samsung Galaxy S Fascinate 4G (SGH-T959P)
Device/Feature | Driver Ported | Driver Upstream | DTS Upstream | Notes
--- | --- | --- | --- | ---
STE CG2900 GPS | No | No | No | Attempted upstream by STE in ~2011, but didn't even meet the threshold for staging
STE M5730 Modem | Yes | No | No | See https://github.com/PabloPL/linux/tree/not-for-upstream/modem with userspace at https://github.com/xc-racer99/ofono/ and https://github.com/xc-racer99/ofono/

### Power Management
Feature | Status | Notes
 --- | --- | ---
Suspend | Not Upstream | See https://github.com/xc-racer99/linux/tree/for-upstream/pm-fixes
Deep Idle | Not Ported |
CPU Idle | Not Upstream | Patches submitted and rejected a couple of times, latest attempt at https://github.com/PabloPL/linux/tree/for-upstream/cpuidle
Power Domains | WIP | Proof of concept at https://github.com/xc-racer99/linux/tree/powerdomain but Audio domain is disabled.  Need to involve the clocks here as they should be enabled when starting up a domain.
Charging/Battery Monitoring | WIP | Charger manager support at https://github.com/PabloPL/linux/tree/for-upstream/charger-manager along with fixes for max8998 charger