**Sprache / Language:** Deutsch (unten) · [English version below ↓](#english)

---

# Datenschutzerklärung – StepsBuddy

**Stand:** August 2026

## 1. Verantwortlicher

Verantwortlich für die Datenverarbeitung im Zusammenhang mit der App **StepsBuddy** (`com.hawkeye.stepsbuddy`) ist der Entwickler. Kontaktaufnahme ausschließlich per E-Mail:

**E-Mail:** hawkeyexp@gmail.com

StepsBuddy ist eine private Companion-App für E-Bike-Systeme (z. B. Shimano STEPS). Sie wird von einem Einzelentwickler ohne kommerzielle Datenverarbeitung betrieben.

## 2. Grundsatz: Lokale Verarbeitung

StepsBuddy verarbeitet personenbezogene Daten grundsätzlich **ausschließlich lokal auf deinem Gerät**. Es gibt **keinen zentralen Server des Entwicklers**, an den Daten gesendet werden. Es findet **kein Tracking, keine Werbung und keine Analyse durch Dritte** statt.

Externe Datenübertragungen erfolgen nur, wenn **du sie selbst aktivierst oder konfigurierst** (z. B. eine eigene Nextcloud-Adresse hinterlegst). Diese Ziele bestimmst und kontrollierst du selbst.

## 3. Verarbeitete Datenarten

### 3.1 Standortdaten (GPS / Fused Location)
Bei aktivierter Standortaufzeichnung erfasst die App deine Standortdaten, um Touren aufzuzeichnen sowie Höhenprofile und Strecken zu berechnen. Die Standortermittlung erfolgt über die **kombinierte Standortbestimmung des Systems (Fused Location)**, die zusätzlich Mobilfunk- und WLAN-Informationen einbezieht, um schneller und energiesparender eine Position zu liefern, sofern diese auf dem Gerät verfügbar ist; andernfalls wird automatisch das **reine GPS-Signal** verwendet. Der aktuelle Standort kann zudem angezeigt werden, damit du ihn bei Bedarf selbst teilen kannst (siehe 3.4).
- **Speicherung:** ausschließlich lokal auf dem Gerät.
- **Rechtsgrundlage:** Art. 6 Abs. 1 lit. a DSGVO (Einwilligung durch Aktivierung der Funktion und Erteilung der Standortberechtigung).
- Die Aufzeichnung kann jederzeit beendet und aufgezeichnete Daten können gelöscht werden.

### 3.2 Bluetooth-/BLE-Daten
Die App verbindet sich per Bluetooth Low Energy mit deinem E-Bike-System und liest Live-Daten (z. B. Geschwindigkeit, Trittfrequenz, Akkustand, Unterstützungsmodus).
- Es werden Geräte-Identifikatoren (MAC-Adresse des Bike-Systems) lokal gespeichert, um die Verbindung wiederherzustellen.
- **Speicherung:** ausschließlich lokal. Es erfolgt keine Übertragung dieser Daten an Dritte.
- **Rechtsgrundlage:** Art. 6 Abs. 1 lit. b/f DSGVO (Bereitstellung der Kernfunktion der App).

### 3.3 Geräte-Sensoren (Sturzhinweis und Lichtwarnung, optional)
Wenn der Sturzhinweis aktiviert ist, wertet die App Daten der geräteinternen Bewegungssensoren (z. B. Beschleunigungssensor) aus, um einen möglichen Sturz zu erkennen und einen Alarm auszulösen. Diese Auswertung erfolgt **ausschließlich lokal und in Echtzeit auf dem Gerät**; die laufenden Sensor-Rohdaten werden nicht gespeichert und nicht übertragen.

**Wird ein Sturzhinweis ausgelöst**, speichert die App zu diesem Ereignis einige **abgeleitete Kontextwerte lokal in den Tourdaten**: den Zeitpunkt, die ungefähre Position bzw. den daraus ermittelten Ortsnamen, einen aus dem Beschleunigungssensor abgeleiteten **relativen Stärke-Wert des Aufpralls** sowie die zuletzt bekannte **Geschwindigkeit** (vom E-Bike-System und/oder GPS). Diese Werte sind Teil der jeweiligen Tour und werden — wie alle Tourdaten — nur dann übertragen, wenn du selbst einen Export oder eine von dir konfigurierte Sicherung (siehe 4.5) auslöst. Du kannst einzelne Sturzhinweise und Touren jederzeit löschen.

Bei aktivierter Lichtwarnung wertet die App zusätzlich den **Umgebungslichtsensor** des Geräts bzw. den vom E-Bike-System gemeldeten Helligkeitswert aus, um bei Dunkelheit an das Licht zu erinnern. Diese Auswertung erfolgt ebenfalls ausschließlich lokal und in Echtzeit; Lichtsensor-Werte werden nicht gespeichert.
- **Speicherung:** keine Speicherung laufender Sensor-Rohdaten; nur die oben genannten abgeleiteten Ereignis-Kontextwerte beim ausgelösten Sturzhinweis, lokal in den Tourdaten.
- **Rechtsgrundlage:** Art. 6 Abs. 1 lit. a DSGVO (Einwilligung durch Aktivierung der Funktion).

### 3.4 Notfallkontakt (optional, Wähl- und Teilhilfe)
Du kannst optional einen Notfallkontakt hinterlegen. Die ausgewählte Kontaktinformation wird **lokal auf dem Gerät** gespeichert. Diese Funktion ist eine reine Bedienhilfe: Die App **wählt nicht selbstständig** und **versendet von sich aus keine Daten**. Sie öffnet lediglich auf deine manuelle Aktion hin den Telefon-Wähler des Systems mit der hinterlegten Nummer bzw. erleichtert das Teilen deines aktuellen Standorts über die von dir gewählte System-App. Ob, wann und an wen du anrufst oder deinen Standort teilst, entscheidest und löst ausschließlich du selbst aus.
- **Speicherung:** lokal auf dem Gerät.
- **Rechtsgrundlage:** Art. 6 Abs. 1 lit. a DSGVO (Einwilligung).

### 3.5 Mediensteuerung / Benachrichtigungszugriff (optional)
Für die optionale Mediensteuerung (Anzeige und Steuerung deines Musik-Players im Bike-Computer sowie der automatische Wiedergabestart nach dem Verbinden) benötigt die App den **Benachrichtigungszugriff** des Android-Systems („Zugriff auf Benachrichtigungen"). Dieser Systemzugriff ermöglicht es einer App technisch, Benachrichtigungen anderer Apps zu lesen. StepsBuddy wertet dabei **ausschließlich Medien-Wiedergabeinformationen** aus (welcher Player aktiv ist und dessen Wiedergabestatus), um den Player anzuzeigen und ihn auf deine Aktion hin bzw. gemäß deiner Einstellungen zu steuern. Inhalte anderer Benachrichtigungen (z. B. Nachrichten) werden **nicht ausgewertet, nicht gespeichert und nicht übertragen**; die Verarbeitung erfolgt ausschließlich lokal und in Echtzeit.

Der Zugriff ist nur aktiv, wenn du ihn in den Android-Systemeinstellungen ausdrücklich für StepsBuddy freigibst, und kann dort jederzeit widerrufen werden; die zugehörigen Funktionen werden dann deaktiviert.
- **Speicherung:** keine Speicherung von Benachrichtigungsinhalten.
- **Rechtsgrundlage:** Art. 6 Abs. 1 lit. a DSGVO (Einwilligung durch Freigabe in den Systemeinstellungen).

### 3.6 Tasker-Integration (optional)
Die App kann Ereignisse und Zustandswerte (z. B. Verbindungsstatus, Geschwindigkeit, Akkustand) an die Automatisierungs-App **Tasker** oder andere mit dem Locale-Plugin-Schnittstellenstandard kompatible Automatisierungs-Apps auf demselben Gerät übermitteln, sofern du dort entsprechende Profile einrichtest. Diese Übermittlung erfolgt ausschließlich **lokal zwischen den Apps auf deinem Gerät**; StepsBuddy überträgt dabei nichts ins Internet. Was die Automatisierungs-App mit diesen Werten tut, bestimmst du über deren Konfiguration; hierfür gilt die Datenschutzerklärung der jeweiligen App.
- **Speicherung:** keine durch StepsBuddy; Weiterverarbeitung gemäß deiner Tasker-Konfiguration.
- **Rechtsgrundlage:** Art. 6 Abs. 1 lit. a DSGVO (Einwilligung durch Einrichtung).

### 3.7 Locus-Map-Anbindung (optional)
Wenn du die Navigations-Anbindung aktivierst und die App **Locus Map** auf demselben Gerät eine Zielführung ausführt, liest StepsBuddy von Locus die aktuellen **Navigationsanweisungen** (z. B. nächstes Abbiegemanöver, Entfernung, Straßenname) sowie die **Routengeometrie**, um sie im Bike-Computer anzuzeigen. Dieser Austausch erfolgt ausschließlich **lokal zwischen den Apps auf deinem Gerät**; StepsBuddy überträgt dabei nichts ins Internet und speichert die empfangenen Navigationsdaten nicht dauerhaft. Für die Verarbeitung in Locus Map gilt deren eigene Datenschutzerklärung.
- **Speicherung:** keine dauerhafte Speicherung durch StepsBuddy.
- **Rechtsgrundlage:** Art. 6 Abs. 1 lit. a DSGVO (Einwilligung durch Aktivierung der Funktion).

## 4. Optionale externe Verbindungen

Die folgenden Funktionen stellen nur dann eine Internetverbindung her, wenn du sie aktivierst. Es werden dabei **keine Daten an den Entwickler** gesendet.

### 4.1 Wetterdaten
Bei aktivierter Wetterfunktion ruft die App Wetterdaten von einem externen Wetterdienst ab. Dabei werden Standortkoordinaten (dein ungefährer oder genauer Standort) an diesen Dienst übermittelt, um regionale Vorhersagen zu erhalten. Die App selbst übergibt dabei **keine Nutzerkennung, kein Konto und keine Geräte-ID**. Wie bei jeder Internetverbindung erhält der Wetterdienst jedoch technisch bedingt deine **IP-Adresse**; in Verbindung mit den übermittelten Koordinaten kann der Abruf daher nicht als vollständig anonym gelten. Welche Daten der Wetterdienst speichert und wie lange, richtet sich nach dessen eigener Datenschutzerklärung.

### 4.2 Karten-/Kartenkacheln
Bei Nutzung der Streckenkarte werden Kartenkacheln von einem externen Kartendienst geladen. Dabei werden die für den jeweiligen Kartenausschnitt nötigen Standortinformationen sowie technisch bedingt deine IP-Adresse an den Kartendienst übermittelt. Die geladenen Kacheln werden lokal zwischengespeichert, sodass wiederholte Abrufe reduziert werden.

### 4.3 Ortsnamen / Adressauflösung (Reverse-Geocoding)
Um aufgezeichneten Touren einen Ortsnamen zuzuordnen (z. B. „Berlin → Hamburg") oder eine Adresse zu einem Standort anzuzeigen, nutzt die App den **Geocoding-Dienst des Android-Systems**. Dabei können Standortkoordinaten an den vom Betriebssystem bzw. Gerätehersteller bereitgestellten Dienst übermittelt werden. Die App selbst sendet diese Daten nicht an den Entwickler. Welcher Anbieter die Adressauflösung durchführt, hängt von deinem Gerät und dessen Systemkonfiguration ab.

### 4.4 Diagnose-Protokolle / Fehleranalyse (optional)
Zur Fehlersuche kann die App ein **Diagnose-Protokoll** führen. Ist diese Funktion aktiviert, werden **technische Detaildaten** auf dem Gerät gespeichert. Diese Protokolle können – je nach Funktion – umfangreiche Informationen enthalten, insbesondere: Roh- und Verbindungsdaten der Bluetooth-Kommunikation mit dem E-Bike-System, **GPS-Positionsdaten** (Koordinaten, Genauigkeit, Satellitenzahl), App-Ereignisse, Fehlermeldungen sowie technische Geräte- und Konfigurationsangaben (z. B. Android-Version, Anzeigegröße, Netzwerk-/Verbindungsstatus).
- Die Protokolle werden **ausschließlich lokal** auf dem Gerät gespeichert.
- Wenn du dem Entwickler ein Protokoll zur Fehleranalyse zukommen lassen möchtest, bereitet die App auf deine manuelle Aktion hin eine **E-Mail mit angehängtem Protokoll** vor. Du entscheidest selbst, ob du diese E-Mail tatsächlich absendest; der Versand erfolgt über deine eigene E-Mail-App.
- Alternativ kannst du gespeicherte Protokolle auf deine **selbst konfigurierte Nextcloud-Instanz** hochladen (siehe 4.5) oder lokal in den Downloads-Ordner deines Geräts exportieren. Auch der Nextcloud-Upload erfolgt ausschließlich auf deine manuelle Aktion hin an den von dir bestimmten Server. **Ohne eine dieser von dir bewusst ausgelösten Aktionen verlässt kein Protokoll dein Gerät.**
- Da Protokolle personenbezogene Daten (insbesondere Standortdaten) enthalten können, sende sie nur, wenn du dies bewusst möchtest. Du kannst gespeicherte Protokolle jederzeit in der App löschen.
- **Rechtsgrundlage:** Art. 6 Abs. 1 lit. a DSGVO (Einwilligung durch das manuelle Versenden der E-Mail).

### 4.5 Nextcloud-Synchronisation (selbst konfiguriert)
Wenn du in den Einstellungen eine **eigene Nextcloud-Adresse** hinterlegst, kannst du deine Tour-, Sicherungs- und/oder Diagnosedaten zur **eigenen externen Sicherung** an **diesen von dir bestimmten Server** übertragen. Dies dient ausschließlich deiner persönlichen Datensicherung; der Entwickler hat keinen Zugriff auf diesen Server oder die dort gespeicherten Daten und erhält darüber keine Daten. Die Verantwortung für diese Datenübertragung und den Zielserver liegt bei dir bzw. dem Betreiber deiner Nextcloud-Instanz.
- **Rechtsgrundlage:** Art. 6 Abs. 1 lit. a DSGVO (Einwilligung durch Einrichtung).

### 4.6 Update-Prüfung (in der Google-Play-Version deaktiviert)
In der über **Google Play** verteilten Version ist die app-eigene Update-Prüfung **vollständig deaktiviert**: Die App erkennt beim Start automatisch anhand ihres Signatur-Zertifikats, dass sie von Google (Play App Signing) signiert und über Google Play verteilt wurde, und blendet sämtliche Selbst-Update-Funktionen aus. **Es wird in diesem Fall keine Verbindung zu einem Update-Bereitstellungsort hergestellt.** Aktualisierungen erfolgen ausschließlich über den Google-Play-Mechanismus, für den die Datenschutzbestimmungen von Google gelten. Die Erkennung selbst arbeitet rein lokal (Zertifikatsvergleich), ohne Netzverbindung und ohne Google-Dienste; kann die Signatur nicht gelesen werden, bleiben die Selbst-Update-Funktionen vorsorglich ebenfalls deaktiviert.

Nur wenn du die App **direkt als APK** (außerhalb von Google Play, mit der Original-Signatur des Entwicklers) installiert hast, kann die App auf neue Versionen prüfen und eine aktualisierte Programmdatei herunterladen. Dabei wird eine Verbindung zum Bereitstellungsort der App-Datei hergestellt (ein vom Entwickler genutzter Cloud-Speicher); technisch bedingt wird dabei deine IP-Adresse an dessen Anbieter übermittelt. Es werden keine darüber hinausgehenden personenbezogenen Daten übertragen.

### 4.7 Externer Unterstützungs-Link (optional)
Die App enthält einen Button, über den du den Entwickler freiwillig unterstützen kannst. Beim Antippen wird lediglich die **Webseite eines externen Zahlungsdienstleisters (PayPal) in deinem Browser** geöffnet. Die App selbst überträgt dabei keine Daten; ab dem Öffnen der Seite gelten die Datenschutzbestimmungen von PayPal und deines Browsers. Die Nutzung ist vollständig freiwillig; die App ist ohne Einschränkung kostenlos nutzbar.

## 5. Berechtigungen

Die App fordert Berechtigungen nur an, wenn die jeweils zugehörige Funktion aktiviert ist:
- **Standort (GPS / Fused Location):** für Tour-Aufzeichnung, Wetterregion, Ortsnamen und das Anzeigen/Teilen des Standorts.
- **Bluetooth / Geräte in der Nähe:** für die Verbindung zum E-Bike-System.
- **Telefonstatus (READ_PHONE_STATE):** nur für die Anzeige des Mobilfunk-/Signalstatus im Bike-Computer (optional). Es wird keine Telefonnummer ausgelesen und kein Anruf getätigt.
- **Bluetooth-Advertising:** um das Gerät im Kopplungsmodus für ein E-Bike-System sichtbar zu machen (optional); dabei wird eine technische Bluetooth-Kennung ausgesendet, aber keine personenbezogenen Daten.
- **Vibration:** für haptische Rückmeldungen (z. B. Sturzhinweis-Alarm, Bedien-Feedback).
- **Akku-Optimierung ignorieren:** auf deine Bestätigung hin, damit die Verbindung und die Tour-Aufzeichnung im Hintergrund nicht vom System beendet werden.
- **Benachrichtigungen:** für Status- und Verbindungshinweise.
- **Benachrichtigungszugriff („Zugriff auf Benachrichtigungen"):** nur für die optionale Mediensteuerung (siehe 3.5); es werden ausschließlich Medien-Wiedergabeinformationen ausgewertet.
- **Overlay / „Über anderen Apps anzeigen":** für die Overlay-Anzeige (optional).

Die App verwendet **keine** Berechtigung zum eigenständigen Telefonieren. Du kannst erteilte Berechtigungen jederzeit in den Android-Systemeinstellungen widerrufen.

## 6. Speicherdauer und Löschung

Lokal gespeicherte Daten (Touren, GPS-Tracks, Tour-bezogene Wetter-Momentaufnahmen, Diagnose-Protokolle, Einstellungen, gekoppelte Geräte) verbleiben auf deinem Gerät, bis du sie löschst oder die App deinstallierst. Die App bietet Funktionen zum Löschen einzelner Touren, gespeicherter Protokolle sowie aller gespeicherten Tourdaten.

## 7. Weitergabe an Dritte

Der **Entwickler selbst** erhält und verarbeitet keine deiner Daten und gibt keine Daten an Dritte weiter. Es findet kein Verkauf von Daten und keine Weitergabe zu Werbe- oder Analysezwecken statt. Eine Ausnahme besteht ausschließlich dann, wenn du **selbst und manuell** ein Diagnose-Protokoll per E-Mail zur Fehleranalyse an den Entwickler sendest (siehe Abschnitt 4.4); diese Daten werden dann nur zur Behebung des gemeldeten Problems verwendet.

Datenübertragungen an externe Stellen erfolgen ausschließlich im oben (Abschnitt 4) beschriebenen, technisch erforderlichen und von dir gesteuerten Umfang: an den genutzten Wetterdienst, den Kartendienst, den System-Geocoding-Dienst sowie an die von dir selbst konfigurierte Nextcloud-Instanz; zudem – rein lokal auf deinem Gerät – an die Tasker-App, sofern du diese Integration eingerichtet hast (siehe 3.6). Außerhalb dieser von dir aktivierten Funktionen werden keine Daten übertragen.

## 8. Deine Rechte

Dir stehen die Rechte aus der DSGVO zu, insbesondere auf Auskunft (Art. 15), Berichtigung (Art. 16), Löschung (Art. 17), Einschränkung der Verarbeitung (Art. 18), Datenübertragbarkeit (Art. 20) und Widerspruch (Art. 21). Da Daten ausschließlich lokal auf deinem Gerät gespeichert werden, kannst du diese Rechte unmittelbar durch Verwaltung bzw. Löschung der Daten in der App und in den Systemeinstellungen selbst ausüben.

Du hast zudem das Recht, dich bei einer Datenschutz-Aufsichtsbehörde zu beschweren.

## 9. Änderungen dieser Datenschutzerklärung

Diese Datenschutzerklärung kann angepasst werden, wenn sich Funktionen der App ändern. Die jeweils aktuelle Fassung ist über die App bzw. den Veröffentlichungsort der App abrufbar.

## 10. Kontakt

Bei Fragen zum Datenschutz: **hawkeyexp@gmail.com**

---

<a id="english"></a>

# Privacy Policy – StepsBuddy

**Last updated:** August 2026

## 1. Controller

The controller responsible for data processing in connection with the **StepsBuddy** app (`com.hawkeye.stepsbuddy`) is the developer. Contact is available by e-mail only:

**E-mail:** hawkeyexp@gmail.com

StepsBuddy is a private companion app for e-bike systems (e.g. Shimano STEPS). It is operated by a single developer with no commercial data processing.

## 2. Principle: Local Processing

StepsBuddy processes personal data **exclusively on your device** by default. There is **no central server operated by the developer** to which data is sent. There is **no tracking, no advertising and no third-party analytics**.

External data transfers occur only when **you enable or configure them yourself** (e.g. by entering your own Nextcloud address). You determine and control these destinations.

## 3. Categories of Data Processed

### 3.1 Location data (GPS / Fused Location)
When location recording is enabled, the app collects your location data to record rides and compute elevation profiles and routes. The location is determined via the **system's combined positioning (Fused Location)**, which additionally uses mobile network and Wi-Fi information to provide a position faster and with lower power consumption, whenever it is available on the device; otherwise the **raw GPS signal** is used automatically. Your current location can also be displayed so that you can share it yourself when needed (see 3.4).
- **Storage:** locally on the device only.
- **Legal basis:** Art. 6(1)(a) GDPR (consent given by enabling the feature and granting the location permission).
- Recording can be stopped at any time and recorded data can be deleted.

### 3.2 Bluetooth / BLE data
The app connects to your e-bike system via Bluetooth Low Energy and reads live data (e.g. speed, cadence, battery level, assist mode).
- Device identifiers (the bike system's MAC address) are stored locally to re-establish the connection.
- **Storage:** locally only. This data is not transmitted to third parties.
- **Legal basis:** Art. 6(1)(b)/(f) GDPR (provision of the app's core function).

### 3.3 Device sensors (crash detection and light warning, optional)
When crash detection is enabled, the app analyzes data from the device's built-in motion sensors (e.g. accelerometer) to detect a possible crash and trigger an alert. This analysis happens **exclusively on the device and in real time**; the continuous raw sensor data is neither stored nor transmitted.

**When a crash hint is triggered**, the app stores a few **derived context values locally with the ride data** for that event: the time, the approximate position or the place name derived from it, a **relative impact-strength value** derived from the accelerometer, and the last known **speed** (from the e-bike system and/or GPS). These values are part of the respective ride and are only transmitted — like all ride data — when you yourself trigger an export or a backup you have configured (see 4.5). You can delete individual crash hints and rides at any time.

When the light warning is enabled, the app additionally evaluates the device's **ambient light sensor** or the brightness value reported by the e-bike system to remind you of the lights in the dark. This evaluation also happens exclusively on the device and in real time; light sensor values are not stored.
- **Storage:** no storage of continuous raw sensor data; only the derived event context values described above when a crash hint is triggered, locally with the ride data.
- **Legal basis:** Art. 6(1)(a) GDPR (consent given by enabling the feature).

### 3.4 Emergency contact (optional, dialing and sharing aid)
You can optionally set an emergency contact. The selected contact information is stored **locally on the device**. This feature is purely a convenience aid: the app **does not dial on its own** and **does not send any data by itself**. Upon your manual action it only opens the system phone dialer with the stored number, or makes it easier to share your current location via the system app you choose. Whether, when and with whom you call or share your location is determined and triggered solely by you.
- **Storage:** locally on the device.
- **Legal basis:** Art. 6(1)(a) GDPR (consent).

### 3.5 Media control / notification access (optional)
For the optional media control feature (showing and controlling your music player in the bike computer, and auto-starting playback after connecting), the app requires the Android system's **notification access**. Technically, this system permission allows an app to read other apps' notifications. StepsBuddy evaluates **media playback information only** (which player is active and its playback state) in order to display the player and control it on your action or according to your settings. The content of other notifications (e.g. messages) is **not evaluated, not stored and not transmitted**; processing happens exclusively on the device and in real time.

The access is only active if you explicitly grant it to StepsBuddy in the Android system settings and can be revoked there at any time; the related features are then disabled.
- **Storage:** no notification content is stored.
- **Legal basis:** Art. 6(1)(a) GDPR (consent by granting access in the system settings).

### 3.6 Tasker integration (optional)
The app can pass events and state values (e.g. connection status, speed, battery level) to the automation app **Tasker**, or other automation apps compatible with the Locale plug-in interface standard, on the same device, provided you set up corresponding profiles there. This exchange happens **exclusively locally between the apps on your device**; StepsBuddy transmits nothing to the internet in this process. What the automation app does with these values is determined by its configuration; the respective app's own privacy policy applies.
- **Storage:** none by StepsBuddy; further processing according to your Tasker configuration.
- **Legal basis:** Art. 6(1)(a) GDPR (consent by setting it up).

### 3.7 Locus Map integration (optional)
If you enable the navigation integration and the **Locus Map** app is running a route guidance on the same device, StepsBuddy reads the current **navigation instructions** from Locus (e.g. next turn, distance, street name) as well as the **route geometry**, in order to display them in the bike computer. This exchange happens **exclusively locally between the apps on your device**; StepsBuddy transmits nothing to the internet in this process and does not permanently store the received navigation data. Locus Map's own privacy policy applies to the processing within Locus Map.
- **Storage:** no permanent storage by StepsBuddy.
- **Legal basis:** Art. 6(1)(a) GDPR (consent given by enabling the feature).

## 4. Optional External Connections

The following features establish an internet connection only when you enable them. **No data is sent to the developer** in the process.

### 4.1 Weather data
When the weather feature is enabled, the app retrieves weather data from an external weather service. Location coordinates (your approximate or precise location) are sent to that service to obtain regional forecasts. The app itself transmits **no user identifier, no account and no device ID**. However, as with any internet connection, the weather service technically receives your **IP address**; combined with the transmitted coordinates, the request therefore cannot be considered fully anonymous. What data the weather service stores, and for how long, is governed by its own privacy policy.

### 4.2 Map tiles
When using the route map, map tiles are loaded from an external map service. The location information needed for the respective map section, and technically your IP address, are transmitted to the map service. Loaded tiles are cached locally to reduce repeated requests.

### 4.3 Place names / address resolution (reverse geocoding)
To assign a place name to recorded rides (e.g. "Berlin → Hamburg") or to display an address for a location, the app uses the **Android system geocoding service**. Location coordinates may be sent to the service provided by the operating system or device manufacturer. The app itself does not send this data to the developer. Which provider performs the address resolution depends on your device and its system configuration.

### 4.4 Diagnostic logs / error analysis (optional)
For troubleshooting, the app can keep a **diagnostic log**. When this feature is enabled, **detailed technical data** is stored on the device. Depending on the feature, these logs may contain extensive information, in particular: raw and connection data of the Bluetooth communication with the e-bike system, **GPS position data** (coordinates, accuracy, satellite count), app events, error messages, and technical device and configuration details (e.g. Android version, display size, network/connection status).
- Logs are stored **locally on the device only**.
- If you wish to send a log to the developer for error analysis, the app prepares an **e-mail with the log attached** upon your manual action. You decide yourself whether to actually send this e-mail; it is sent via your own e-mail app.
- Alternatively, you can upload stored logs to your **self-configured Nextcloud instance** (see 4.5) or export them locally to your device's Downloads folder. The Nextcloud upload, too, happens exclusively upon your manual action and only to the server you designate. **No log leaves your device without one of these actions knowingly triggered by you.**
- Because logs may contain personal data (in particular location data), only send them if you knowingly wish to do so. You can delete stored logs in the app at any time.
- **Legal basis:** Art. 6(1)(a) GDPR (consent by manually sending the e-mail).

### 4.5 Nextcloud synchronization (self-configured)
If you enter your **own Nextcloud address** in the settings, you can transfer your ride, backup and/or diagnostic data to **that server, which you designate**, for your **own external backup**. This serves solely your personal data backup; the developer has no access to this server or the data stored on it and receives no data through it. Responsibility for this data transfer and the target server lies with you or the operator of your Nextcloud instance.
- **Legal basis:** Art. 6(1)(a) GDPR (consent given by setting it up).

### 4.6 Update check (disabled in the Google Play version)
In the version distributed via **Google Play**, the app's own update check is **completely disabled**: at startup the app automatically detects, based on its signing certificate, that it was signed by Google (Play App Signing) and distributed via Google Play, and hides all self-update features. **In this case no connection to an update hosting location is established.** Updates are handled exclusively via the Google Play mechanism, to which Google's privacy terms apply. The detection itself works purely locally (certificate comparison), without any network connection and without Google services; if the signature cannot be read, the self-update features remain disabled as a precaution.

Only if you installed the app **directly as an APK** (outside Google Play, carrying the developer's original signature) can the app check for new versions and download an updated program file. This establishes a connection to the location where the app file is hosted (a cloud storage used by the developer); technically, your IP address is transmitted to its provider. No personal data beyond this is transmitted.

### 4.7 External support link (optional)
The app contains a button that lets you voluntarily support the developer. Tapping it merely opens the **website of an external payment provider (PayPal) in your browser**. The app itself does not transmit any data; from the moment the page opens, PayPal's and your browser's privacy terms apply. Use is entirely voluntary; the app remains fully usable free of charge.

## 5. Permissions

The app requests permissions only when the corresponding feature is enabled:
- **Location (GPS / Fused Location):** for ride recording, weather region, place names and displaying/sharing your location.
- **Bluetooth / Nearby devices:** to connect to the e-bike system.
- **Phone state (READ_PHONE_STATE):** only to display the mobile network/signal status in the bike computer (optional). No phone number is read and no call is made.
- **Bluetooth advertising:** to make the device visible to an e-bike system in pairing mode (optional); a technical Bluetooth identifier is broadcast, but no personal data.
- **Vibration:** for haptic feedback (e.g. crash-hint alarm, interaction feedback).
- **Ignore battery optimizations:** upon your confirmation, so that the connection and ride recording are not terminated by the system in the background.
- **Notifications:** for status and connection messages.
- **Notification access:** only for the optional media control feature (see 3.5); media playback information only is evaluated.
- **Overlay / "Display over other apps":** for the overlay display (optional).

The app uses **no** permission to place calls on its own. You can revoke granted permissions at any time in the Android system settings.

## 6. Retention and Deletion

Locally stored data (rides, GPS tracks, ride-related weather snapshots, diagnostic logs, settings, paired devices) remains on your device until you delete it or uninstall the app. The app provides functions to delete individual rides, stored logs, as well as all stored ride data.

## 7. Disclosure to Third Parties

The **developer** does not receive or process any of your data and does not disclose any data to third parties. No data is sold and none is shared for advertising or analytics purposes. The only exception is when you **yourself and manually** send a diagnostic log to the developer by e-mail for error analysis (see Section 4.4); that data is then used solely to resolve the reported issue.

Data transfers to external parties occur only within the scope described above (Section 4) — technically necessary and controlled by you: to the weather service used, the map service, the system geocoding service, and the Nextcloud instance you configure yourself; additionally – purely locally on your device – to the Tasker app if you have set up that integration (see 3.6). Outside these features that you enable, no data is transmitted.

## 8. Your Rights

You have the rights granted under the GDPR, in particular access (Art. 15), rectification (Art. 16), erasure (Art. 17), restriction of processing (Art. 18), data portability (Art. 20) and objection (Art. 21). As data is stored exclusively on your device, you can exercise these rights directly by managing or deleting the data in the app and in your system settings.

You also have the right to lodge a complaint with a data protection supervisory authority.

## 9. Changes to This Privacy Policy

This privacy policy may be amended if app features change. The current version is available via the app or the app's place of publication.

## 10. Contact

For privacy questions: **hawkeyexp@gmail.com**
