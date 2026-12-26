# IAR Smart Cockpit für iPhone und iPad

**Testversion für Windows 4.7.1 im selben Heimnetz.** Die Windows-App liefert die Live-Daten. Auf dem iPhone oder iPad öffnet sich das Cockpit über ein eigenes Symbol ohne Safari-Adressleiste.

### 1. Am Windows-PC starten

[Windows x64 installieren](https://github.com/IAR-Cescoba/IAR-Smart-Cockpit/releases/download/v4.7.1/IAR-Smart-Cockpit-4.7.1-x64.msi) und IAR Smart Cockpit starten.

**[iOS-Einrichtung am PC herunterladen](https://github.com/IAR-Cescoba/IAR-Smart-Cockpit/raw/refs/heads/main/iOS/IAR-Cockpit-iOS.html)** und die HTML-Datei per Doppelklick öffnen. Falls der Browser Quelltext zeigt, [hier die Datei öffnen](IAR-Cockpit-iOS.html) und oben rechts „Download raw file“ wählen.

### 2. Persönliches Profil erstellen

In der Windows-App **Handy koppeln → Kopplungstext anzeigen** öffnen. Dort kann „Android koppeln“ stehen. Kopplungstext und CA-Fingerabdruck aus diesem Fenster in die heruntergeladene Seite kopieren. **iOS-Profil erstellen** anklicken. Die Verarbeitung erfolgt lokal. Den Kopplungstext geheim halten.

### 3. Auf dem Apple-Gerät installieren

1. Die erzeugte Datei privat übertragen, etwa über das eigene iCloud Drive. In „Dateien“ öffnen und unter **Einstellungen → Profil geladen** prüfen.
2. Das unsignierte Profil enthält einen entfernbaren Webclip und das öffentliche Stammzertifikat des eigenen PCs. Nur das selbst erstellte Profil installieren. Den Namen des Zertifikats mit der Ausgabe am PC vergleichen.
3. Unter **Einstellungen → Allgemein → Info → Zertifikatsvertrauenseinstellungen** nur dieses IAR-Zertifikat aktivieren. Das Vertrauen gilt geräteweit. Bei Abweichungen abbrechen.
4. **IAR Cockpit** auf dem Home-Bildschirm öffnen und den neunstelligen Code vom PC eingeben. Nach fünf Minuten am PC einen neuen QR-Code erzeugen.

Bei geänderter PC-Adresse oder neuem Zertifikat das alte Profil unter **Allgemein → VPN und Geräteverwaltung** entfernen und neu erstellen. Auch bei Ende der Nutzung das Profil entfernen.

Die Profilerstellung wurde lokal geprüft. Der Test auf einem echten iPhone oder iPad steht noch aus. [Apple erklärt das Zertifikatsvertrauen](https://support.apple.com/de-de/102390).
