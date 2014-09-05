# Raspberry Pi vorbereiten

Es wird ein Raspberry Pi mit dem aktuellen, offiziellen Raspbian Image benötigt. Wenn man einen älteren Raspbian-Stand hat, dann braucht kein neues Image eingespielt werden. Das Update erfolgt über die Befehle:
1. apt-get update
2. apt-get upgrade 
3. rpi-update (Kernel und Firmware-Updates. funktioniert erst, wenn die Zeit gesetzt wurde. Falls das Programm nicht vorhanden ist: "apt-get install rpi-update" ).

In folgendem Link ist schön beschrieben, wie man I2C im Raspbian-Linux aktiviert:
http://quick2wire.com/articles/physical-python-part-1/ 
oder auch hier: 
https://learn.adafruit.com/adafruit-16-channel-servo-driver-with-raspberry-pi/configuring-your-pi-for-i2c


## Installation i2c-tools
    apt-get install i2c-tools



Weiter: [[Funktionen des LED-Controllers|Funktionen-LEDController]]