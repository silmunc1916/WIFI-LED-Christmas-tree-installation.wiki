# Funktionen des LED-Controllers

Der [[LED-Controller PCA9622|PCA9622]] besitzt eine Menge Register, über die man seine Funktionen konfigurieren kann. Sie sind alle im [Datenblatt](http://www.nxp.com/documents/data_sheet/PCA9622.pdf) des Chips aufgeführt. Das wichtigste ist das "Control Register", denn erst darüber kann auf die anderen Funktionen zugegriffen werden.
Was wird ins "Control Register" geschrieben? Ein Wert, der sich zusammensetzt aus der Nummer des eigentlichen Registers, das man ändern will und Informationen darüber, ob die Nummer gleich weitergezählt werden soll, weil man mehrere aufeinanderfolgende Register beschreiben will (kommt oft vor und erleichtert die Arbeit). Die Details stehen im Handbuch und werden jeden CV-gestählten Bit-Schubser in Entzücken versetzen.

Es gibt Register für:
* allgemeiner Betriebsmodus des Chips (MODE1, MODE2)
* 16x Helligkeit des LED-Kanals
* Gesamt-Helligkeit für alle Kanäle eines Chips
* Blink-Frequenz
* 4x LED-Output-Modus zusammengefaßt für Kanal: 0-3, 4-7, 8-11, 12-15 (sind zu fixen Gruppen zusammengefasst)

## Die einzelnen Funktionen

### Allgemeiner Betriebsmodus
MODE1: wichtig ist hier vor allem, im Betrieb den Sleep-Modus auszuschalten, sonst funktioniert die Gesamt-Helligkeit und das Blinken nicht
MODE2: hier kann ua. zwischen den Funktionen Gesamthelligkeit und Blinken umgeschaltet werden

### Helligkeit des jeweiligen LED-Kanals
PWM-Wert 0 (finster) bis 255 (100% Helligkeit)

### Gesamt-Helligkeit für alle Kanäle
unabhängig von den Heligkeitswerten der einzelnen LEDs kann hier die Helligkeit für den gesamten Controller-Chip angepasst werden.

### Blink-Frequenz
kann leider nur abwechselnd mit der Gesamt-Helligkeit verwendet werden (die Gesamt-Helligkeit könnte aber auch über den "Oe" Eingang des LED-Controllers vom Microcontroller mit einem PWM-Signal gesteuert werden!)

### LED-Output
für die 4 LED-Output-Gruppen kann jeweils (leider nur starr) ein Ausgabe-Modus festgelegt werden:
* LEDs aus (Zustand nach dem Einschalten)
* LEDs an auf 100%
* LEDs an unter Berücksichtigung der individuellen Helligkeit des jeweiligen LED-Kanals
* LEDs an unter Berücksichtigung der individuellen Helligkeit des jeweiligen LED-Kanals + globale Helligkeit/Blinken (es kann immer nur globale Helligkeit ODER Blinken verwendet werden - nie beides zur selben Zeit).

Weiter: [[Steuerung per i2cset|Steuerung-i2cset]]