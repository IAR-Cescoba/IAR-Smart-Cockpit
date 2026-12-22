# IAR Smart Cockpit 4.7.1

**Windows x64 mit optionaler Android-Anzeige · Öffentliche Testversion**

[Windows-Setup herunterladen](https://github.com/IAR-Cescoba/IAR-Smart-Cockpit/releases/download/v4.7.1/IAR-Smart-Cockpit-4.7.1-x64.msi) · [Android-APK](https://github.com/IAR-Cescoba/IAR-Smart-Cockpit/releases/download/v4.7.1/IAR-Smart-Cockpit.apk) · [Anleitung](Anleitung.md) · [SHA-256-Prüfsummen](SHA256SUMS.txt)

Das Cockpit zeigt Spiel- und PC-Daten auf deinem Rechner und auf Wunsch auf einem Handy oder Tablet im Heimnetz. Diese Ausgabe läuft ohne Sprachmodell, Sprachausgabe oder KI-Konto. Audiomixer und Soundboard bleiben verfügbar.

![Cockpit mit simulierten Flugdaten](Cockpit.png)

## In drei Schritten zum Cockpit

1. **Installieren.** Exportiere beim Update zuerst deine Layouts und beende die alte App auch im Infobereich. Öffne die MSI und starte „IAR Smart Cockpit Public“ vom Desktop. Das Setup enthält auch die APK, die Anleitung und die Lizenzhinweise.
2. **Verbinden.** Aktiviere die Spiel-Telemetrie in Star Citizen. Trage die Telemetrie-Passphrase ausschließlich am eigenen PC ein. Zum Mitlesen brauchst du keine Freigabe für Spielaktionen.
3. **Einrichten.** Unter Einstellungen → Profil → Neues Profil kannst du leer anfangen oder das aktuelle Layout kopieren. Die App merkt sich die Auswahl pro Gerät. Dein bisheriges Layout findest du unter „Star Citizen“.

Für Android beide Geräte auf 4.7.1 aktualisieren. Installiere die APK, erlaube die Heimnetzverbindung am PC und scanne den privaten Kopplungscode mit der Android-App. Die [Anleitung](Anleitung.md) erklärt die optionalen Freigaben für Audio, Tastatur und HUD.

## Voraussetzungen und Teststand

Windows x64 mit Microsoft Edge WebView2 Runtime und ein unterstützter Star-Citizen-Build im Zweig sc-alpha-5.0.0. Optional Android ab 8 mit aktuellem System-WebView im Querformat im selben privaten IPv4-Netz.

Die MSI hat keine Herausgebersignatur. Die APK ist mit dem bisherigen Projektschlüssel signiert. Windows-Start, Paketinhalt und Profile wurden geprüft. Die Oberflächentests verwendeten simulierte Spieldaten. Ein Test im laufenden Spiel und auf einem physischen Android-Gerät steht aus.

Dieses kostenlose, unabhängige Fanprojekt wird von RSI und Cloud Imperium Games weder unterstützt noch gebilligt. Das Repository enthält Downloads, Dokumentation und [Lizenzhinweise](Lizenzen.txt). Die automatisch erzeugten Quellarchive enthalten keine installierbare App.

[Probleme melden](https://github.com/IAR-Cescoba/IAR-Smart-Cockpit/issues) · Bitte keine persönlichen Daten, QR-Codes oder Passphrasen veröffentlichen.
