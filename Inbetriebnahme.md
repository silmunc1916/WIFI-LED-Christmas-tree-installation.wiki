# Verbinden der Komponenten

![Prinzipschaltbild](https://github.com/silmunc1916/WIFI-LED-Christmas-tree-installation/blob/master/pics/bild1-3.png)


## Spannungsversorgung

Sowohl Raspberry Pi als auch das LED-Controller-Modul arbeiten mit 3,3V Versorgungsspannung. Das Raspberry Pi-Board wird allerdings mit 5V versorgt. Diese Spannung wird am Board selbst auf 3,3V gewandelt. Am GPIO-Stecker des Raspberry Pi stehen sowohl 5V als auch 3,3V zur Verfügung. Die 3,3V dürfen aber mit max. 50mA belastet werden. Je nach Verwendung könnte das für den LED-Controller genügen. Ich habe mich dagegen ausgesprochen und verwende eine eigene 3,3V Spannungsversorgung.

Alternative Spannungsversorgung des Raspberry Pi:

Will man das Raspberry Pi nicht mit einem Steckernetzteil über die Micro-USB-Buchse vesorgen, weil man zB. keine Steckdose zur Verfügung hat, sondern Modellbahn-Niederspannung oder einen Akku, gibt es folgende alternative Möglichkeiten:

* Man kann das Raspberry Pi über den GPIO-Stecker an den 5V Pins mit (natürlich) 5V versorgen. Zu beachten ist, dass man dabei den board-internen Überspannungs-Schutz umgeht. Man muss dann selbst für diesen Schutz sorgen.
* Oder man schnitzt sich aus einem alten Micro-USB-Kabel einen eigenen Adapter und versorgt das Raspberry Pi über die offizielle Micro-USB-Versorgungsbuchse. Ich habe mich für diese Variante entschieden.

Das Micro-USB-Kabel hat standardmäßig 4 farblich gekennzeichnete Adern:
rot 5V
schwarz GND (Masse)
weiß Data+
grün Data-

Weiß und Grün werden nicht gebraucht und daher werden sie gut isoliert. Über Rot (5V) und Schwarz (Masse) findet die Spannungsversorgung aus einem Schaltwandler-Modul statt, das auf 5V eingestellt ist. Dieses enthält wiederum seine Spannung aus dem 12V-Netzteil der LED-Leiste.

![microusbvsupply](https://github.com/silmunc1916/WIFI-LED-Christmas-tree-installation/blob/master/pics/bild2-1.jpg)


## Anschluss LED-Controller Modul an Raspberry Pi

Wenn die Spannungsversorgung für das Raspberry Pi und das LED-Modul sichergestellt ist, wird es Zeit, sich um den I2C-Bus zu kümmern. Die Signale SDA, SCL und GND vom Raspberry GPIO Port müssen mit dem LED-Controller-Modul verbunden werden.

Im [Raspberry Pi Wiki](http://elinux.org/Rpi_Low-level_peripherals#General_Purpose_Input.2FOutput_.28GPIO.29) ist zu sehen, wie man das Raspberry Pi mit dem LED-Controller verbindet. Zu beachten ist dabei, dass in der Revision 2 des Raspberry Pi Boards hier der I2C-Bus Nummer 1 zu finden ist, auf den älteren Boards aber I2C-Bus Nummer 0. Das ist später für die Ansteuerung durch die Software wichtig.


| PI | Bezeichnung am LED-Controller-Modul |
------| -------------------------------------
| SDA | SD die Datenleitung |
| SCL | SC der Takt |
| GND | Gn die gemeinsame Masse |

"+" wird mit den eigens bereitgestellten 3,3V verbunden
"Oe" sollte wie erwähnt auf Masse hängen, wenn man damit nichts anderes vor hat.

+, Gn, SD, SC und Oe sind am LED-Modul doppelt vorhanden, sodass man hier sofort weitere LED-Module anschließen könnte.

![LED-Controller](https://github.com/silmunc1916/WIFI-LED-Christmas-tree-installation/blob/master/pics/bild2-2.jpg)

Die beiden Pull-Up-Widerstände für den I2C-Bus sind bereits am Raspberry Pi Board vorhanden. Die Verkabelung ist nicht wirklich aufwendig. Sollen die LEDs wirklich leuchten, so muss man den "Oe" (Output enable) Anschluss des LED-Moduls noch mit Masse verbinden. Gedacht ist diese Funktion dafür, mehrere LED-Module, die nacheinander am I2C-Bus hängen, gleichzeitig komplett ein/ausschalten zu können. So können zB. beim Ausschalten unschöne Effekte durch unkontrolliert aufleuchtende LEDs beim Zusammenbrechen der Spannung unterdrückt werden. Das heißt: will man diese Funktion nutzen, so schließt man sie an einen frei programmierbaren Ausgang des Raspberry Pi ("GPIO") (dann aber mit einem Pull-Up Widerstand auf die Versorgungsspannung, sonst können wieder undefinierte Zustände auftreten). Zum Testen reicht es aber, den Anschluss auf "immer ein" zu setzen, das bedeutet in diesem Fall auf Masse zu hängen, da der Eingang laut Datenblatt "active low" ist, also die Funktion gegeben ist, wenn "0" ("GND", "Ground", "Masse") anliegt. Liegt "1" ("High", "Versorgungsspannung") an, so ist der Chip auf "finster" geschaltet. Ist der "Oe" Anschluss gar nicht verbunden, so kann man nicht sagen, was passiert. Der Zustand ist "undefiniert" und kann je nach Betriebszustand des Chips und anderer äußerer Einflüsse ein störendes Eigenleben entwickeln (mal finster, mal nicht) - daher unbedingt zu vermeiden.

![Raspi-i2c](https://github.com/silmunc1916/WIFI-LED-Christmas-tree-installation/blob/master/pics/bild1-4.jpg)


## LEDs

Was jetzt dringend gebraucht wird, um weiterzumachen, sind LEDs!!

Ich habe testweise ein Stück einer RGB-LED-Leiste mit 3 LED verwendet. Die RGB-LEDs sind  jeweils für die Farben Rot, Grün und Blau getrennt anzusteuern. Vorwiderstände sind bereits integriert, somit kann nicht mehr viel passieren. Werden die Vorwiderstände vergessen, werden vermutlich die LEDS als auch der LED-Controller zerstört, also Achtung!

![test-circuit](https://github.com/silmunc1916/WIFI-LED-Christmas-tree-installation/blob/master/pics/bild2-3.jpg)

Der LED-Controller bietet 16 Kanäle, über die LEDs getrennt gesteuert werden können. Die LED-Kanäle sind für MAXIMAL je 100mA ausgelegt. Die Spannung kann bis 40V betragen. Durch die hohe Spannung können viele LEDs in Serie ("aufgefädelt an einem Faden") angeschlossen werden, das spart Strom! Achtung: die 40V sind nur für die LED-Kanäle gültig. Die Versorgungsspannung des LED-Moduls darf aber max. 5,5V betragen!

Schließt man mehrere LED-Stränge parallel an einen LED-Kanal, so erhöht sich der Stromfluss. Man sollte die Bauteile nie bis an die Grenze auslasten. Daher muss man das Ganze schon ein wenig durchrechnen und eher bei max. 80mA bleiben. Das Handbuch warnt auch davor, die Gesamtstrombelastung des Chips außer Acht zu lassen: 100mA * 16 Kanäle = 1,6A. Bis zu 50% dieses Wertes soll ohne Kühlung des Chips (durch Lüfter oder Kühlkörper) möglich sein.

Der Anschluss der LEDs wird als Schaltplan im Handbuch des LED-Moduls gezeigt. Die LEDs samt Vorwiderstand hängen mit einer Seite an der LED-Spannung (bis 40V) und auf der anderen Seite an einem LED-Kanal des Moduls. Welche LED-Seite man wo anschließen muss, ist wie bei allen Dioden-Arten entscheidend! LED-Leisten sind üblicherweise entsprechende beschriftet. Bei einzelnen LEDs kann man das leicht je nach Bauform ergoogeln.


## Aufbau des Weihnachtsbaumes

Der fertige Aufbau besteht passenderweise aus der Verpackung des Playmobil-Adventkalenders und sieht so aus (ca. 50x90cm):

![tree](https://github.com/silmunc1916/WIFI-LED-Christmas-tree-installation/blob/master/pics/bild4-1.jpg)

Die LED-Strip-Elemente sind in 10 Segmenten angeordnet (10*3 Kanäle). Einerseits, weil die LED-Kanäle nur jeweils mit maximal 100mA Strom belastet werden dürfen und anderseits so ein paar grafische Spielereien möglich sind. Dafür mußte ein 2. LED-Controller an den I2C-Bus geängt werden. Wie im Handbuch beschrieben, wurde eine Adressleitung umkonfiguriert (A3 durchtrennt und auf Masse gelegt), um eine vom 1. LED-Controller unterschiedliche Adresse zu erhalten. Im Auslieferungszustand haben alle LED-Controller die gleiche Adresse und können somit ohne Änderung nicht am selben I2C-Bus betrieben werden. Somit ist der 2. LED-Controller unter der I2C-Adresse 06h erreichbar.


Das Ergebnis im Modus "Standard-Baum" sieht so aus:

![tree-lit](https://github.com/silmunc1916/WIFI-LED-Christmas-tree-installation/blob/master/pics/bild4-2.jpg)

Sind die LEDs angeschlossen, [[geht's auf der Softwareseite mit der Steuerung weiter |Software]].
