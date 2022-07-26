## Existing Implementations

#### Computer:
* Python: [python-osc](https://pypi.org/project/python-osc/)

#### Device: 
* Arduino: [ArduinoOSC](https://github.com/hideakitai/ArduinoOSC)
* Arduino: [CNMAT](https://github.com/CNMAT/OSC )
* C: [tinyosc](https://github.com/mhroth/tinyosc)

## Implementation (Step-by-step guide)
### Use Case 1 - IMU Mouse
#### Arduino OSC on ESP32
Cabeling:
ESP32 <--> IMU 

Noch zu überarbeiten:
- 3.3V <--> 3.3V 
- GND <--> GND 
- GPIO5 <--> SCK 
- GPIO6 <--> SDA


First we prepare the ESP32 to send sensor data from the IMU. First we need to wire up the I2C connection, like described here:  https://github.com/hanyazou/BMI160-Arduino#i2c-mode. This can very depending on the IMU you got, in my case it is the BMI160.

Now we can prepare the software:
1. Download [ArduinoOSC from Github](https://github.com/hideakitai/ArduinoOSC), Click Code > Download ZIP
2. Unpack ZIP and rename folder from ArduinoOSC-master to ArduinoOSC
3. Move ArduinoOSC folder into your ../Arduino/libraries folder and restart the Arduino IDE
4. Open the [esp32_imu_mouse.ino](https://github.com/timschr/OSC/blob/main/use_case_imu_mouse/esp32_imu_mouse/esp32_imu_mouse.ino) file and try to understand it, it is well documented. Please insert the Wifi credentials and the IP address of your computer. How do I find the IP address:
* Windows: https://support.microsoft.com/en-gb/windows/find-your-ip-address-in-windows-f21a9bbc-c582-55cd-35e0-73431160a1b9
* Mac: https://kb.wisc.edu/helpdesk/page.php?id=6526
5. Choose the ESP32 Board and upload the sketch
##### Possible Problems:
1. You have never worked with ESP32 board before and cannot find the ESP32 in the Board selector. Follow the instruction here: https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/
2. You get the compilation error "exec: "python": executable file not found in $PATH, Error compiling for the board ESP32C3 Dev Module". Your local Python path is still on Python 2 not 3. Solution described in: https://forum.arduino.cc/t/mac-os-update-killed-esp32-sketch/969580/9.

Now we need to prepare the OSC Server on our PC to receive the messages:
#### Python OSC Server with mouse control

1. Run [imu_mouse.py](https://github.com/timschr/OSC/blob/main/use_case_imu_mouse/imu_mouse.py) python script
2. It may need to allow the control of the mouse in the system preferences

If every thing works out fine, you see the imu sensor values flying over the python console and you can control the mouse with the IMU, like in the video below.

##### Possible Problems:
1. You don't see any numbers, just "Server running on "...."". That means you do not receive any OSC messages.
* check the serial console of the ESP32 if it works fine, also check if you got the same IP and Port in both files
2. All values are zeros: The sensor is not working properly. Check your I2C connection and wiring.






![](https://github.com/timschr/OSC/blob/develop/assets/imu_mouse.gif)




## Limitations and possibilities
#### Use case 1: IMU Sensor Daten übertragen?
#### Use case 2 Bilddaten übertragen?