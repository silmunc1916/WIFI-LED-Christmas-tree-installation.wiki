# Funktionen des LED-Controllers

Der LED-Controller PCA9622 besitzt eine Menge Register, über die man seine Funktionen konfigurieren kann. Sie sind alle im [Datenblatt](http://www.nxp.com/documents/data_sheet/PCA9622.pdf) des Chips aufgeführt. Das wichtigste ist das "Control Register", denn erst darüber kann auf die anderen Funktionen zugegriffen werden.
Was wird ins "Control Register" geschrieben? Ein Wert, der sich zusammensetzt aus der Nummer des eigentlichen Registers, das man ändern will und Informationen darüber, ob die Nummer gleich weitergezählt werden soll, weil man mehrere aufeinanderfolgende Register beschreiben will (kommt oft vor und erleichtert die Arbeit). Die Details stehen im Handbuch und werden jeden CV-gestählten Bit-Schubser in Entzücken versetzen.

Es gibt Register für:
* allgemeiner Betriebsmodus des Chips (MODE1, MODE2)
* 16x Helligkeit des LED-Kanals
* Gesamt-Helligkeit für alle Kanäle eines Chips
* Blink-Frequenz
* 4x LED-Output-Modus zusammengefaßt für Kanal: 0-3, 4-7, 8-11, 12-15 (sind zu fixen Gruppen zusammengefasst)


Weiter: [[Steuerung per i2cset|Steuerung-i2cset]]