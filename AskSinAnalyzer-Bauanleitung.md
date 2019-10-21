Alle Bauteile sind in SMD Bauform 805 gewählt, um das Löten per Hand zu erleichtern.

Zuerst den ESP und den ATmega auflöten, die Markierung (kleiner Punkt) muss zur Beschriftung U22 zeigen.
Danach die anderen Bauteile (Kondensatoren, Widerstände, etc.) auflöten.
Das große Pad unter dem ESP32-Modul muss nicht angelötet werden!

Als Resonator Y21 kann entweder die große Bauform (CSTCC) oder die kleine (CSTCE) verwendet werden.

Mit einem Multimeter messen ob kein Kurzschluss zwischen VCC und GND besteht (mehrere 10 k Widerstand sind okay).

Das Auflöten des Funkmoduls kann vor oder nach dem Programmieren des ATmegas erfolgen, wichtig ist jedoch dass der Programmieradapter nur 3,3 V Versorgungsspannung bereitstellt, denn mehr verträgt das CC1101 nicht.

Die Lötbrücke JP2 muss geschlossen werden, sie ist die Verbindung zwischen dem TX-Ausgang des ATmega328p und dem RX2-Eingang des ESP32.
JP1 kann offen bleiben, da diese Richtung momentan nicht benutzt wird.

Bei den LEDs muss das kurze Beinchen (Kathode) ans quadratische Lötpad. Die umgebogenen Beine sollen flach auf der Platine aufliegen, das Gehäuse der LED an der Platinenkante anschließen.

Der DIP-Schalter SW11 und der Taster SW13 sind im [Wiki beschrieben](https://github.com/jp112sdl/AskSinAnalyzer/wiki/Elektronik_Verdrahtung).
Der Taster SW12 schließt den Pin IO0 des ESP32 nach Masse kurz und wird ebenso wie der Reset-Taster SW14 nur benötigt, um den ESP32 in den Programmiermodus zu versetzen.
Für die initiale Programmierung empfiehlt es sich, SW12 und SW14 nur zu stecken, aber nicht zu verlöten. Weitere Updates erfolgen über das Webinterface.

Die Antenne kann entweder aus ~8,3 cm Draht bestehen, oder als gewinkelte Schraubantenne mit männlichem SMA-Anschluss.

Das Display wird mit etwa 9 mm Abstand auf der Platinenrückseite angelötet, oder per Buchsenleiste gesteckt.
