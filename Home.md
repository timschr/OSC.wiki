[[images/OSC-logo.png|width=400px]]

## Was erwartet den Leser dieses Wikis?

Diese Repository soll eine gute Übersicht zum Thema Open Sound Control (OSC) bieten. Dazu wird neben einer theoretischen Einführung der Fokus auf der Implementierung liegen. Anhand verschiedener Use Cases und Entwicklungsumgebungen werden die Möglichkeiten und Grenzen von Open Sound Control auch außerhalb des Musikbereichs gezeigt. Dazu werden Lösungen auf verschiedener Hardware (ESP32, ...) implementiert und etwaige Fallstricke identifiziert, um den Einstieg ins Thema OSC zu erleicherten.  


## Was ist OSC?

Open Sound Control ist ein Kodierungsformat für Echtzeit-Nachrichten zwischen Anwendungen und Hardware. Ursprünglich OSC wurde ursprünglich als Kommunikationsmethode für Echtzeit-Musikperformancen konzipiert und bildete so eine kabellose und flexible Alternative zu [MIDI](https://midi.org/specifications). OSC wird seither auch außerhalb der Audiotechnik eingesetzt, da es viel praktische Eigenschaften mitbringen, dazu gehören:
* Adressierung von OSC-Nachrichten ist komplett user-definiert
* Unterstützung einer Vielzahl (hochauflösender) Datentypen, darunter präzise Timestemps für genaue zeitliche Koordinierung und Bündelung von Daten
* Kann durch Pattern-Matching-Sprache, mit der mehreren Empfänger für eine einzige Nachricht angegeben werden können und bietet somit eine Lösung für die Kommunikation zwischen Anwendungen und Geräten, sowohl lokal als auch über ein Netzwerk

 Mehr Informationen zur Entwicklung von OSC auf https://opensoundcontrol.stanford.edu.

## Wie funktioniert OSC?


[[images/osc-schematic.png]]
[[images/osc-msg.png]]






