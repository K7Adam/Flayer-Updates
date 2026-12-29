# Televy Privacy Policy

**Last updated:** 2026-12-29

This privacy policy applies to the Televy Android app.

## Controller

Adam Karepin  
GitHub: [https://github.com/K7Adam](https://github.com/K7Adam)  
Contact: [77991070+K7Adam@users.noreply.github.com](mailto:77991070+K7Adam@users.noreply.github.com)  
Project Repository: [https://github.com/K7Adam/Flayer-Updates/issues](https://github.com/K7Adam/Flayer-Updates/issues)

## What Televy is

Televy is a local IPTV player. The app does not provide channels, movies or series. It plays playlists and subscriptions that the user adds manually.

## Data we collect

Televy does not send personal data to the developer. Televy itself contains no ads, no analytics and no tracking. One exception concerns casting: after you switch on Chromecast, Google's Cast library may send technical usage and diagnostic data to Google. What Televy sends to other recipients is listed under "Data that leaves your device".

## Data stored locally on your device

The following data is stored locally in the app:

- Playlist metadata (name, URL, upload type, settings).
- Channel and EPG / programme data downloaded from your provider.
- Programme reminders you set (channel, programme title and time).
- Xtream / provider credentials (server URL, username, password). Credentials are encrypted with AES-256-GCM using a key held in the Android Keystore.
- App settings (theme, language, UI preferences, watchlist, continue-watching progress, searches you saved, hidden categories, and the audio track you picked for a movie or episode).
- TMDB artwork and metadata cache. TMDB database records expire after 150 days. After startup, the app also clears the shared memory/disk image cache when its persisted last-clear timestamp is unknown or older than 150 days. "Delete TMDB data" in Settings clears TMDB records and the shared image cache, including provider images. Images and metadata may be fetched again on demand.
- User profiles and profile-specific data.
- On phones and tablets, the titles you are currently watching also appear in the app's launcher shortcuts and in the "Continue watching" home-screen widget if you add it.
- Backup restore: when you restore a backup file, Televy keeps a private copy of its content (profile names, watchlist and history entries, hidden categories, playlist titles and server names) until each playlist has been added. The entries of a playlist are removed from the copy once they are used, and "Do not wait any longer" removes the waiting ones. What remains then is the list of playlists with their titles and how many entries were found. The copy is deleted at the first app start more than 30 days after the restore, and by "Delete all local data". Android never backs it up or transfers it to another device.
- On Android TV and Google TV, Televy adds the movies and episodes you are watching and your saved movies and series to the system's "Continue watching" row: title, the provider's description, artwork, progress and a link back into Televy (no stream addresses or credentials). The TV's home-screen app shows them; on Google TV that app is provided by Google and handles the row under Google's terms. Removing a title from the row keeps it out until you watch it again.
- Diagnostics (Settings > Diagnostics): the reasons Android reports for recent app exits (for example a crash, a hang or a stop by the system for memory or CPU use, with the code locations of a hang), a crash summary limited to error types and code locations (no error messages), statistics of your last 20 playbacks (playback type, start time, buffering, dropped frames, video resolution, bitrate and codec, error code, optional HTTP response code on playback failure, number of chapters embedded in the file; no titles, chapter names, channel names or addresses), up to the last 20 Xtream account-check failure categories and optional HTTP response codes (no addresses, host names or credentials), for the last 10 playlist refreshes how many titles changed (numbers only, no titles or addresses), basic device facts (model, Android version, memory, supported video decoders) and, on Android 16 and later, performance traces the system records when the app hangs or is stopped for excessive memory or CPU use. "Clear" there deletes everything the app stored; the exit history itself is kept by Android, and after "Clear" Televy no longer shows the older entries.

The login in the list above is encrypted. The stream addresses of an Xtream provider also contain your user name and password, and so may the address of an M3U playlist and the addresses in it. These addresses lie in the app's private database without extra encryption, protected by Android's app sandbox, and are removed when you delete the playlist.

Android's cloud backup is switched off for Televy. When you set up a new phone or TV by direct transfer from the old one, Android can copy the app's database and settings to it, including these addresses and your watch history. The encrypted login store is not copied.

None of this data is sent to us.

## Data that leaves your device

Your device may send data to third parties only as part of using the app:

- **Your IPTV provider:** when you add an M3U URL or Xtream account, the app contacts your provider to download playlists, EPG and metadata. This includes the credentials and server address you entered.
- **Pictures named by your provider:** channel logos and posters are loaded from the addresses your provider's list names. These can be servers of third parties, which receive your public IP address, and the address can be unencrypted `http://`.
- **Guide sources named by your playlist or by you:** an M3U playlist can name programme-guide (XMLTV) addresses in its header (`x-tvg-url` / `url-tvg`), and you can enter your own guide address for a playlist in Settings > EPG. Televy downloads these guides from the servers they point to, which may belong to someone other than your provider and receive your public IP address. Only the address the playlist names or you entered is requested; Televy adds no credentials, titles or profile data. The addresses are stored encrypted on the device. Guide assignments you choose for channels and guide time offsets stay on the device.
- **The Movie Database (TMDB):** the app sends programme / movie / series titles or TMDB IDs to `api.themoviedb.org` and requests images from `image.tmdb.org` to fetch artwork, cast, descriptions and recommendations. Provider poster links that only mirror a TMDB image file (another host serving the TMDB file name) are loaded directly from `image.tmdb.org` over HTTPS instead; only when TMDB no longer has that file is the provider link used. TMDB/Xperi in the USA receives the device's public IP address as part of these network connections. On Android TV, the system's Watch Next row may show a TMDB image of a title you are watching or saved; the launcher then loads that image from `image.tmdb.org` itself.
- **Optional background TMDB enrichment:** "Add metadata from TMDB" is off by default and separately enabled on phone or TV. Its purpose is to fill missing catalogue genre/year information and store metadata, including cast and director names, locally. After import/sync, or when enabled, it sends distinct movie/series TMDB IDs already supplied by the provider; for entries without an ID it may send a cleaned title and a known release year (in the app language and, for titles with an explicit language prefix such as "EN -", also in that language). The recipients are TMDB/Xperi in the USA, who also receive your public IP address. No playlist URLs, provider credentials, categories or profile data are sent. Downloads run only over an unmetered connection (Wi-Fi or Ethernet) while "Background downloads only on Wi-Fi or Ethernet" is on (the default); with it switched off they also use mobile data. On devices with a battery, the battery must also not be low. Turning this off cancels background work and prevents new enrichment requests; an already sent request cannot be recalled. Existing cached content expires within 150 days. "Delete TMDB data" turns enrichment off and removes its metadata, keywords, progress/checkpoints and all title mappings, including manual choices. On-demand detail/artwork requests remain available when you use those features. TMDB-derived information is never sent to AI/LLM features or Android assistants by Televy.
- **Optional skip segments (SkipDB):** "Skip intros and credits" is off by default. When you turn it on, starting a movie or episode that has a TMDB ID sends the IMDb ID of the title (for series also the season and episode number) and the length of the playing video in seconds, so the service can match the cut of the title, to SkipDB (`api.skipdb.tv`, operated by the SkipDB project, skipdb.tv) to fetch community timestamps of intros, recaps and end credits. SkipDB receives your device's public IP address as part of the connection. It runs behind Cloudflare (a US company, so a transfer to a third country can occur), publishes no privacy policy (checked 2026-12-29), does not say how long it keeps IP addresses and does not name a controller beyond the SkipDB project. No titles, playlist URLs, provider credentials, categories, profile data or viewing history are sent, and nothing is submitted to SkipDB. Answers are kept in memory for the current session only. Televy takes the IMDb ID from the title page if it is already stored on the device, otherwise it asks TMDB (`api.themoviedb.org`, TMDB ID only, at most once per title and session, a failed request at most every ten minutes). To make sure the provider numbers an episode like TMDB does, starting an episode may also request that series' season list from TMDB (TMDB ID only, at most once per series and session, unless the title page already loaded it). If the numbers do not fit, nothing is sent to SkipDB. If you turned the setting on before SkipDB was used, nothing is sent until you turn it off and on again. Turning the setting off stops these requests.
- **Trailers (YouTube):** only when you select a trailer, Televy opens its public YouTube video ID as a link in the YouTube app (YouTube for Android TV on TV) or, as a fallback, the browser. Televy does not call internal YouTube player endpoints or play extracted trailer streams. The receiving app or website processes the request, including your IP address, under its own privacy rules. Televy passes no playlist URLs, provider credentials, profile data or viewing history.
- **GitHub:** in the **self-hosted** build, the app contacts the public `K7Adam/Flayer-Updates` repository to check for signed update metadata and, if an update is available, to download the APK and its startup profile (a small file that lets Android optimise the update during installation). The Play build does not contact GitHub.
- **Google Cast (optional, phones and tablets only):** only after you turn on "Chromecast (beta)" in Settings. Google Play services then discover Cast devices on your network. When you cast, the stream address of the selected item (for Xtream providers this address contains your login), its title and artwork are sent to the Cast device you chose, which loads the stream directly from your provider. Other apps on the same network can see that something is playing, its title and artwork, and it cannot be ruled out that they can also read the stream address. Streams in raw MPEG-TS format (`.ts`), which Cast devices cannot play themselves, are fetched by your phone instead and passed to the Cast device over your local network: the Cast device then receives only a temporary address on your phone, protected by a random key, not your provider's address, and your phone keeps the only connection to your provider. Only the last few segments (under a minute of video) are held in memory; nothing is written to storage. While Casting is on, Google's Cast library may send technical usage and diagnostic data to Google under Google's privacy policy. Casting is off by default.

- **Experimental assistant access:** When enabled on a supported device, authorized Android assistants can request catalogue searches and playback actions using your active Televy profile and playlist. Televy shares only relevant titles, content types, local identifiers and action results. It does not share provider credentials, stream addresses, HTTP headers or your complete viewing history. The assistant may process your request and returned information using its own online services and privacy policy. Disabling access prevents new requests and invalidates pending Televy assistant actions.

- **A backup file you save yourself (phones and tablets):** only when you choose "Save backup", Televy writes one file to the place you pick, which may be a cloud storage app. You choose where the file goes and who receives it. It holds profile names, watchlist and watch history with titles, categories, positions and times, hidden categories, selected settings (including your own title patterns), playlist titles and the server name and port of your Xtream provider. It holds no user name, password or stream address. It is not encrypted, so anyone who can read it can see what you watched and which provider you use. "Delete all local data" and uninstalling Televy do not delete files you saved.
- **Setting up the TV from your phone:** the web page that the TV shows as a QR code sends what you enter on the phone to the TV: playlist address, login, title settings and, if you enter one, your own TMDB key. It travels unencrypted through your home network. Only somebody with the key that is part of the link on the TV can send it.
- **The same backup file through the TV's web page:** a TV has no file dialog, so the page that the TV shows as a QR code also sends and receives this file. It can only be downloaded while the backup dialog is open on the TV, and it can be uploaded while that dialog or the first-start page is shown. Both need the key that is part of the link on the TV. The file travels unencrypted through your home network. An uploaded file changes nothing until you confirm it on the TV. The page sends nothing to the internet.

- **A diagnostics report you choose to share:** only when you tap "Share report" in Settings > Diagnostics and pick an app (for example email) the report text goes to that app and to whoever you send it. You choose the app and the recipient. Addresses, IP addresses, host names and login data are removed from it before it is shown or shared. System performance traces are never included.

The app never shares your provider credentials with TMDB or GitHub.

## HTTPS and unencrypted providers

The app permits `http://` provider URLs because some IPTV providers still require cleartext HTTP. When you enter an `http://` provider URL, the app shows an in-app warning that the connection is unencrypted and that your provider login and streams may be readable by others on the same network. If an `https://` playlist redirects a stream to unencrypted `http://`, the player shows an on-screen badge while controls are visible and Settings stores only a local warning flag per affected playlist ID (never any stream URL) until that playlist is deleted.

## Permissions

The app requests the following permissions and explains why at runtime where required:

- `INTERNET` and `ACCESS_NETWORK_STATE` - required to fetch playlists, EPG and artwork.
- `ACCESS_LOCAL_NETWORK` (Android 17+) — required for the TV web-setup server so a phone on the same network can add a playlist to the TV app or send and receive a backup file, and on phones to pass MPEG-TS streams to a Cast device (asked when you first cast such a stream), and to reach a playlist server in your own network.
- `WAKE_LOCK` - keeps the processor and Wi-Fi awake while a video plays, while a background import or sync runs, and while the phone passes a stream to a Cast device, also with the screen off.
- `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_DATA_SYNC` — required so WorkManager can import or refresh playlists and sync EPG in the background.
- `POST_NOTIFICATIONS` — required to show progress for background import / sync operations and the programme reminders you set.
- `RECEIVE_BOOT_COMPLETED` - lets planned syncs and your programme reminders continue after the device restarted.
- `FOREGROUND_SERVICE_MEDIA_PLAYBACK` — on phones and tablets, keeps playback running in the background (Android 17 silences background audio without it) and shows media controls in the notification and on the lock screen, also while a Cast session is running. It sends no data anywhere.
- `READ_EPG_DATA` / `WRITE_EPG_DATA` — required to add your in-progress and watchlisted content to the Android TV Home / Watch Next rows.
- `REQUEST_INSTALL_PACKAGES` / `UPDATE_PACKAGES_WITHOUT_USER_ACTION` (only in the version from GitHub) - let Televy install its own updates after you agreed to one. Televy never installs other apps.
- `SYSTEM_ALERT_WINDOW` ("Display over other apps", only in the version from GitHub) — only if you allow it under **Settings > App update > Reopen after updates**: lets Televy open again by itself after it installed its own update. Televy never shows anything over other apps and sends no data.

## Legal basis

For people in the European Economic Area, data is processed on these grounds of the General Data Protection Regulation (GDPR):

- Art. 6 (1) b: functions you start yourself, such as adding a playlist, loading the programme guide, playing a title, showing artwork and information from TMDB, saving a backup file or sharing a diagnostics report.
- Art. 6 (1) a: optional functions that are off until you turn them on, namely "Add metadata from TMDB", "Skip intros and credits", Chromecast and assistant access. You can withdraw your consent at any time by turning the function off. This does not affect what was processed before.

## Your rights

You have the right of access, rectification, erasure, restriction of processing, data portability and objection, and the right to withdraw a consent you gave. You can also complain to a data protection supervisory authority, for example in the country where you live.

The developer holds no data about you from the app, because the app sends none to the developer. The developer can therefore only answer these rights for messages you send. The data on your device is under your control: you can view it in the app, save a backup file and delete it. For data held by your provider or another recipient named above, contact that recipient.

## Automated decision-making

There is no automated decision-making and no profiling in the sense of Art. 22 GDPR.

## Data retention and deletion

Local settings and user data remain until you delete them or uninstall the app. TMDB content, automatic mappings and enrichment checkpoints/progress expire within 150 days; manual mappings store your own ID choice until reset/deletion and never extend cached content retention. Uninstalling Televy removes the app data, the credential store and the local database.

You can also use the in-app "Delete all local data" feature at any time in **Settings > Delete all local data**. This permanently clears all playlists, channels, EPG, provider credentials, watch history, settings, and cached metadata without needing to uninstall the app.

## Children's privacy

Televy is not directed at children under 13 years of age. We do not knowingly collect personal data from children.

## Changes to this policy

We may update this privacy policy from time to time. The latest version will always be available at https://github.com/K7Adam/Flayer-Updates/blob/main/PRIVACY.md.

## Contact

For privacy questions, contact the app owner at the address listed under "Controller".

---

## Datenschutzerklärung

**Letzte Aktualisierung:** 2026-12-28

Diese Datenschutzerklärung gilt für die Android-App Televy.

## Verantwortlicher

Adam Karepin  
GitHub: [https://github.com/K7Adam](https://github.com/K7Adam)  
Kontakt: [77991070+K7Adam@users.noreply.github.com](mailto:77991070+K7Adam@users.noreply.github.com)  
Projekt-Repository: [https://github.com/K7Adam/Flayer-Updates/issues](https://github.com/K7Adam/Flayer-Updates/issues)

## Was Televy ist

Televy ist ein lokaler IPTV-Player. Die App stellt keine Sender, Filme oder Serien bereit. Sie spielt Playlists und Abos ab, die der Nutzer manuell hinzufügt.

## Daten, die wir erheben

Televy sendet keine personenbezogenen Daten an den Entwickler. Televy selbst enthält keine Werbung, keine Analyse-Tools und kein Tracking. Eine Ausnahme betrifft das Übertragen: Wenn du Chromecast einschaltest, kann die Cast-Bibliothek von Google technische Nutzungs- und Diagnosedaten an Google senden. Was Televy an andere Empfänger sendet, steht unter „Daten, die dein Gerät verlassen“.

## Lokal auf deinem Gerät gespeicherte Daten

Folgende Daten werden lokal in der App gespeichert:

- Playlist-Metadaten (Name, URL, Upload-Typ, Einstellungen).
- Sender- und EPG-/Programmdaten, die vom Anbieter heruntergeladen wurden.
- Von dir gesetzte Sendungserinnerungen (Sender, Sendungstitel und Uhrzeit).
- Xtream-/Anbieter-Zugangsdaten (Server-URL, Benutzername, Passwort). Zugangsdaten werden mit AES-256-GCM und einem im Android Keystore gehaltenen Schlüssel verschlüsselt.
- App-Einstellungen (Design, Sprache, UI-Einstellungen, Watchlist, Weiterschauen-Fortschritt, von dir gespeicherte Suchen, ausgeblendete Kategorien und die Tonspur, die du bei einem Film oder einer Folge gewählt hast).
- TMDB-Bilder- und Metadaten-Cache. TMDB-Datenbankeinträge verfallen nach 150 Tagen. Nach dem Start leert die App auch den gemeinsamen Bilder-Cache im Arbeitsspeicher und auf dem Datenträger, wenn der gespeicherte Zeitpunkt der letzten Leerung unbekannt oder älter als 150 Tage ist. „TMDB-Daten löschen“ entfernt TMDB-Einträge und den gemeinsamen Bilder-Cache einschließlich Anbieterbildern. Bilder und Metadaten werden bei Bedarf erneut geladen.
- Nutzerprofile und profilspezifische Daten.
- Auf Smartphones und Tablets erscheinen die Titel, die du gerade schaust, außerdem in den App-Verknüpfungen des Launchers und im Startbildschirm-Widget „Weiterschauen“, falls du es hinzufügst.
- Wiederherstellung einer Sicherung: Wenn du eine Sicherungsdatei wiederherstellst, behält Televy eine private Kopie ihres Inhalts (Profilnamen, Einträge der Merkliste und des Verlaufs, ausgeblendete Kategorien, Playlist-Titel und Servernamen), bis die jeweilige Playlist hinzugefügt ist. Die Einträge einer Playlist werden aus der Kopie entfernt, sobald sie übernommen sind, und „Nicht länger warten“ entfernt die wartenden. Übrig bleibt dann die Liste der Playlists mit ihren Titeln und der Zahl der gefundenen Einträge. Die Kopie wird beim ersten App-Start mehr als 30 Tage nach der Wiederherstellung gelöscht und durch „Alle lokalen Daten löschen“. Android sichert sie nicht und überträgt sie nicht auf ein anderes Gerät.
- Auf Android TV und Google TV trägt Televy die Filme und Folgen, die du gerade schaust, und deine gemerkten Filme und Serien in die Systemzeile „Weiter ansehen“ ein: Titel, die Beschreibung des Anbieters, Bild, Fortschritt und einen Link zurück in Televy (keine Stream-Adressen oder Zugangsdaten). Angezeigt werden sie von der Startbildschirm-App des Fernsehers; auf Google TV stammt diese App von Google und verarbeitet die Zeile nach den Bedingungen von Google. Entfernst du einen Titel aus der Zeile, bleibt er draußen, bis du ihn wieder schaust.
- Diagnose (Einstellungen > Diagnose): die von Android gemeldeten Gründe für die letzten App-Beendigungen (zum Beispiel ein Absturz, ein Hänger oder ein Beenden durch das System wegen Speicher- oder CPU-Nutzung, mit den Code-Stellen eines Hängers), eine Absturzzusammenfassung, die auf Fehlertypen und Code-Stellen beschränkt ist (keine Fehlermeldungen), Statistiken deiner letzten 20 Wiedergaben (Wiedergabeart, Startzeit, Puffern, ausgelassene Bilder, Videoauflösung, Bitrate und Codec, Fehlercode, optionaler HTTP-Statuscode bei Wiedergabefehlern, Zahl der in der Datei eingebetteten Kapitel; keine Titel, Kapitelnamen, Sendernamen oder Adressen), bis zu 20 letzte Fehlerkategorien bei Xtream-Kontoabfragen einschließlich optionalem HTTP-Statuscode (keine Adressen, Hostnamen oder Zugangsdaten), für die letzten 10 Aktualisierungen einer Playlist, wie viele Titel sich geändert haben (nur Zahlen, keine Titel oder Adressen), grundlegende Geräteangaben (Modell, Android-Version, Speicher, unterstützte Videodecoder) und ab Android 16 Leistungsaufzeichnungen, die das System erstellt, wenn die App hängt oder wegen übermäßiger Speicher- oder CPU-Nutzung beendet wird. „Löschen“ dort entfernt alles, was die App gespeichert hat; den Beendigungsverlauf selbst führt Android, und nach „Löschen“ zeigt Televy die älteren Einträge nicht mehr an.

Die oben genannten Zugangsdaten werden verschlüsselt gespeichert. Die Stream-Adressen eines Xtream-Anbieters enthalten aber ebenfalls deinen Benutzernamen und dein Passwort, und das kann auch für die Adresse einer M3U-Playlist und die Adressen darin gelten. Diese Adressen liegen ohne zusätzliche Verschlüsselung in der privaten Datenbank der App, geschützt durch die App-Sandbox von Android, und werden entfernt, wenn du die Playlist löschst.

Die Cloud-Sicherung von Android ist für Televy ausgeschaltet. Wenn du ein neues Telefon oder einen neuen Fernseher durch direkte Übertragung vom alten Gerät einrichtest, kann Android die Datenbank und die Einstellungen der App mitkopieren, einschließlich dieser Adressen und deines Wiedergabeverlaufs. Der verschlüsselte Zugangsdatenspeicher wird nicht kopiert.

Keine dieser Daten werden an uns gesendet.

## Daten, die dein Gerät verlassen

Dein Gerät kann Daten nur in folgenden Fällen an Dritte senden:

- **Dein IPTV-Anbieter:** Wenn du eine M3U-URL oder einen Xtream-Account hinzufügst, kontaktiert die App deinen Anbieter, um Playlists, EPG und Metadaten herunterzuladen. Dazu gehören die von dir eingegebenen Zugangsdaten und Serveradresse.
- **Von deinem Anbieter genannte Bilder:** Senderlogos und Poster werden von den Adressen geladen, die die Liste deines Anbieters nennt. Das können Server Dritter sein, die dabei deine öffentliche IP-Adresse erhalten, und die Adresse kann unverschlüsseltes `http://` sein.
- **Von deiner Playlist oder von dir genannte EPG-Quellen:** Eine M3U-Playlist kann in ihrem Kopf Adressen für den Programmführer (XMLTV) nennen (`x-tvg-url` / `url-tvg`), und du kannst unter Einstellungen > EPG eine eigene EPG-Adresse für eine Playlist eintragen. Televy lädt diese Programmdaten von den genannten Servern, die auch jemand anderem als deinem Anbieter gehören können und dabei deine öffentliche IP-Adresse erhalten. Abgerufen wird nur die Adresse, die die Playlist nennt oder die du eingetragen hast; Televy fügt keine Zugangsdaten, Titel oder Profildaten hinzu. Die Adressen werden verschlüsselt auf dem Gerät gespeichert. Von dir gewählte EPG-Zuordnungen und Zeitversätze bleiben auf dem Gerät.
- **The Movie Database (TMDB):** Die App sendet Programm-/Film-/Serientitel oder TMDB-IDs an `api.themoviedb.org` und ruft Bilder von `image.tmdb.org` ab, um Bilder, Besetzung, Beschreibungen und Empfehlungen zu laden. Poster-Links des Anbieters, die nur eine TMDB-Bilddatei spiegeln (ein anderer Server mit dem TMDB-Dateinamen), lädt die App stattdessen direkt über HTTPS von `image.tmdb.org`; nur wenn TMDB die Datei nicht mehr hat, wird der Anbieter-Link verwendet. TMDB/Xperi in den USA erhält bei diesen Verbindungen auch die öffentliche IP-Adresse deines Geräts. Auf Android TV kann die Systemzeile „Weiter ansehen“ ein TMDB-Bild eines Titels zeigen, den du schaust oder gemerkt hast; der Launcher lädt dieses Bild dann selbst von `image.tmdb.org`.
- **Optionale TMDB-Anreicherung im Hintergrund:** „Metadaten von TMDB ergänzen“ ist standardmäßig ausgeschaltet und wird auf Smartphone oder TV gesondert aktiviert. Sie ergänzt fehlende Genre-/Jahresangaben und speichert Metadaten einschließlich der Namen von Besetzung und Regie lokal. Nach Import/Synchronisierung oder beim Einschalten sendet sie unterschiedliche, bereits vom Anbieter gelieferte Film-/Serien-TMDB-IDs; für Einträge ohne ID gegebenenfalls einen bereinigten Titel mit bekanntem Erscheinungsjahr (in der App-Sprache und bei Titeln mit ausdrücklichem Sprachpräfix wie „EN -“ zusätzlich in dieser Sprache). Empfänger ist TMDB/Xperi in den USA, das dabei auch deine öffentliche IP-Adresse erhält. Playlist-URLs, Anbieter-Zugangsdaten, Kategorien und Profildaten werden nicht gesendet. Downloads laufen nur über eine nicht getaktete Verbindung (WLAN oder LAN), solange „Hintergrund-Downloads nur über WLAN oder LAN“ eingeschaltet ist (Standard); ausgeschaltet nutzen sie auch mobile Daten. Auf Geräten mit Akku muss außerdem der Akkustand ausreichend sein. Abschalten beendet die Hintergrundarbeit und verhindert neue Anreicherungsanfragen; bereits versendete Anfragen lassen sich nicht zurückholen. Gespeicherte Inhalte verfallen innerhalb von 150 Tagen. „TMDB-Daten löschen“ schaltet die Anreicherung aus und entfernt Metadaten, Schlagwörter, Fortschritt/Prüfstände sowie alle Zuordnungen einschließlich manueller Auswahl. Abrufe für geöffnete Detailseiten und Bilder bleiben verfügbar. Televy gibt TMDB-Daten niemals an KI-/LLM-Funktionen oder Android-Assistenten weiter.
- **Optionale Sprungmarken (SkipDB):** „Intro und Abspann überspringen“ ist standardmäßig ausgeschaltet. Wenn du es einschaltest, sendet der Start eines Films oder einer Folge mit TMDB-ID die IMDb-ID des Titels (bei Serien zusätzlich Staffel- und Folgennummer) sowie die Länge des laufenden Videos in Sekunden, damit der Dienst die Schnittfassung abgleichen kann, an SkipDB (`api.skipdb.tv`, betrieben vom Projekt SkipDB, skipdb.tv), um von der Community erfasste Zeitpunkte von Intro, Rückblick und Abspann abzurufen. SkipDB erhält dabei die öffentliche IP-Adresse deines Geräts. Der Dienst läuft hinter Cloudflare (ein US-Unternehmen, daher ist eine Übermittlung in ein Drittland möglich), veröffentlicht keine Datenschutzerklärung (geprüft am 2026-12-29), nennt nicht, wie lange er IP-Adressen speichert, und nennt über das Projekt SkipDB hinaus keinen Verantwortlichen. Titel, Playlist-URLs, Anbieter-Zugangsdaten, Kategorien, Profildaten oder Wiedergabeverlauf werden nicht gesendet, und Televy übermittelt nichts an SkipDB. Antworten werden nur für die laufende Sitzung im Arbeitsspeicher gehalten. Die IMDb-ID nimmt Televy von der Titelseite, wenn sie schon auf dem Gerät gespeichert ist, sonst fragt Televy TMDB (`api.themoviedb.org`, nur die TMDB-ID, höchstens einmal pro Titel und Sitzung, nach einer gescheiterten Anfrage frühestens nach zehn Minuten erneut). Damit sicher ist, dass der Anbieter eine Folge wie TMDB nummeriert, kann der Start einer Folge zusätzlich die Staffelliste dieser Serie bei TMDB abrufen (nur die TMDB-ID, höchstens einmal pro Serie und Sitzung, sofern die Titelseite sie nicht schon geladen hat). Passen die Nummern nicht, wird nichts an SkipDB gesendet. Hast du den Schalter schon vor der Umstellung auf SkipDB eingeschaltet, wird nichts gesendet, bis du ihn einmal aus- und wieder einschaltest. Ausschalten beendet diese Anfragen.
- **Trailer (YouTube):** Nur wenn du einen Trailer auswählst, öffnet Televy dessen öffentliche YouTube-Video-ID als Link in der YouTube-App (auf TV: YouTube for Android TV) oder ersatzweise im Browser. Televy ruft keine internen YouTube-Player-Endpunkte ab und spielt keine extrahierten Trailer-Streams ab. Die empfangende App bzw. Website verarbeitet den Abruf einschließlich deiner IP-Adresse nach ihren eigenen Datenschutzregeln. Televy übergibt keine Playlist-URLs, Anbieter-Zugangsdaten, Profildaten oder deinen Wiedergabeverlauf.
- **GitHub:** In der **self-hosted** Version kontaktiert die App das öffentliche Repository `K7Adam/Flayer-Updates`, um signierte Update-Metadaten zu prüfen und gegebenenfalls das APK und sein Startprofil herunterzuladen (eine kleine Datei, mit der Android das Update schon bei der Installation optimiert). Die Play-Version kontaktiert kein GitHub.
- **Google Cast (optional, nur Smartphones und Tablets):** Nur wenn du in den Einstellungen „Chromecast (Beta)“ einschaltest. Die Google Play-Dienste suchen dann Cast-Geräte in deinem Netzwerk. Beim Übertragen werden die Stream-Adresse des gewählten Inhalts (bei Xtream-Anbietern enthält diese Adresse deine Zugangsdaten), sein Titel und sein Bild an das ausgewählte Cast-Gerät gesendet, das den Stream direkt bei deinem Anbieter abruft. Andere Apps im selben Netzwerk können sehen, dass etwas läuft, sowie Titel und Bild, und es lässt sich nicht ausschließen, dass sie auch die Stream-Adresse lesen können. Streams im reinen MPEG-TS-Format (`.ts`), die Cast-Geräte selbst nicht abspielen, ruft stattdessen dein Telefon ab und reicht sie über dein lokales Netzwerk an das Cast-Gerät weiter: Das Cast-Gerät erhält dann nur eine vorübergehende, mit einem Zufallsschlüssel geschützte Adresse auf deinem Telefon, nicht die Adresse deines Anbieters, und nur dein Telefon ist mit dem Anbieter verbunden. Dabei bleiben nur die letzten Abschnitte (weniger als eine Minute Video) im Arbeitsspeicher; nichts wird auf dem Gerät gespeichert. Solange die Übertragung eingeschaltet ist, kann die Cast-Bibliothek von Google technische Nutzungs- und Diagnosedaten nach der Datenschutzerklärung von Google an Google senden. Die Übertragung ist standardmäßig ausgeschaltet.

- **Experimenteller Assistentenzugriff:** Wenn du ihn auf einem unterstützten Gerät einschaltest, können autorisierte Android-Assistenten Katalogsuchen und Wiedergabeaktionen für dein aktives Televy-Profil und deine Playlist anfordern. Televy teilt nur relevante Titel, Inhaltstypen, lokale Kennungen und Aktionsergebnisse. Anbieter-Zugangsdaten, Stream-Adressen, HTTP-Header und dein vollständiger Wiedergabeverlauf werden nicht geteilt. Der Assistent kann deine Anfrage und die erhaltenen Informationen mit seinen eigenen Onlinediensten und nach seiner eigenen Datenschutzerklärung verarbeiten. Abschalten verhindert neue Anfragen und macht ausstehende Televy-Assistentenaktionen ungültig.

Die App teilt deine Anbieter-Zugangsdaten niemals mit TMDB oder GitHub.

- **Eine Sicherungsdatei, die du selbst speicherst (Smartphones und Tablets):** Nur wenn du „Sicherung speichern“ wählst, schreibt Televy eine Datei an den von dir gewählten Ort, der auch eine Cloudspeicher-App sein kann. Du bestimmst, wohin die Datei geht und wer sie erhält. Sie enthält Profilnamen, Merkliste und Wiedergabeverlauf mit Titeln, Kategorien, Positionen und Zeitpunkten, ausgeblendete Kategorien, ausgewählte Einstellungen (einschließlich deiner eigenen Titelmuster), Playlist-Titel sowie Servername und Port deines Xtream-Anbieters. Sie enthält keinen Benutzernamen, kein Passwort und keine Stream-Adresse. Sie ist nicht verschlüsselt: Wer sie lesen kann, sieht, was du gesehen hast und welchen Anbieter du nutzt. „Alle lokalen Daten löschen“ und die Deinstallation von Televy löschen von dir gespeicherte Dateien nicht.
- **Den Fernseher mit dem Telefon einrichten:** Die Webseite, die der Fernseher als QR-Code zeigt, sendet deine Eingaben vom Telefon an den Fernseher: Playlist-Adresse, Zugangsdaten, Einstellungen für Titel und, falls du ihn eingibst, deinen eigenen TMDB-Schlüssel. Sie gehen unverschlüsselt durch dein Heimnetz. Senden kann sie nur, wer den Schlüssel hat, der Teil des Links auf dem Fernseher ist.
- **Dieselbe Sicherungsdatei über die Webseite des Fernsehers:** Ein Fernseher hat keine Dateiauswahl. Deshalb sendet und empfängt die Seite, die der Fernseher als QR-Code zeigt, auch diese Datei. Herunterladen lässt sie sich nur, solange der Dialog „Sicherung“ auf dem Fernseher geöffnet ist. Hochladen lässt sie sich, solange dieser Dialog oder die Seite beim ersten Start angezeigt wird. Beides braucht den Schlüssel, der Teil des Links auf dem Fernseher ist. Die Datei geht unverschlüsselt durch dein Heimnetz. Eine hochgeladene Datei ändert nichts, bevor du sie am Fernseher bestätigst. Die Seite sendet nichts ins Internet.

- **Ein Diagnosebericht, den du selbst teilst:** Nur wenn du unter Einstellungen > Diagnose auf „Bericht teilen“ tippst und eine App auswählst (zum Beispiel E-Mail), geht der Berichtstext an diese App und an alle, denen du ihn schickst. Du bestimmst App und Empfänger. Adressen, IP-Adressen, Hostnamen und Zugangsdaten werden vor dem Anzeigen oder Teilen entfernt. Leistungsaufzeichnungen des Systems sind nie enthalten.

## HTTPS und unverschlüsselte Anbieter

Die App erlaubt `http://`-Anbieter-URLs, weil einige IPTV-Anbieter weiterhin unverschlüsseltes HTTP erfordern. Wenn du eine `http://`-Anbieter-URL eingibst, zeigt die App eine Warnung an, dass die Verbindung unverschlüsselt ist und dein Anbieter-Login sowie deine Streams im selben Netzwerk mitgelesen werden können. Leitet eine `https://`-Wiedergabeliste einen Stream auf unverschlüsseltes `http://` um, blendet der Player in der Steuerleiste ein Hinweis-Abzeichen ein und die Einstellungen merken sich lokal pro betroffener Playlist-ID lediglich ein Warnkennzeichen (niemals eine Stream-Adresse), bis die Wiedergabeliste gelöscht wird.

## Berechtigungen

Die App fordert folgende Berechtigungen an und erklärt diese bei Bedarf zur Laufzeit:

- `INTERNET` und `ACCESS_NETWORK_STATE` - erforderlich, um Playlists, EPG und Bilder abzurufen.
- `ACCESS_LOCAL_NETWORK` (Android 17+) — erforderlich für den TV-Web-Einrichtungsserver, damit ein Telefon im selben Netzwerk eine Playlist zur TV-App hinzufügen oder eine Sicherungsdatei senden und empfangen kann, und auf Smartphones, um MPEG-TS-Streams an ein Cast-Gerät weiterzureichen (Abfrage beim ersten Übertragen eines solchen Streams), und um einen Playlist-Server in deinem eigenen Netzwerk zu erreichen.
- `WAKE_LOCK` - hält Prozessor und WLAN wach, während ein Video läuft, während ein Import oder eine Synchronisierung im Hintergrund läuft und während das Telefon einen Stream an ein Cast-Gerät weiterreicht, auch bei ausgeschaltetem Bildschirm.
- `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_DATA_SYNC` — erforderlich, damit WorkManager Playlists im Hintergrund importieren / aktualisieren und EPG synchronisieren kann.
- `POST_NOTIFICATIONS` — erforderlich, um Fortschrittsanzeigen für Hintergrund-Importe / -Synchronisationen und die von dir gesetzten Sendungserinnerungen anzuzeigen.
- `RECEIVE_BOOT_COMPLETED` - damit geplante Synchronisierungen und deine Sendungserinnerungen nach einem Neustart des Geräts weiterlaufen.
- `FOREGROUND_SERVICE_MEDIA_PLAYBACK` — hält auf Smartphones und Tablets die Wiedergabe im Hintergrund am Laufen (Android 17 schaltet Hintergrund-Audio ohne sie stumm) und zeigt Wiedergabe-Steuerelemente in der Benachrichtigung und auf dem Sperrbildschirm, auch während einer Cast-Übertragung. Dabei werden keine Daten gesendet.
- `READ_EPG_DATA` / `WRITE_EPG_DATA` — erforderlich, um deine laufenden und watchlisteten Inhalte in die Android-TV-Startseite / Watch-Next-Zeile hinzuzufügen.
- `REQUEST_INSTALL_PACKAGES` / `UPDATE_PACKAGES_WITHOUT_USER_ACTION` (nur in der Version von GitHub) - damit installiert Televy seine eigenen Updates, nachdem du einem zugestimmt hast. Televy installiert niemals andere Apps.
- `SYSTEM_ALERT_WINDOW` („Über anderen Apps einblenden“, nur in der Version von GitHub) — nur wenn du sie unter **Einstellungen > App-Update > Nach Updates wieder öffnen** erlaubst: Televy öffnet sich damit nach der Installation eines eigenen Updates von selbst wieder. Televy blendet nie etwas über anderen Apps ein und sendet dabei keine Daten.

## Rechtsgrundlagen

Für Personen im Europäischen Wirtschaftsraum erfolgt die Verarbeitung auf diesen Grundlagen der Datenschutz-Grundverordnung (DSGVO):

- Art. 6 Abs. 1 lit. b: Funktionen, die du selbst startest, etwa eine Playlist hinzufügen, den Programmführer laden, einen Titel abspielen, Bilder und Angaben von TMDB anzeigen, eine Sicherungsdatei speichern oder einen Diagnosebericht teilen.
- Art. 6 Abs. 1 lit. a: freiwillige Funktionen, die ausgeschaltet sind, bis du sie einschaltest, nämlich „Metadaten von TMDB ergänzen“, „Intro und Abspann überspringen“, Chromecast und der Assistentenzugriff. Du kannst deine Einwilligung jederzeit widerrufen, indem du die Funktion ausschaltest. Die Verarbeitung bis dahin bleibt davon unberührt.

## Deine Rechte

Du hast das Recht auf Auskunft, Berichtigung, Löschung, Einschränkung der Verarbeitung, Datenübertragbarkeit und Widerspruch sowie das Recht, eine erteilte Einwilligung zu widerrufen. Du kannst dich außerdem bei einer Datenschutz-Aufsichtsbehörde beschweren, zum Beispiel in dem Land, in dem du wohnst.

Der Entwickler hat aus der App keine Daten über dich, weil die App ihm keine sendet. Er kann diese Rechte deshalb nur für Nachrichten erfüllen, die du ihm schickst. Die Daten auf deinem Gerät liegen in deiner Hand: Du kannst sie in der App ansehen, als Sicherungsdatei speichern und löschen. Für Daten bei deinem Anbieter oder einem anderen oben genannten Empfänger wende dich an diesen Empfänger.

## Automatisierte Entscheidungsfindung

Es gibt keine automatisierte Entscheidungsfindung und kein Profiling im Sinne von Art. 22 DSGVO.

## Datenaufbewahrung und Löschung

Lokale Einstellungen und Nutzerdaten bleiben, bis du sie löschst oder die App deinstallierst. TMDB-Inhalte, automatische Zuordnungen und Prüfstände/Fortschritt der Anreicherung verfallen innerhalb von 150 Tagen; manuelle Zuordnungen speichern deine eigene ID-Auswahl bis zum Zurücksetzen/Löschen und verlängern niemals die Aufbewahrung zwischengespeicherter Inhalte. Die Deinstallation von Televy entfernt App-Daten, den Zugangsdatenspeicher und die lokale Datenbank.

Du kannst zudem jederzeit die In-App-Funktion "Alle lokalen Daten löschen" unter **Einstellungen > Alle lokalen Daten löschen** nutzen. Dies löscht alle Playlists, Sender, EPG, Anbieter-Zugangsdaten, den Watch-Verlauf, Einstellungen und zwischengespeicherte Metadaten vollständig und dauerhaft, ohne dass die App deinstalliert werden muss.

## Datenschutz für Kinder

Televy richtet sich nicht an Kinder unter 13 Jahren. Wir sammeln wissentlich keine personenbezogenen Daten von Kindern.

## Änderungen dieser Datenschutzerklärung

Wir können diese Datenschutzerklärung von Zeit zu Zeit aktualisieren. Die aktuellste Version ist immer unter https://github.com/K7Adam/Flayer-Updates/blob/main/PRIVACY.md verfügbar.

## Kontakt

Bei Datenschutzfragen kontaktiere den App-Betreiber unter der im Abschnitt "Verantwortlicher" angegebenen Adresse.
