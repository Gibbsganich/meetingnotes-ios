# MeetingNote – iPad-App für handschriftliche PDF-Notizen

Neue Notizen entstehen als Kopie einer hinterlegten PDF-Vorlage (z. B. Formular für Telefon- oder
Besprechungsnotizen) und werden mit dem Apple Pencil ausgefüllt. Jede Änderung wird automatisch gespeichert.
Fertige Notizen lassen sich als PDF per E-Mail versenden, in eine Nextcloud hochladen oder teilen.

## Bedienung

**Obere Leiste**

| Schaltfläche | Funktion |
|---|---|
| Notizen | Notizliste links ein- und ausblenden |
| Neu | neue Notiz anlegen: aus einer Vorlage, als leeres A4-Blatt oder aus einem Foto der Mediathek |
| Akte | Akte zuordnen (z. B. „10000/26 BMW“): aus den zuletzt verwendeten wählen oder neu eingeben. Erscheint hinter dem Titel und im Dateinamen |
| Stern | Notiz als Favorit markieren bzw. Markierung entfernen (Stern erscheint auch in der Notizliste) |
| Seite | leere Seite am Ende anfügen |
| Bearbeiten (Stift im Kreis) | Menü mit **Stifte anzeigen** (Stiftauswahl mit Stift, Marker, Radierer, Farben, Rückgängig wieder einblenden), **Text markieren** (siehe unten) und **Text erkennen** (Handschrift auf dem iPad erkennen und anzeigen) |
| E-Mail | PDF als Anhang an die eingestellte Adresse (ohne Apple-Mail-Konto: Auswahl einer anderen Mail-App) |
| Nextcloud | PDF in den eingestellten Nextcloud-Ordner hochladen |
| Teilen | PDF über AirDrop, Dateien-App usw. weitergeben |
| Zahnrad | Einstellungen |

Rechts stehen nur Symbole: Stern, Seite anfügen, Bearbeiten, E-Mail, Nextcloud, Teilen, Einstellungen.
Nach dem Versenden per E-Mail oder dem Hochladen wird die Notiz geschlossen und die Startseite angezeigt.

**Notizliste:** Der Button „Notizen“ blendet links unterhalb der Button-Leiste die Notizliste ein oder aus
(neueste oben). Ein Tipp zeigt die Notiz rechts an – so lassen sich die Notizen schnell durchblättern.
Das Feld oben filtert nach Titel, Akte oder Datum; der Stern daneben zeigt nur Favoriten. Langes Drücken auf einen Eintrag bietet „Löschen“ an.
Die Breite der Notizliste lässt sich durch Ziehen an der Trennlinie zwischen Notizliste und PDF ändern.

**PDF aus einer anderen App übernehmen:** In Mail, Outlook, Dateien, Safari usw. ein PDF über **Teilen** an
„MeetingNote“ senden (ggf. in der App-Zeile nach rechts wischen oder unter „Mehr“ suchen). Das PDF wird als neue Notiz
angelegt, erscheint in der Notizliste und wird sofort geöffnet. Der Dateiname wird zum Titel.

**Bild übernehmen:** Ebenso lassen sich Bilder (JPEG, PNG, HEIC …) an „MeetingNote“ teilen. Die App erstellt daraus
eine A4-Seite – Hochformat bei hochformatigen, Querformat bei querformatigen Bildern –, passt das Bild mit kleinem
Rand ein und öffnet die neue Notiz. Fotos aus der Fotos-App lassen sich außerdem über **Neu → Foto aus der Mediathek**
übernehmen.

**Text markieren:** Bearbeiten → **Text markieren** schaltet den Markiermodus ein (gelbe Hinweisleiste oben).
Mit dem Apple Pencil über Text streichen – der Text wird zeilengenau gelb hinterlegt. Tippen mit dem Pencil auf eine
Markierung entfernt sie. Mit dem Finger wird weiter geblättert. „Fertig“ beendet den Modus. Funktioniert nur bei PDFs
mit echtem Text (nicht bei Scans, Fotos oder Handschrift – dort den Marker aus der Stiftauswahl verwenden).
Die Markierungen sind echte PDF-Hervorhebungen und erscheinen auch im versendeten PDF.

Es ist immer genau eine Notiz geöffnet. Beim Start öffnet die App die zuletzt bearbeitete Notiz.
In der Notizliste zeigen kleine Symbole, ob eine Notiz bereits per E-Mail versendet oder hochgeladen wurde und ob sie ein Favorit ist.

Mit dem Finger wird geblättert und gezoomt, geschrieben wird mit dem Apple Pencil
(umstellbar in den Einstellungen: „Mit dem Finger schreiben“).

## Einstellungen

- **Vorlagen:** „PDF-Vorlage hinzufügen“ übernimmt PDF-Dateien aus der Dateien-App. Der Dateiname
  (z. B. `Telefonnotiz.pdf`) wird zum Titel der Notiz. **Standard-Vorlage:** wird für „Neue Notiz“ auf der Startseite verwendet.
- **E-Mail:** Empfänger, Betreff-Präfix, Nachrichtentext
- **Nextcloud:** wie in der App „Diktat“ – öffentlicher Upload-Link (Freigabe „Dateiablage (nur Hochladen)“)
  oder Benutzerkonto mit WebDAV-Ordner-Adresse und App-Passwort

## Speicherung

Jede Notiz liegt in einem eigenen Ordner der App:

- `Document.pdf` – unveränderte Kopie der Vorlage
- `Page-0.drawing`, `Page-1.drawing` … – Handschrift je Seite (bleibt dadurch jederzeit bearbeitbar und radierbar)
- `Info.json` – Titel, Akte, Erstellungs- und Änderungsdatum, Versandstatus

Für Versand, Upload und Teilen wird daraus ein PDF erzeugt, in dem die Handschrift fest auf den Seiten liegt.
Dateiname: `yyyy-MM-dd-HHmmss <Titel> <Akte>.pdf`, z. B. `2026-12-05-203705 Telefonnotiz 10000-26 BMW.pdf`
(der Schrägstrich ist in Dateinamen nicht erlaubt und wird durch einen Bindestrich ersetzt). Ein erneuter Upload derselben Notiz überschreibt die Datei in der Nextcloud
(sofern die Freigabe das zulässt).

## Versionen

Die Versionsnummer steht in `project.yml` (`MARKETING_VERSION`) und wird bei jeder Änderung hochgezählt:
neue Funktionen erhöhen die mittlere Stelle (1.1.0 → 1.2.0), kleine Korrekturen die letzte (1.2.0 → 1.2.1).
Anzeige in der App: auf der Startseite unten und in den Einstellungen.

| Version | Änderungen |
|---|---|
| 1.3.0 | Gemeinsame, persönliche Aktenliste über iCloud (mit Dictate und künftigen Apps) |
| 1.2.10 | App heißt jetzt „MeetingNote“ (wie in App Store Connect) |
| 1.2.9 | Textmarkierung: kräftiges, deckendes Gelb hinter dem Text; Beginn am Wortanfang; überlappende Markierungen werden zusammengefasst |
| 1.2.8 | Neues App-Icon im Stil von Dictate (gleiches Blau, Dokument und Stift reduziert) |
| 1.2.7 | Gebaut mit Xcode 27 / iOS-27-SDK (GitHub-Runner „xcode-27“) |
| 1.2.6 | Einstellungen: Beispiel-Link unter „Cloud“ nicht mehr doppelt; „In der Cloud gespeichert“ statt „Nextcloud“ |
| 1.2.5 | Einstellungen: Abschnitt „Cloud“ mit kopierbarem Beispiel-Link, Copyright-Zeile |
| 1.2.4 | Bundle-ID `com.gibbsganich.meetingnotes` (Repository heißt jetzt meetingnotes-ios) |
| 1.2.3 | Datenschutz-Manifest für App Store/TestFlight, Datenschutzerklärung (DATENSCHUTZ.md) |
| 1.2.2 | App-Name auf dem Home-Bildschirm: „MeetingNotes“ (statt „Notizen“) |
| 1.2.1 | E-Mail-Betreff wie in der Diktat-App: Akte, Notizart, Datum |
| 1.2.0 | Text gelb markieren (Bearbeiten → Text markieren, nur mit dem Apple Pencil) |
| 1.1.0 | Versionsnummer, größere Schrift in den Menüs „Neu“ und „Bearbeiten“, Standard-Vorlage in den Einstellungen |
| 1.0.0 | erster Stand (Notizen, Vorlagen, Akte, Notizliste, Favoriten, Versand, Nextcloud, Teilen, Bilder, Texterkennung) |

## App bauen

Bei jeder Änderung auf `main` baut GitHub Actions die App automatisch (Workflow „App bauen“).
Ergebnis ist eine unsignierte Datei `MeetingNote.ipa`.

**Herunterladen:** Repository → **Actions** → oberster grüner Lauf „App bauen“ → unten unter
**Artifacts** auf **MeetingNote-ipa** klicken. Es wird eine ZIP-Datei geladen, darin liegt `MeetingNote.ipa`.

## Installation mit Sideloadly (kostenlose Apple-ID)

1. iPad per USB anschließen und „Diesem Computer vertrauen“ bestätigen.
2. Sideloadly starten, `MeetingNote.ipa` in das Fenster ziehen.
3. Apple-ID eintragen und **Start** klicken, dann das Passwort eingeben.
4. Auf dem iPad: **Einstellungen → Allgemein → VPN und Geräteverwaltung** → Apple-ID antippen → **Vertrauen**.
5. Falls verlangt: **Einstellungen → Datenschutz & Sicherheit → Entwicklermodus** einschalten und neu starten.

Mit kostenloser Apple-ID läuft die App 7 Tage; danach erneut mit Sideloadly installieren
(App vorher **nicht** löschen, sonst gehen die Notizen verloren).

## Projektstruktur

- `project.yml` – Projektbeschreibung für XcodeGen (das Xcode-Projekt wird beim Bauen erzeugt)
- `Sources/NoteStore.swift` – Notizen und Vorlagen speichern, PDF-Export
- `Sources/NoteEditorView.swift` – PDF-Anzeige (PDFKit) mit Zeichenfläche (PencilKit) je Seite
- `Sources/ContentView.swift` – Hauptansicht mit oberer Leiste
- `Sources/NoteSidebarView.swift` – Notizliste
- `Sources/CaseFileView.swift`, `Sources/SettingsView.swift` – Akte und Einstellungen
- `Sources/NextcloudUploader.swift` – Upload per WebDAV
- `.github/workflows/build.yml` – automatischer Build

## Verteilung über TestFlight

Der Workflow **„TestFlight hochladen“** wird nur von Hand gestartet (Actions → TestFlight hochladen → Run workflow).
Er baut die App, signiert sie über den App-Store-Connect-API-Schlüssel und lädt sie zu App Store Connect hoch.
Die Build-Nummer ist die Laufnummer des Workflows.

Benötigte Secrets (Settings → Secrets and variables → Actions):
`APPLE_TEAM_ID`, `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8` (Inhalt der .p8-Datei).

Datenschutzerklärung: [DATENSCHUTZ.md](DATENSCHUTZ.md) – als Adresse in App Store Connect eintragen:
https://github.com/Gibbsganich/meetingnotes-ios/blob/main/DATENSCHUTZ.md

TestFlight-Builds laufen nach 90 Tagen ab: spätestens alle zwei bis drei Monate den Workflow erneut starten.

## Gemeinsame Aktenliste (iCloud)

Die zuletzt verwendeten Akten werden über iCloud mit den anderen eigenen Apps (MeetingNote, Dictate) und allen Geräten
mit derselben Apple-ID abgeglichen. Technik: iCloud-Schlüssel-Wert-Speicher mit der gemeinsamen Kennung
`<Team-ID>.com.gibbsganich.dictate` (Datei `App.entitlements`, Code in `Sources/CaseFileCloud.swift` – in allen Apps identisch).
Funktioniert nur in Builds über TestFlight/App Store; in per Sideloadly installierten Builds bleibt die Liste lokal.
Voraussetzung: Bei jeder App-ID ist unter developer.apple.com → Identifiers die Funktion **iCloud** aktiviert.
