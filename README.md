# BLEShark Nano: VPN-Einrichtung und US-Firmware

Diese Anleitung dokumentiert meinen Aufbau mit zwei Rechnern: **Windows** für den Hersteller-Flasher und **Kali Linux** für einen separaten WLAN-Hotspot. Hintergrund: Mein Windows-PC hat kein eingebautes WLAN, und der USB-WLAN-Adapter lief unter Windows bei mir nicht zuverlässig als Hotspot.

Der Ablauf ist ein Erfahrungsbericht, keine Garantie dafür, welche Firmware der Hersteller heute anbietet. Verwende nur Firmware für dein Gerätemodell und beachte Herstellerangaben sowie die Funkvorgaben für deinen Einsatzort. Der Leitfaden behandelt Einrichtung und Firmware-Download, nicht den Einsatz von Funk-Testfunktionen.

## 1. Windows: WireGuard und Hersteller-Flasher

1. Installiere **WireGuard** für Windows. Lade im Proton-VPN-Konto eine WireGuard-Konfiguration für einen US-Server herunter.
2. Importiere die Konfigurationsdatei in WireGuard und aktiviere die Verbindung.
3. Öffne in Chrome den [BLEShark Nano Flasher des Herstellers](https://flasher.infishark.com/) und folge den Hinweisen auf der Seite für dein Gerätemodell.

<img width="944" height="506" alt="Proton VPN und WireGuard unter Windows – Schritt 1" src="https://github.com/user-attachments/assets/946801d5-2902-45b8-bc22-be89f99e0b39" />

<img width="950" height="505" alt="Proton VPN und WireGuard unter Windows – Schritt 2" src="https://github.com/user-attachments/assets/9cbdca62-9141-4aa9-ae2e-60c81e8384c3" />

<img width="596" height="469" alt="Proton VPN und WireGuard unter Windows – Schritt 3" src="https://github.com/user-attachments/assets/b341ab54-a737-45b1-81f5-7ff1371159b7" />

## 2. Kali Linux: WLAN-Hotspot einrichten

Für den Hotspot habe ich einen **Alfa AWUS036ACM** verwendet. Ob ein Adapter als Zugangspunkt arbeiten kann, zeigt `iw`:

```bash
iw list | grep -A 10 'Supported interface modes'
ip link
```

Der Adapter muss im ersten Ergebnis den Modus **AP** unterstützen. Mit `ip link` findest du seinen Schnittstellennamen. Ersetze in diesem Beispiel `wlan0` durch den tatsächlichen Namen und setze ein eigenes starkes Hotspot-Passwort:

```bash
nmcli device wifi hotspot ifname wlan0 ssid KaliHotspot password 'DEIN-EIGENES-HOTSPOT-PASSWORT'
```

Der Hotspot stellt das WLAN **KaliHotspot** bereit. NetworkManager vergibt die Adressen für verbundene Geräte automatisch.

## 3. Kali Linux: OpenVPN-Profil importieren

1. Lade im Proton-VPN-Konto im Bereich **OpenVPN** das Profil für den gewünschten Server herunter. Halte den OpenVPN-Benutzernamen und das zugehörige Passwort bereit. Teile weder die Konfiguration noch Zugangsdaten öffentlich.
2. Öffne in Kali die Netzwerkeinstellungen. Füge eine VPN-Verbindung hinzu und wähle den Import einer gespeicherten VPN-Konfiguration.
3. Importiere die OpenVPN-Datei, trage die Zugangsdaten ein und aktiviere die Verbindung.

<img width="945" height="569" alt="OpenVPN-Konfiguration im Proton-VPN-Konto – Schritt 1" src="https://github.com/user-attachments/assets/e4c01378-b588-4eb4-9c49-41e33cb6c8fb" />

<img width="945" height="611" alt="OpenVPN-Konfiguration im Proton-VPN-Konto – Schritt 2" src="https://github.com/user-attachments/assets/36bfb571-1b5c-4e6c-ba0d-4f917e176c96" />

<img width="945" height="766" alt="OpenVPN-Konfiguration im Proton-VPN-Konto – Schritt 3" src="https://github.com/user-attachments/assets/e188421a-bc47-4bec-be07-f7d8e7d2c3fc" />

<img width="945" height="692" alt="VPN-Profil in den Kali-Netzwerkeinstellungen importieren – Schritt 1" src="https://github.com/user-attachments/assets/aaa2212e-aa34-470b-a3b0-59722910b3f2" />

<img width="945" height="594" alt="VPN-Profil in den Kali-Netzwerkeinstellungen importieren – Schritt 2" src="https://github.com/user-attachments/assets/60ac92bd-9405-4f64-b177-ab04820a645d" />

<img width="945" height="687" alt="VPN-Profil in den Kali-Netzwerkeinstellungen importieren – Schritt 3" src="https://github.com/user-attachments/assets/1e086c14-d7ba-4bba-9478-bf8dc88bb49f" />

<img width="944" height="197" alt="VPN-Profil in den Kali-Netzwerkeinstellungen importieren – Schritt 4" src="https://github.com/user-attachments/assets/cfa7c5d6-0165-4f1b-865b-eaf2c55e6ee2" />

<img width="470" height="204" alt="Aktive VPN-Verbindung in Kali Linux – Schritt 1" src="https://github.com/user-attachments/assets/0d4fce29-a45b-4a47-8e67-88e644d4c14a" />

## 4. BLEShark Nano verbinden und Download prüfen

1. Starte den BLEShark Nano und verbinde dein Smartphone mit **BLEShark Setup**.
2. Wähle im Setup **KaliHotspot** und gib das Hotspot-Passwort ein.
3. Prüfe, ob das Gerät mit dem Hotspot verbunden ist und ob der Firmware-Download nach dem Neustart beginnt. Ein IP-Test auf dem Kali-Rechner bestätigt nur den Weg des Rechners. Wenn du auch den Hotspot prüfen willst, teste mit einem daran verbundenen Client.

Zum Abschalten:

```bash
nmcli connection down Hotspot
```

Ist der Verbindungsname anders, zeige ihn zuerst mit `nmcli connection show --active` an.
