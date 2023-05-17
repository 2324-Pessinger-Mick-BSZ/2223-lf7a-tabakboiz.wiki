Welcome to the 2223-lf7a-tabakboiz wiki!

# **CO2 Sensor aufbauen:**

Der Sensor muss zwingend in folgender Reihenfolge eingesteckt werden; rot, blau, gelb, leer und dann schwarz.

![image](https://github.com/2324-Pessinger-Mick-BSZ/2223-lf7a-tabakboiz/assets/132893260/bdfd23b1-6b6a-40fb-bbc9-25c72a539247)

# **Benötigte Skripts**
* raspi_server.py
* sql_client.py

## raspi_server Skript
Das raspi_server Skript wird auf dem Raspberry, an dem der Sensor angeschlossen ist, ausgeführt. Er erfasst die Daten und veröffentlicht diese über OPCUA und Mqttc.

Für OPCUA braucht man einen OPCUA Client, in welchem sich man mit dem Server connecten muss.

Für die Mqttc publizierten Daten muss man node red auf seinem Rechner installiert haben und dieses über die Commando zeilen ausführen. Dann kann man über localhost:1880/ui auf das Dashboard zugreifen.

## sql_client Skript

Das sql_client Skript ruft die Daten über die OPCUA veröffentlichte Daten da. Diese werden über SQL in eine Datenbank geschrieben.





