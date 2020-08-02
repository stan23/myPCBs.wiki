### Bauteile

#### Reichelt

[Bestellliste für Bestückungsvariante 1](https://www.reichelt.de/my/1602822)

Bauteil                           | Bestellnummer    | Anzahl | Kommentar
--------------------------------- | ---------------- | ------ | ---------
C1, C2                            | T491B 22U 16     |   2    | -
C3                                | X7R-G0805 10N    |   1    | -
C4, C5, C7                        | X7R-G0805 100N   |   3    | für Variante 3 (USB-Debugging)
C6                                | T491B 4,7U 20    |   1    | für Variante 3 (USB-Debugging)
C11, C13, C21                     | X5R-G0805 10/16  |   3    | -
C12, C14, C15, C22, C23, C25, C26 | X7R-G0805 100N   |   7    | -
C24                               | X7R-G0805 1,0/25 |   1    | -
FB1                               | BLM21PG 300      |   1    | für Varianten 1 und 3 (Versorgung über die USB-Buchse)
J2                                | MIC USB BBU      |   1    | für Varianten 1 und 3 (Versorgung über die USB-Buchse)
J23                               | SMA BU P         |   1    | optional für eine externe Antenne
LED11                             | LED 3MM GE       |   1    | -
LED21                             | LED 3MM GN       |   1    | -
Q1                                | IRLML 5203       |   1    | für Variante 2 (Verpolschutz)
Q11, Q12                          | BC 817 NXP       |   2    | für Variante 3 (USB-Debugging)
R1                                | RND 0805 1 100K  |   1    | für Variante 2
R2                                | RND 0805 1 200   |   1    | für Variante 1 (Versorgung über die USB-Buchse)
R11, R15, R21, R23                | RND 0805 1 10K   |   4    | -
R13, R14                          | RND 0805 1 2,7K  |   2    | für Variante 3 (USB-Debugging)
R12, R24                          | RND 0805 1 330   |   2    | -
R22                               | RND 0805 1 1,0M  |   1    | -
SW11                              | NT 04            |   1    | -
SW12, SW13, SW14                  | TASTER 3301      |   3    | -
U1                                | LM 1117 IMP3.3   |   1    | -
U2                                | FT 232 RL        |   1    | für Variante 3 (USB-Debugging)
U22                               | ATMEGA 328P-AU   |   1    | -
Y21                               | CSTCC 8,00       |   1    | alternativ CSTCE 8,00 (kleiner und schwieriger zu löten)
Verbindung zu U11                 | BL 1X20G 2,54    |   1    | optionale Buchsenleiste um das Display steckbar zu machen



#### Sonstiges

Bauteil | Bestellnummer              | Anzahl | Kommentar
------- | -------------------------- | ------ | ---------
SW1     | DPDT (2x UM) Schiebeschalter | 1    | Rastermaß 2,54 mm, z.B. MSS22D18D passt ziemlich gut auf die Pads
U11     | 2,8 Zoll 240 x 320 SPI TFT |   1    | mit ILI9341 Interface-Chip [[Amazon]](https://www.amazon.de/BQLZR-Aufloesung-TFT-LCD-Farb-Port-Modul-ILI9341/dp/B017FZTIO6) [[AliExpress]](https://de.aliexpress.com/item/33012793224.html)
U12     | ESP-WROOM-32               |   1    |
U21     | CC1101 Funkmodul 868 MHz   |   1    | [[eBay]](https://www.ebay.de/itm/272455136087)
~       | ~8,3 cm Draht oder eine externe Antenne |   1    | 868 MHz SMA male gewinkelt [[Amazon]](https://www.amazon.de/gp/product/B078Y54T3D/)  [[AliExpress]](https://de.aliexpress.com/item/32974352350.html)


[zusätzliche Teile für Option 3](https://www.reichelt.de/my/1649899)



### Programmieradapter
- 1x ISP (z.B. [diesen hier](https://www.diamex.de/dxshop/USB-ISP-Programmer-fuer-Atmel-AVR-Rev2))
- 1x FTDI Adatper (z.B. [diesen hier](https://www.amazon.de/dp/B01N9RZK6I/))


### Spannungsversorgung

Die Platine kann entweder über die Micro-USB-Buchse oder über die Lötaugen J1 mit 5 Volt versorgt werden. Die Stromaufnahme liegt bei etwa 150 mA mit Display.
An J1 ist ein Verpolschutz vorhanden.