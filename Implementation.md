
### Voraussetzungen: 
* Python Library: [python-osc](https://pypi.org/project/python-osc/)
* Arduino Library: [ArduinoOSC](https://github.com/hideakitai/ArduinoOSC)
* Hardware: [ESP32](https://www.espressif.com/en/products/modules/esp32)


### Wichtige Links:
https://code.visualstudio.com/docs/python/python-tutorial

https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/

https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-mac-and-linux-instructions/


### Vorbereitung:
1. Suche im Arduino Library Manager nach der "Arduino OSC" Bibliothek und installiere sie. Danach muss die Arduino IDE neu gestartet werden.
2. Öffne das Python-Skript [python_osc_server.py](https://github.com/timschr/OSC/blob/main/python_osc_server.py)
3. Trage im Code deine IP Adresse ein.
4. Starte den OSC Server auf dem PC, indem du das Python Skript ausführst.
5. Wenn alles klappt, sollte auf der Konsole "Serving on (DEINE_IP_ADRESSE, 5005)" auftauchen.

#### Wie kann ich die IP-Adresse herausfinden?
* Windows: https://support.microsoft.com/en-gb/windows/find-your-ip-address-in-windows-f21a9bbc-c582-55cd-35e0-73431160a1b9
* Mac: https://kb.wisc.edu/helpdesk/page.php?id=6526

#### Mögliche Probleme:
* Wie starte ich ein Python Skript? -> https://geekflare.com/de/how-to-run-python-scripts/
* python-osc kann nicht gefunden werden -> In der Konsole eingeben "pip install python-osc"


## Aufgabe 1: Hello World (Einstieg)
Sende mit dem ESP32 über OSC ein "Hello World" an deinen Computer.
1. Öffne die Datei [hello_world.ino](https://github.com/timschr/OSC/blob/main/hello_world/hello_world.ino) und schaue es dir an.
2. Trage den Wifi Namen, das Wifi Passwort und die gleiche IP Adresse, wie schon ins Python Skript ein.
3. Jetzt kompiliere die Datei und lade sie auf den ESP32.
4. Wenn alles klappt sollte in der Python Konsole alle 5s ein neues "Hello World" auftauchen.

#### Mögliche Probleme:
* Ich sehe kein "Hello World" -> Überprüfe ob sowohl das Python Skript als auch der ESP32 richtig laufen und ob in beiden Files deine IP Adresse angegeben ist.

## Aufgabe 2: Hello World mit Counter
Sende mit dem ESP32 über OSC ein "Hello World + COUNTER" an deinen Computer. Dabei ist COUNTER eine hochzählende Zahl, also "Hello World 1", "Hello World 2", usw...
Jetzt bist du dran, versuche einen Counter hinzuzufügen. Falls es zu schwierig wird, kannst du dich natürlich jederzeit hier inspierieren lassen: [hello_world_with_counter.ino](https://github.com/timschr/OSC/blob/main/hello_world_with_counter/hello_world_with_counter.ino) Falls dir das zu langweilig ist, dann lege am besten gleich mit dem Chat los :)

#### Tipps:
* Überlege dir wie du einen Counter hochzählen kannst.
* Überlege dir wie du den Counter an das "Hello World" anhängen kannst.
* Google oder einfach fragen funktioniert meistens ;)

## Aufgabe 3: Chat
Jetzt wo wir warm sind, wird es erst richtig spannend. Sende mit dem ESP32 über OSC eine Nachricht an deinen Computer, die du über die Serielle Schnittstelle des ESP32 eingegeben hast. Falls es zu schwierig wird oder du einfach nur mit deinem Nachbar chatten möchtest: [hello_world_with_counter.ino](https://github.com/timschr/OSC/blob/main/hello_world_with_counter/hello_world_with_counter.ino)

#### Tipps:
* Überlege dir wie du Nachrichten in die Serielle Konsole eingeben kannst.
* Überlege dir wie du eine Nachricht senden kannst, wenn eine Nachricht eingegeben wurde.

## Aufgabe 4: Chatte mit deinem Nachbar
Überlegt zusammen wie ihr einander Nachrichten schicken könnt.

#### Tipps:
* Überlege dir an welche IP Adressen ihr eure Nachrichten jeweils schicken müsst.
* Es ist hilfreich die Fenster Python Konsole und den Seriellen Monitor des ESP32 nebeneinander zu haben.

## Use case (zusätzlich) - IMU Maus
Sensordaten werden über den ESP32 so übertragen, dass er wie eine Computermaus funktioniert. Zu diesem Zweck wird eine Interial Measurement Unit an den ESP32 angeschlossen. Mit OSC werden die Sensordaten an einen OSC-Server auf dem PC gesendet, der gesteuert werden soll.

Zuerst bereiten wir den ESP32 darauf vor, Sensordaten von der IMU zu senden. Zuerst müssen wir die I2C-Verbindung verdrahten, wie hier beschrieben: https://github.com/hanyazou/BMI160-Arduino#i2c-mode. Dies kann je nach IMU sehr unterschiedlich sein, in meinem Fall ist es die BMI160.

Nun können wir die Software vorbereiten:

1. Öffne die Datei [esp32_imu_mouse.ino](https://github.com/timschr/OSC/blob/main/use_case_imu_mouse/esp32_imu_mouse/esp32_imu_mouse.ino). Bitte gebe die Wifi-Anmeldeinformationen und die IP-Adresse deines Computers ein. 
2. Wähle den ESP32 Board und lade den Sketch hoch
3. Starte das Python-Skript [python_osc_maus.py](https://github.com/timschr/OSC/blob/main/python_osc_maus.py)
4. Eventuell muss die Steuerung der Maus in den Systemeinstellungen erlaubt werden

Wenn alles klappt, sieht man die IMU-Sensorwerte über die Python-Konsole fliegen und man kann die Maus mit der IMU steuern, wie im Video unten.

##### Mögliche Probleme:
1. Du siehst keine Zahlen, nur "Server läuft auf "...."". Das bedeutet, dass du keine OSC-Nachrichten erhälst.
* Überprüfe die serielle Konsole des ESP32, ob sie einwandfrei funktioniert, und ob du in beiden Dateien die gleiche IP und den gleichen Port angegeben hast.
2. Alle Werte sind Nullen: Der Sensor funktioniert nicht richtig. Überprüfe die I2C-Verbindung und Verkabelung.

![](https://github.com/timschr/OSC/blob/main/assets/imu_mouse.gif)
