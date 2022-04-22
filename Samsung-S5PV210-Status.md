### Common for all Aries based phones
Device/Feature | Driver Ported | Driver Upstream | DTS Upstream | Notes
--- | --- | --- | --- | ---
cpufreq | Yes | Yes | v5.0 | Could investigate moving some parts to Exynos devfreq (DMC frequency) and clk driver (suspend frequencies) and using cpufreq-dt
BCM4329 (WiFi) | Yes | Yes | v4.18 | Patches for suspend in v5.8
MAX8998 PMIC | Yes | Yes | v4.18 | 
MAX8998 RTC | Yes | Yes | v4.18 (Partial) | Interrupt fixes in v5.8, no wakeup support
MAX8998 Charger | Yes | Partial (No DT) | No | See https://github.com/PabloPL/linux/tree/for-upstream/max8998-charger - charger manager patches upstream, but DTS not accepted due to charger-manager being deprecated.
MAX17040 Fuel Gauge | Yes | Yes | v4.18 | RCOMP value set as of v5.9
OneNAND | Yes | Partial (No DT) | No | Gone through review multiple times, latest patches at https://github.com/PabloPL/linux/tree/for-upstream/onenand
Hardware Keys | Yes | Yes | v4.18 | 
SD Card | Yes | Yes | v4.18 |
UART2 | Yes | Yes | v4.18 | Serial Console
FIMD | Yes | Yes | v4.18 |
S6E63M0 AMOLED | Yes | Yes | v5.8 | 
Atmel maxTouch | Yes | Yes | v4.18 |
USB (Peripheral) | Yes | Yes | v4.18 | Patch to phy driver in v5.8 so it works
USB (OTG) | Yes | Yes | v4.18 | Untested, should work, needs external power
WM8994 Audio | Yes | Yes | v5.9 | Machine driver in v5.9, fix to WM8994 driver in v5.18 and backported to stable v5.4+
FSA9480 USB Mux | Yes | Yes | v5.8 | 
BCM4329 (Bluetooth) | Yes | Yes | v5.0 | Corrections in v5.9 for max UART speed
Cypress Touchkey | Yes | Yes | v5.8 | 
GP2A Light/Proximity Sensor | Yes | Yes | v5.9 |
YAS529 Magnetic Sensor | Yes | No | No | See https://github.com/xc-racer99/linux/tree/ce147-v2
BMA023 Accelerometer | Yes | Yes | v5.9 | 
PWM Vibrator | Yes | Yes | v5.0 | Attached to PWM1
G2D | No | Partial | Yes | Media variant is supported, DRM variant only supports newer revision which uses DMA - see also https://github.com/xc-racer99/linux/tree/s5pv210-g2d
JPEG Decoder | Yes | Yes | v4.20 |
Rotator | Yes | Yes | v5.0 |
MFC | Yes | Yes | Yes |
FIMC (DRM support) | Yes | Partial | No | See https://github.com/PabloPL/linux/tree/for-upstream/drm-fimc
S5KA3DFX Front Camera | Yes | No | No | See https://github.com/PabloPL/linux/tree/for-upstream/fimc - there's no documentation of the device itself so many magic values are used
NEC CE147 Rear Camera | WIP | No | No | See https://github.com/xc-racer99/linux/tree/ce147-v2
PowerVR SGX540 | Yes | No | No | See https://github.com/PabloPL/linux/issues/18
TV Out | Yes | No | No | See https://github.com/xc-racer99/linux/tree/tvout-wip

### Samsung Galaxy S (i9000)
Device/Feature | Driver Ported | Driver Upstream | DTS Upstream | Notes
--- | --- | --- | --- | ---
Internal MMC | Yes | Yes | v4.18 |
SI4709 FM Radio | Yes | Yes | v5.8 | 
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
Suspend | Yes | Some issues with UART2 console and resume, disable CONFIG_SAMSUNG_CONSOLE for proper use or else
Deep Idle | Not Ported |
CPU Idle | Not Upstream | Patches submitted and rejected a couple of times, latest attempt at https://github.com/PabloPL/linux/tree/for-upstream/cpuidle
Power Domains | Yes (not upstream) | Can be extracted from https://github.com/xc-racer99/linux/tree/all-devices
Charging/Battery Monitoring | Yes (not upstream) | Charger manager core driver changes upstream, but max8998 driver needs work and DTS won't be merged to enable charger-manager