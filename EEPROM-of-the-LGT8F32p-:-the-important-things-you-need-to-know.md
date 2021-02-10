# EEPROM of the LGT8F32p : the important things you need to know 

(2021-02-10 : this doc is work in progress)

## 0) two EEPROM library are available 

The original EEPROM library provided by LGT is not compatible with the standard Arduino EEPROM library, and it is limited to 512 bytes of EEPROM which will "overrun to zero" (if you write from 512 to 1023, it will actually overwrite from 0 to 511).

The new EEPROM library is compatible with both the original LGT EEPROM library and the standard Arduino EEPROM Library. It is being tested here : https://github.com/dbuezas/lgt8fx/pull/64

Because of the specificity of the LGT8F32p, there will be some caveats and drawbacks that you should be made aware of.


## 1) the EEPROM memory is emulated

On the LGT8F32p, there is no real EEPROM memory embedded.

Instead, it contains an hardware module whose purpose is to emulate EEPROM using the top of the main Flash memory.

This mean that the emulated EEPROM will share space with the program memory and the boot-loader.

## 2) you can change the size of the emulated EEPROM

By default, the size of this emulated EEPROM is set to 1KB, and it can be changed at run-time to 0KB, 1KB,2KB, 4K or 8KB.

However, changing its size at run-time might have some consequences that detailed below.

## 3) each 1KB of emulated EEPROM occupies 2KB of main Flash memory

When a EEPROM/FLash memory cell is blank (filled with 0xFF), it is possible to write data directly into it. ( Only bits set to 0 can be written ).

So, when you want to update a non-blank cell of the emulated EEPROM, this cell has to be erased first. But, because the EEPROM is emulated using Flash memory, it is not possible to erase one single cell alone : The Flash memory is organized in page of 1KB, and only a full 1KB page can be erased.

To prevent data-loss, the controller of the emulated EEPROM uses an algorithm based on "page-flipping" : as a consequence, each 1KB of emulated EEPROM  will use 2 pages of Flash memory.

One page is "current", and the other is "old".

Then, each time a memory cell needs to be updated, the controller erases the old page, copies the updated data from the current page to the old page, and flips them : the old page becomes the current page, and current page become the old page.

## 4) for each 1KB of emulated EEPROM, only 1020 are available

Because of the "page-flipping" algorithm, the emulated EEPROM controller has to keep track of which page is the current, and which page is the old. For this purpose, it uses the last cell of each 1KB page to write a flag. At the hardware level, each cell of the Flash memory is 32bits wide (4 bytes). 

When the emulated EEPROM is set to 1KB (default), the only consequence is that only 1020 bytes will be available (instead of 1024). 

However, when the emulated EEPROM is set to 2KB, 4KB or 8KB, the consequence is that EVERY last cell of EACH 1KB pages will be unavailable !
In other words : there will be holes into the memory space of the emulated EEPROM ; the emulated EEPROM memory space will not be continuous.

Neither the algorithm of the controller, nor the original LGT EEPROM library did provide any solution to skip these holes automatically.

But the new EEPROM library ( being tested here : https://github.com/dbuezas/lgt8fx/pull/64 ) will automatically take care of these holes for you, unless you disable this feature.

| number of 1KB pages of the EEPROM | theoretical size of the EEPROM | actual available bytes | occupied space into main Flash memory | beginning address into Flash memory |
|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 | n/a |
| 1 | 1024 | 1020 | 2048 | 0x7800 |
| 2 | 2048 | 2040 | 4096 | 0x7000 |
| 4 | 4096 | 4080 | 8192 | 0x6000 |
| 8 | 8192 | 8160 | 16384 | 0x4000 |
| default | 1024 | 1020 | 2048 | 0x7800 |

## 5) Increasing the size of the EEPROM will overwrite the boot-loader

The [default bootloader](https://github.com/dbuezas/lgt8fx/tree/master/lgt8f/bootloaders/lgt8fx8p) is stored from `0x7400` to `0x77ff`. 

So, increasing the size of the EEPROM above 1KB will overwrite this boot-loader.

The only way to restore the boot-loader is using [an ISP](https://github.com/SuperUserNameMan/LGTISP).

But if you have an ISP, you don't need the boot-loader anymore.

## 6) Increasing the size of the EEPROM might overwrite a part of your program

Larger emulated EEPROM will leave less space available into the Flash for your program. If you don't calculate correctly, they might overlap.

## ( TO BE CONTINUED )