# IAR Smart Cockpit 2.2.0

Dein Android-Handy oder Tablet zeigt beim Einsteigen das Cockpit und beim Aussteigen die Werte für „Zu Fuß“ oder EVA. Auf dem PC läuft die Verbindung zu Star Citizen. ChatGPT und ein zusätzliches Benutzerkonto brauchst du dafür nicht.

## Vor der Installation

Kostenloses, unabhängiges Fanprojekt für Star Citizen. Keine Unterstützung oder Billigung durch RSI oder Cloud Imperium Games. Diese Version ist eine Testversion. Getestet wurden die Bedienung mit simulierten Spieldaten und die Kopplung mit einem lokalen Testclient. Der vollständige Test auf verschiedenen echten Android-Geräten steht noch aus.

Du brauchst Windows x64, Microsoft Edge WebView2 Runtime, einen unterstützten Star-Citizen-Build des Zweigs sc-alpha-5.0.0 und optional Android ab 8 mit aktuellem System-WebView im Querformat. Handy und PC müssen im selben privaten IPv4-Netz sein. IAR unterstützt einen PC mit LAN-Kabel und ein Handy im WLAN desselben Routers. Sensoren und Aktionen hängen von Hardware, Spielversion, Schiff und Sitz ab.

Das Windows-Setup hat keine Herausgebersignatur. Die Android-App ist mit dem eigenen Projektschlüssel signiert. Lade die Dateien nur aus dem Projekt IAR-Cescoba/IAR-Smart-Cockpit und prüfe bei Zweifeln die SHA-256-Prüfsummen. Behalte deine Schutzfunktionen bei.

## 1 · Windows einrichten

Öffne die MSI-Datei. Sie installiert das Cockpit für dein Windows-Konto einschließlich Android-Datei, Anleitung und Lizenzen. Starte „IAR Smart Cockpit“ vom Desktop. Beim ersten Start öffnet sich die Einrichtung. Oben über „Einrichtung“ kommst du jederzeit zurück.

Bei einem Update von 2.1 zuerst eigene Profile auf Android über die Einstellungen exportieren und die alte PC-App beenden. Aktualisiere beide Geräte, kopple Android neu und importiere bei Bedarf das Profil. Das Windows-Setup ersetzt die gleichnamige Desktop-Verknüpfung.

## 2 · Star Citizen verbinden

Starte das Spiel. Öffne mit Esc die Einstellungen und wähle „Comms, FOIP, VR & Head Tracking“. Scrolle dort ganz nach unten, vorbei an Mikrofon und Kopfhörern. Lass die Audioeinstellungen unverändert.

- Zugriff auf lokale Dienste → Nur lokal
- Spiel-Telemetrie → Ja
- Spiel-Telemetrie-Aktionen → Ja, wenn du Tasten benutzen möchtest
- Spiel-Telemetrie Debug-Infos → optional für FPS und Ping

Öffne am PC „Spiel & Verbindung“. Wähle LIVE oder PTU passend zum gestarteten Spiel. Trage die im Spiel angezeigte Telemetrie-Passphrase mit Bindestrichen ein. Verwende niemals dein Konto-Passwort. Schalte „Smartphone im Heimnetz zulassen“ für dein Handy oder Tablet ein. Wähle „Speichern und verbinden“. Die Einrichtung zeigt den Verbindungsstatus an.

Für Touch-Befehle aktiviere zusätzlich „Manuelle Spielaktionen für diese Sitzung erlauben“. Diese Freigabe gilt für alle gekoppelten Geräte bis zum Beenden der PC-App. Nach jedem Neustart erneut freigeben. Ein Antippen löst sofort einen einzelnen Befehl aus. Zum Ablesen reicht die Telemetrie.

## 3 · Android installieren und koppeln

Wähle am PC „Einrichtung“ und „Android-App laden“. Scanne den Download-Code mit der normalen Handykamera und öffne die heruntergeladene APK. Bestätige die Installation auf Android. Falls Android für die Installation eine Erlaubnis für diese Quelle verlangt, prüfe die Herkunft und entziehe die Erlaubnis danach wieder. Alternativ findest du die APK über „IAR Android-Datei“ im Windows-Startmenü und kannst sie per USB kopieren.

Öffne jetzt die installierte IAR-App auf Android. Wähle am PC „Handy koppeln“ und in der IAR-App „QR scannen“. Erlaube der App den Kamerazugriff. Scanne nur den privaten Kopplungscode deines eigenen PCs. Er gilt einmal für fünf Minuten. Ohne Kamera kannst du den vollständigen Kopplungstext privat übertragen und unter „Ohne Kamera“ einfügen. Teile oder veröffentliche diesen Code niemals.

## 4 · Spielen

Schließe das Spielmenü und steige ein. Die Seite „Cockpit“ folgt der Spielsituation. Wische nach oben, drehe das Mausrad oder tippe auf „↓ Mehr“. Unter den Fluginstrumenten findest du unter anderem Türen, Verriegelung, SCM, NAV, VTOL, Radar und Andocken. „↑ Oben“ bringt dich zurück. Die ATC-Anfrage ist noch keine Landefreigabe. Beachte die Antwort im Spiel.

Über „PC-Monitor“ bleiben deine Hardwarewerte sichtbar, bis du wieder „Cockpit“ antippst. Die PC-App darf im Infobereich weiterlaufen. Wenn du sie beendest, verliert Android die Verbindung.

## Wenn etwas fehlt

- „Build prüfen“ → Kanal kontrollieren. Unter „Einrichtung“ den Spielordner LIVE bzw. PTU mit build_manifest.id wählen. Bei inkompatiblem Zweig auf ein Update warten.
- „Passphrase prüfen“ → Passphrase im Spiel erneut ablesen und für den richtigen Kanal speichern.
- „Spiel offline“ → Spiel starten, Telemetrie und lokale Dienste kontrollieren. IAR versucht es erneut.
- „PC offline“ → PC-App, Heimnetz-Freigabe und WLAN prüfen. Gastnetz und VPN können die Verbindung trennen. Falls Windows fragt, nur im vertrauenswürdigen privaten Netz erlauben. Die Firewall eingeschaltet lassen. Der PC verwendet TCP 7642 im Heimnetz und 7641 lokal.
- Neue IP oder abgelaufenes Zertifikat → PC-App neu starten. Auf Android über den Verbindungsstatus „PC neu koppeln“ wählen und neu scannen.
- „Gesperrt“ → Spielmenü schließen, aktuelle Daten abwarten, Freigabe am PC und Spiel-Telemetrie-Aktionen im Spiel prüfen. Einige Befehle sind nur in bestimmten Sitzen verfügbar. Prüfe vor einem erneuten Tipp den tatsächlichen Zustand im Spiel.

## Daten, Löschung und Kontakt

IAR verarbeitet Spiel- und PC-Werte für die Live-Anzeige und sendet sie an gekoppelte Geräte im Heimnetz. Die App überträgt keine Telemetrie an das Projekt. GitHub erhält beim Download die üblichen Verbindungsdaten. Die Kamera dient dem lokalen QR-Scan. Der PC speichert Passphrasen und private Zertifikatsdaten geschützt über das Windows-Konto. Profile und Einstellungen bleiben lokal. Android speichert die Kopplung im App-Speicher. Eine Kopplung ist bis zu 90 Tage gültig. „Alle trennen“ widerruft den Zugriff.

Zum Entfernen die Passphrase je Kanal in „Spiel & Verbindung“ löschen, alle Geräte trennen, IAR beenden und über Windows „Installierte Apps“ deinstallieren. Android-App-Daten löschen oder die APK deinstallieren. Profile und lokale Einstellungen bleiben auf dem PC unter %LOCALAPPDATA%\IAR Smart Cockpit erhalten. Entferne bei Bedarf nur die zugehörigen Nutzerdaten. Bewahre eigene Entwicklungs- und Signaturschlüssel separat auf.

Support und Datenschutz über IAR-Cescoba in den GitHub-Issues des Projekts. Bitte dort nur allgemeine Fragen oder eine Bitte um privaten Kontakt posten. Keine Zugangsdaten, Kopplungscodes, privaten Logs oder persönlichen Informationen öffentlich teilen. Die Lizenzhinweise liegen dem Paket bei.
