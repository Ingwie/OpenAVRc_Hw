# Shield update
Like the wireless trainer system project, this telemetry system uses an ESP32-C3 connected to the Bluetooth port.  
It is therefore necessary to implement the same corrections/modifications for this project.  

Several shield PCBs were produced, versions 2.0 to 2.2.  
The first two need to be slightly modified.  

## Shield v2.0
When the v2.0 board was created, Bluetooth functionality was not yet implemented.  
The pin assignment that activates it was not yet defined.  
Therefore, a connection must be created between pin G4 and resistor R40.  
![](https://github.com/Ingwie/OpenAVRc_Hw/blob/V3/Bluetooth_Replacement/Hardware/Shield_v2.0_update.png)  
The Q1 MOSFET (BSS84) also needs to be replaced with a much more efficient OA3401.  
Change R5 connection to P10 pin 1.  
![](Shield_v2.0-v2.1_sch_update.png)  
![](v2.0_pcb_mod.png)  

## Shield v2.1
During the creation of PCB v2.1, the pin that controlled the HC05 was initially assigned to a pin that was subsequently reassigned to the Bluetooth KEY pin.  
This connection must be broken to connect resistor R40 to pin G4.  
![](Shield_v2.1_update.png)  
Just like in version v2.0, you need to replace the Q1 mosfet with an oa3401.  
Change R5 connection to P10 pin 1.  
![](Shield_v2.0-v2.1_sch_update.png)  
![](v2.1_pcb_mod.png)  

## Shield v2.2
R44 and R46 must not be installed. Replace R44 with a wire or a 0 ohm resistor.  
![](Shield_v2.2_update.png)  
![](Shield_v2.2_sch_update.png)  

## Summary
| ** Shield v2.0 ** | ** Shield v2.1 ** | ** Shield v2.2 ** |
| :---: | :---: | :---: |
| <img src="BT_v2.0.png" width="150" /> | <img src="BT_v2.1.png" width="150" /> | <img src="BT_v2.2.png" width="150" /> |


# Wireless HC05 PCB simulator for External JR Bay
This board is usable with a RC transmitter as a Tx16s who has an external JR bay.  
It accept CPPM and SBUS ouput or CPPM and SBUS input .  

## Schematic
![](ESPNOW_Trainer.png)  

## PCB
| ** Top view ** | ** Bottom view ** |
| :---: | :---: |
| <img src="JR_Bay/ESPNOW_Trainer_Top-v1.1.jpg" width="150" /> | <img src="JR_Bay/ESPNOW_Trainer_Bot-v1.1.jpg" width="150" />|

### PCB v1.0 change
Due to a programming change, on version v1.0 of the PCB, the button was moved from pin 10 to pin 9.  
It is therefore necessary to cut the connection between J3 and pin 10 and make a connection between J3 and pin 9.  
![](JR_Bay/v1.0_mod.png)  

## How to use
These commands are intended for diagnostics and configuration.
They do not interfere with OpenAVRc operation.

```
Commands:
  help
  ?
  debug on
  debug off
  status
  gpssat <0..255>
  gpssat off
```
