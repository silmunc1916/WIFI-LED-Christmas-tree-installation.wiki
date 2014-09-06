# Steuerung per Python

## Pi wie Python

Um den Nutzen noch etwas zu erhöhen, jetzt die ganzen Funktionen der [[Steuerung per i2cset|Steuerung-i2cset]] noch in einer Script-Sprache, dem am Raspberry Pi recht gebräuchlichen Python. Die Aufrufe sind im Prinzip identisch: zuerst der Wert für's Control-Register, dann die Daten.


	import smbus as smbus
	import time

	#I2C Adresse des LED-Moduls
	i2c_addr = 0x0e

	#I2C Kanal 0 auswählen
	i2c = smbus.SMBus(0)

	# Mode1 register sleep auf off stellen
	i2c.write_byte_data(i2c_addr,0x00,0x81)

	# Wert 0xff nach register 14 "LED output state 0" schreiben
	i2c.write_byte_data(i2c_addr,0x14,0xff)

	# LED0 einschalten auf 100% (blau)
	i2c.write_byte_data(i2c_addr,0x02,0xff)
	# LED1 einschalten auf 100% (rot)
	i2c.write_byte_data(i2c_addr,0x03,0xff)
	# LED2 einschalten auf 100% (grün)
	i2c.write_byte_data(i2c_addr,0x04,0xff)

	#oder in einem Befehl: LED0 - LED2 einschalten auf 100% 
	i2c.write_i2c_block_data(i2c_addr,0x82,[0x40,0x60,0x80])

	#einfache Farbschleife:

	for r in range(0, 15):
			for g in range(0, 15):
					for b in range(0, 15):
							print "Rot=", r*16, " Grün=", g*16, " Blau=", b*16
							i2c.write_i2c_block_data(i2c_addr,0x82,[b*16,r*16,g*16])
							time.sleep(0.2)

	#global dimming:
	# register 14 "LED output state 0" -> Modus ändern von 0xaa (individual PWM only) auf 0xff (individual + global PWM)
	i2c.write_byte_data(i2c_addr,0x14,0xff)
	#Gesamt-Helligkeit für alle Kanäle einstellen
	i2c.write_byte_data(i2c_addr,0x12,0x0e)
	# software reset
	i2c.write_i2c_block_data(0x03,0xa5,[0x5a])


## Verwendetes Python-Script
Das Python-Script ledserver.py funktioniert als Server im Netzwerk (tcp) und nimmt über LAN oder WLAN Steuerungsbefehle entgegen. Das Script wird beim Systemstart gestartet - mit "root"-Rechten. Das ist zwar nicht perfekt, aber wer das hacken will, soll es tun. Die Weihnachtsbeleuchtung hat ihr eigenes, abgeschottetes Netzwerk.

| File | Funktion|
--- |----
| ledserver.py | Hauptprogramm mit dem tcp-Socket, command-parsing |
| ledconfig.py | Konfig-File |
| ledfx.py | Licht-Effekte |
| ledudp.py | Auto-Discovery über udp |



Weiter: [[Android Steuerungsprogramm|Steuerung-Android]]