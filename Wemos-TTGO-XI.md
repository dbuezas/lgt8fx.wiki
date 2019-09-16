![Wemos Nano style](https://raw.githubusercontent.com/dbuezas/lgt8fx/master/docs/boards/TTGO_XI_8F328P-U_nano_V3.0_LQFP32.png)
# Wemos TTGO-XI board features:
* LGT8F328P processor in QFP-32 package
* Holtek HT42B534 USB<>serial bridge
* ASM1117 3.3V linear regulator
* Reset button
* Micro-USB device port
* Dual layer PCB with components on only one side
* Dimensions: 1" by 2" (25.4mm x 50.8mm) (the micro-USB connector extends beyond one end of the board)
* 32 pins in two 0.1" (0.254mm) pitch rows spaced 22.5mm
* Selectable 5/3.3V I/O voltage (by solder jumper on front of board)

# Front
![Front](https://github.com/dbuezas/lgt8fx/blob/master/docs/boards/LGT8F328P_TTGO_front.jpg)
# Back
![Back](https://github.com/dbuezas/lgt8fx/blob/master/docs/boards/LGT8F328P_TTGO_back.jpg)

# Issues
* The builtin LED is on output 12 instead of the standard 13.  Use the BUILTIN_LED define.