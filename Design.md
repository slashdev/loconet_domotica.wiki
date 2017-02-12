# Loconet Domotica module
This module is intended to be used in e.g. houses to switch on or off different lights. The module works with a mask for 16 outputs. 
The code supports up to 16 outputs.

## Modi
The module supports three modi:
* Fast clock enabled
* React on an input message (B2, opc_input_rep)
* Indiviual switches per output (switch using opc_sw_req)

### Modus: Fast clock enabled
### Modus: React on input message
In CV value 4 the address is stored of the device on which the domotica unit will respond. If the address sends a high value, the mask of CV value 5 will be used to switch outputs on/off. If the address sends a low value, the mask of CV value 6 will be used to switch outputs on/off

### Modus: Individual switches
The module has X+1 addresses, that can be used to switch outputs on/off, by sending a opc_sw_req to the module. Let M be the address of the module, set in CV 0. Then:

    M+0: output 0 is switched
    M+1: output 1 is switched
    ...
    M+15: output 15 is switched
    M+16: all outputs are switched

## Masks
We use masks to switch the output, bitwise.3

|15   |14   |13   |12   |11   |10   |09   |08   |07   |06   |05   |04   |03   |02   |01   |00   |
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
|Out15|Out14|Out13|Out12|Out11|Out10|Out09|Out08|Out07|Out06|Out05|Out04|Out03|Out02|Out01|Out00|

For example value 65535 switches all outputs, value 34945 switches outputs 0, 7, 11 and 15.

## Denoting time in the interval CVs

## CV values
|CV |Name                                  |Possible values|
|---|--------------------------------------|---------------|
| 0 | Address of the module                | 1 - 65535 |
| 1 | Reserved                             | 1210 |
| 2 | Priority                             | 1-10 |
| 3 | Fast clock modus                     |0 - switched off|
|   |                                      |1 - switched on, overridable by other modi|
|   |                                      |2 - switched on, fast clock always overrides other modi|
| 16 | Brightness output 0                 | 0 - 255 |
| 17 | Brightness output 2                 | 0 - 255 |
| 18 | Brightness output 3                 | 0 - 255 |
| 19 | Brightness output 4                 | 0 - 255 |
| 20 | Brightness output 5                 | 0 - 255 |
| 21 | Brightness output 6                 | 0 - 255 |
| 22 | Brightness output 7                 | 0 - 255 |
| 23 | Brightness output 8                 | 0 - 255 |
| 24 | Brightness output 9                 | 0 - 255 |
| 25 | Brightness output 10                | 0 - 255 |
| 26 | Brightness output 11                | 0 - 255 |
| 27 | Brightness output 12                | 0 - 255 |
| 28 | Brightness output 13                | 0 - 255 |
| 29 | Brightness output 14                | 0 - 255 |
| 30 | Brightness output 15                | 0 - 255 |
|    | **React on address 1**              |           |
| 31 | Loconet address of input message    | 0 - 65535 |
| 32 | Mask on for high input message #31  | 0 - 65535 |
| 33 | Mask off for high input message #31 | 0 - 65535 |
| 34 | Mask on for low input message #31   | 0 - 65535 |
| 35 | Mask off for low input message #31  | 0 - 65535 |
|    | **React on address 2**              |           |
| 36 | Loconet address of input message    | 0 - 65535 |
| 37 | Mask on for high input message #36  | 0 - 65535 |
| 38 | Mask off for high input message #36 | 0 - 65535 |
| 39 | Mask on for low input message #36   | 0 - 65535 |
| 40 | Mask off for low input message #36  | 0 - 65535 |
|    | **React on address 3**              |           |
| 41 | Loconet address of input message    | 0 - 65535 |
| 42 | Mask on for high input message #41  | 0 - 65535 |
| 43 | Mask off for high input message #41 | 0 - 65535 |
| 44 | Mask on for low input message #41   | 0 - 65535 |
| 45 | Mask off for low input message #41  | 0 - 65535 |
|    | **React on address 4**              |           |
| 46 | Loconet address of input message    | 0 - 65535 |
| 47 | Mask on for high input message #46  | 0 - 65535 |
| 48 | Mask off for high input message #46 | 0 - 65535 |
| 49 | Mask on for low input message #46   | 0 - 65535 |
| 50 | Mask off for low input message #46  | 0 - 65535 |
|    | **React on address 3**              |           |
| 41 | Loconet address of input message    | 0 - 65535 |
| 42 | Mask on for high input message #41  | 0 - 65535 |
| 43 | Mask off for high input message #41 | 0 - 65535 |
| 44 | Mask on for low input message #41   | 0 - 65535 |
| 45 | Mask off for low input message #41  | 0 - 65535 |
|    | **React on address 4**              |           |
| 46 | Loconet address of input message    | 0 - 65535 |
| 47 | Mask on for high input message #46  | 0 - 65535 |
| 48 | Mask off for high input message #46 | 0 - 65535 |
| 49 | Mask on for low input message #46   | 0 - 65535 |
| 50 | Mask off for low input message #46  | 0 - 65535 |
|    | **React on address 5**              |           |
| 51 | Loconet address of input message    | 0 - 65535 |
| 52 | Mask on for high input message #51  | 0 - 65535 |
| 53 | Mask off for high input message #51 | 0 - 65535 |
| 54 | Mask on for low input message #51   | 0 - 65535 |
| 55 | Mask off for low input message #51  | 0 - 65535 |
|    | **React on address 6**              |           |
| 56 | Loconet address of input message    | 0 - 65535 |
| 57 | Mask on for high input message #56  | 0 - 65535 |
| 58 | Mask off for high input message #56 | 0 - 65535 |
| 59 | Mask on for low input message #56   | 0 - 65535 |
| 60 | Mask off for low input message #56  | 0 - 65535 |