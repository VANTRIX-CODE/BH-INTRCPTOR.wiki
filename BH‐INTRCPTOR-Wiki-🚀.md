**Advanced Heating Control Daemon & Web Portal**
**Metadata / Author Information:**
* **Author:** Heiko Zschenderlein "Vantrix"
* **Country:** Germany
* **Contact:** vantrix@brainhack.eu | [www.brainhack.eu](http://www.brainhack.eu)
* **Version:** 1.0 (2026)

---
* 🇩🇪 **[Zum Deutschen Handbuch](#-deutsches-handbuch-wiki)**
* 🇬🇧 **[Jump to English Manual](#-english-manual-wiki)**
---

<a name="-deutsches-handbuch-wiki"></a>
## 🇩🇪 Deutsches Handbuch (Wiki)

### 1. Systemübersicht
Der **BH-INTRCPTOR** ist ein in C++ geschriebenes, hochstabiles Gateway zur Steuerung von Heizungsanlagen. Das System besteht aus einem ausfallsicheren Hintergrunddienst (Daemon), der die physische Kommunikation mit der Hardware sowie die MQTT-Datenübertragung (z.B. zu Home Assistant) übernimmt, und einem eingebetteten Web-Portal zur komfortablen Konfiguration. 

Über das Web-Portal (erreichbar über den Webbrowser) lässt sich das gesamte System in Echtzeit anpassen. Das Portal ist in vier Hauptbereiche (Tabs) unterteilt, die nachfolgend im Detail erklärt werden.
<img width="1316" height="583" alt="image" src="https://github.com/user-attachments/assets/d6d329eb-947e-4fa9-887c-fefd94d5cf1d" />

---

### 2. Tab 1: Netzwerk & System
In diesem Reiter werden die grundlegenden System- und Sicherheitseinstellungen konfiguriert.

* **Netzwerk-Modus:** 
  * *OS Standard / Ethernet (Standard):* Wähle diese Option, wenn das System über das normale Linux-Betriebssystemnetzwerk (Kabel oder systemeigenes WLAN) angebunden ist.
  * *WLAN (ESP32):* Falls das Backend in einem ESP32-Szenario eingesetzt wird, blendet diese Auswahl zusätzliche Eingabefelder für **WLAN SSID** und das **WLAN Passwort** ein.
* **Portal Port:** Der TCP-Port, auf dem dieses Webinterface erreichbar ist. Standard ist `8093` (z.B. `http://192.168.1.50:8093`).
* **Sicherheit & Passwörter:**
  * *Admin Passwort:* Das generelle Login-Passwort für das Webinterface. Das anfängliche Standard-Passwort lautet `admin123`.
  * *Fachmann PIN:* Die PIN zum Entsperren sensibler Einstellungen im Reiter "Parameter". Die Standard-PIN lautet `8844`.
<img width="1315" height="506" alt="image" src="https://github.com/user-attachments/assets/0bc8e714-cd44-47a0-8ae3-17bb4e77f55b" />
---

### 3. Tab 2: Kommunikation
Hier wird definiert, wie der Daemon physisch oder logisch mit der Heizungsanlage spricht.

* **Schnittstellen-Typ:**
  * *Lokal / Hardware:* Für direkte Verbindungen (z.B. USB-RS485-Adapter direkt am Raspberry Pi).
  * *Remote / ser2net:* Für Verbindungen über das Netzwerk zu einem anderen Gerät (z.B. ein ESP, auf dem ser2net läuft).
  * *Virtuell (Test):* Simuliert eine Heizung, um das System und die MQTT-Anbindung gefahrlos zu testen, ohne dass echte Hardware angeschlossen sein muss.
* **Port / IP:** Bei einer lokalen Verbindung trägst du hier den Pfad ein (z.B. `/dev/ttyUSB0`). Bei einer Remote-Verbindung trägst du die IP-Adresse des Zielgeräts ein (z.B. `192.168.1.100`).
* **TCP Port:** *(Wird nur bei Remote-Verbindungen eingeblendet)* Der Netzwerk-Port der Gegenstelle (z.B. `4001`).
* **Serielle Parameter:** *(Werden nur bei lokalen Verbindungen eingeblendet)* Wähle hier passend zur Heizungsanlage die **Baudrate** (meist 9600 oder 19200), **Datenbits**, **Parität** und **Stoppbits** aus.
<img width="1318" height="485" alt="image" src="https://github.com/user-attachments/assets/2c371924-2074-4e37-b0c8-aa1dc989040f" />

---

### 4. Tab 3: MQTT & TLS
Damit die Heizungsdaten in deinem Smart Home (z.B. Home Assistant) ankommen, muss das System mit einem MQTT-Broker verbunden werden.

* **Broker IP & Port:** Die IP-Adresse deines MQTT-Servers (z.B. Mosquitto). Der Standardport ist `1883`.
* **Base Topic:** Der Haupt-Knotenpunkt in der MQTT-Struktur (Standard: `heater`). Alle Sensoren werden unterhalb dieses Topics angelegt (z.B. `heater/sensor/...`).
* **User & Passwort:** Optionale Zugangsdaten, falls dein Broker eine Authentifizierung erfordert.
* **Secure MQTT (TLS/SSL):** Aktiviert die verschlüsselte Übertragung.
  * Wenn aktiviert, wechselt der Port automatisch auf `8883`.
  * Es wird ein neues Feld **CA Zertifikat Pfad** eingeblendet. Hier muss der absolute Pfad zum Zertifikat auf dem System angegeben werden (z.B. `/etc/ssl/certs/ca-certificates.crt`). Schaltest du TLS wieder aus, springt der Port zurück auf `1883`.
<img width="1312" height="554" alt="image" src="https://github.com/user-attachments/assets/e1eff01d-436b-43d1-bda8-4ab4f23ef29d" />

---

### 5. Tab 4: Parameter (Datenbank)
Dies ist das Herzstück des Portals. Hier siehst du alle Parameter, die von der Heizung abgefragt werden können.
<img width="1324" height="606" alt="image" src="https://github.com/user-attachments/assets/4c5eaf4e-a817-4f27-bdc3-cd111109e582" />

* **Der Fachmann-Modus:** Um versehentliche Fehlkonfigurationen zu vermeiden, sind alle Dropdown-Menüs und Schalter in diesem Reiter gesperrt (ausgegraut). Um Änderungen vorzunehmen, klicke oben rechts auf **"🔒 Fachmann Login"** und gib die PIN (Standard: `8844`) ein.
* **Live-Werte:** Neben jedem Parameternamen siehst du ein kleines grünes Badge. Dieses zeigt den Live-Wert an, wie er aktuell von der Heizung kommt. Der Wert wird ressourcenschonend alle 2,5 Sekunden aus der RAM-Disk gelesen (verhindert SD-Karten-Verschleiß) und blinkt kurz auf, wenn er sich ändert.
* **Home Assistant Typ (HA-Typ):** Bestimmt, wie das Smart Home den Wert interpretiert und darstellt.
  * *Auswahlmöglichkeiten:* Temperatur (°C / K), Druck (bar), Zähler (kWh), Zustandstexte, Schalter, etc.
  * *Setpoint / Regler:* Erzeugt einen Slider mit erweiterten Limits (bis -50), ideal für Absenkungen oder Raum-Sollwerte.
  * **Taster (Push-Button):** Äußerst wichtig für die **Entstörung/Reset**! Ein Taster sendet nur einen extrem kurzen "Press"-Impuls (`1`) und fällt sofort zurück. Verwende hier *niemals* einen "Schalter", da die Anlage sonst dauerhaft resettet wird.
* **Zugriffsrechte (Access):**
  * `0 = Nur Lesen`: Der Wert wird an MQTT gesendet, kann aber vom Smart Home nicht verändert werden.
  * `1 = User (Schreiben)`: Der Wert darf vom Smart Home überschrieben werden (z.B. Solltemperatur anpassen).
  * `2 = Fachmann`: Nur für System-Experten (aktuell im Smart Home meist wie Read-Only behandelt).
* **Active-Schalter:** Ganz rechts befindet sich der Hauptschalter für jeden Parameter. Nur Parameter, deren Schalter auf "Grün" steht, werden vom Daemon abgefragt, über MQTT gesendet und an Home Assistant übermittelt.
<img width="1313" height="773" alt="image" src="https://github.com/user-attachments/assets/ecfe2ba9-c2ad-4ee9-8902-228179746a80" />

Beispielhafte Anbindung an Homeassistant
<img width="1021" height="867" alt="image" src="https://github.com/user-attachments/assets/b4070b1f-2514-4256-bdfa-8d430b6e8927" />

### 6. Fehlerbehebung & Troubleshooting

Sollten keine Daten mehr in deinem Smart Home (z.B. Home Assistant) ankommen, lässt sich die Fehlerquelle mit folgenden Schritten exakt eingrenzen:

#### Schritt 1: Web-Portal Check (Hardware-Verbindung)
Öffne das Web-Portal und navigiere in den Reiter **"Parameter"**.
* **Zucken die grünen Badges und zeigen Werte an?**
  $\rightarrow$ *Fazit:* Die Kommunikation mit der Heizung funktioniert einwandfrei. Der Fehler liegt bei MQTT oder Home Assistant (weiter mit Schritt 2).
* **Zeigen die Badges nur ein Minus (`-`)?**
  $\rightarrow$ *Fazit:* Der Daemon erhält keine Daten von der Heizung. Prüfe Kabelverbindungen, den ESP/ser2net Status oder stelle sicher, dass im Reiter "Kommunikation" Port und Baudrate korrekt sind.

#### Schritt 2: Live-Logs des Daemons prüfen
Überwache den Hintergrunddienst in Echtzeit. Logge dich per SSH ein und gib ein:
```bash
sudo journalctl -u bh-daemon.service -f
```
*(Mit `STRG + C` beendest du die Ansicht).*
* Meldet das Log `[FEHLER] Keine MQTT Verbindung moeglich`? $\rightarrow$ Dein MQTT-Broker ist offline oder Zugangsdaten/IP sind falsch.
* Meldet das Log `[WARNUNG] Keine Antwort von der Heizung (Timeout)`? $\rightarrow$ Die Heizung antwortet nicht (Kabel ab, ser2net tot).

#### Schritt 3: Der "Deep-Debug" Modus
Für maximale Analysekraft kannst du den Daemon zwingen, jedes einzelne gesendete und empfangene Byte auf dem Bildschirm auszugeben.
1. Stoppe den Hintergrunddienst: `sudo systemctl stop bh-daemon.service`
2. Starte den Daemon manuell im Debug-Modus: `/opt/bh-intrcptor/daemon -d`
3. Beobachte die Ausgaben (z.B. ob der Startbefehl `LIN;` erfolgreich ist).
4. Beende den Modus mit `STRG + C` und starte den Dienst normal neu: `sudo systemctl start bh-daemon.service`.

#### Schritt 4: MQTT Traffic direkt abhören
Sagt der Daemon "Alles ok!", aber Home Assistant reagiert nicht? Lausche direkt auf dem Broker:
```bash
mosquitto_sub -h localhost -t "heater/#" -v
```
Rattert hier im Sekundentakt Text über den Bildschirm, arbeitet der BH-INTRCPTOR absolut fehlerfrei. In diesem Fall solltest du Home Assistant neu starten oder die MQTT-Integration dort prüfen.

---
<br><br><br>

<a name="-english-manual-wiki"></a>
## 🇬🇧 English Manual (Wiki)

### 1. System Overview / Introduction
The **BH-INTRCPTOR** is a highly stable C++ gateway for controlling heating systems. It consists of a fail-safe background daemon that handles physical hardware communication and MQTT data transmission (e.g., to Home Assistant), alongside an embedded web portal for convenient configuration.

Via the web portal (accessible via any browser), the entire system can be adjusted in real-time. The portal is divided into four main tabs, which are explained in detail below.

---

### 2. Tab 1: Network & System
This tab configures basic system network properties and security credentials.

* **Network Mode (Netzwerk-Modus):** 
  * *OS Standard / Ethernet (Default):* Choose this if the system is connected via standard Linux networking (cabled Ethernet or native Wi-Fi).
  * *WLAN (ESP32):* If the backend runs in an ESP32 environment, selecting this will reveal additional input fields for the **WLAN SSID** and **WLAN Password**.
* **Portal Port:** The TCP port used to access this web interface. Default is `8093` (e.g., `http://192.168.1.50:8093`).
* **Security & Passwords:**
  * *Admin Password:* The general login password for the web interface. The initial default is `admin123`.
  * *Expert PIN (Fachmann PIN):* The PIN required to unlock sensitive parameter configurations in the "Parameters" tab. The default is `8844`.

---

### 3. Tab 2: Communication
Define how the daemon physically or logically communicates with the heating controller.

* **Interface Type (Schnittstellen-Typ):**
  * *Local / Hardware:* For direct physical connections (e.g., a USB-RS485 adapter directly connected to the Raspberry Pi).
  * *Remote / ser2net:* For network-based serial connections to a remote device (e.g., an ESP running ser2net).
  * *Virtual (Test):* Simulates a heating unit to safely test the system and MQTT broker connectivity without actual hardware.
* **Port / IP:** For local connections, enter the device path (e.g., `/dev/ttyUSB0`). For remote connections, enter the target IP address (e.g., `192.168.1.100`).
* **TCP Port:** *(Only visible when Remote is selected)* The network port of the remote server (e.g., `4001`).
* **Serial Parameters:** *(Only visible when Local is selected)* Select the appropriate **Baudrate** (usually 9600 or 19200), **Data bits**, **Parity**, and **Stop bits** matching your heating system's protocol.

---

### 4. Tab 3: MQTT & TLS
To ensure your heating data reaches your Smart Home (e.g., Home Assistant), the system must be linked to an MQTT broker.

* **Broker IP & Port:** The IP address of your MQTT server (e.g., Mosquitto). The default port is `1883`.
* **Base Topic:** The root node in your MQTT structure (Default: `heater`). All sensor data will be published under this path (e.g., `heater/sensor/...`).
* **User & Password:** Optional credentials if your MQTT broker requires authentication.
* **Secure MQTT (TLS/SSL):** A toggle to enable encrypted transmissions.
  * When enabled, the port automatically changes to `8883`.
  * A new field **CA Certificate Path** appears. Enter the absolute path to your CA certificate on the system (e.g., `/etc/ssl/certs/ca-certificates.crt`). Disabling TLS reverts the port back to `1883`.

---

### 5. Tab 4: Parameters (Database)
This is the core of the portal. It displays all queryable parameters from the heating system.

* **Expert Mode (Fachmann-Modus):** To prevent accidental misconfigurations, all dropdowns and switches in this tab are locked (greyed out) by default. To make changes, click the **"🔒 Fachmann Login"** button at the top right and enter the PIN (Default: `8844`).
* **Live Values:** Next to each parameter name is a small green badge. It displays the live value directly from the heating unit. This data is read efficiently from a RAM-Disk every 2.5 seconds (preventing SD card wear) and flashes briefly when the value updates.
* **Home Assistant Type (HA-Typ):** Determines how the Smart Home interprets and displays the data.
  * *Options:* Temperature (°C / K), Pressure (bar), Energy Counter (kWh), Status texts, Switches, etc.
  * *Setpoint:* Generates a slider with extended limits (down to -50), ideal for night-time reduction or room target temperatures.
  * **Push-Button (Taster):** Crucial for **Fault Resets (Entstörung)**! A push-button sends only a brief "press" signal (`1`) and instantly resets. *Never* use a standard toggle "Switch" for resets, as it would cause the system to be permanently stuck in a reset loop.
* **Access Rights:**
  * `0 = Read Only`: Sent to MQTT, but cannot be modified via the Smart Home.
  * `1 = User (Write)`: Allowed to be changed via the Smart Home (e.g., adjusting a thermostat).
  * `2 = Expert`: Reserved for system experts.
* **Active Switch:** Located on the far right. Only parameters with a "Green" (Active) switch are queried by the daemon, published to MQTT, and sent to Home Assistant via auto-discovery.

### 6. Troubleshooting

If data stops arriving in your Smart Home (e.g., Home Assistant), you can precisely isolate the error using the following steps:

#### Step 1: Web Portal Check (Hardware Connection)
Open the web portal and navigate to the **"Parameters"** tab.
* **Are the green badges flashing and displaying values?**
  $\rightarrow$ *Conclusion:* The physical communication with the heating unit is working perfectly. The error lies with MQTT or Home Assistant (proceed to Step 2).
* **Are the badges only showing a dash (`-`)?**
  $\rightarrow$ *Conclusion:* The daemon is not receiving data from the heating unit. Check cable connections, the ESP/ser2net status, or ensure the Port and Baudrate in the "Communication" tab are correct.

#### Step 2: Check Daemon Live Logs
Monitor the background service in real-time. Log in via SSH and execute:
```bash
sudo journalctl -u bh-daemon.service -f
```
*(Press `CTRL + C` to exit the log view).*
* If the log says `[FEHLER] Keine MQTT Verbindung moeglich` $\rightarrow$ Your MQTT broker is offline or the IP/credentials are wrong.
* If the log says `[WARNUNG] Keine Antwort von der Heizung (Timeout)` $\rightarrow$ The heating unit is not responding (cable unplugged, ser2net crashed).

#### Step 3: Deep-Debug Mode
For maximum analytical power, you can force the daemon to print every single byte sent and received to the screen.
1. Stop the background service: `sudo systemctl stop bh-daemon.service`
2. Start the daemon manually in debug mode: `/opt/bh-intrcptor/daemon -d`
3. Observe the output (e.g., whether the initial login command `LIN;` is successful).
4. Exit the mode by pressing `CTRL + C` and restart the normal background service: `sudo systemctl start bh-daemon.service`.

#### Step 4: Intercept MQTT Traffic
If the daemon reports everything is working fine but Home Assistant is unresponsive, listen directly to the broker:
```bash
mosquitto_sub -h localhost -t "heater/#" -v
```
If you see lines of data streaming across the screen every second, the BH-INTRCPTOR is doing its job flawlessly. In this case, try restarting Home Assistant or checking its MQTT integration settings.