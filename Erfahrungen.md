# Erfahrungen aus dem Betrieb

Die WRWLB-Installation verrichtet brav seine Dienste - den ganzen Dezember im 24 Stunden Dauereinsatz. Da ich die LEDs nur mit 20% der möglichen Helligkeit ansteuere (und selbst das ist in der Nacht noch sehr hell), ist auch keine Kühlung der LED-Controller notwendig. Sie werden nicht einmal warm.

In den Stromversorgungsadapter habe ich noch einen Stecker zur Versorgung des USB-Hubs eingelötet. Der USB-Hub ist wird verwendet, um den Strombedarf des WLAN-Sticks zu decken. Das wäre direkt an den USB-Ports des Pi je nach eingesetztem WLAN-Stick nicht immer möglich. Die Hintergründe dazu kann man im [Raspberry Pi Wiki](http://elinux.org/RPi_Hardware#Power_Supply_Problems) unter "Power Supply Problems" nachlesen.
Die gesamte Installation wird aus dem Schaltnetzteil des LED-Streifens mit Strom versorgt. Die benötigten Spannungen werden daraus mit Schaltwandlern erzeugt, sodass die Schaltung genausogut aus einem Akku (8V aufwärts) gespeist werden könnte, ohne am System zu verändern. 

## Aufgetretene Probleme

1. WLAN: wird der WLAN-Router abgeschalten und später wieder in Betrieb genommen, so verbindet sich das Raspi nicht wieder automatisch. Die Verbindung kommt erst zustande, wenn ich den WLAN-Stick nochmals neu in den USB-Hub stecke. Die WLAN-Konfiguration läuft aber seit den ersten Tests unverändert. Es kann schon sein, dass da noch etwas fehlt.

2. LED-Controller hängt sich auf: Ich habe einen ColorFader programmiert, um weich zwischen einzelnen Farben überzublenden. Dabei hat es zum ersten Mal ein paar Probleme gegeben. Bisher ging's in meinen LED-Programmen recht gemächlich zur Sache (Farbänderung alle 10 Sekunden oä.). Bei der neuen Überblendung wird alle 0,1s ein neuer Farbwert ausgegeben. Dabei zeigt sich einer der beiden LED-Controller etwas störrisch. Regelmäßig verweigert er kurzzeitig die Annahme neuer Werte (beim nächsten mal geht's dann wieder) und irgendwann bleibt er komplett mit einem nicht programmierten Muster hängen und lässt sich nicht mal mehr neu initialisieren. Es ist immer der selbe Controller und auch das selbe Störmuster, bei dem er hängenbleibt. Erst der stromlose Zustand oder ein Reset-Befehl über den I2C-Bus bringt ihn wieder zur Räson. Ich vermute, das es an dem controller-Modul selbst liegt, nicht an der I2C-Verbindung. Das läßt sich einfach prüfen, indem ich das Modul gegen ein anderes tausche. Dazu muss ich allerdings alle berbindungen umlöten. Bei der Gelegenheit werde ich auf eine Steckverbindung umsteigen - das hat nicht nur im Fehlerfall Vorteile. Die Module lassen sich dann abseits der Weihnachsts-Saison auch anderweitig nützen..



