# Key press resistance measurements

The purpose of this research is to measure the resistance when certain keys on the Commodore 64 keyboard are pressed. The keys that will be measured are "S", "D", "F", "A", "W" and "G". 

## Test setup

To measure the key press resistance a simple test is set up like the illustration below (**NOTE:** In the illustration below the resistance of the "A" key is measured). The keyboard connector is removed from the Commodore 64, and instead the keyboard connector is used for measuring the resistance when a key is pressed with a multimeter. To avoid damaging the the female keyboard connector, and to streamline the test process, two Dupont cables are used to interface the multimeter and the keyboard connector.

<p align="center">
    <img src="Images/Setup_01.png" alt="Description" width="800">
</p>

20 readings for each key are done, releasing and pressing it again with normal typing pressure.

**DISCLAIMER:** Measuring the correct resistance from key presses on the Commodore 64 is not straightforward. For each key press the downward force will change slightly (as this is done manually) creating a slightly difference in resistance. Also, it takes time for the multimeter to settle on the measured value. Nevertheless, the readings should bring information on the boundaries (maximum and minimum) - and also the mean value - of normal key presses on the Commodore 64. 

## Test equipment

<div align="center">
    
| Description | Manufactor | Model | Note |
|:----------:|:----------:|:----------:|:----------:|
| Multimeter | Zoyi | ZT-203S | Open OSC Firmware: 0.23.32 |
| Multimeter probes | XZZ | P2 | Internal resistance: 0.03 Ω |

</div>

For more information about the multimeter, and the multimeter probes, please check links as listed below.

- [Multimeter](https://zotektools.com/?lm1/37.html)
- [Multimeter probes](https://www.aliexpress.com/item/1005012236171514.html)

## Test points

The two Dupont wires are connected to the C64 keyboard connector according to the keyboard matrix shown below ([credits](https://ist.uwaterloo.ca/~schepers/MJK/keyboard_int.html))

<p align="center">
    <img src="Images/Setup_02.gif" alt="Description" width="500">
</p>

From the keyboard matrix we can see that the key "A" is associated with CIA bit #1 on PORT A, and with bit #2 on PORT B. With this information we can then check which pin on the C64 keyboard connector these bits are associated with ([credits](https://ist.uwaterloo.ca/~schepers/MJK/keyboard_int.html)).

<p align="center">
    <img src="Images/Setup_03.gif" alt="Description" width="500">
</p>
