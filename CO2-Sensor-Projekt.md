Welcome to the 2223-lf7a-tabakboiz wiki!

# **CO2 Sensor aufbauen:**

Der Sensor muss zwingend in folgender Reihenfolge eingesteckt werden; rot, blau, gelb, leer und dann schwarz.

![image](https://github.com/2324-Pessinger-Mick-BSZ/2223-lf7a-tabakboiz/assets/132893260/bdfd23b1-6b6a-40fb-bbc9-25c72a539247)

# **Benötigte Skripts**



# **Python Test Skript angepasst für OPCUA:**

1) OPCUA Server initialisiert
2) einen Ordner erstellt und dazu Variablen definiert
3) Dann die Werte vom Sensor an die Variablen übergeben 



# **Python Skript für Node-red angepasst:**

Dazu wird ein Mqttc Client verwendet. Dieser verbindet sich zum Localhost auf dem Port 1883. 
Die Daten werden in einem Objekt übergeben.
Die Daten werden dann unter das Topic "home/air" übergeben.

# **Dashboard für Daten erstellt:**

Daten werden über das Topic "home/air" geholt.
In den jeweiligen Funktionen werden die Keys der jeweiligen Attribute aufgerufen.
Am Ende wird es an einem Chart geschickt, welcher die Darstellung der Attribute übernimmt

# **Client Script für SQL**

Client wird 






