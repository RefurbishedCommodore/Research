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
| Multimeter | Zoyi | ZT-703S | Open OSC Firmware: 0.23.32<BR>REL disabled<BR>Logging enabled<BR>Manual 250 Ohm mode<BR>Output voltage in resistance mode: 1.005 VDC |
| Multimeter probes | XZZ | P2 | Internal resistance: 0.03 Ω (*) |
| Dupont cables |  |  | Internal resistance: 0.08 Ω (**) |

</div>

(*) The measured resistance varies. This is due to the multimeter(s) used noe being able, or calibrated, to such fine low resistance values. Measuring the resistance with the Zoyi ZT-703S multimeter the readings varies from 0.00 - 0.03 Ω. With the Fuzzr FR17B+ the read value is 0.0 Ω. The Zoyi ZT-703S has a 25 counts multimeter, and the Fuzzr FR17B+ has a 6500 count meter. 

(**) The internal resistance from the Dupont cables is the sum of both two cables in series. The measurement is done connecting the two Dupont cables together, and then using the P2 probes to measure the resistance with the Zoyi ZT-703S multimeter. Note that 0.03 Ω are subtracted from the readings (due to the internal resistance of the P2 probes). 

For more information about the multimeter, and the multimeter probes, please check links as listed below.

- [Multimeter](https://zotektools.com/?lm1/37.html)
- [Multimeter probes](https://www.aliexpress.com/item/1005012236171514.html)

## Test points

The two Dupont wires are connected to the C64 keyboard connector according to the keyboard matrix shown below ([credits](https://ist.uwaterloo.ca/~schepers/MJK/keyboard_int.html))

<p align="center">
    <img src="Images/Setup_02.gif" alt="Description" width="500">
</p>

From the keyboard matrix we can see that the key "A" is associated with CIA bit #1 on PORT A (COL), and with bit #2 on PORT B (ROW). With this information we can then check which pin on the C64 keyboard connector these bits are associated with ([credits](https://ist.uwaterloo.ca/~schepers/MJK/keyboard_int.html)).

<p align="center">
    <img src="Images/Setup_03.gif" alt="Description" width="700">
</p>

So, for the "A" key we can see that it is connected to pin #19 (bit #1 PORT A) and pin #10 (bit #2 PORT B) on the C64 keyboard connector.

In the table below the test points that are used in this measurement are listed.

<div align="center">
    
| Key | Connector pin PORT A | Connector pin PORT B |
|:----------:|:----------:|:----------:|
| "A" | 19 | 10 |
| "S" |  19 | 7  |
| "D" |  18 | 10  |
| "F" |  18 | 7 |
| "W" | 19   | 11 |
| "G" |  17  |  10 |

</div>

# Logging sessions

In the table below the logging sessions, in CSV format, containing the measurements can be downloaded.

**INFORMATION:**

- The ZIP file contains a log file for each individual key ("A","S","D","F","W" and "G")
- For each CSV log file the following applies:
  - The key is pressed 20 times with a short pause between each key press
  - Between each key press the measured value is "OL" (Open Line)
  - At the end of the 20 key presses, the key is held down firmly until the reading settles. This will be lowest Ohms value each key will give.



<div align="center">
    
| Keyboard Serial No. | Keyboard Model | Log files (CSV) |
|:----------:|:----------:|:----------:|
| 17830803 | 326166-02 | [Download](https://github.com/RefurbishedCommodore/Research/blob/main/Commodore%2064/Keyboard/Logs/SerNo_17830803.zip) |
| 50900610 | 326166-04 | [Download](https://github.com/RefurbishedCommodore/Research/blob/main/Commodore%2064/Keyboard/Logs/SerNo_50900610.zip) |

</div>

