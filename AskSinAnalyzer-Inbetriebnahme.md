Zur Versorgung sollte jedes verfügbare USB-Ladegerät funktionieren, die Stromaufnahme mit Display liegt bei rund 150 mA.

**Achtung:**
Manche ESP-Module kommen beim Anstecken der Versorgungsspannung nicht aus dem Reset. Man kann es leicht erkennen weil das Display dunkel bleibt. Dann einfach kurz den mittleren Taster (ESP Reset) drücken.

Die 4 DIP-Schalter auf der Rückseite haben folgende Bedeutung, von oben nach unten:
* DIP4: legt fest ob die Wasserstandsanzeige nur für Rauschen oder alle Telegramme gilt
* DIP3: Linien anzeigen
* DIP2: Online-Modus: WLAN ist aktiv, und es wird versucht die Gerätenamen aufzulösen
* DIP1: Details anzeigen

Die 3 Taster sind von links nach rechts:
1. AP-Mode: beim Reset drücken um den AP-Mode zu starten (DIP2 _online_ muss aktiv sein)
   zur Laufzeit kann man damit zwischen den verschiedenen Anzeigen durchschalten
2. ESP Reset: um den ESP neu zu starten
3. ESP Boot: muss beim Reset gedrückt werden um in den Bootloader zu springen


Im AP-Mode mit dem WiFi "_Analyzer-AP_" verbinden und 192.168.4.1 verbinden. Dort kann dann SSID, Passwort, CCU-IP und weiteres eingegeben werden. Anschließend verbindet sich der Analyzer mit dem WiFi.


[Mehr Details hat Jérôme in seinem Wiki](https://github.com/jp112sdl/AskSinAnalyzer/wiki/Home)