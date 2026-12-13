# Compilations
This HC05 simulator firmware for an Mini ESP32C3 Oled can be compiled with the Arduino IDE 2.3.7.  

## How to compile and upload
1. Open your Arduino IDE.  
2. Install the Espressif json link.  
```
https://espressif.github.io/arduino-esp32/package_esp32_index.json  
```
3. Select ONLY the 3.3.8 core version.  
![](BUILD_FROM_SOURCES/EPS32C3_Core_3.3.8.png)  
4. Download these [libraries](BUILD_FROM_SOURCES/libraries.zip).  
5. Unzip our [software](BUILD_FROM_SOURCES/).  
6. Select settings. 
  - select the board **esp32/ESP32 C3 Dev Module** or **esp32/ESP32 S3 Dev Module** (for joystick feature only).  
  - use C3 settings that follow.  
  ![pic](BUILD_FROM_SOURCES/compilation_C3.png)  
  - use S3 settings that follow.  
  ![pic](compilation_S3.png)  
7. Compile and upload the sketch.  

With the 1.8c version and more, It's possible to use an [OTA upload mode](Software_Upload_OTA.md).  

## Follow instructions
[How to Use](../HowToUseTraining.md)  