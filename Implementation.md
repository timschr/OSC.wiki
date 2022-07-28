
### Vorraussetzungen: 
* Python Library: [python-osc](https://pypi.org/project/python-osc/)
* Arduino Library: [ArduinoOSC](https://github.com/hideakitai/ArduinoOSC)
* Hardware: [ESP32](https://www.espressif.com/en/products/modules/esp32)

### Vorbereitung:
1. Suche im Arduino Library Manager nach der "Arduino OSC" Bibliothek und installiere sie. Danach muss die Arduino IDE neu gestartet werden.
2. Öffne das Python-Skript [python_osc_server.py](https://github.com/timschr/OSC/blob/main/python_osc_server.py)
3. Trage im Code deine IP Adresse ein.
4. OSC Server auf PC starten, indem du das Python Skript ausführst.
5. Wenn alles klappt sollte auf der Konsole "Serving on (DEINE_IP_ADRESSE, 5005)" auftauchen.

#### Wie kann ich die IP-Adresse herausfinden?
* Windows: https://support.microsoft.com/en-gb/windows/find-your-ip-address-in-windows-f21a9bbc-c582-55cd-35e0-73431160a1b9
* Mac: https://kb.wisc.edu/helpdesk/page.php?id=6526

#### Mögliche Probleme:
* Wie starte ich ein Python Skript? -> https://geekflare.com/de/how-to-run-python-scripts/
* python-osc kann nicht gefunden werden -> In der Konsole eingeben "pip install python-osc"


### Aufgabe 1: Hello World (Einstieg)
Sende mit dem ESP32 über OSC ein "Hello World" an deinen Computer.
1. Öffne die Datei [hello_world.ino](https://github.com/timschr/OSC/blob/main/hello_world/hello_world.ino) und versuche, sie zu verstehen, sie ist gut dokumentiert.
2. Trage den Wifi Namen, das Wifi Passwort und die gleiche IP Adresse, wie schon ins Python Skript ein.
3. Jetzt kompiliere die Datei und lade sie auf den ESP32.
4. Wenn alles klappt sollte in der Python KOnsole alle 5s ein neues "Hello World" auftauchen.

#### Mögliche Probleme:
* Ich sehe kein "Hello World" -> Überprüfe ob sowohl, dass Python Skript als auch der ESP32 richtig laufen und ob in beide files deine IP Adresse angegeben ist.

### Use Case 2: Hello World mit Counter
Sende mit dem ESP32 über OSC ein "Hello World + COUNTER" an deinen Computer. Dabei ist COUNTER eine hochzählende Zahl, also "Hello World 1", "Hello World 2", usw...
Jetzt bist du dran, versuche einen Counter hinzuzufügen. Falls es zu schwierig wird, kannst du dich natürlich jederzeit hier inspierieren lassen: [hello_world_with_counter.ino](https://github.com/timschr/OSC/blob/main/hello_world_with_counter/hello_world_with_counter.ino)

#### Tipps:
* Überlege wie du einen Counter hochzählen kannst.
* Überlege wie du den Counter an das "Hello World" anhängen kannst.
* Google oder einfach fragen funktioniert meistens ;)

### Aufgabe 2: Chat
Jetzt wo wir warm sind, wird es erst richtig spannend. Sende mit dem ESP32 über OSC eine Nachricht an deinen Computer, die du über die Serielle Schnittstelle des ESP32 eingegeben hast. Falls es zu schwierig wird oder du einfach nur mit deinem Nachbar chatten möchtest: [hello_world_with_counter.ino](https://github.com/timschr/OSC/blob/main/hello_world_with_counter/hello_world_with_counter.ino)

#### Tipps:
* Überlege dir wie du Nachrichten in die Serielle Konsole eingeben kannst.
* Überlege dir wie du eine Nachricht senden kannst, wenn eine Nachricht eingegen wurde.

### Aufgabe 3: Chatte mit deinem Nachbar
Überlegt zusammen, wie ihr einander Nachrichten schicken könnt.


### Use case (zusätzlich) - IMU Maus
Sensordaten werden über den ESP32 so übertragen, dass er wie eine Computermaus funktioniert. Zu diesem Zweck wird eine Interial Measurement Unit an den ESP32 angeschlossen. Mit OSC werden die Sensordaten an einen OSC-Server auf dem PC gesendet, der gesteuert werden soll.

Verkabelung:
ESP32 <--> IMU 

Noch zu überarbeiten:
- 3.3V <--> 3.3V 
- GND <--> GND 
- GPIO5 <--> SCK 
- GPIO6 <--> SDA


Zuerst bereiten wir den ESP32 darauf vor, Sensordaten von der IMU zu senden. Zuerst müssen wir die I2C-Verbindung verdrahten, wie hier beschrieben: https://github.com/hanyazou/BMI160-Arduino#i2c-mode. Dies kann je nach IMU sehr unterschiedlich sein, in meinem Fall ist es die BMI160.

Nun können wir die Software vorbereiten:

2. Öffnen Sie die Datei [esp32_imu_mouse.ino](https://github.com/timschr/OSC/blob/main/use_case_imu_mouse/esp32_imu_mouse/esp32_imu_mouse.ino) und versuchen Sie, sie zu verstehen, es ist gut dokumentiert. Bitte geben Sie die Wifi-Anmeldeinformationen und die IP-Adresse Ihres Computers ein. 
3. Wählen Sie das ESP32 Board und laden Sie den Sketch hoch

##### Mögliche Probleme:
1. Sie haben noch nie mit einem ESP32-Board gearbeitet und können das ESP32-Board nicht in der Board-Auswahl finden. Folgen Sie der Anleitung hier: https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/
2. Sie erhalten den Kompilierungsfehler "exec: "python": ausführbare Datei nicht in $PATH gefunden, Fehler beim Kompilieren für das Board ESP32C3 Dev Module". Ihr lokaler Python-Pfad ist immer noch auf Python 2 und nicht 3. Die Lösung ist beschrieben in: https://forum.arduino.cc/t/mac-os-update-killed-esp32-sketch/969580/9.

Nun müssen wir den OSC Server auf unserem PC vorbereiten, um die Nachrichten zu empfangen:

#### Python OSC Server mit Maussteuerung

1. Starten Sie das Python-Skript [imu_mouse.py](https://github.com/timschr/OSC/blob/main/use_case_imu_mouse/imu_mouse.py)
2. Eventuell muss die Steuerung der Maus in den Systemeinstellungen erlaubt werden

Wenn alles klappt, sieht man die IMU-Sensorwerte über die Python-Konsole fliegen und man kann die Maus mit der IMU steuern, wie im Video unten.

##### Mögliche Probleme:
1. Sie sehen keine Zahlen, nur "Server läuft auf "...."". Das bedeutet, dass Sie keine OSC-Nachrichten erhalten.
* Überprüfen Sie die serielle Konsole des ESP32, ob sie einwandfrei funktioniert, und ob Sie in beiden Dateien die gleiche IP und den gleichen Port angegeben haben.
2. Alle Werte sind Nullen: Der Sensor funktioniert nicht richtig. Überprüfen Sie Ihre I2C-Verbindung und Verkabelung.

![](https://github.com/timschr/OSC/blob/develop/assets/imu_mouse.gif)
