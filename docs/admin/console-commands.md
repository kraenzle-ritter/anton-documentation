# Console Commands

Antons Kommandos sind [Laravel-Kommandos](https://laravel.com/docs/artisan) und
werden über `artisan` aufgerufen.

Diese Seite beschreibt die im Betrieb wichtigsten Befehle mit Kontext. Eine
**vollständige, automatisch erzeugte Liste** aller Befehle steht am Ende unter
[Vollständige Referenz](#vollstandige-referenz).

Die Befehle von Lotte, dem Dienst für das Digitale Archiv neben Anton, stehen in einer eigenen [Befehlsreferenz](../lotte/commands.md).

## Grundsätzliches

Die meisten Befehle erwarten die Angabe einer Umgebung, also eines
Kunden-Slugs:

```bash
php artisan anton:command --env=besenval
```

Anton-Befehle geben auf `stdout` nur etwas aus, wenn die Ausführlichkeit erhöht
wird: `-v` zeigt `info`-Meldungen, `-vv` zusätzlich `debug`-Meldungen. Ohne
Flag laufen sie still. Fehler und Warnungen gehen immer auf `stderr`
([ottosmops/consoleoutput](https://github.com/ottosmops/consoleoutput)).

Für einen Cronjob heisst das: keine Ausgabe und Rückgabewert 0 ist der
Normalfall, nicht ein ausgebliebener Lauf. Wer einen Beleg im Protokoll
braucht, ruft mit `-v` auf.

!!! warning "Vor schreibenden Befehlen sichern"
    Befehle, die in die Datenbank schreiben — Reparaturen, Merges, Reset —
    sollten nie ungesichert auf einem produktiven Archiv laufen. Erst
    [`anton:backup`](#sicherung-und-wiederherstellung), dann handeln.

## Installation und Aktualisierung

| Befehl | Zweck |
|---|---|
| `anton:install --env=<slug>` | Eine neue Installation aus einer `.env`-Datei aufsetzen |
| `anton:customdir` | Das Kundenverzeichnis samt Unterordnern anlegen (siehe [Installation](installation.md)) |
| `anton:update --env=<slug>` | Auf die letzte stabile Version aktualisieren — führt Migrationen und Seeder aus, ohne Beschriftungen zu überschreiben |
| `anton:setting` / `anton:home` | Eine Einstellung bzw. einen Startseiten-Eintrag lesen oder setzen |
| **`matomo --env=<slug>`**{#matomo} | Den Mandanten bei Matomo anmelden: Website, Benutzer mit Leserecht darauf und Token, und die beiden Einstellungen `analytics_id` und `analytics_auth_token` eintragen (siehe [Installation](installation.md#matomo-einbinden)) |

## Sicherung und Wiederherstellung {#sicherung-und-wiederherstellung}

**`anton:backup`** erstellt einen Datenbank-Dump. Ohne `--target-dir` landet er
im Kundenverzeichnis (`db_backup`). Für rotierende Sicherungen bereiten
`--hourly`, `--weekly`, `--monthly`, `--yearly` die Dateinamen vor (z.B.
`00_backup_besenval-daily-19.sql.gz`); `--file` gibt einen eigenen Namen vor.

```bash
php artisan anton:backup --env=besenval
```

!!! note "Nur die Datenbank"
    `anton:backup` sichert **keine** Mediendateien. Ein vollständiges
    Backup-Konzept behandelt [Sicherung und Wiederherstellung](restore.md);
    was welche Sicherung enthält, zeigt die [Export-Matrix](export-matrix.md).

**`anton:restore`** spielt standardmässig die letzte Sicherung zurück.
**`anton:reset`** setzt eine Installation (Datenbank und Assets) auf einen
definierten Stand zurück — die Grundlage des täglich zurückgesetzten
Testarchivs.

## Medien und Integrität

**`media:check`**{#mediacheck} prüft die Konsistenz zwischen Anton-Datenbank, lokalem
Dateisystem, Inge und DIMAG. Sechs Prüfebenen, einzeln oder kombiniert:

```bash
php artisan media:check --levels=1,5,6 --env=besenval -vv
```

```
    --levels=               Prüfebenen (1-6), kommasepariert
    --sip=                  Nur Medien eines bestimmten SIP (AntonObject-ID)
    --fix-cloud-status      Repariert cloud_status in der DB (Ebene 5)
    --delete-local-masters  Löscht lokale Master nach Cloud-Verifikation (Ebene 5)
    --delete-from-system    Löscht Dateisystem-Einträge ohne DB-Pendant (Ebene 3)
    --delete-from-inge      Löscht Waisen aus Inge/DIMAG (Ebene 6)
```

Ebene 4 verifiziert die **Prüfsumme** jeder Datei gegen die Datenbank (SHA-512, wo
vorhanden, sonst MD5) — die eigentliche Fixity-Prüfung, mit derselben Logik wie
`media:snapshot --verify`. Auf DIMAG-Installationen wird sie übersprungen
(die Master liegen dort). Details siehe [Inge und DIMAG](inge.md) und
[Digitales Archiv](preservation.md#integritat-prufen).

**`media:snapshot`**{#mediasnapshot} vereint zwei Aufgaben in einem Durchgang:

- **Listen der Referenzwerte** aller Medien aus der Datenbank, ohne eine Datei zu
  lesen: `<datum>.sha512` und `<datum>.md5`, prüfbar mit `sha512sum -c` bzw.
  `md5sum -c`. Mit `--git` landen sie in einem lokalen Git-Repository; dessen
  Historie zeigt, wann sich ein Referenzwert geändert hat. Der Wechsel von MD5
  auf SHA-512 heisst dort `UPGRADED`, nicht `CHANGED`.
- **Prüfung der Dateien** gegen ihre Referenz, wie `media:check --levels=4`:
  alle mit `--verify`, oder mit `--oldest=N` die N am längsten nicht geprüften —
  so wandert ein nächtlicher Lauf mit der Zeit durch den ganzen Bestand. Jede
  Prüfung ist ein Ereignis, auf dem [`media:repair`](#mediarepair) aufbaut;
  Befunde stehen in `logs/findings_<datum>.txt`, der Befehl endet dann mit 1.

```bash
php artisan media:snapshot --env=besenval --oldest=2000 --git
```

Jeder Lauf hinterlässt eine Zeile in `logs/runs.log`, auch wenn sich nichts
geändert hat. Ein Medium ohne Referenzprüfsumme wird gemeldet, nicht mit einer
Prüfsumme aus der heutigen Datei versehen. Anton führt den Befehl nicht von
selbst aus; er wird pro Installation als Cronjob eingerichtet.

**`media:checksum`**{#mediachecksum} rechnet SHA-512 für Medien nach, die noch
keine haben (vor Version 0.98 hochgeladen). Jede Datei wird einmal gelesen und
zuerst gegen ihre gespeicherte MD5 geprüft: Weicht sie ab, ist das ein
Integritätsbefund, und aus der Datei wird keine SHA-512 gespeichert. Nur lokal
liegende Master; ein abgebrochener Lauf macht beim nächsten Aufruf weiter.
`--dry-run` vergleicht nur, `--limit` und `--ids` grenzen ein.

**`media:repair`**{#mediarepair} holt Medien, deren Integritätsprüfung
fehlschlug, aus der lokalen Sicherung zurück: der erste Stand, dessen Prüfsumme
dem Referenzwert entspricht, ersetzt die Datei; die beschädigte Fassung kommt in
die Quarantäne.

```bash
php artisan media:repair --env=besenval --dry-run
```

```
    --from=     Sicherungswurzel (Vorgabe: MEDIA_REPAIR_BACKUP_ROOT)
    --dry-run   Nur berichten
    --max=      Bei mehr Befunden nichts reparieren (Vorgabe 10)
    --ids=      Nur diese Medien
```

Exit 0: nichts zu tun oder alles repariert; 1: nicht reparierbar oder Schwelle
überschritten (dann wurde nichts repariert); 2: Sicherung fehlt, ist leer oder
beschreibbar. Einrichtung siehe
[Installation](installation.md#selbstreparatur-aus-der-lokalen-sicherung), Ablauf
siehe [Digitales Archiv](preservation.md#wenn-die-prufung-anschlagt).

**`media:identify`**{#mediaidentify} bestimmt das Dateiformat (Siegfried/Fido → PRONOM-ID) und
leitet daraus die NARA-Risikobewertung ab. Bei neuen Uploads läuft das
automatisch; der Befehl dient dem Nachtragen bei Altbeständen. Ohne `--force`
nur Medien ohne Erkennungsdaten; mit `--force` erkennt er auch bereits erkannte
Medien neu und hält die bisherige PRONOM-ID im Ereignis fest. `--oldest=N`
nimmt die N Medien, deren letzte Erkennung am längsten zurückliegt, solche ohne
Erkennungsereignis zuerst: Ein Nachtlauf mit fester Portion geht so den ganzen
Bestand durch, macht nach einem Abbruch dort weiter und erkennt später mit
neueren Signaturen erneut. Auswertung siehe
[Preservation Planning](preservation-planning.md).
Liegt der Master nur noch in DIMAG oder S3, überspringt der Befehl das Medium und
sagt am Anfang, wie viele es sind; mit `--from-cloud` holt er solche Master
vorübergehend, prüft die Prüfsumme und löscht die Kopie danach wieder. Das
belastet INGE — in einem ruhigen Moment laufen lassen.

**`media:validate-formats`**{#mediavalidate-formats} prüft die Medien des
Bestands mit dem Werkzeug ihres Formats: PDF mit qpdf und pdftocairo (dazu
veraPDF bei behauptetem PDF/A, sofern installiert), TIFF mit `tiffinfo -D`,
andere Bilder mit ImageMagick, Ton und Video mit einer vollständigen
ffmpeg-Dekodierung; Text, Office-Dokumente und Pakete nach ihrem Aufbau
(Kodierung, CSV, XML und JSON; OOXML und ODF als ZIP, DOC, XLS und PPT mit
LibreOffice; ZIP, TAR und GZ mit ihren eigenen Prüfsummen). Bei der Übernahme läuft dieselbe Prüfung in kürzerer Form
schon. Jedes Ergebnis wird als Ereignis am Medium festgehalten (gültig,
ungültig, nicht geprüft), ebenso Widersprüche zwischen Endung, Format und
PRONOM-ID und bei PDF Erhaltungsrisiken (nicht eingebettete Schriften,
Verschlüsselung, JavaScript, Verweise nach aussen). `--oldest=N` nimmt die N am längsten nicht
geprüften Medien — so läuft der Bestand nachts in Portionen durch, wie bei
[`media:snapshot`](#mediasnapshot). `--from-cloud` wie oben. Exit 1, wenn
ungültige Dateien gefunden wurden.

```bash
php artisan media:validate-formats --env=besenval --oldest=500
```

**`media:watch-formats`**{#mediawatch-formats} beobachtet das Veralten der
Formate (anton#675). Ist die NARA-Tabelle eine andere als beim letzten Lauf
(verglichen über ihre SHA-256), bewertet er jedes Format des Bestands neu und
hält bei jedem Medium, dessen Bewertung sich ändert, ein Ereignis
`risk-assessment` mit altem und neuem Wert fest; Medien ohne Bewertung bewertet
er in jedem Fall. Die Formatnamen gleicht er mit PRONOM in der Fassung ab, die
`sf -version` nennt; die Signaturdatei dazu holt er einmal bei The National
Archives (`PRONOM_DOWNLOAD=false` auf Servern ohne Internet, dann die Datei
nach `storage/app/pronom/` legen). `--dry-run` sagt nur, was sich änderte,
`--force` bewertet auch bei unveränderter Tabelle neu. Bleibt die Tabelle
gleich, ist der Lauf kurz; er gehört als Cron je Mandant in anton-ansible.

```bash
php artisan media:watch-formats --env=besenval
```

**`media:virus-scan`**{#mediavirus-scan} prüft die Master und aufbewahrten
Fassungen des Bestands mit ClamAV, mit den jeweils neuesten Signaturen. Bei der
Übernahme wird jede Datei ohnehin geprüft; der Befehl erreicht, was vor der
Einrichtung von clamd kam, und alte Dateien, für die es inzwischen neue
Signaturen gibt. Er verschiebt nichts: Ein Fund wird als Ereignis am Medium
vermerkt, ins Sicherheitsprotokoll geschrieben und gemeldet, die Datei bleibt
liegen. `--oldest=N` nimmt die N am längsten nicht geprüften, nie geprüfte
zuerst; `--from-cloud` wie oben. Antwortet clamd für eine Datei nicht
rechtzeitig, wird sie als nicht geprüft vermerkt und der Lauf geht weiter;
`--timeout=` setzt die Wartezeit für den Lauf, sonst gilt `CLAMD_TIMEOUT`; sie
wächst mit der Grösse, um `VIRUS_SCAN_SECONDS_PER_GB` (240 s) je GB.
Master über 512 MB (`VIRUS_SCAN_WHOLE_MAX_SIZE`) prüft er gleich in
überlappenden Teilen (`VIRUS_SCAN_PART_SIZE`, 256 MB; `VIRUS_SCAN_PART_OVERLAP`,
1 MB), kleinere ebenso, wenn clamd an `MaxScanSize` oder `MaxFileSize` aufhört,
und zählt sie gesondert als «ohne Befund, in Teilen geprüft».
Exit 1 bei einem Fund, Exit 2, wenn die Virenprüfung aus ist oder clamd nicht
mehr antwortet.

```bash
php artisan media:virus-scan --env=besenval --oldest=500
```

**`media:add`** hängt ein Medium über die Kommandozeile an einen Datensatz —
nützlich, wenn eine Datei zu gross für den Browser-Upload ist:

```bash
php artisan media:add file.jpg --env=besenval --id=123
```

**`media:check-names`**{#mediacheck-names} listet Medien, deren Datei nicht nach der Signatur ihres Datensatzes heisst. Ändert jemand eine Signatur, benennt Anton die Dateien selbst um; der Befehl findet ältere Abweichungen. `--fix` benennt sie nach einer Rückfrage um und behält die Bildnummern. Vorher die Liste durchsehen und mit dem Archiv absprechen: Ein Teil kann aus einer früheren Schreibregel für Dateinamen stammen. Master in der Cloud oder im Digitalen Archiv werden gelistet, aber nicht umbenannt. Der Befehl listet auch Dateinamen und Bildnummern, die mehrere Medien eines Datensatzes tragen; diese benennt `--fix` nicht um. (Ab der Version nach v0.140.2; bis dahin vergab der Import über die Kommandozeile eine Nummer doppelt, wenn gesperrte Medien am Datensatz hingen.)

```bash
php artisan media:check-names --env=besenval
php artisan media:check-names --env=besenval --fix
```

**`media:rename`**{#mediarename} benennt alle Medien eines Archivs um: mit `--to-identifier` nach der Signatur, mit `--to-original` nach dem ursprünglichen Dateinamen. `--dry-run` zeigt die Namen nur an. Ein voller Lauf mit `--to-original` schaltet `keep_original_filenames` ein, damit auch neue Medien ihren Namen behalten.

**`storage:audit`** prüft lokale Masterdateien und SIP-Verzeichnisse;
`--clean-sips` und `--clean-masters` räumen auf.

**`format-policy:list`**{#format-policylist} zeigt die Format-Regeln, die Anton
beim Einliefern anwendet: Vorgabe, Schalter dieses Archivs, ob die Regel wirkt
und ob ihre Werkzeuge auf dem Server vorhanden sind. **`format-policy:enable`**
und **`format-policy:disable`** schalten eine Regel für ein Archiv ein oder aus,
unabhängig von ihrer Vorgabe:

```bash
php artisan format-policy:enable tiff_zip --env=gosteli
```

Die erste Regel, `tiff_zip`, packt TIFF-Dateien verlustfrei nach Deflate mit
Predictor 2 um; sie ist überall aus und gilt nicht für SIPs. Die zweite,
`pdfx_pdfa2b`, macht PDF/X zu PDF/A-2b und gilt nur für `media:migrate`. Admins schalten
die Regeln auch in der Oberfläche, unter
[Format Policy](preservation.md#regeln-fuer-dateien). Unter dem Erhaltungsauftrag «Technische Betreuung» schreibt jedes
Umschalten, hier wie in der Oberfläche, eine neue Fassung des
[Strategiedokuments](preservation-mandate.md#strategiedokument), ohne neue Bestätigung.

**`format-policy:list --json`** gibt zu jeder Regel aus, worauf sie wirkt, was dabei entsteht und ob sie beim Einliefern gilt. **`format-list:show`**{#format-listshow} zeigt die [Formatliste](formatliste.md) des Archivs. **`preservation:strategy`**{#preservationstrategy} zeigt den geltenden [Erhaltungsauftrag](preservation-mandate.md) mit seiner Strategie; `--output=<datei>` schreibt das Dokument unverändert in eine Datei. Mit `--json` antworten alle drei wie die [API](../api/index.md).

**`media:migrate`**{#mediamigrate} wendet eine dieser Regeln auf Medien an, die
schon in Anton liegen — etwa TIFF-Master, die vor der Regel als LZW eingeliefert
wurden. Die Regel gilt dabei unabhängig davon, ob sie für neue Dateien
eingeschaltet ist; umgepackt und geprüft wird genau wie beim Einliefern.

```bash
php artisan media:migrate --env=gosteli --rule=tiff_zip --collection=image
php artisan media:migrate --env=gosteli --rule=tiff_zip --collection=image --write --limit=50
```

```
    --rule=              Die Regel (Pflicht)
    --ids=               Nur diese Medien
    --collection=        Nur Medien dieser Sammlung
    --filename-pattern=  Nur Dateinamen wie dieses Muster, z. B. %.tif
    --limit=             Höchstens so viele Medien, auf die die Regel zutrifft
    --discard-original   Original verwerfen statt behalten (nur Regeln, die es
                         ersetzen dürfen, z. B. tiff_zip)
    --probe              Die Regel an Kopien der Master ausprobieren, je Medium
                         berichten; ändert nichts
    --report=            Mit --probe: den Bericht zusätzlich als CSV schreiben
    --request-approval   Das Archiv per Mail um Freigabe dieser Massnahme
                         bitten; ändert nichts
    --approval=          Mit --write: die Nummer der bestätigten Freigabe
    --agreement=         Mit --write: wo eine Vereinbarung ausserhalb von Anton
                         festgehalten ist, z. B. "Mail vom 02.11.2026"
    --write              Umpacken (ohne: nur berichten)
```

**Nur mit Grundlage.** Seit v0.118.0 läuft `--write` nur, wenn etwas die Massnahme deckt (anton#807):

- der [Erhaltungsauftrag](preservation-mandate.md) «Technische Betreuung». Er deckt eine Massnahme, die das Original behält (oder die es verwirft, wenn das Archiv das eingeschlossen hat), lässt ausgenommene Formate und Bestände aus und gilt nur, solange der gebuchte Speicher (`maximum_storage`) reicht. Geschätzt wird der Mehrbedarf mit der Grösse der betroffenen Master, wenn das Original bleibt;
- ein Auftrag des Archivs für genau diese Medien, den `--request-approval` per Mail angefragt und eine Ansprechperson bestätigt hat (`--approval=<nummer>`). Die Anfrage geht an die Ansprechpersonen für digitale Archivierung, an die Gesamtverantwortung, wenn die Massnahme über den gebuchten Speicher hinausgeht;
- eine Vereinbarung ausserhalb von Anton, die der Lauf mit `--agreement` nennt.

Ohne Grundlage bricht der Befehl ab und ändert nichts. Jedes Ereignis nennt die Grundlage unter `migration.authorization`; der [Monatsbericht](protokolle.md) zählt die Massnahmen je Regel und Grundlage.

Ohne `--write` sagt der Befehl nur, wie viele Medien die Regel träfe. Mit
`--write` legt er das Ergebnis neben den Master, prüft es und tauscht Datei und
Prüfsummen in einem Schritt; schlägt etwas fehl, bleibt der alte Master. Jedes
umgepackte Medium bekommt ein Ereignis `format-normalization` (Kategorie
`migration`) mit Werkzeugversionen und den Prüfsummen vorher und nachher.
Wechselt die Regel das Format, wie `pdfx_pdfa2b` (PDF/X → PDF/A-2b,
[PDF](formate-pdf.md#pdfx)), erkennt Anton das Format danach neu und bewertet es
mit NARA neu.

`--probe` wendet die Regel auf Kopien der Master an und schreibt je Medium eine
Zeile: übernommen würde, scheitert mit Befund, Grösse vorher und nachher,
PRONOM-Kennung nachher; am Ende steht, wie viel Platz die behaltenen Originale
brauchen. Der Probelauf schreibt weder Ereignisse noch Fassungen und prüft
danach, dass jeder Master unverändert ist. `--report=<datei>` legt dieselben
Zeilen als CSV ab.

**Das Original bleibt.** Es wandert in den Ordner `original/` des Mediums und wird als [behaltenes Original](preservation.md#behaltene-originale) geführt und geprüft; massgebend ist die Datei, wie sie übernommen wurde. Nur eine Regel, die das Original ersetzen darf, verwirft es, und nur mit `--discard-original`: heute `tiff_zip`, die jedes Pixel prüft. Ein verworfenes Original bleibt nur in der lokalen [Sicherung](#sicherung-und-wiederherstellung), bis deren Jahresstände rotieren; seine Prüfsummen stehen im Ereignis. Bei jeder anderen Regel lehnt der Befehl `--discard-original` ab. `--keep-original`, bis Version 0.113 der Weg zum Behalten, nimmt er weiter an; es ändert nichts mehr.

Folgen, die man kennen sollte:

- Während ein `--write`-Lauf dauert, lassen [`media:check --check-integrity`](#mediasnapshot)
  und [`media:repair`](#mediarepair) für dieses Archiv ihren Lauf aus; umgekehrt
  startet `media:migrate --write` nicht, solange einer der beiden läuft.
- Der nächste [`media:snapshot`](#mediasnapshot) meldet die umgepackten Medien
  als CHANGED; das Ereignis am Medium belegt den Grund.
- Bis zum nächsten Sicherungslauf passt kein Sicherungsstand zur neuen
  Prüfsumme; `media:repair` hätte für diese Medien bis dahin keinen Ersatz.

**`media:replace`**{#mediareplace} tauscht Master gegen Dateien, die ausserhalb von Anton entstanden sind: neu gepackte TIFF, berichtigte Metadaten, eine gedrehte Seite. Das Medium behält ID, Namen und Datensatz; Grösse, Prüfsummen und technische Merkmale führt Anton nach.

```bash
php artisan media:replace --env=gosteli --list=/pfad/liste.csv --reason="Rechtevermerk berichtigt" --report=/tmp/bericht.csv
php artisan media:replace --env=gosteli --list=/pfad/liste.csv --reason="Rechtevermerk berichtigt" --agreement="Mail vom 02.11.2026" --by="Name der Person" --write
```

Die Liste ist eine CSV-Datei mit Kopfzeile. `master_checksum` ist die Prüfsumme (MD5 oder SHA-512) des Masters, aus dem die neue Datei entstanden ist:

```
media_id,file,master_checksum
7630,neu/agof_110-fs-1346-0001.tif,9e107d9d372bb6826bd81d3542a419d6
```

Ohne `--write` prüft der Befehl nur. Er lehnt eine Datei ab, wenn sie aus einem anderen Master entstanden ist, ein anderes Format hat, die Viren- oder Formatprüfung nicht besteht oder andere Pixel zeigt (bei Ton und Video: andere Spuren). Auch ein Master, der nicht zu seiner Prüfsumme passt, bleibt unberührt. Der Bericht nennt je Medium, welche eingebetteten Metadaten dazukommen, wegfallen oder anders lauten.

```
    --list=              Die Liste (Pflicht)
    --reason=            Grund des Austauschs (Pflicht); steht in jedem Ereignis
    --pixels-changed     Das Bild soll anders aussehen, etwa nach dem Drehen;
                         die Ansichtsbilder entstehen neu
    --discard-original   Den alten Master verwerfen statt behalten; nicht
                         zusammen mit --pixels-changed
    --report=            Bericht als CSV schreiben
    --agreement=         Mit --write: wo die Vereinbarung festgehalten ist
    --by=                Mit --write: wer den Lauf auslöst
    --write              Austauschen (ohne: nur prüfen)
```

`--write` verlangt wie [`media:migrate`](#mediamigrate) eine Grundlage: den Erhaltungsauftrag oder eine Vereinbarung. Der alte Master bleibt als [behaltene Fassung](preservation.md#behaltene-originale). Am Medium steht danach das Ereignis «Datei ausgetauscht» mit Grund, Person, beiden Prüfsummen und den geänderten Metadaten, auch im PREMIS-Export. Ein abgebrochener Lauf lässt sich mit derselben Liste wiederholen. Master in DIMAG, S3 oder im Digitalen Archiv tauscht der Befehl nicht aus.

**`media:register-originals`**{#mediaregister-originals} trägt Originale nach,
die schon vor Version 0.105 in den Ordnern `original/` lagen, und führt sie als
[behaltene Originale](preservation.md#behaltene-originale). Ohne `--write` nennt
er nur die Zahl; die Prüfsumme ist die vom Tag der Erfassung.
**`media:versions-to-cloud`**{#mediaversions-to-cloud} übergibt behaltene
Originale an DIMAG, wenn die Installation das vorsieht (siehe
[Inge und Dimag](inge.md#originale-in-dimag)).

Empfohlener Ablauf: Probelauf, dann `--write --limit=50`, Stichprobe in der
Ansicht und mit `media:check --check-integrity --ids=…`, dann der Rest.
Archive mit DIMAG oder S3 sind ausgenommen.

**`media:derivatives`**{#mediaderivatives} führt Buch über die Ableitungen jedes Mediums: Nutzungskopie, Vorschaubild, Posterbild. Anton rechnet sie nach der Übernahme in der Warteschlange, nie während eine Seite lädt. Fehlt eine beim Aufruf, zeigt die Seite einen Platzhalter und stellt die Ableitung in die Warteschlange; ein PDF meldet «wird vorbereitet».

```bash
php artisan media:derivatives --reconcile --env=besenval
php artisan media:derivatives --backfill --limit=500 --env=besenval
```

`--reconcile` gleicht das Buch mit den Dateien ab: Liegt die Datei da, ist die Ableitung vorhanden, sonst fehlt sie. Einmal nach dem Update auf die Version mit diesem Befehl, danach nur, wenn Dateien von Hand verschoben wurden; `--ids` und `--collection` grenzen ein. `--backfill` stellt fehlende Ableitungen in die Warteschlange, dazu fehlgeschlagene mit weniger als drei Versuchen und solche, die seit mehr als einem Tag warten, höchstens `--limit` je Lauf; `--dry-run` zählt nur. Er läuft nächtlich als Cronjob.

Was dreimal nicht erzeugt werden konnte, versucht Anton nicht mehr: Mit dem Medium stimmt etwas nicht. Solche Ableitungen stehen in der Erhaltungsplanung unter «Ableitungen», im Monatsbericht als Befund und in `anton:doctor --media`.

### Digitales Archiv: Lotte {#digitales-archiv-lotte}

Für Mandanten, die an [Lotte](lotte-anbindung.md) angebunden sind, oder dorthin umziehen:

**`archive:pull-changes`**{#archivepull-changes} übernimmt die Einträge aus Lottes Änderungsfeed seit dem letzten Lauf: zurückgezogene Objekte, neue Versionen, Text für die Suche, Stand der Ableitungen. Läuft als Cronjob jede Minute; zwei Läufe für denselben Mandanten überschneiden sich nie. `--limit` (Vorgabe 500) und `--batches` (20) begrenzen einen Lauf, der nächste macht weiter.

```bash
php artisan archive:pull-changes --env=besenval
```

**`archive:push-format-scope`**{#archivepush-format-scope} schickt Lotte die Formatliste des Archivs: die angenommenen Formate, ob Dateien ausserhalb abgewiesen oder mit Hinweis angenommen werden, und die Formate mit Web-Fassung. Nach jeder Änderung auf den Seiten Formatliste und Format-Policy geschieht das von selbst; von Hand nach dem Einrichten oder wenn `anton:doctor --archive` meldet, dass die beiden auseinanderliegen. Siehe [Formatliste und Web-Fassung](lotte-anbindung.md#formate).

```bash
php artisan archive:push-format-scope --env=besenval
```

**`archive:move-to-lotte`**{#archivemove-to-lotte} zieht die Master, die noch auf dem Anton-Server liegen, nach Lotte um, jedes geprüft gegen Antons SHA-512 vor dem Senden und nach dem Abschluss, mit einem Protokoll je Lauf. Ohne `--delete-local` bleibt der lokale Master liegen. Details unter [Bestehende Master umziehen](lotte-anbindung.md#bestehende-master-umziehen).

```bash
php artisan archive:move-to-lotte --env=besenval --dry-run
php artisan archive:move-to-lotte --env=besenval --limit=100
```

**`archive:delete-local-masters`**{#archivedelete-local-masters} löscht die Master, die nach einem Umzug ohne `--delete-local` noch auf dem Anton-Server liegen. Jede Datei wird vorher aus Lotte geholt und ihre SHA-512 mit der lokalen verglichen. Ohne `--write` prüft der Befehl nur. Details unter [Lokale Master nach dem Umzug löschen](lotte-anbindung.md#lokale-master-loeschen).

```bash
php artisan archive:delete-local-masters --env=besenval
php artisan archive:delete-local-masters --env=besenval --write
```

**`archive:move-from-lotte`**{#archivemove-from-lotte} holt Master und ihre früheren Versionen aus Lotte auf den Anton-Server zurück, jede Datei geprüft, mit einem Protokoll je Lauf. Mit `--confirm` holt der Befehl nichts, sondern bestätigt Lotte die früher zurückgeholten Dateien; das braucht es vor dem Löschen in Lotte. Details unter [Zurück auf den Anton-Server](lotte-anbindung.md#zurueckholen).

```bash
php artisan archive:move-from-lotte --env=besenval --dry-run
php artisan archive:move-from-lotte --env=besenval --ids=12,13
```

## Suche (Typesense)

Die [schnelle Suche](typesense.md) hält einen eigenen Index. Bei Störungen oder
nach grösseren Datenänderungen wird er neu aufgebaut:

| Befehl | Zweck |
|---|---|
| `typesense:status` | Zustand der Collections anzeigen |
| `typesense:reindex` | Alle Collections eines Archivs neu aufbauen (Setup + Objekte + Volltext + Galerie) |
| `typesense:reindex-all-tenants` | Dasselbe über alle Installationen |
| `typesense:flush` | Alle Dokumente aus der Collection entfernen |

## Import und Export

| Befehl | Zweck |
|---|---|
| `anton:import` | Excel-Import; die Vorgaben sind bewusst defensiv (siehe [Datenimport](../user/import.md)) |
| `anton:import-native` / `anton:export-native` | Verlustfreier Round-Trip eines Teilbaums (Sicherung, wieder einlesbar) |
| `anton:export` | EAD/EAD3-Export |
| `anton:export-rdf` | RDF-Export in drei Profilen (siehe unten) |
| `anton:latex` | Findbuch eines Bestands als PDF, mit LuaLaTeX gesetzt (nur wo LaTeX installiert ist, siehe unten) |
| `resources:sync` | [Normdaten-Abgleich](authorities.md) mit GND, Wikidata, Metagrid |
| `anton:sips-prune` | Entpackte SIPs wegräumen, die kein Import mehr braucht; hängende Prüfungen als abgebrochen markieren; verlassene Uploads in `limbo/` nach `--limbo-days` (2) löschen (als Cron; zuerst `--dry-run`) |

**`anton:import`** prüft eine Tabelle; mit `--import` startet er den Import. Dieser läuft in der Warteschlange, der Befehl endet also vorher und nennt die Seite des Laufs. Mit `--wait` bleibt er, bis der Import zu Ende ist, mit `--json` gibt er die Angaben zum Lauf (Nummer, Kennung, Stand, Fehler, Adresse) für ein Skript aus:

```bash
php artisan anton:import tabelle.xlsx --env=besenval --import --wait --json
```

Der Rückgabewert sagt, wie es ausging: 0 gestartet oder gut beendet, 1 abgelehnt oder gescheitert, 2 dieselbe Datei ist schon importiert oder wird gerade importiert, 3 der Lauf war mit `--wait` nach vier Stunden noch nicht zu Ende, 4 beendet, aber einzelne Dateien konnten nicht übernommen werden; der Lauf nennt sie.

**`anton:export-rdf`** exportiert einen Bestand — oder den ganzen Mandanten,
wenn `--root=` fehlt — als RDF:

```bash
php artisan anton:export-rdf --env=kr --root=42 --profile=a-plus --format=turtle > fonds.ttl
```

- `--profile=a-plus` (Vorgabe) — CIDOC CRM + RiC-O; `turtle`, `jsonld`, `rdfxml`, `ntriples`
- `--profile=ric` — reines RiC-O 1.1, Vorgabe `jsonld`
- `--profile=memobase` — Memobase-JSON-LD

Details unter [RDF-Export](download-rdf.md). Die Ausgabe geht auf `stdout`.

**`anton:latex`** schreibt das Findbuch eines Bestands als LaTeX-Dokument und setzt es mit LuaLaTeX (über `latexmk`) als PDF: Titelblatt, Inhaltsverzeichnis, allgemeine Angaben, die Gliederung als Überschriften und jede Verzeichnungseinheit darunter. Gesperrte Datensätze sind enthalten und als «gesperrt» markiert; das Findbuch ist für das Archiv selbst gedacht, etwa wenn es Anton verlässt, nicht zur Veröffentlichung.

```bash
php artisan anton:latex --env=kr --ids=42
```

- `--ids=` — die Bestände, je ein Findbuch (`findbuch-<id>/findbuch.pdf`)
- `--target-dir=` — Zielordner, Vorgabe der Export-Ordner des Mandanten
- `--tex-only` — nur die `.tex`-Datei schreiben, nicht setzen
- `--binary=latexmk`, `--timeout=1800` — Programm und Sekunden je Findbuch

Wo LaTeX fehlt (etwa in DDEV), schreibt der Befehl die `.tex`-Datei und nennt den Aufruf, mit dem sie auf einem Rechner mit LaTeX gesetzt wird. Text aus den Datensätzen wird maskiert, TeX läuft ohne Shell-Escape.

## Wartung und Reparatur

Diese Befehle stellen die Konsistenz abgeleiteter Felder wieder her. Warum es sie
gibt — materialisierte Felder in einer Closure Table — erklärt
[Nebenläufigkeit](../developer/events-jobs.md).

| Befehl | Zweck |
|---|---|
| `anton:repair-closure-table` | Konsistenz der Hierarchie-Tabelle prüfen und reparieren |
| `anton:reorder-positions` | Positionsfeld der Geschwister neu ordnen; `anton:restore-positions` macht es aus einem Snapshot rückgängig |
| `anton:update-fulltext` | Volltextindex neu aufbauen (nötig z.B. nach Sprachänderungen) |
| `anton:update-dates` / `anton:update-all-dates` | Aggregierte Datierung neu berechnen |
| `anton:update-release-year` | Das effektive Jahr «Frei ab» materialisieren |
| `anton:access-labels` | Eigene Bezeichnungen und Hilfetexte von «Datensatz gesperrt», «Schutzfrist» und «Frei ab» neben dem Standard auflisten; `--adopt` übernimmt den Standard |
| `anton:merge <type> <target_id>` | Akteur:innen, Orte oder Schlagwörter zusammenführen |
| `anton:repair-content-locale --from=<sprache>` | Titel und Textfelder, die ein Import unter der falschen Sprache abgelegt hat, in die Inhaltssprache des Archivs verschieben |
| `anton:audit-orphans` | Zeilen melden, deren Datensatz nicht mehr existiert, und sie auf Wunsch entfernen |
| `media:audit-orphan-folders` | Medienordner melden, zu denen es keine Medienzeile gibt, und sie auf Wunsch entfernen |

`anton:repair-content-locale` betrifft Archive, die **vor dem 15. August 2026**
importiert haben: bis dahin schrieb ein Import die Standardsprache der Anwendung
statt die des Archivs. Ein Titel, der unter einer nicht eingerichteten Sprache
liegt, erscheint auf der Detailseite, in Listen aber als leere Zelle.

Der Befehl macht ohne `--write` nur einen Probelauf und meldet, was er
verschieben würde. `--from` ist erforderlich, `--to` ist die erste eingerichtete
Sprache des Archivs. Datensätze, die die Zielsprache bereits tragen, werden
nicht überschrieben, sondern aufgelistet. Eine `--from`-Sprache, die zu den
eingerichteten Sprachen des Archivs gehört, wird ohne `--force` abgelehnt —
Inhalt in einer eingerichteten Sprache ist nicht falsch abgelegt.

`anton:audit-orphans` sucht Zeilen, die auf einen Datensatz zeigen, den es
nicht mehr gibt. Anton führt Textfelder, externe Identifikatoren, Kommentare,
Termwerte, Upload-Token und Beziehungen in polymorphen Tabellen; fällt der
Besitzer weg, nimmt ihn nichts mit. Sichtbar ist davon nichts — eine Zeile ohne
Besitzer stellt niemand dar —, und genau deshalb muss man sie suchen.

Seit anton#821 gehört auch `anton image` dazu: ein Bildlink an einem Schlagwort,
einer Person oder einem Ort, dessen Datensatz gelöscht ist. Neue entstehen nicht
mehr, ein Löschen nimmt sie mit.

Ohne `--write` wird nur berichtet. `--only=` grenzt auf eine Stelle ein, und
jeder Fund bringt die ersten Ids mit, damit man hinsehen kann, bevor man
entscheidet. **Medien werden gemeldet und nie entfernt**: eine Medienzeile ist
die Anmeldung einer Datei auf der Platte, und die Zeile zu löschen verliert die
Spur zur Datei, nicht die Datei.

`media:audit-orphan-folders` sucht das Gegenstück: Medienordner, zu denen es
keine Medienzeile mehr gibt. Bis Anton 0.104.2 blieben sie beim Löschen eines
Datensatzes liegen, mit den Ansichtsbildern, teils auch mit dem Original. Der
Bericht ordnet sie nach Inhalt (leer, nur Ansichtsbilder, Original).

Ohne `--write` wird nur berichtet, `--ids=` grenzt auf einzelne Medien ein.
Nicht entfernt wird ein Ordner, der am letzten Tag geändert wurde — er kann zu
einem Medium gehören, das gerade entsteht. Bei Archiven mit DIMAG fragt der
Befehl zuerst bei Inge nach: Hält DIMAG das Medium noch, bleibt der Ordner, und
der Bericht nennt die AID. Das Medium muss dann zuerst in DIMAG gelöscht werden.
Ist Inge nicht erreichbar, bleibt der Ordner ebenfalls.

`anton:bind-sheets-to-copies` verknüpft Blätter mit dem Exemplar, in das sie eingebunden sind. Er leitet den Identifikator eines Blattes aus seiner Platte ab, setzt die Beziehung «eingebunden in» (`isBoundIn`) zum Exemplar und macht den Namen des Exemplars im Textfeld zum Link, wo der Text es schon nennt. Das Exemplar findet er über die Inventarnummer des Blattes (gleich oder über ihren Stamm, `3.29-12` → `3.29`), sonst über einen Link auf das Exemplar im Text. Was sich nicht eindeutig zuordnen lässt, meldet der Befehl, statt zu raten. Er lässt sich wiederholen, etwa für neu erfasste Blätter.

Mit `--dry-run` schreibt er nichts, `--output=` legt den Bericht als Markdown ab, `--under=` grenzt auf einen Teilbaum ein. Ohne eingeschaltete Objekt-Beziehungen (`object_relations`) schreibt er nichts. Den übrigen Wortlaut des Textfelds ändert er nur mit `--replace=ALT=NEU`.

`anton:relate-by-identifier` verknüpft die Datensätze zweier Bestände, die dieselbe Nummer tragen, etwa einen Abzug mit seiner Glasplatte («Kopie von», `isCopyOf`) oder eine Karteikarte mit den Negativen, die sie zeigt. `--source=` und `--target=` nennen die beiden Bestände (Datensatz-IDs), reguläre Ausdrücke mit einer Gruppe `(?<n>…)` lesen die Nummer aus der Signatur (`--source-pattern`, `--target-pattern`) oder der Altsignatur (`--source-old-pattern`, `--target-old-pattern`). Eine Gruppe `(?<to>…)` macht einen Bereich, jede Nummer darin zählt; ein Bereich, der rückwärts läuft oder länger ist als `--max-range` (50), gilt als Tippfehler und erscheint im Bericht. Nummern werden ohne führende Nullen verglichen. Trägt mehr als ein Ziel dieselbe Nummer, verknüpft der Befehl nichts und meldet den Fall. `--type=` wählt die Beziehung (Vorgabe `isCopyOf`), `--skip-if=` lässt Datensätze aus, die schon eine Beziehung dieser Art haben, etwa um einen Abzug nur dort mit der Karte zu verknüpfen (`isRelatedTo`), wo kein Original gefunden wurde.

```bash
php artisan anton:relate-by-identifier --env=kr --source=120 --target=118 \
  --source-old-pattern='#\bB\.?\s*(?<n>\d+)#' --target-pattern='#/(?<n>\d+)$#' --dry-run --output=bericht.md
```

Mit `--dry-run` schreibt er nichts, `--output=` legt den Bericht als Markdown ab (verknüpft, schon verknüpft, mehrdeutig, ohne Ziel, Bereich verworfen). Er schreibt nur, wo `object_relations` eingeschaltet ist, und lässt sich wiederholen, ohne Beziehungen doppelt anzulegen.

`anton:fill-gender` führt das leere Feld **Geschlecht** von Personen nach ([Akteur:innen](../user/actors.md#geschlecht)), aus dem, was das Archiv schon hat: einem Kommentar «Geschlecht: …», den gespeicherten GND- und Wikidata-Daten und mit `--first-names` aus Vornamen und Anreden. Einen Vornamen nimmt der Befehl nur, wenn mindestens drei bekannte Personen des Archivs ihn tragen und mindestens 95 % davon dasselbe Geschlecht haben. Er fragt keinen Dienst an und schreibt nur leere Felder, jeden Wert mit seiner Herkunft. Widersprechen sich die Hinweise, bleibt das Feld leer, und `--output=` listet die Fälle in einem Markdown-Bericht. Mit `--dry-run` schreibt er nichts.

```bash
php artisan anton:fill-gender --env=kr --first-names --dry-run --output=geschlecht.md
```

**`record:find`**{#recordfind} findet Datensätze nach denselben Bedingungen wie die [erweiterte Suche](../user/search.md) und gibt sie als Liste aus, mit `--ids` als Auswahl für `record:edit`. Der Befehl liest nur.

```bash
php artisan record:find Brief --env=besenval --below="AFG 12"
php artisan record:find --env=besenval --where="level=file" --where="location=Magazin 2" --where="title contains Photo"
php artisan record:edit $(php artisan record:find --env=besenval --where="title contains Photo" --ids) \
  --env=besenval --search="Photo" --replace="Foto"
```

| Option | Auswahl |
|---|---|
| Wörter ohne Option | im Volltext, wie im Suchfeld des Katalogs |
| `--where="feld vergleich wert"` | eine Bedingung; mehrere gelten alle zusammen |
| `--below` | nur Datensätze unter diesem (Id, UUID oder Signatur), ohne ihn selbst |
| `--actor`, `--place` | mit dieser Person, Körperschaft oder diesem Ort verknüpft, im Ereignis oder als Deskriptor; Id oder Bezeichnung, bei mehreren genügt eine |
| `--from`, `--to` | Entstehungszeit: ein Jahr, `1925-03` oder `16.03.1925` |

Die Felder sind jene des Suchformulars, für das Personal dazu alle Textfelder; sie tragen ihren internen Namen, etwa `title`, `identifier`, `level`, `location`, `keywords`, `scopecontent`, `private`, `digitized`, `updated_at`. Verglichen wird je nach Feld mit `=`, `<>`, `>`, `>=`, `<`, `<=`, `contains`, `contains_not`, `starts_with`, `ends_with`, `is_not_empty`, `in` oder `not_in`. Vergleiche mit `<` und `>` gehören in Anführungszeichen, sonst liest die Shell sie als Umleitung. Werte aus Listen, Schlagwörter, Personen und Orte nimmt der Befehl als Id oder Bezeichnung.

Ein unbekanntes Feld, ein unbekannter Name, ein leerer Wert oder ein Aufruf ohne jede Bedingung wird abgelehnt, damit die Auswahl nie grösser wird als gemeint. `--as` sucht mit anderen Augen wie bei [`record:show`](#recordshow), `--json` gibt Daten für Skripte aus. Gelistet werden 50 Datensätze, mit `--limit` mehr oder weniger, mit `--limit=0` alle; `--ids` gibt ohne `--limit` immer alle aus. Findet der Befehl nichts, endet er mit dem Rückgabewert 1. (Ab der nächsten Version nach v0.141.4.)

**`record:edit`**{#recordedit} ist die [Sammelbearbeitung](../user/selection.md#sammelbearbeitung) auf der Kommandozeile: eine Änderung an den genannten Datensätzen (Id, UUID oder Signatur) oder mit `--below` an allen Datensätzen unter einem. Ohne `--write` listet der Befehl nur auf, was sich ändern würde. Mit `--write` zieht er zuerst eine Sicherung und schreibt dann; ohne Sicherung schreibt er nichts. Es gilt dieselbe Höchstzahl wie auf der Seite (500, `BULK_EDIT_MAX`).

```bash
php artisan record:edit "AFG 12/3" "AFG 12/4" --env=besenval --set="location=Magazin 2"
php artisan record:edit --below=143 --env=besenval --search="Photo" --replace="Foto" --whole-word
php artisan record:edit 143 --env=besenval --text="scopecontent=Digitalisiert 2026." --append --lang=de --write
```

| Option | Änderung |
|---|---|
| `--set="feld=wert"` | Werteliste setzen: `location`, `object_type`, `status_of_description`, `detail_of_description`, soweit das Feld im Formular des Archivs steht; der Wert ist eine Id oder eine Bezeichnung |
| `--text="feld=text"` | Textfeld setzen, mit `--append` anhängen; das Feld trägt seinen internen Namen, etwa `scopecontent` |
| `--clear=feld` | Werteliste oder Textfeld leeren |
| `--add-keyword`, `--remove-keyword` | Schlagwort hinzufügen oder entfernen, nach Id oder Bezeichnung; neue Schlagwörter legt der Befehl nicht an |
| `--search` mit `--replace` | wörtlich suchen und ersetzen, im Titel oder mit `--in=feld` in einem Textfeld; dazu `--case-sensitive` und `--whole-word` |

`--only-empty` ändert bei `--set` und `--text` nur, wo noch nichts steht. `--lang` wählt die Sprache des Textes und der Bezeichnungen. Ein unbekanntes Feld, ein mehrdeutiger Wert oder ein leerer Text hinter dem Gleichheitszeichen wird abgelehnt, nicht erraten.

Der Status der Beschreibung eines Bestands gilt auch für alle Datensätze darunter; die Vorschau nennt ihre Zahl. Der Änderungsverlauf nennt das Konto auf dem Server, etwa `muster@cli:record:edit`. (Ab der nächsten Version nach v0.141.3.)

## Diagnose

**`record:access`**{#recordaccess} sagt, wer einen Datensatz und seine Medien sieht und welche Regel die anderen fernhält: das Archiv ist für Gäste geschlossen, der Datensatz ist gesperrt (mit dem obersten gesperrten Datensatz darüber) oder ein Entwurf, eine Schutzfrist läuft (mit Jahr und Herkunft), einzelne Medien sind gesperrt. Der Befehl nennt auch die Konten, die den Datensatz über einen zugewiesenen Teilbaum sehen, und weist auf Widersprüche hin, etwa einen offenen Datensatz unter einem gesperrten. Er liest nur.

```bash
php artisan record:access "AFG 12/3" --env=besenval
```

**`record:show`**{#recordshow} zeigt einen Datensatz mit den Feldern der Detailseite und seinen Medien, ohne Angabe so, wie ihn das Personal sieht. `--as` zeigt ihn mit anderen Augen: `guest`, eine Rolle (`user`, `user_intern`, `editor`, `admin`) oder ein Benutzername. `--lang` wählt die Sprache, `--json` gibt Daten für Skripte aus. Galerie, Kommentare und Ausleihen gibt es nur auf der Seite; `--json` zählt solche Felder unter `not_described` auf. Auch dieser Befehl liest nur.

```bash
php artisan record:show 143 --env=besenval
php artisan record:show 143 --env=besenval --as=guest
```

Beide nehmen Id, UUID oder Signatur. Eine Angabe nur aus Ziffern gilt als Id. Tragen mehrere Datensätze dieselbe Signatur, listet der Befehl sie auf, statt einen zu wählen. (Beide ab v0.141.0.)

**`anton:doctor`**{#antondoctor} prüft eine Installation auf Konsistenz — dieselben Prüfungen
wie die Oberfläche unter [Anton Doctor](doctor.md), nur skriptfähig:

```bash
php artisan anton:doctor --env=besenval --all -vv
```

```
    --all           alles prüfen
    --archive       Anbindung an Lotte (Digitales Archiv)
    --binaries      externe Programme
    --closure       Closure-Table (mit --repair reparieren)
    --database      Positionskollisionen
    --disk          Speicherplatz
    --environment   Umgebungsvariablen, Einstellungen
    --jobs          läuft der Supervisor?
    --media         problematische Medien
```

Weitere Diagnosebefehle: **`anton:check-disk-space`** (identisch mit
`anton:doctor --disk`; warnt ab 80 % des in `maximum_storage` hinterlegten
Kontingents), **`anton:db-info`** (aktiver Treiber und Version),
**`sip:reconcile`** (SIP-Status über Anton, Inge und DIMAG),
**`inge:check-infrastructure`** (Verbindung zu Inge/DIMAG). Die
`anton:audit-*`-Befehle melden Dubletten bei Signaturen und Positionen, ohne zu
ändern.

**`sip:restore-titles <run>`** gibt Dokumenten aus einem eCH-0160-Import die gelieferten Titel zurück, wo Anton sie gekürzt hat. Betroffen sein können Importe mit v0.50.0 bis v0.142.6, bei denen `import-dossier-from-directory` eingeschaltet war. Der Befehl braucht die ursprüngliche Lieferung und zeigt nur an, was er ändern würde. Erst mit `--write` legt er eine Sicherung an und schreibt. Titel, die seither jemand geändert hat, bleiben. `--tidied` nimmt auch Titel dazu, bei denen nur die Schreibweise geändert wurde («Muster Gmb H» statt «Muster GmbH»).

## Nachrichten

**`notification:send`** legt eine [System-Nachricht](notifications.md) in einer
oder allen Installationen an:

```bash
php artisan notification:send --title="Wartung" --body="Details." --env=besenval
php artisan notification:send --title="Update" --all --audience=editors
```

`--title` (Pflicht) und `--body` akzeptieren einen String oder JSON für
mehrere Sprachen; `--audience` schränkt auf `editors` oder `admins` ein.

## Vollständige Referenz

Die folgende Tabelle listet **alle** admin-relevanten Befehle mit der
Beschreibung aus ihrer eigenen `--help`-Ausgabe. Sie wird aus `php artisan list`
erzeugt und mit jeder Änderung an den Befehlen nachgeführt.

!!! note "Automatisch erzeugt"
    Dieser Abschnitt wird generiert; die Beschreibungen stehen in der Sprache
    des Codes (Englisch). Nicht enthalten sind interne Entwickler-Befehle
    (`boost:`, `debugbar:`, `ide-helper:` …) und kundenspezifische Namespaces
    (`gf:`, `gosteli:`, `ballyana:`).

<!-- BEGIN generated command reference -->

### anton: (72)

| Befehl | Beschreibung |
|---|---|
| `anton:access-labels` | List the archive's own labels and help texts of record lock, closure period and release year n… |
| `anton:add-user` | Add or update a user; a new one without --password gets an invitation to set its own password.… |
| `anton:audit-duplicate-users` | Konten melden, die sich einen Benutzernamen oder eine Adresse teilen (#572). |
| `anton:audit-identifiers` | Report duplicate values in objects.identifier. Empty/NULL identifiers (e.g. on Lod=class) are … |
| `anton:audit-note-name-collisions` | Detect (name, type) collisions that would block the unify-note migration on this tenant. |
| `anton:audit-orphans` | Report (and optionally remove) rows pointing at a record that no longer exists (#512). |
| `anton:audit-positions` | Report position collisions: records sharing the same (parent_id, position) value. |
| `anton:backup` | Create a Database dump and save it to local storage. |
| `anton:bind-sheets-to-copies` | Derive sheet identifiers from their plate and bind sheets into their copy (isBoundIn), by inve… |
| `anton:check-customer-fields` | Check the current database for legacy antonfields with id > 4999 |
| `anton:check-terms` | Check Term. |
| `anton:condense-history` | Reduce the entries in object.history field |
| `anton:count` | Count rows in a db-table. |
| `anton:create-accession-archive` | Create a AntonObject for accessions (eg SIP) |
| `anton:customdir` | Manage customers directory. |
| `anton:db-info` | Print the active database driver, version, and resolved geo-axis order. |
| `anton:doctor` | Check an installation. You have to use the --env=slug option. What is checked: 1) check slug 2… |
| `anton:exception-mail-test` | Send a test exception mail as a real exception is mailed, past the switch, dedup and throttle … |
| `anton:export` | Export metadata to a XML-File (EAD or EAD3) |
| `anton:export-antonfields` | Export per-formset field labels, form order and controlled-vocabulary labels as antonfields.js… |
| `anton:export-dip` | Export records with their subtree as a DIP: BagIt (default) or E-ARK DIP 2.2.0 (--format=eark,… |
| `anton:export-native` | Export an Anton subtree as a lossless native round-trip package (anton-import-format + media). |
| `anton:export-rdf` | Export Anton tenant data as RDF (CIDOC CRM + RiC-O A+ profile, Memobase, or a self-contained A… |
| `anton:fill-gender` | Fill the empty gender of persons from notes, stored GND and Wikidata records, and on request f… |
| `anton:formset-template` | Set up a ready form set (publication) in this archive; an existing one is left as it is. |
| `anton:home` | Get or set a home entry. If you set a value, you should also choose a locale |
| `anton:i18n-check` | Find user-visible strings that are missing a translation (JSON + PHP keys) |
| `anton:import` | Import an Excel File. The default options are as defensive as possible. |
| `anton:import-actors` | Import an Excel-File to actors-table |
| `anton:import-columns` | Print the columns of the table import as a Markdown table, for the documentation |
| `anton:import-descriptors` | Import an Excel-File of descriptors |
| `anton:import-directory` | Scan a directory and list all contents in a flat array with parent information |
| `anton:import-native` | Restore an Anton subtree from a native round-trip package (anton-import-format + media). |
| `anton:import-pages` | Import an excel file with metadata for pages |
| `anton:import-skos` | Import a thesaurus (SKOS or table) into a concept scheme of keywords. |
| `anton:install` | Install Anton for a .env file with --env |
| `anton:latex` | Write the finding aid of a holding as a LaTeX document and typeset it as a PDF (needs LaTeX) |
| `anton:local-login` | Local development only: print a one-time link that signs an account in without a password. |
| `anton:mail` | Send a circular (or a downtime notice) to this tenant's editors and admins |
| `anton:measure-disk-usage` | Measure and cache storage disk usage in the background (feeds anton:doctor CheckDiskSpace, #293) |
| `anton:merge` | Merge multiple records into one (actors, places, or keywords) |
| `anton:migrate-import-audit` | Move import sidecars from the archive into the import audit log. |
| `anton:move-objects` | Move objects into a parent |
| `anton:moveMediaToCloud` | Move media files to an cloud-storage (s3 or inge), but keep the conversions. |
| `anton:protection-baseline` | Snapshot or diff the current per-object protection-period release decision (read-only, #256). |
| `anton:prune-cache` | Delete expired rows from the database cache table (#389) |
| `anton:reencrypt-secrets` | Re-encrypt two-factor secrets and passkeys onto the current APP_KEY (#479). |
| `anton:relate-by-identifier` | Relate the records of two holdings that carry the same number in their identifier or old ident… |
| `anton:reorder-positions` | Reorder AntonObjects position field (deterministic tie-break + automatic pre-snapshot for roll… |
| `anton:repair-closure-table` | Check and repair the object_closure table consistency |
| `anton:repair-content-locale` | Move objects.title and notes from a wrongly written language into the archive's own (#506). |
| `anton:repair-edit-metadata` | Restore updated_at/updated_by from the history column on records a mass run restamped (#421). |
| `anton:repair-unicode` | Compose decomposed umlauts and accents (NFD, from macOS file names) in titles, names and text … |
| `anton:reset` | Reset a Anton Installation (DB and assets) |
| `anton:restore` | Restore Database from the last Backup (by default) |
| `anton:restore-positions` | Restore object positions from an anton:reorder-positions snapshot TSV. |
| `anton:review-logs` | Check the security and holdings logs, mail only when something needs doing (#670) |
| `anton:save-searchqueries` | Exports and deletes data based on the given year and saves it to a file. |
| `anton:setting` | Get or set a setting. Admin users can edit "editable" settings, superusers can edit all settin… |
| `anton:setup-import-audit` | Migrate this tenant from accessions_archives_id (legacy) to import_audit_archives_id (new) — s… |
| `anton:shrink-to-public` | Create a public anton from a production anton. |
| `anton:sips-prune` | Remove SIP extractions no import needs any more, mark hung checks as failed, clear abandoned u… |
| `anton:sitemap` | Generate sitemap.xml for this tenant (#383) |
| `anton:update` | Update Anton to the last stable Version. |
| `anton:update-all-dates` | Fast update all dates in the objects table. |
| `anton:update-dates` | Update the dates in the objects table. |
| `anton:update-fulltext` | Refresh or update the full_text column in the objects table. |
| `anton:update-has_children` | Update has_children attribute in objects table. |
| `anton:update-loans` | Refresh or update the loans (users_objects table) for descendants |
| `anton:update-path` | Fill path attribute of objects.table |
| `anton:update-release-year` | Materialize release_year_calculated (the single effective release year) for all objects (#256). |
| `anton:upwd` | Set the password of an account; without the password argument it is asked for hidden. |

### archive: (5)

| Befehl | Beschreibung |
|---|---|
| `archive:delete-local-masters` | Delete the local masters of media in Lotte, each after fetching it from there and comparing th… |
| `archive:move-from-lotte` | Take masters and their earlier versions back from Lotte to this server, each checked by SHA-51… |
| `archive:move-to-lotte` | Move the masters kept on this server to Lotte, each checked against Anton's SHA-512, with a pr… |
| `archive:pull-changes` | Apply the entries of Lotte's change feed after the tenant's cursor (digital archive, #857) |
| `archive:push-format-scope` | Hand the format scope (format list, refuse or warn, formats with an access copy) to Lotte (#881) |

### contract: (2)

| Befehl | Beschreibung |
|---|---|
| `contract:read-token` | Create an API token that reads only the billing address and the usage statements. |
| `contract:usage-statement` | Write the monthly usage statement for the invoice: storage, media, accounts, AI cost, booked i… |

### format-list: (1)

| Befehl | Beschreibung |
|---|---|
| `format-list:show` | Show the format list in force: which formats this archive prefers, accepts and does not accept |

### format-policy: (3)

| Befehl | Beschreibung |
|---|---|
| `format-policy:disable` | Switch a format rule off for this archive (over its default) |
| `format-policy:enable` | Switch a format rule on for this archive (over its default) |
| `format-policy:list` | List the format rules (preingest): default, this archive's switch, whether in force, and wheth… |

### inge: (3)

| Befehl | Beschreibung |
|---|---|
| `inge:check-infrastructure` | Check connectivity between Anton and Inge (and Dimag via Inge /status). On failure, reports a … |
| `inge:retry-handovers` | Hand over to DIMAG again the media whose hand-over failed, with their local master (#753) |
| `inge:unconfirmed-masters` | List media whose md5 check was deferred and never passed, and whether the local master is gone… |

### matomo (1)

| Befehl | Beschreibung |
|---|---|
| `matomo` | Register this tenant with Matomo (site, user, token) and store analytics_id. Needs MATOMO_ADMI… |

### media: (25)

| Befehl | Beschreibung |
|---|---|
| `media:add` | Add a media file to an AntonObject |
| `media:audit-orphan-folders` | Report (and optionally remove) media folders that no media row owns (#648). |
| `media:check` | Check Media. level 1: Mediacount. Count media in Database and Filesystem. level 2: Media from … |
| `media:check-names` | List media whose file name does not match the identifier of their record or is given twice, an… |
| `media:checksum` | Compute SHA-512 for media without one, verifying each file against its stored MD5 (#574) |
| `media:conversions` | Create media conversions. The select options are exclusive. If you do not specify a conversion… |
| `media:count-pdf-pages` | Count PDF pages per fonds using pdfinfo. Shows page count statistics grouped by fonds (Bestand). |
| `media:delete-master` | Delete local master files whose copy in the cloud (INGE/DIMAG, S3) is confirmed |
| `media:derivatives` | Keep media_derivatives true to the disk and make up missing or failed derivatives (#857) |
| `media:dimag-deliveries` | List every Inge medium with its delivery for the DIMAG restructure (#853); read-only. |
| `media:identify` | Process media files for format identification and NARA risk assessment |
| `media:migrate` | Repack or migrate media already in Anton with a format policy rule, keeping references and evi… |
| `media:register-dimag-versions` | Register migrated representations that appeared in DIMAG at their media (#853). |
| `media:register-originals` | Register the copies in the media folders' original/ as kept versions (#565). |
| `media:rename` | Rename media to original name or vice versa |
| `media:repair` | Replace media that failed the integrity check with a verified copy from the local backup (#590) |
| `media:replace` | Replace masters by files made outside Anton, after a list, keeping references and evidence (#5… |
| `media:set-to-private` | Set media to private |
| `media:size` | Get the size of media and save it into the media table. |
| `media:snapshot` | Reference checksum lists of all media (git), and the integrity check of all or the N least rec… |
| `media:validate-formats` | Validate media formats (qpdf/veraPDF, tiffinfo, ImageMagick, ffmpeg; text, office and packages… |
| `media:validate-pdfs` | Validate PDF media (master + web conversion). Records results in media.custom_properties.event… |
| `media:versions-to-cloud` | Send kept versions (originals) to DIMAG when MEDIA_ORIGINALS_LOCATION=cloud and cloud = inge (… |
| `media:virus-scan` | Scan masters and kept versions with ClamAV; records virus-check events, moves nothing (#662) |
| `media:watch-formats` | Re-assess media formats when NARA changes a rating, and follow PRONOM's format names (#675) |

### notification: (3)

| Befehl | Beschreibung |
|---|---|
| `notification:digest` | Summarise the quiet release reports into one announcement. |
| `notification:release` | Create the quiet release report for a version from its German news file. |
| `notification:send` | Create a system notification in one or all tenant databases. |

### preservation: (2)

| Befehl | Beschreibung |
|---|---|
| `preservation:read-token` | Create an API token that reads only the preservation strategy. |
| `preservation:strategy` | Show the preservation mandate in force and its strategy, or write the strategy to a file |

### record: (4)

| Befehl | Beschreibung |
|---|---|
| `record:access` | Say who sees a record and its media, and which rule keeps the others out |
| `record:edit` | Edit records from the command line: a value list, a text field, a keyword, or search and repla… |
| `record:find` | Find records by full text, fields, place in the archive, actors, places and period; --ids give… |
| `record:show` | Show the fields and media of one record as its detail page does, for staff or with --as as som… |

### resources: (2)

| Befehl | Beschreibung |
|---|---|
| `resources:sync` | Anton-specific resources (external links) management |
| `resources:test-resources` | Check that every configured resource provider still answers |

### sip: (6)

| Befehl | Beschreibung |
|---|---|
| `sip:check` | Some function for debugging the SIP-Ingest / import array. It checks the package (zip) and sho… |
| `sip:check-import` | Check the import of a SIP after it was done. Revert it if something failed downstream (INGE, D… |
| `sip:import-agate` | Run an agate-driven SIP import for an existing Importevent (issue #190). |
| `sip:import-file` | Import a large package in anton-import-format that lies on the server (#818). |
| `sip:reconcile` | Reconcile SIP state across Anton DB, Inge and Dimag. Shows per-run media counts and flags disc… |
| `sip:restore-titles` | Give documents of an eCH-0160 import the titles of their delivery back where the import cut th… |

### storage: (3)

| Befehl | Beschreibung |
|---|---|
| `storage:audit` | Audit local storage: count master files on disk, list SIP archives vs. unpacked directories. |
| `storage:link` | Create the symbolic links configured for the application |
| `storage:unlink` | Delete existing symbolic links configured for the application |

### typesense: (10)

| Befehl | Beschreibung |
|---|---|
| `typesense:compare-search` | Compare the full-text hits of the database and the search index for some terms. |
| `typesense:flush` | Delete all documents from the active tenant's Typesense collection (keeps the collection schem… |
| `typesense:gallery-index` | Index gallery media into the active tenant's Typesense gallery collection. |
| `typesense:index` | Index AntonObjects into the active tenant's Typesense collection. |
| `typesense:index-media-texts` | Index MediaText (PDF/OCR) content into the active tenant's Typesense media-texts collection. |
| `typesense:reindex` | Reindex all Typesense collections (setup + objects + media-texts + gallery) for the active ten… |
| `typesense:reindex-all-tenants` | Run setup + index + index-media-texts + gallery-index across every active tenant. |
| `typesense:setup` | Create or update the Typesense collection for the active tenant. |
| `typesense:status` | Show the Typesense collections status for the active tenant. |
| `typesense:update-release` | Recompute time-dependent release flags (is_released, is_publicly_searchable) on every media-te… |
<!-- END generated command reference -->
