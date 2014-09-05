# Steuerung per i2cset

Die bereits installierten i2c-tools bieten 2 Befehle, um lesend und schreibend auf den LED-Controller zuzugreifen:

* i2cget zum Auslesen der Einstellungen
* i2cset zum Schreiben neuer Werte

Über "man i2cset" bekommt man die Beschreibung des Befehls, das gilt auch für die anderen i2c-tools.


## Inbetriebnahme der LEDs per i2cset

Bei meiner Test-LED-Leiste hängen die blauen LEDs an Kanal 0, die roten an Kanal 1 und die grünen an Kanal 2.

Zuerst wird der allgemeine Betriebsmodus konfiguriert:

    i2cset -y 0 0x0e 0x00 0x81
Mode1-Register einstellen (nach jedem Einschalten)

Die Bedeutung der einzelnen Befehlsoptionen:
* 0: I2C Bus Nummer 0
* 0x0e: I2C Adresse des LED-Moduls
* 0x00: Wert für's "Control Register": kein Weiterzählen der Registeradresse, nur 1 Register (Nummer 0) wird beschrieben
* 0x81: Mode1 Sleep auf 0!!
* "0x" ist die Kennzeichnung für hexadezimale Zahlen, man kann das natürlich auch in dezimal (ohne Kennung) oder binär ("0b") angeben.

Diese Konfiguration gleich für alle LED-Controller am Bus durchführen:

    i2cset -y 0 0x70 0x00 0x81
Der Befehl unterscheidet sich nur durch die angegebene I2C-Adresse 0x70, die "All Call"-Adresse des LED-Chips. Über diese Adresse nimmt den Befehl jedes am I2C-Bus hängende LED-Controller-Modul des gleichen Typs entgegen.

LED-Output für LED-Kanal 0-3 aktivieren:

    i2cset -y 0 0x0e 0x14 0xff
Wert 0xff nach Register 0x14 "LED output state 0" schreiben

mögliche Werte:
* 0x00 für LEDs aus
* 0x55 für LEDs an auf 100%
* 0xaa für LEDs an mit individuellen Helligkeit des jeweiligen LED-Kanals
* 0xff für LEDs an mit individuellen Helligkeit des jeweiligen LED-Kanals samt Gesamthelligkeit oder Blinken

Individuellen Helligkeit des jeweiligen LED-Kanals setzen:

    i2cset -y 0 0x0e 0x02 0xff 
LED Kanal 0 100% an -> blau

    i2cset -y 0 0x0e 0x03 0xff 
LED Kanal 1 100% an -> rot

    i2cset -y 0 0x0e 0x04 0xff 
LED Kanal 2 100% an -> grün

Die Bedeutung der einzelnen Befehlsoptionen:
* 0: I2C Bus Nummer 0
* 0x0e: I2C Adresse des LED-Moduls
* 0x04: Nummer des jeweiligen LED-Kanal-Registers
* 0xff: Helligkeitswert

..ergibt weißes Licht mit voller Helligkeit

Man kann auch mehrere Werte mit einem Befehl übertragen. Das bietet sich hier bei den Helligkeitswerten für die LED-Kanäle an:

    i2cset -y 0 0x0e 0x82 0xff 0xff 0xff i

Die Bedeutung der einzelnen Befehlsoptionen:
* 0: I2C Bus Nummer 0
* 0x0e: I2C Adresse des LED-Moduls
* 0x82: Control Register: auto increment + Register Nummer 2: binär: 100 00010 = 0x82
* auto increment bedeutet: nach dem Schreiben des Wertes für Kanal 0 wird die Registernummer erhöht -> Kanal 1 und so weiter..
* 0xff: Wert für LED-Kanal 0,1,2
* i: "I2C block Write Modus" zum Übertragen mehrer Daten

Das kann natürlich auch für alle 16 Kanäle in einem Befehl gemacht werden, indem man die entsprechend Werte vor dem "i" einfügt

**Blinken**

    i2cset -y 0 0x0e 0x01 0x25 
MODE2 für Blinken setzen (00100101 = 0x25 die Beschreibung der einzelnen bits siehe Datenblatt)

    i2cset -y 0 0x0e 0x14 0xff
 LED-Output für LED-Kanal 0-3 auf 0xff stellen. nur dann blinken alle LEDs.

    i2cset -y 0 0x0e 0x13 0x10
-> die Blinkfrequenz im Frequenzregister setzen

    i2cset -y 0 0x0e 0x12 0x80
-> das Register für die globale Helligkeit definiert im Blinmodus das Verhältnis von Einschaltdauer zu Ausschaltdauer des Blinkvorganges. 0x80 (128) bedeutet hier, dass die LEDs gleichlange ein- wie ausgeschalten sind.

Bei RGB-LEDs kann natürlich auch zwischen den Farben hin und hergeblinkt werden, indem das Bit-Muster für die LED-Kanäle entsprechend gesetzt wird:

    i2cset -y 0 0x0e 0x14 0x77
 -> LED output: Blinkt von rot auf orange in meiner Konstellation!!!!

**Software Reset**

    i2cset -y 0 0x03 0xa5 0x5a i

* 0x03: die Software Reset Adresse der LED-Controller
* 0xa5 0x5a: die spezielle Befehlsfolge für den Software Reset. 

Weiter: [[Steuerung per Python|Steuerung-Python]]