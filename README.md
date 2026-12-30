# Zeiterfassung für Odoo – Windows

Eigene Stunden und Anwesenheit in Odoo direkt aus dem Infobereich der Windows-Taskleiste
erfassen: Projekt und Aufgabe wählen, Dauer eintragen oder die Zeit mit Starten und Stoppen
messen. Ein- und Ausstempeln mit einem Klick; ein Klick auf die Uhr neben der Systemuhr öffnet
das Fenster, ein Rechtsklick das Menü.

Die Windows-Fassung der [Mac-App](https://github.com/BM1-de/timesheets-for-odoo): dieselben
Abläufe, dieselben Texte und dieselben Tests, umgesetzt mit WinUI 3.

> **Alpha:** Die App ist neu und wird bei der Baumgärtner Marketing GmbH erprobt. Sie wird ohne
> Gewährleistung bereitgestellt (AGPL-3.0, Abschnitte 15 und 16).

<p>
  <img src="docs/screenshots/fenster-hell.png" width="372" alt="Fenster über dem Infobereich: Anwesenheit, Einträge des Tages und neuer Eintrag">
  <img src="docs/screenshots/fenster-dunkel.png" width="372" alt="Dasselbe Fenster im dunklen Erscheinungsbild">
</p>

## Was die App kann

- **Zeiteinträge:** Projekt (mit Suche, zuletzt verwendete oben), Aufgabe, Beschreibung und
  Dauer. Die Dauer versteht `1:30`, `1,5`, `90 min` oder `1h30`, auch mit englischen und
  französischen Einheiten (`2 hours`, `1 heure 30`), und wird auf 15, 30 oder 60 Minuten gerundet
  (ab Werk 15) oder gar nicht. Die Einträge des Tages stehen mit Summe darüber; frühere Tage lassen
  sich durchblättern und nachtragen.
- **Projekt-Timer:** Ohne Dauer startet „Starten“ im Formular die Zeit für Projekt, Aufgabe und
  Beschreibung, auch ganz ohne Angaben; was fehlt, wählst du, während sie läuft, oder beim
  Stoppen im Formular, das dann mit der gemessenen Dauer bucht. ▶ an einem Eintrag startet
  dieselbe Arbeit erneut. Es läuft immer nur eine Zeit, ein neuer Start bucht die laufende.
  Stoppen bucht sofort auf den Tag, an dem die Zeit begann, gerundet wie eingestellt; lief sie
  keine Minute, kommt sie ins Formular, verloren geht nichts. Die Zeit läuft weiter, wenn die
  App beendet wird.
- **Bearbeiten:** Ein Klick auf einen Eintrag öffnet ihn unten im Formular, auch um ihn auf einen
  anderen Tag zu legen; löschen geht nach einer Rückfrage. Abgerechnete Einträge sperrt Odoo bis
  auf die Beschreibung, die App zeigt das.
- **Anwesenheit:** ein- und ausstempeln, die Zeiten und Pausen des Tages und wie viel davon noch
  nicht auf Projekte gebucht ist. Mit dem Recht dazu lassen sich Zeiten korrigieren, Pausen
  verschieben, vergessene Zeiten nachtragen und Zeiträume löschen. Hat Odoo automatisch
  ausgestempelt, markiert die App die Zeit zum Korrigieren.
- **Mehrere Firmen:** Die Projektauswahl ordnet die Projekte nach Firma, die Einträge eines Tages
  stehen je Firma mit Zwischensumme. Odoo bucht jeden Eintrag in der Firma seines Projekts; wer in
  mehreren Firmen einen Mitarbeiter hat, wählt in den Einstellungen, für welche Firma er stempelt.
- **Modul „Arbeitszeitgesetz“ (optional):** Ist es in Odoo installiert, erkennt die App die
  Pausen, die Odoo selbst einfügt, und rechnet beim Verschieben einer Pause vor, ob sie reicht.
- **Infobereich:** Ein grüner Punkt an der Uhr zeigt, dass eine Projektzeit läuft (abschaltbar).
  Der Tooltip nennt die laufende Zeit, die Projektzeit und die Anwesenheit von heute. Im Menü
  des Rechtsklicks stoppt *Stoppen und buchen* die laufende Zeit, ohne das Fenster zu öffnen.
- **Funktionen einzeln:** Zeiterfassung und Anwesenheit lassen sich getrennt einschalten. Beim
  Verbinden prüft die App, welche Odoo-Apps installiert sind und welche Rechte der Benutzer hat;
  was fehlt, bleibt mit Begründung ausgeschaltet.
- **Windows-typisch:** hell und dunkel, Akzentfarbe des Systems, Fenster mit Acryl und Mica wie
  die Flyouts von Windows 11. Tastatur: `Eingabe` trägt ein, `Esc` bricht ab oder schließt das
  Fenster, `Alt+←` und `Alt+→` blättern, `Alt+Pos1` springt zu heute, `F5` oder `Strg+R` lädt
  neu, `Strg+,` öffnet die Einstellungen. Beschriftungen für die Sprachausgabe.
- **Updates:** kommen über den Microsoft Store.
- **Sprachen:** Deutsch, Englisch und Französisch, nach der Sprache von Windows. Datum und Uhrzeit
  folgen der eingestellten Region, auch mit 12-Stunden-Uhr.

<p>
  <img src="docs/screenshots/timer-laeuft.png" width="372" alt="Oben im Fenster läuft eine Projektzeit seit 14:52 mit Beschreibung, Projekt und Aufgabe, daneben Verwerfen und Stoppen">
  <img src="docs/screenshots/bearbeiten.png" width="372" alt="Ein Eintrag ist zum Bearbeiten geöffnet: Projekt, Aufgabe, Beschreibung, Dauer und Datum, darunter Löschen, Sichern und Abbrechen">
</p>
<p>
  <img src="docs/screenshots/anwesenheit.png" width="372" alt="Gestern: Anwesenheit von 8:10 bis 17:10 mit den Zeiten des Tages, Pause und der noch nicht gebuchten Zeit">
</p>

## Voraussetzungen

- Windows 10 Version 2004 oder neuer oder Windows 11, x64 oder ARM64
- Odoo 17, 18, 19 oder 20, Community oder Enterprise, selbst betrieben, auf Odoo.sh oder Odoo Online
- die Odoo-Apps *Zeiterfassung* und/oder *Anwesenheiten*; der Odoo-Benutzer muss mit einem
  Mitarbeiter verknüpft sein
- ein API-Schlüssel des eigenen Odoo-Benutzers

## Einrichtung

1. App starten. Windows 11 legt neue Symbole zunächst in den Überlauf (der Pfeil `^` neben der
   Systemuhr). Damit die Uhr immer zu sehen ist: *Einstellungen › Personalisierung › Taskleiste ›
   Andere Symbole der Taskleiste* und dort *Zeiterfassung für Odoo* einschalten.
2. Auf die Uhr klicken, Serveradresse und API-Schlüssel eintragen. Den Schlüssel erstellt man in
   Odoo über das Profilbild oben rechts › *Meine Präferenzen* › *Sicherheit* › *API-Schlüssel
   hinzufügen* (Odoo 17 und 18: *Mein Profil* › *Kontosicherheit* › *Neuer API-Schlüssel*). Er wird
   in der Anmeldeinformationsverwaltung von Windows gespeichert.
3. Bei Odoo 17 und 18 fragt die App zusätzlich nach dem Benutzernamen, bei mehreren Datenbanken
   auf einem Server nach deren Namen.

Läuft der API-Schlüssel ab, meldet die App das und bittet um einen neuen.

**Ohne Odoo ausprobieren:** als Server `demo` und als API-Schlüssel `demo` eintragen. Die App
zeigt dann erfundene Projekte und Einträge in ihrer Sprache. Was man bucht oder stempelt, bleibt
bis zum Beenden der App erhalten und verlässt den Rechner nicht.

<p>
  <img src="docs/screenshots/anmeldung.png" width="372" alt="Anmeldung: Server und API-Schlüssel">
  <img src="docs/screenshots/einstellungen.png" width="460" alt="Einstellungen: Funktionen mit Status, Infobereich und Konto">
</p>

## Rechte in Odoo

- **Zeiteinträge:** Das Grundrecht der Zeiterfassung („nur eigene Zeiterfassungen“) genügt, auch
  zum Ändern und Löschen der eigenen Einträge. Abgerechnete Einträge sperrt Odoo bis auf die
  Beschreibung, freigegebene (Odoo Enterprise) ganz.
- **Stempeln und Korrigieren:** Über die Schnittstelle erlaubt Odoo das Anlegen und Ändern von
  Anwesenheiten nur mit dem Recht *Sachbearbeiter: Alle Anwesenheiten verwalten* oder als
  Administrator, außerdem wenn man beim eigenen Mitarbeiter als *Anwesenheitsgenehmiger*
  eingetragen ist. Ab Odoo 20 genügt das Recht *Eigenständige Bearbeitung der Anwesenheit*; löschen
  darf man damit nicht, und genehmigte Anwesenheiten sind gesperrt. Ohne das nötige Recht zeigt die
  App die Anwesenheit nur an und weist darauf hin; gestempelt wird dann weiter in Odoo, Korrekturen
  trägt die zuständige Person ein.
- Wer nur die Anwesenheiten anderer genehmigt, hat in Odoo das Recht *Sachbearbeiter:
  Anwesenheiten verwalten*, darf aber nicht für sich selbst stempeln. Das zeigt Odoo erst beim
  Versuch; die App blendet das Stempeln dann aus. Nach einer Änderung der Rechte in den
  Einstellungen auf *Erneut prüfen* klicken.

## Wie die App mit Odoo spricht

- **Odoo 19 und 20:** die Schnittstelle JSON-2 (`/json/2/<Modell>/<Methode>`) mit dem API-Schlüssel.
- **Odoo 17 und 18** sowie Odoo Online ohne JSON-2: die ältere Schnittstelle JSON-RPC
  (`/jsonrpc`) mit Benutzername und API-Schlüssel. Odoo hat sie mit Version 19 abgekündigt und
  will sie mit Odoo 22 entfernen.
- Alle Aufrufe laufen mit den Rechten des angemeldeten Benutzers. Gelesen werden der eigene
  Benutzer mit seinen Firmen und Mitarbeitern, Projekte, Aufgaben, die eigenen Zeiteinträge und
  Anwesenheiten; geschrieben werden nur die eigenen Zeiteinträge und Anwesenheiten.
- Der API-Schlüssel liegt in der Anmeldeinformationsverwaltung von Windows, die übrigen
  Einstellungen in den Daten der App. Die App verbindet sich nur mit dem eigenen Odoo und sammelt
  keine Nutzungsdaten.
- Unverschlüsselte Adressen (`http://`) sind nur für `localhost` erlaubt.
- Leitet der Server auf eine andere Adresse um, folgt die App nicht, damit der API-Schlüssel nur
  an die eingetragene Adresse geht. Sie nennt stattdessen die Zieladresse.
- Ohne Verbindung versucht die App es selbst erneut, erst nach Sekunden, dann in wachsenden
  Abständen bis fünf Minuten. Bleibt beim Speichern die Antwort aus, prüft sie vor dem nächsten
  Versuch, ob der Eintrag schon in Odoo angekommen ist, und legt ihn nicht doppelt an.

## Installation

Die App kommt aus dem Microsoft Store:
[Zeiterfassung für Odoo](https://apps.microsoft.com/detail/9PLPXXJ8QH0Q) (der Eintrag erscheint,
sobald Microsoft die erste Version freigegeben hat). In der Eingabeaufforderung geht es auch mit

```powershell
winget install --id 9PLPXXJ8QH0Q --source msstore
```

Sie steht danach im Startmenü, Updates kommen über den Store. *Mit Windows starten* schaltet man in
den Einstellungen der App ein. Texte und Angaben für den Eintrag stehen in
[docs/store.md](docs/store.md).

**Ohne Store.** Solange der Eintrag im Store fehlt, hängen am
[letzten Release](https://github.com/BM1-de/timesheets-for-odoo-windows/releases/latest) das Paket
und das Zertifikat, mit dem wir es signiert haben. Windows installiert ein Paket nur, wenn der
Rechner dem Zertifikat vertraut: erst `Zeiterfassung.cer` laden und in einer PowerShell als
Administrator einrichten, dann `Zeiterfassung.appinstaller` öffnen.

```powershell
Import-Certificate -FilePath .\Zeiterfassung.cer -CertStoreLocation Cert:\LocalMachine\TrustedPeople
```

Auf verwalteten Firmenrechnern ist dieser Schritt oft gesperrt; dort führt nur der Store zum Ziel.

## Selbst bauen

Unter Windows mit dem .NET 10 SDK und MSBuild aus Visual Studio 2026 oder den Build Tools. Das MSIX-Paket für
x64:

```powershell
msbuild src/Zeiterfassung.App/Zeiterfassung.App.csproj /restore /p:Configuration=Release /p:Platform=x64 /p:RuntimeIdentifier=win-x64 /p:GenerateAppxPackageOnBuild=true /p:UapAppxPackageBuildMode=SideloadOnly /p:AppxBundle=Never
```

Windows installiert das Paket nur signiert. Zum Ausprobieren genügt ein selbst ausgestelltes Zertifikat auf den
Herausgeber aus `Package.appxmanifest`, dem der Rechner vertraut; so macht es die Prüfung auf GitHub in
[`.github/workflows/build.yml`](.github/workflows/build.yml). In Visual Studio installiert *Bereitstellen* die App
direkt. Veröffentlicht wird über GitHub Actions, siehe [RELEASE.md](RELEASE.md).

Dieselbe App läuft auch **ohne Paket**, als Ordner zum Entpacken, ohne MSIX und ohne Signatur:

```powershell
dotnet publish src/Zeiterfassung.App/Zeiterfassung.App.csproj -c Release -r win-x64 -p:Platform=x64 -p:WindowsPackageType=None -o build\unverpackt
```

Entscheidend ist `WindowsPackageType=None`: Dann startet das Windows App SDK ohne Paketidentität, und der Bau legt
die Ressourcen als `resources.pri` neben die Programmdatei — nur unter diesem Namen findet WinUI die Vorlagen seiner
Bedienelemente, wenn kein Paket da ist. Was in dieser Fassung anders läuft, steht unten unter *Ohne Paket*.

## Entwicklung

- `src/Zeiterfassung.Core`: Odoo-Anbindung, App-Logik und Texte, ohne Oberfläche (`net10.0`, baut
  und testet auch auf macOS und Linux). `src/Zeiterfassung.App`: Oberfläche mit WinUI 3 und dem
  Windows App SDK, Symbol im Infobereich, Anmeldeinformationen, Autostart und Updates.
- Tests: `dotnet test --project tests/Zeiterfassung.Core.Tests`. Es sind die Tests der Mac-App,
  übertragen auf C#; sie laufen gegen ein simuliertes Odoo im Arbeitsspeicher.
- Ohne Windows: `scripts/check-app.sh` kompiliert den C#-Teil der App auch auf macOS und Linux;
  Platzhalter ersetzen den Code, den der XAML-Compiler erzeugt. XAML selbst prüft erst der Bau unter Windows.
- Übersetzungen: `Localization/Localizable.xcstrings` ist der Katalog der Mac-App, unverändert
  übernommen; Ausgangssprache Deutsch, dazu Englisch und Französisch. `Windows.xcstrings` enthält
  die Texte, die es nur unter Windows gibt, und ersetzt einzelne Sprachen eines Mac-Textes, wo
  Windows andere Begriffe nutzt („Paramètres“ statt „Réglages“). Texte im Code stehen auf Deutsch
  in `Loc.T("…")`, in XAML als `{z:Str Key='…'}`. Der Test „Sprachen“ prüft, ob jeder Text in
  jeder Sprache vorliegt.
- Bildschirmfotos: `Zeiterfassung.exe --screenshots <Ordner> [--language de|en|fr] [--theme dark]` zeichnet
  die wichtigsten Zustände mit erfundenen Daten und fester Uhrzeit in PNG-Dateien und beendet sich; dazu ein
  Protokoll mit den Tooltips. Die installierte App ist über diesen Namen erreichbar (Ausführungsalias). GitHub
  Actions installiert bei jedem Bau das Paket, zeichnet die Bilder auf Deutsch hell und dunkel sowie auf Englisch
  und legt sie als Artefakt `bilder` ab.
- Symbole: `python3 scripts/make-assets.py` erzeugt Kacheln, App-Symbol und die Symbole für den
  Infobereich aus den SVG-Dateien in `design/symbole` (braucht `rsvg-convert`).

## Ohne Paket

Beide Fassungen kommen aus demselben Code; `PackageInfo.IsPackaged` entscheidet zur Laufzeit. Was ohne Paket anders
läuft:

| | Im Paket (MSIX) | Ohne Paket (ZIP) |
|---|---|---|
| Einstellungen | lokale App-Einstellungen von Windows | `%LOCALAPPDATA%\Zeiterfassung\settings.json` |
| API-Schlüssel | Anmeldeinformationsverwaltung | dieselbe |
| Mit Windows starten | Startaufgabe des Pakets, nach dem ersten Start an | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, Wert `ZeiterfassungFuerOdoo`; aus, bis man ihn einschaltet |
| Start beim Anmelden erkennen | Aktivierungsart `StartupTask` | Argument `--autostart` am Eintrag im Run-Schlüssel |
| Updates | sucht selbst über die `.appinstaller`-Datei | aus; neue Versionen holt man von der Release-Seite |
| Aufruf als `Zeiterfassung` | Ausführungsalias | entfällt; die Programmdatei liegt im entpackten Ordner |
| Eingebaute Texte von WinUI | folgen der Sprache der App | folgen der Anzeigesprache von Windows |

Die eigenen Texte der App stehen in jeder Fassung in der gewählten Sprache; nur die wenigen, die WinUI selbst
mitbringt — etwa *Ein* und *Aus* am Schalter — richten sich ohne Paket nach Windows. Das fällt nur auf, wenn
beide Sprachen auseinandergehen, denn `PrimaryLanguageOverride` gibt es nur mit Paketidentität.

Den Autostart schaltet die unverpackte Fassung **nicht** von selbst ein: Ein entpackter Ordner, den jemand nur
ausprobiert, soll nichts am System ändern, von dem er nichts weiß. Die Fassung aus dem Paket darf das, dort hat man
die App bewusst installiert.

Dass der Eintrag auf die Programmdatei zeigt, heißt: Verschiebt man den entpackten Ordner, zeigt er ins Leere. Beim
nächsten Start setzt die App ihn auf den neuen Pfad. Ausschalten kann man ihn in der App oder in den
Windows-Einstellungen unter *Apps › Autostart*; schaltet Windows ihn dort ab, bleibt er abgeschaltet, bis man ihn
dort wieder einschaltet.

Updates bleiben aus, weil es ohne Paketidentität keinen Weg über den App Installer gibt. Ein eigener Updater müsste
die laufende Programmdatei austauschen und die App neu starten — eigene Software für einen Fall, den der erneute
Download aus dem Release erledigt. Die Einstellungen nennen dafür unter *Über* die Seite des Projekts.

## Grenzen

- Der Projekt-Timer läuft in der App, nicht in Odoo: Er erscheint nicht im Timer von Odoo
  Enterprise und nicht auf anderen Geräten.
- Sprachen: Deutsch, Englisch, Französisch. Steht keine davon in der Sprachliste von Windows,
  erscheint die App auf Englisch.
- Ein Odoo-Konto je Windows-Benutzer.

## Marke

Odoo ist eine Marke der Odoo S.A. Dieses Projekt ist unabhängig und steht in keiner Verbindung
zu Odoo S.A. Das App-Symbol ist eigenes Werk und verwendet kein Logo von Odoo.

## Lizenz

Copyright © 2026 Baumgärtner Marketing GmbH. Lizenziert unter der
[GNU Affero General Public License, Version 3 oder neuer](LICENSE).

Die App enthält das [Windows App SDK](https://github.com/microsoft/WindowsAppSDK) von Microsoft, das unter den
Lizenzbedingungen von Microsoft steht und mit dem Paket ausgeliefert wird. Damit das neben der AGPL zulässig ist,
gilt diese zusätzliche Erlaubnis nach Abschnitt 7 der AGPL:

> Additional permission under GNU AGPL version 3 section 7: If you modify this Program, or any covered work, by
> linking or combining it with the Microsoft Windows App SDK (or a modified version of that library), containing
> parts covered by the terms of the Microsoft Software License Terms for the Windows App SDK, the licensors of this
> Program grant you additional permission to convey the resulting work.

*English: A Windows system tray app to log your own timesheets and attendance in Odoo 17–20:
pick project and task, enter the duration or time it with start and stop, check in and out with
one click. Uses JSON-2 (Odoo 19 and 20) or JSON-RPC (Odoo 17/18) with a personal API key stored in the
Windows Credential Manager. The Windows version of the macOS menu bar app, built with WinUI 3.
User interface in German, English and French. Alpha, AGPL-3.0, no warranty. Not affiliated with
Odoo S.A.*

<!-- bm1-verweise:start (scripts/readme-bm1.py, nicht von Hand ändern) -->

## Weitere Odoo-Projekte von BM1

| Projekt | Zweck |
| ------- | ----- |
| [Cc und Bcc](https://github.com/BM1-de/odoo-mail-cc-bcc) | Cc und Bcc beim Mailversand, eine einzige E-Mail an alle Empfänger |
| [Briefanrede](https://github.com/BM1-de/odoo-partner-salutation) | Anrede am Kontakt und die passende Grußzeile in Rechnungsmails |
| [Namenszusatz](https://github.com/BM1-de/odoo-partner-name-addition) | Zweite Namenszeile am Kontakt, gedruckt in jeder Anschrift |
| [Stundennachweis auf der Rechnung](https://github.com/BM1-de/odoo-timesheet-invoice) | Abgerechnete Zeiteinträge auf der Rechnung, je Aufgabe summiert |
| [Arbeitszeitgesetz](https://github.com/BM1-de/odoo-l10n-germany-arbzg) | Gesetzliche Pausen und Höchstarbeitszeit bei Anwesenheiten, Arbeitszeitkonto ab Odoo 20 |
| [Deutsche EÜR](https://github.com/BM1-de/odoo-l10n-germany-euer) | Einnahmenüberschussrechnung mit Anlage EÜR, AVEÜR und Anlagenverzeichnis |
| [Papierkram-Import](https://github.com/BM1-de/odoo-papierkram-import) | Kontakte, Rechnungen, Belege, Zahlungen und Zeiten aus Papierkram übernehmen |
| [Zeiterfassung für Odoo (macOS)](https://github.com/BM1-de/timesheets-for-odoo) | Menüleisten-App für Zeiten und Anwesenheit |

## Über BM1

<a href="https://bm1.de"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/bm1/logo-bm1-negativ.svg"><img src="docs/bm1/logo-bm1.svg" alt="BM1" width="180"></picture></a>

Entwickelt und gepflegt von [BM1](https://bm1.de), der Baumgärtner Marketing GmbH aus
Bayreuth: Agentur für [Websites](https://bm1.de/websites/),
[Webentwicklung](https://bm1.de/webentwicklung/), [SEO](https://bm1.de/seo/) und
[individuelle digitale Lösungen](https://bm1.de/digitale-spezial-themen/). Wir arbeiten selbst
jeden Tag mit Odoo und bauen, was uns dort fehlt. Wenn Sie Unterstützung bei Odoo, einer
Website oder einer Anbindung brauchen, die es nicht von der Stange gibt:
[sprechen Sie uns an](https://bm1.de/kontakt/).

<!-- bm1-verweise:end -->
