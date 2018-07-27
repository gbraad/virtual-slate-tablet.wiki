Using a CSR 4.0 Bluetooth radio, setup using Zadig to use the WinUSB driver

```
PS> node .\peripheral-explorer.js f38222513936
peripheral with ID f38222513936 found
  Local Name        = Bamboo Slate
  Manufacturer Data = 55472d434c522e7361
  Service Data      = []
  Service UUIDs     =

services and characteristics:
1800 (Generic Access)
  2a00 (Device Name)
    properties  read, write
    value       42616d626f6f20536c617465 | 'Bamboo Slate'
  2a01 (Appearance)
    properties  read
    value       0000 | '  '
  2a04 (Peripheral Preferred Connection Parameters)
    properties  read
    value       0600060002002c01 | '   ,'
1801 (Generic Attribute)
  2a05 (Service Changed)
    properties  indicate
000015231212efde1523785feabcd123
  000015241212efde1523785feabcd123
    properties  read, notify
    value       a112af41a2140000a74194140000ffffffffffff | '!/A"  'A  '
  000015251212efde1523785feabcd123
    properties  read, indicate
    value       00 | ' '
ffee0001bbaa99887766554433221100
  ffee0002bbaa99887766554433221100
    properties  writeWithoutResponse, write
  ffee0003bbaa99887766554433221100
    properties  notify
  ffee0004bbaa99887766554433221100
    properties  indicate
180f (Battery Service)
  2a19 (Battery Level)
    properties  read, notify
    value       64 | 'd'
180a (Device Information)
  2a29 (Manufacturer Name String)
    properties  read
    value       5761636f6d20436f2e2c204c74642e | 'Wacom Co., Ltd.'
  2a24 (Model Number String)
    properties  read
    value       436f6c756d626961 | 'Columbia'
  2a25 (Serial Number String)
    properties  read
    value       463338323232353133393336 | 'F38222513936'
  2a26 (Firmware Revision String)
    properties  read
    value       533131305f382e302e30 | 'S110_8.0.0'
  2a28 (Software Revision String)
    properties  read
    value       4231363038303561 | 'B160805a'
  2a50 (PnP ID)
    properties  read
    value       006a0529030100 | ' j) '
6e400001b5a3f393e0a9e50e24dcca9e
  6e400003b5a3f393e0a9e50e24dcca9e
    properties  notify
  6e400002b5a3f393e0a9e50e24dcca9e
    properties  writeWithoutResponse, write
3a340720c57211e586c50002a5d5c51b
  3a340721c57211e586c50002a5d5c51b
    properties  notify
000015301212efde1523785feabcd123
  000015321212efde1523785feabcd123
    properties  writeWithoutResponse
  000015311212efde1523785feabcd123
    properties  write, notify
  000015341212efde1523785feabcd123
    properties  read
    value       0100 | ' '
```

LiveMode is available as the following characteristics: 000015241212efde1523785feabcd123, 000015251212efde1523785feabcd123 (notify and indicate REAL_TIME state). Nothing in the hardware prevents this from working on a PC.