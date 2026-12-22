
  Firmware | Version | Options| Test | Prossessor | Board | Interface   
 :--- | :--- | :--- | :--- | :---  | :--- | :---  
Grbl_ESP32_R | v1.3a | HP | F | Espressif | ESP32 WROOM devkit V01 | U,W,Bt 
Grbl_ESP32 | v1.3a | H | F | Espressif | ESP32 WROOM devkit V01 | U,W,Bt
FluidNC | v4.0.1 | H | F | Espressif | ESP32 WROOM devkit V01 | W
uCNC | v1.17.4 | H | F | Raspberry | RP2040 | U, We 
uCNC | v1.17.3 | H | F | Espressif | ESP32 WROOM devkit V01 | U,W  
uCNC | v1.17.4 | H | F | Atmel | SAMD21 | We 
uCNC | v1.17.4 | H | F | Atmel | Arduino Mega 2560 R3 | We 
GRBL-L | v1.3 | H | F | Atmel | Arduino Uno R3 | U,We,Bte
GRBL-L | v1.3 | H | F | Atmel | Arduino Uno R3 Wi-Fi R3 RobotDyn | U,W
GRBL-L-Mega | v1.3 | H | F | Atmel | Arduino Mega 2560 R3 | U
GRBL-L-Mega | v1.3 | H | B | Atmel | Arduino Mega 2560 R3 + RAMPS 1.6 shield | U
GRBL-L-Mega | v1.3 | H | F | Atmel | Arduino Mega 2560 Wi-Fi R3 RobotDyn | U,W
GRBL | v1.1h |  |  | Atmel | Arduino Uno R3 | U,We,Bte  
GRBL | v1.1h |  |  | Atmel | Arduino Uno R3 Wi-Fi R3 RobotDyn | U,W
GRBL-Mega | v1.1F |  |  | Atmel | Arduino Mega 2560 R3 | U
grbl-HAL | 20261008 |  | B | Espressif | ESP32 WROOM devkit V01 | U
grbl-HAL | 20211103 |  | B | STM | STM32F103C8T6 blue pill | U

H=supports rotational axis homing  
P=supports push messages  
F=Full test on the lathe  
B=Bench tested  
U=USB  
W=WiFi (onboard)  
We=Wifi external serial to WiFi converter (ESP8266)  
Bt=Bluetooth (onboard)    
Bte=Bluetooth external serial to Bluetooth converter (HC04, HC05, SPP-C)  

Seems the latest unbranded Chinese Arduino Mega 2560 Wi-Fi R3 boards have an unreliable WiFi. I now use an external ESP8266 based WiFi board.
