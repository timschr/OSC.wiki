## Existing Implementations

#### Computer:
* Python: [python-osc](https://pypi.org/project/python-osc/)

#### Device: 
* Arduino: [ArduinoOSC](https://github.com/hideakitai/ArduinoOSC)
* Arduino: [CNMAT](https://github.com/CNMAT/OSC )
* C: [tinyosc](https://github.com/mhroth/tinyosc)

## Implementation (Step-by-step guide)
#### Arduino OSC on ESP32
1. Download [ArduinoOSC from Github](https://github.com/hideakitai/ArduinoOSC), Click Code > Download ZIP
2. Unpack ZIP and rename folder from ArduinoOSC-master to ArduinoOSC
3. Move ArduinoOSC folder into your ../Arduino/libraries folder and restart the Arduino IDE
4. Open the [esp32_imu_mouse.ino](https://github.com/timschr/OSC/blob/main/use_case_imu_mouse/esp32_imu_mouse/esp32_imu_mouse.ino) file, choose the ESP32 board and upload the sketch
##### Possible Problems:
1. You have never worked with ESP32 board before and cannot find the ESP32 in the Board selector. Follow the instruction here: https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/
2. You get the compilation error "exec: "python": executable file not found in $PATH, Error compiling for the board ESP32C3 Dev Module". Your local Python path is still on Python 2 not 3. Solution described in: https://forum.arduino.cc/t/mac-os-update-killed-esp32-sketch/969580/9.

## Limitations and possibilities
#### Use case 1: IMU Sensor Daten übertragen?
#### Use case 2 Bilddaten übertragen?