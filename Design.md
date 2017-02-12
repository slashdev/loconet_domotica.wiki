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
| 15 | Brightness output 0                 | 0 - 255 |
| 16 | Brightness output 2                 | 0 - 255 |
| 17 | Brightness output 3                 | 0 - 255 |
| 18 | Brightness output 4                 | 0 - 255 |
| 19 | Brightness output 5                 | 0 - 255 |
| 20 | Brightness output 6                 | 0 - 255 |
| 21 | Brightness output 7                 | 0 - 255 |
| 22 | Brightness output 8                 | 0 - 255 |
| 23 | Brightness output 9                 | 0 - 255 |
| 24 | Brightness output 10                | 0 - 255 |
| 25 | Brightness output 11                | 0 - 255 |
| 26 | Brightness output 12                | 0 - 255 |
| 27 | Brightness output 13                | 0 - 255 |
| 28 | Brightness output 14                | 0 - 255 |
| 29 | Brightness output 15                | 0 - 255 |
|    | **React on address 1**              |           |
| 30 | Loconet address of input message    | 0 - 65535 |
| 31 | Mask on for high input message #31  | 0 - 65535 |
| 32 | Mask off for high input message #31 | 0 - 65535 |
| 33 | Mask on for low input message #31   | 0 - 65535 |
| 34 | Mask off for low input message #31  | 0 - 65535 |
|    | **React on address 2**              |           |
| 35 | Loconet address of input message    | 0 - 65535 |
| 36 | Mask on for high input message #36  | 0 - 65535 |
| 37 | Mask off for high input message #36 | 0 - 65535 |
| 38 | Mask on for low input message #36   | 0 - 65535 |
| 39 | Mask off for low input message #36  | 0 - 65535 |
|    | **React on address 3**              |           |
| 40 | Loconet address of input message    | 0 - 65535 |
| 41 | Mask on for high input message #41  | 0 - 65535 |
| 42 | Mask off for high input message #41 | 0 - 65535 |
| 43 | Mask on for low input message #41   | 0 - 65535 |
| 44 | Mask off for low input message #41  | 0 - 65535 |
|    | **React on address 4**              |           |
| 45 | Loconet address of input message    | 0 - 65535 |
| 46 | Mask on for high input message #46  | 0 - 65535 |
| 47 | Mask off for high input message #46 | 0 - 65535 |
| 48 | Mask on for low input message #46   | 0 - 65535 |
| 49 | Mask off for low input message #46  | 0 - 65535 |
|    | **React on address 5**              |           |
| 50 | Loconet address of input message    | 0 - 65535 |
| 51 | Mask on for high input message #51  | 0 - 65535 |
| 52 | Mask off for high input message #51 | 0 - 65535 |
| 53 | Mask on for low input message #51   | 0 - 65535 |
| 54 | Mask off for low input message #51  | 0 - 65535 |
|    | **React on address 6**              |           |
| 55 | Loconet address of input message    | 0 - 65535 |
| 56 | Mask on for high input message #56  | 0 - 65535 |
| 57 | Mask off for high input message #56 | 0 - 65535 |
| 58 | Mask on for low input message #56   | 0 - 65535 |
| 59 | Mask off for low input message #56  | 0 - 65535 |

From 60 - 239 the addresses are used for the fast clock modus:

|Time|Mask on|Mask off|
|----|-------|--------|
|60|61|62|
|63|64|65|
|66|67|68|
|69|70|71|
|72|73|74|
|75|76|77|
|78|79|80|
|81|82|83|
|84|85|86|
|87|88|89|
|90|91|92|
|93|94|95|
|96|97|98|
|99|100|101|
|102|103|104|
|105|106|107|
|108|109|110|
|111|112|113|
|114|115|116|
|117|118|119|
|120|121|122|
|123|124|125|
|126|127|128|
|129|130|131|
|132|133|134|
|135|136|137|
|138|139|140|
|141|142|143|
|144|145|146|
|147|148|149|
|150|151|152|
|153|154|155|
|156|157|158|
|159|160|161|
|162|163|164|
|165|166|167|
|168|169|170|
|171|172|173|
|174|175|176|
|177|178|179|
|180|181|182|
|183|184|185|
|186|187|188|
|189|190|191|
|192|193|194|
|195|196|197|
|198|199|200|
|201|202|203|
|204|205|206|
|207|208|209|
|210|211|212|
|213|214|215|
|216|217|218|
|219|220|221|
|222|223|224|
|225|226|227|
|228|229|230|
|231|232|233|
|234|235|236|
|237|238|239|