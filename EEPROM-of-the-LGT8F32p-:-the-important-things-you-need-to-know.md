# EEPROM of the LGT8F32p : the important things you need to know 

(2021-03-01 : this doc is work in progress)


## Intro : two EEPROM libraries are available 

The original EEPROM library provided by LGT is not compatible with the standard Arduino EEPROM library, and it is limited to 512 bytes of EEPROM which will "overrun to zero" (if you write from 512 to 1023, it will actually overwrite from 0 to 511).

The new EEPROM library keeps compatibility with the original LGT EEPROM library, adds an extended C/C++ API, and adds the standard Arduino EEPROM Library. It is being tested here : https://github.com/dbuezas/lgt8fx/pull/64

It is specifically developped for the 328p variants, but basic support and backward compatibility have been added for 88a, 88d and 328d (despite it has not yet been tested on these specific MCU).

Because of the specificities of the LGT8Fx MCU, there will be some caveats and drawbacks that you should be made aware of.

## Summary :
1. [the EEPROM memory is emulated](#h-1)
2. [you can change the size of the emulated EEPROM](#h-2)
3. [each 1KB of emulated EEPROM occupies 2KB of main Flash memory](#h-3)
4. [for each 1KB of emulated EEPROM, only 1020 are available](#h-4)
5. [Increasing the size of the EEPROM will overwrite the boot-loader](#h-5)
6. [Increasing the size of the EEPROM might overwrite a part of your program](#h-6)
7. [The new EEPROM library](#h-7) <br>
    7.1 [the new C/C++ API](#h-7-1) <br>
    7.2 [the new LGT EEPROM API](#h-7-2) <br>
    7.3 [the new Arduino EEPROM API](#h-7-3) <br>
8. [LGT8Fx8-A and LGT8Fx8-D support](#h-8)

## 1) The EEPROM memory is emulated <a id="h-" />

There is no real EEPROM memory embedded.

Instead, it contains an hardware module whose purpose is to emulate EEPROM using the top of the main Flash memory.

This mean that the emulated EEPROM will share space with the program memory and the boot-loader.


## 2) You can change the size of the emulated EEPROM <a id="h-2" />

By default, the size of this emulated EEPROM is set to 1KB, and it can be changed at run-time to 0KB, 1KB,2KB, 4K or 8KB.

However, changing its size at run-time might have some consequences that detailed below.

## 3) Each 1KB of emulated EEPROM occupies 2KB of main Flash memory <a id="h-3" />

When a EEPROM/FLash memory cell is blank (filled with 0xFF), it is possible to write data directly into it. ( Only bits set to 0 can be written ).

So, when you want to update a non-blank cell of the emulated EEPROM, this cell has to be erased first. But, because the EEPROM is emulated using Flash memory, it is not possible to erase one single cell alone : The Flash memory is organized in page of 1KB, and only a full 1KB page can be erased.

To prevent data-loss, the controller of the emulated EEPROM uses an algorithm based on "page-flipping" : as a consequence, each 1KB of emulated EEPROM  will use 2 pages of Flash memory.

One page is "current", and the other is "old".

Then, each time a memory cell needs to be updated, the controller erases the old page, copies the updated data from the current page to the old page, and flips them : the old page becomes the current page, and current page become the old page.

## 4) For each 1KB of emulated EEPROM, only 1020 are available <a id="h-4" />

Because of the "page-flipping" algorithm, the emulated EEPROM controller has to keep track of which page is the current, and which page is the old. For this purpose, it uses the last cell of each 1KB page to write a flag. At the hardware level, on the 328p, each cell of the Flash memory is 32bits wide (4 bytes). 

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

## 5) Increasing the size of the EEPROM will overwrite the boot-loader <a id="h-5" />

The [default bootloader](https://github.com/dbuezas/lgt8fx/tree/master/lgt8f/bootloaders/lgt8fx8p) is stored from `0x7400` to `0x77ff`. 

So, increasing the size of the EEPROM above 1KB will overwrite this boot-loader.

The only way to restore the boot-loader is using [an ISP](https://github.com/SuperUserNameMan/LGTISP).

But if you have an ISP, you don't need the boot-loader anymore.

## 6) Increasing the size of the EEPROM might overwrite a part of your program <a id="h-6" />

Larger emulated EEPROM will leave less space available into the Flash for your program. If you don't calculate correctly, they might overlap.

## 7) The new EEPROM library <a id="h-7" />

As mentioned, the new EEPROM library is being tested here : https://github.com/dbuezas/lgt8fx/pull/64

It is written specifically for the LGT8F328p MCU. <br>
Basic support has been added for LGT8F88a, 88d and 328d, and features specific to the 328p have been back-ported. However, it has not been tested on these variants so far.<br>
If you encounter issues with other LGT MCU, please, let us know so we can improve compatibility.

This new library offers 3 API :
- the slightly improved LGT EEPROM object API
- the standard Arduino EEPROM object API
- a lower level C/C++ API internally used by both EEPROM API implementations that you could use to optimize your code

The LGT C/C++ API will always be available when ``#include <EEPROM.h>``.

But you will have to choose between the LGT EEPROM API or the Arduino EEPROM API (default).

If you want the LGT EEPROM API, you will have to :
```` C++
#define USE_LGT_EEPROM_API
#include <EEPROM.h>
````

### 7.1) the new C/C++ API <a id="h-7-1" />

This C/C++ API contains functions and macro used internally by the EEPROM classes.

It contains the original LGT C/C++ API, plus some improvements.

By default, this new improved version of the LGT C/C++ API will automatically skip the holes at the end of each 1KB page. 
But you can disable this behaviour by setting the last parameter (namely `real_address_mode`) of each function to `true`.

```` C++

// Change the size of the EEPROM at runtime :
// - valid values are : 0, 1, 2, 4 and 8.
// - /!\ This function will have no effect on 88a and 88d.
void lgt_eeprom_init( uint8_t number_of_1KB_pages = 1 ); 

// Return the current size of the EEPROM in bytes :
// - if theoretical is false (default), returns the number of bytes actually 
//  available for write (does not count the holes at the end of each 1KB page)
// - if theoretical is true, returns the theoretical size of the EEPROM 
// ( include the holes at the end of each 1KB page ).
int lgt_eeprom_size( bool theoretical = false );

// Converts a continuous space address to a real hardware address :
// - this helper function is used internally to automatically skip the holes 
//   at the end of each 1KB page.
uint16_t lgt_eeprom_continuous_address_to_real_address( uint16_t address );

// Read and write a byte :
// - if the last parameter is false (default), the address will be automatically 
//  converted to skip the holes at the end of each 1KB page
uint8_t lgt_eeprom_read_byte( uint16_t address, bool real_address_mode = false );
void lgt_eeprom_write_byte( uint16_t address, uint8_t value, bool real_address_mode = false );

// Read and write a buffer :
// - if the last parameter is false (default), the address will be automatically 
//  converted to skip the holes at the end of each 1KB page
void lgt_eeprom_read_block( uint8_t *pbuf, uint16_t address, uint8_t len, bool real_address_mode = false );
void lgt_eeprom_write_block( uint8_t *pbuf, uint16_t address, uint8_t len, bool real_address_mode = false );

// Read and write native 32bits data :
// - on the 328p, at the hardware level, the Flash/EEPROM is organized in 32bits cells (which contains 4 bytes).
//   It is, thus, more optimized to read/write from/to the EEPROM as 32bits aligned data.
// - /!\ These 2 specific functions do not skip the holes at the end of each 1KB page !
// - /!\ These 2 specific functions are emulated on 88a, 88d and 328d variants.
uint32_t lgt_eeprom_read32( uint16_t address );
void lgt_eeprom_write32( uint16_t address, uint32_t value );

// Read and write native 32bits buffer :
// - at the hardware level, the Flash/EEPROM is organized in 32bits cells (which contains 4 bytes).
//   It is, thus, more optimized to read/write from/to the EEPROM as 32bits aligned data.
// - "SWM" stands for "Serial Write Mode". It prevents flipping pages between each write, which is 
//   the most optimized way to write a buffer into the emulated EEPROM.
// - /!\ These 2 specific functions do not skip the holes at the end of each 1KB page !
// - /!\ These 2 specific functions are emulated on 88a, 88d and 328d variants.
void lgt_eeprom_writeSWM( uint16_t address, uint32_t *pData, uint8_t length );
void lgt_eeprom_readSWM( uint16_t address, uint32_t *pData, uint8_t length );

// MACRO : enable and disable the "SWM" mode :
// - they are used internally by lgt_eeprom_writeSWM().
// - /!\ These 2 specific functions are emulated on 88a, 88d and 328d variants.
lgt_eeprom_SWM_ON();
lgt_eeprom_SWM_OFF();

````

## 7.2) The new LGT EEPROM API <a id="h-7-2" />

TODO

## 7.3) The new Arduino EEPROM API <a id="h-7-3" />

TODO

## 8) LGT8Fx8-A and LGT8Fx8-D support <a id="h-8" />

TODO

## ( TO BE CONTINUED )