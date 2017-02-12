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

## Masks and brightness of outputs

## CV values
0. Address of the module
1. reserved
2. Priority
3. fast clock enabled: 0 - switched off, 1 - switched on, overridable by other modi, 2 - switched on, fast clock always overrides other modi
4. React on input message: 0 - switched off, x > 0 -> x is the address
5. Mask if input message is high
6. Mask if input message is low
7. Brightness output 0
8. Brightness output 2
9. Brightness output 3
10. Brightness output 4
11. Brightness output 5
12. Brightness output 6
13. Brightness output 7
14. Brightness output 8
15. Brightness output 9
16. Brightness output 10
17. Brightness output 11
18. Brightness output 12
19. Brightness output 13
20. Brightness output 14
21. Brightness output 15