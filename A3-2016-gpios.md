```
GPIOs 0-7, platform/139b0000.pinctrl, gpa0:
 gpio-3   (tkey_gpio_int       ) in  hi
 gpio-4   (cod3022x_irq        ) in  hi
 gpio-5   (s2mu003_mfd_irq     ) in  hi
 gpio-7   (gpio_proximity_out  ) in  hi

GPIOs 8-15, platform/139b0000.pinctrl, gpa1:
 gpio-9   (imagis,irq_gpio     ) in  hi
 gpio-10  (nfc_int             ) in  lo
 gpio-14  (bten_gpio           ) out lo

GPIOs 16-23, platform/139b0000.pinctrl, gpa2:
 gpio-16  (gpio-keys: KEY_VOLUM) in  hi
 gpio-17  (gpio-keys: KEY_VOLUM) in  hi
 gpio-18  (btwake_gpio         ) out lo
 gpio-19  (WLAN_HOST_WAKE      ) in  lo
 gpio-21  (gpio-keys: KEY_HOMEP) in  hi
 gpio-22  (bthostwake_gpio     ) in  lo
 gpio-23  (gpio-keys: KEY_POWER) in  hi

GPIOs 24-31, platform/139b0000.pinctrl, gpa3:
 gpio-24  (bhy_int             ) in  lo
 gpio-25  (DWMCI_EXT_CD        ) in  lo

GPIOs 32-35, platform/110b0000.pinctrl, gpz0:

GPIOs 36-39, platform/110b0000.pinctrl, gpz1:

GPIOs 40-44, platform/110b0000.pinctrl, gpz2:

GPIOs 45-48, platform/110b0000.pinctrl, gpz3:

GPIOs 49-52, platform/138e0000.pinctrl, gpc0:

GPIOs 53-55, platform/13750000.pinctrl, gpr0:

GPIOs 56-63, platform/13750000.pinctrl, gpr1:

GPIOs 64-65, platform/13750000.pinctrl, gpr2:

GPIOs 66-69, platform/13750000.pinctrl, gpr3:

GPIOs 70-76, platform/13750000.pinctrl, gpr4:

GPIOs 77-78, platform/104e0000.pinctrl, gpm0:

GPIOs 79-82, platform/138c0000.pinctrl, gpc3:

GPIOs 83-90, platform/139c0000.pinctrl, gpb0:
 gpio-85  (sda                 ) in  hi
 gpio-86  (scl                 ) in  hi

GPIOs 91-92, platform/139c0000.pinctrl, gpb1:

GPIOs 93-100, platform/139c0000.pinctrl, gpb2:

GPIOs 101-105, platform/139c0000.pinctrl, gpc1:

GPIOs 106-111, platform/139c0000.pinctrl, gpc2:

GPIOs 112-115, platform/139c0000.pinctrl, gpc5:

GPIOs 116-123, platform/139c0000.pinctrl, gpd0:

GPIOs 124-130, platform/139c0000.pinctrl, gpd1:
 gpio-124 (WLAN_REG_ON         ) out lo

GPIOs 131-138, platform/139c0000.pinctrl, gpd2:
 gpio-131 (scl                 ) in  hi
 gpio-132 (sda                 ) in  hi
 gpio-133 (GPIO_UART_SEL       ) out hi
 gpio-137 (GPS_PWR_EN          ) out lo

GPIOs 139-143, platform/139c0000.pinctrl, gpd3:
 gpio-140 (scl                 ) out hi
 gpio-141 (sda                 ) in  hi
 gpio-142 (scl                 ) in  hi
 gpio-143 (sda                 ) in  hi

GPIOs 144-151, platform/139c0000.pinctrl, gpe0:
 gpio-144 (nfc_firm            ) out lo
 gpio-150 (CP_RST_N            ) out hi

GPIOs 152-156, platform/139c0000.pinctrl, gpe1:

GPIOs 157-161, platform/139c0000.pinctrl, gpf0:

GPIOs 162-169, platform/139c0000.pinctrl, gpf1:

GPIOs 170-171, platform/139c0000.pinctrl, gpf2:

GPIOs 172-174, platform/138d0000.pinctrl, gpc4:
a3xeltexx:/sys/kernel/debug # cat gpio                                                                                                                                                                            
GPIOs 0-7, platform/139b0000.pinctrl, gpa0:
 gpio-3   (tkey_gpio_int       ) in  hi
 gpio-4   (cod3022x_irq        ) in  hi
 gpio-5   (s2mu003_mfd_irq     ) in  hi
 gpio-7   (gpio_proximity_out  ) in  lo

GPIOs 8-15, platform/139b0000.pinctrl, gpa1:
 gpio-9   (imagis,irq_gpio     ) in  hi
 gpio-10  (nfc_int             ) in  lo
 gpio-14  (bten_gpio           ) out hi

GPIOs 16-23, platform/139b0000.pinctrl, gpa2:
 gpio-16  (gpio-keys: KEY_VOLUM) in  hi
 gpio-17  (gpio-keys: KEY_VOLUM) in  hi
 gpio-18  (btwake_gpio         ) out hi
 gpio-19  (WLAN_HOST_WAKE      ) in  lo
 gpio-21  (gpio-keys: KEY_HOMEP) in  hi
 gpio-22  (bthostwake_gpio     ) in  lo
 gpio-23  (gpio-keys: KEY_POWER) in  hi

GPIOs 24-31, platform/139b0000.pinctrl, gpa3:
 gpio-24  (bhy_int             ) in  lo
 gpio-25  (DWMCI_EXT_CD        ) in  lo

GPIOs 32-35, platform/110b0000.pinctrl, gpz0:

GPIOs 36-39, platform/110b0000.pinctrl, gpz1:

GPIOs 40-44, platform/110b0000.pinctrl, gpz2:

GPIOs 45-48, platform/110b0000.pinctrl, gpz3:

GPIOs 49-52, platform/138e0000.pinctrl, gpc0:

GPIOs 53-55, platform/13750000.pinctrl, gpr0:

GPIOs 56-63, platform/13750000.pinctrl, gpr1:

GPIOs 64-65, platform/13750000.pinctrl, gpr2:

GPIOs 66-69, platform/13750000.pinctrl, gpr3:

GPIOs 70-76, platform/13750000.pinctrl, gpr4:

GPIOs 77-78, platform/104e0000.pinctrl, gpm0:

GPIOs 79-82, platform/138c0000.pinctrl, gpc3:

GPIOs 83-90, platform/139c0000.pinctrl, gpb0:
 gpio-85  (sda                 ) in  hi
 gpio-86  (scl                 ) in  hi

GPIOs 91-92, platform/139c0000.pinctrl, gpb1:

GPIOs 93-100, platform/139c0000.pinctrl, gpb2:

GPIOs 101-105, platform/139c0000.pinctrl, gpc1:

GPIOs 106-111, platform/139c0000.pinctrl, gpc2:

GPIOs 112-115, platform/139c0000.pinctrl, gpc5:

GPIOs 116-123, platform/139c0000.pinctrl, gpd0:

GPIOs 124-130, platform/139c0000.pinctrl, gpd1:
 gpio-124 (WLAN_REG_ON         ) out lo

GPIOs 131-138, platform/139c0000.pinctrl, gpd2:
 gpio-131 (scl                 ) in  hi
 gpio-132 (sda                 ) in  hi
 gpio-133 (GPIO_UART_SEL       ) out hi
 gpio-137 (GPS_PWR_EN          ) out lo

GPIOs 139-143, platform/139c0000.pinctrl, gpd3:
 gpio-140 (scl                 ) out hi
 gpio-141 (sda                 ) in  hi
 gpio-142 (scl                 ) in  hi
 gpio-143 (sda                 ) in  hi

GPIOs 144-151, platform/139c0000.pinctrl, gpe0:
 gpio-144 (nfc_firm            ) out lo
 gpio-150 (CP_RST_N            ) out hi

GPIOs 152-156, platform/139c0000.pinctrl, gpe1:

GPIOs 157-161, platform/139c0000.pinctrl, gpf0:

GPIOs 162-169, platform/139c0000.pinctrl, gpf1:

GPIOs 170-171, platform/139c0000.pinctrl, gpf2:

GPIOs 172-174, platform/138d0000.pinctrl, gpc4:
```