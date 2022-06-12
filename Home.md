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
Open Sound Control wurde unabhängig vom Transportprotokoll entworfen, die meisten Anwendungen verwenden jedoch [UDP](https://www.ip-insider.de/was-ist-udp-user-datagram-protocol-a-789006/). Allerdings ist OSC auch über [TCP](https://www.ip-insider.de/was-ist-tcp-a-814290/) oder eine serielle Schnittstelle möglich. Die OSC-Nachrichten werden dementsprechend an die IP Adresse des Empfängers gesendet. Um bidirektionale Kommunikation zu ermöglichen, definiert jedes Gerät einen Input und einen Output Port. Dabei ist die Übertragungseinheit von OSC ist ein OSC-Paket. Jede Anwendung, die OSC-Pakete sendet, ist ein OSC-Client; jede Anwendung, die OSC-Pakete empfängt, ist ein OSC-Server.

[[images/osc-schematic.png]]
[[images/osc-msg.png]]






