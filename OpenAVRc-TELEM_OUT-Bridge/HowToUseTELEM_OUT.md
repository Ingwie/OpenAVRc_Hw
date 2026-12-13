# How to use TELEM_OUT
In these explanations, I'm using a **TX16S MkII radio running EdgeTX** as an alternative radio.  

## First Use

1. TELEM_OUT is integrated into the OpenAVRc firmware but remains an optional feature.  
	Since the system uses the same connection port as the HC05 Bluetooth module, TELEM_OUT must be selected within the desktop compilation tool.  
	Enabling this option prevents the use of the HC05 Bluetooth module.  
	TELEM_OUT does not add any new screens to the firmware; it merely creates a serial connection to carry telemetry data.  

2. Update the OpenAVRc transmitter with the new firmware.  

3. Depending on the version of the shield, it may be necessary to make modifications to it.  
  
4. Connect an ESP32-C3 OLED to the Bluetooth port.  
  
5. Install the Android application `Telemetry viewer` on your smartphone.  
	[Android application only](Softwares\Android\app-release_2.6.1_9-11-2026.apk).  


## Normal Operation
  - Power ON your radio.  
  - Connection is automatic.  
  - Open your Bluetooth feature on your smartphone.  
  - Open your Android application.  
  - Select `CONNECT` and choose `Bluetooth BLE`.  
  - You can choose which sensors to view in the app by tapping the `Settings` logo and then selecting the sensors you wish to see under the `Sensors` section.  
  
## Use serial commands
It's possible to configure the two esp32 by serial commands.  
```
  h              -> help

```
