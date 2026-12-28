# Lotte: Betrieb

Diese Seite beschreibt, was es braucht, um Lotte auf einem Server zu betreiben: Installation, Mandanten, Clients und Schlüssel, die Worker, die wiederkehrenden Aufgaben, Sicherung, Überwachung und Wiederherstellung. Was Lotte ist und wie die Daten liegen, steht im [Überblick](index.md); alle Befehle mit ihren Optionen stehen in der [Befehlsreferenz](commands.md).

**Bei Anton as a Service** betreibt k & r Lotte. **On Premises** richtet die betreibende Institution den Dienst nach dieser Seite ein.

## Voraussetzungen {#voraussetzungen}

- PHP 8.3 mit den üblichen Erweiterungen einer Laravel-Anwendung, Composer;
- MySQL 8, dieselbe Instanz wie die Anton-Datenbanken der Mandanten, mit einem eigenen Datenbankbenutzer für Lotte, der die Datenbanken `<slug>_archiv` anlegen darf und auf Antons Datenbanken keine Rechte hat;
- ein Webserver mit eigenem Hostnamen für Lotte, mit TLS;
- ein Speicherort für die Ordner der Mandanten, gross genug für die Master und ihre Fassungen;
- die Werkzeuge der Prüfungen und Ableitungen, wie Anton sie braucht: ClamAV (`clamd`), Siegfried (`sf`), veraPDF, ImageMagick, Ghostscript, poppler-utils, qpdf, MuPDF, libtiff-tools, ExifTool, `file`, FFmpeg, LibreOffice (ohne Oberfläche), Tesseract mit den Sprachen des Bestands, ocrmypdf und img2pdf;
- für die zweite Prüfung der OCFL-Objekte `ocfl-py` (Python), mit dem Befehl `ocfl-validate.py` im Pfad.

Lotte braucht keine Verbindung zu Anton und baut keine Verbindung nach aussen auf; die Werkzeuge laufen als Programme auf dem Server.

## Installation {#installation}

Lotte ist eine Laravel-Anwendung und wird installiert wie eine:

```bash
composer install --no-dev --optimize-autoloader
cp .env.example .env
php artisan key:generate
```

In der `.env` stehen die Verbindung zur Datenbank (Lottes eigener Benutzer; die Datenbank wählt Lotte je Mandant selbst), die Adresse des Dienstes und die Einstellungen von Lotte:

| Variable | Bedeutung | Vorgabe |
|---|---|---|
| `APP_URL` | die Adresse des Dienstes; signierte Adressen zeigen auf sie | |
| `DB_CONNECTION` | bleibt `tenant`: die Datenbank folgt dem Mandanten | `tenant` |
| `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD` | die MySQL-Instanz und Lottes Datenbankbenutzer | |
| `QUEUE_CONNECTION` | bleibt `database`: die Warteschlange liegt in der Datenbank des Mandanten | `database` |
| `LOTTE_BASE_PATH` | wo die Ordner der Mandanten liegen: `<basis>/<slug>/` | `storage/app/tenants` |
| `LOTTE_TENANTS_FILE` | die Mandanten-Datei | `tenants.php` |
| `LOTTE_VIRUS_CHECK` | `required` weist eine Datei ab, die ClamAV nicht prüfen konnte; `optional` übernimmt sie mit einer Warnung (nur für Entwicklung) | `required` |
| `LOTTE_CLAMD_SOCKET` | der Socket von `clamd` | |
| `LOTTE_CLAMD_TIMEOUT` | Sekunden, die `clamd` mindestens hat; für grosse Dateien wächst die Wartezeit mit `LOTTE_VIRUS_SCAN_SECONDS_PER_GB` | `30` |
| `LOTTE_VIRUS_SCAN_SECONDS_PER_GB` | Wartezeit je GiB, die `clamd` für eine grosse Datei oder einen Teil bekommt | `240` |
| `LOTTE_VIRUS_SCAN_WHOLE_MAX_SIZE` | Bytes; grössere Dateien werden in Teilen geprüft | 512 MiB |
| `LOTTE_VIRUS_SCAN_MAX_SIZE` | Bytes, die ClamAV höchstens am Stück prüft; darüber nur in Teilen | 2 GiB |
| `LOTTE_VIRUS_SCAN_PART_SIZE`, `LOTTE_VIRUS_SCAN_PART_OVERLAP` | Grösse der Teile und ihre Überlappung in Bytes; ein Teil muss unter `StreamMaxLength` von `clamd` bleiben. Das Ergebnis heisst dann «clean in parts» | 256 MiB, 1 MiB |
| `LOTTE_IDENTIFICATION` | `required` weist eine Datei ab, wenn Siegfried fehlt; ein unbekanntes Format wird nie abgewiesen | `required` |
| `LOTTE_OPERATOR_LOG` | das Betreiber-Protokoll des Servers, eine JSON-Zeile je Lauf eines schreibenden Befehls | `storage/logs/operator.log` |
| `LOTTE_FORMAT_VALIDATION_INVALID` | `warn` übernimmt eine ungültige Datei und vermerkt es, `reject` weist sie ab | `warn` |
| `LOTTE_VERAPDF_BINARY`, `LOTTE_MUTOOL_BINARY` | veraPDF und MuPDF, wo sie nicht im Pfad liegen | |
| `LOTTE_PACKAGE_RETENTION_DAYS` | nach wie vielen Tagen ein vergessenes Paket verworfen wird | `7` |
| `LOTTE_OCR_LANGUAGES` | die Sprachen von Tesseract für OCR | `deu+eng+fra+ita` |
| `LOTTE_SIGNED_URL_MINUTES` | wie lange eine signierte Adresse gilt | `15` |
| `LOTTE_DERIVATIVE_RETRY_AFTER` | nach wie vielen Sekunden ein Client nach einer Ableitung wieder fragen soll | `30` |
| `LOTTE_HEALTH_QUEUE_WARNING_MINUTES` | ab wie vielen Minuten Wartezeit eines Auftrags die Überwachung warnt | `15` |

Der Webserver zeigt auf `public/`. Lotte braucht keine Sitzungen und kein Login; alles ausser `/health` und den signierten Adressen verlangt einen Schlüssel.

## Mandanten {#mandanten}

Die Mandanten eines Servers stehen in der Mandanten-Datei (`tenants.php`, nicht im Repository; Vorlage `tenants.example.php`). Je Mandant: die Datenbank (Vorgabe `<slug>_archiv`), die Regeln der Format Policy, die bei der Übernahme gelten, und ob Bilder und PDF ohne Textebene ihren Text mit OCR bekommen:

```php
return [
    'beispiel' => [
        'database' => 'beispiel_archiv',
        'format_policy' => ['tiff_zip' => true],
        'ocr' => false,
    ],
];
```

Ein neuer Mandant bekommt seinen Ordner und seine Datenbank mit [`lotte:tenant:init`](commands.md#lotte-tenant-init); der Befehl legt `ocfl/`, `derivatives/`, `text/` und `work/` an, erstellt die Datenbank und migriert sie. Nach einer Aktualisierung von Lotte migriert [`lotte:migrate --all`](commands.md#lotte-migrate) die Datenbanken aller Mandanten.

```bash
php artisan lotte:tenant:init beispiel
php artisan lotte:migrate --all
```

## Clients und Schlüssel {#clients}

Ein Client ist ein System, das Lotte über die API nutzt, für Anton ein Client je Mandant. Er bekommt einen Schlüssel, der nur für seinen Mandanten gilt, und Befugnisse:

| Befugnis | erlaubt |
|---|---|
| `read` | Objekte, Dateien, Ableitungen, Text und das Änderungsfeed lesen, Aufträge ansehen |
| `ingest` | Pakete beschreiben, hochladen, prüfen, abschliessen und verwerfen |
| `jobs` | Aufträge anlegen und ansehen |
| `metadata` | einem Objekt eine neue Metadaten-Kopie geben |
| `withdraw` | ein Objekt zurückziehen oder zurücknehmen |

[`lotte:client:create`](commands.md#lotte-client-create) legt den Client an und zeigt den Schlüssel einmal; Lotte speichert ihn nur als Hash. [`lotte:client:revoke`](commands.md#lotte-client-revoke) widerruft alle Schlüssel eines Clients. Ob ein Schlüssel funktioniert, zeigt `GET /t/<slug>/whoami`.

```bash
php artisan lotte:client:create beispiel anton --abilities=read,ingest,jobs,metadata,withdraw
curl -H "Authorization: Bearer <schlüssel>" https://<lotte>/t/beispiel/whoami
php artisan lotte:client:revoke beispiel anton
```

Purge und die Verwaltung von Mandanten und Clients gibt es nur auf der Kommandozeile, für Operatoren mit Zugang zum Server.

## Ein Worker je Mandant {#worker}

Prüfungen, Ableitungen, Text und Aufträge laufen in der Warteschlange, und die liegt in der Datenbank des Mandanten. Jeder Mandant braucht darum einen eigenen Worker, [`lotte:work <slug>`](commands.md#lotte-work), als Dienst, der nach einem Absturz neu startet (etwa mit systemd oder Supervisor). Nach einer Aktualisierung von Lotte werden die Worker neu gestartet, damit sie den neuen Code laden. Ein Auftrag darf lange laufen; eine Umwandlung von Stunden wird nicht zweimal vergeben.

```bash
php artisan lotte:work beispiel
```

## Wiederkehrende Aufgaben {#wiederkehrende-aufgaben}

Lotte bringt keinen eigenen Zeitplan mit; die wiederkehrenden Aufgaben richtet der Betrieb als Cronjobs ein, je Mandant, wo der Befehl einen Mandanten verlangt. Empfohlen:

| Befehl | Rhythmus | Zweck |
|---|---|---|
| [`lotte:prune-packages --all`](commands.md#lotte-prune-packages) | täglich | Pakete verwerfen, die nach der Aufbewahrungsfrist weder abgeschlossen noch verworfen sind |
| [`lotte:derivatives <slug> --backfill`](commands.md#lotte-derivatives) | nachts | fehlende Ableitungen, solche mit weniger als drei Fehlschlägen und liegengebliebene in die Warteschlange stellen |
| [`lotte:derivatives <slug> --reconcile`](commands.md#lotte-derivatives) | gelegentlich | den Stand der Ableitungen mit den Dateien in `derivatives/` und `text/` abgleichen |
| [`lotte:verify <slug> --share=12 --ocfl --report=<datei>`](commands.md#lotte-verify) | monatlich | ein Zwölftel der Objekte gegen ihre Prüfsummen und mit `ocfl-py` prüfen: zuerst die nie geprüften, dann die am längsten nicht geprüften; so ist jedes Objekt einmal im Jahr geprüft |
| [`lotte:verify <slug> --sample=<n> --report=<datei>`](commands.md#lotte-verify) | nach jedem Update von Lotte | eine Stichprobe von `<n>` zufälligen Objekten prüfen |
| [`lotte:health`](commands.md#lotte-health) | alle paar Minuten, aus der Überwachung | Zustand des Dienstes und jedes Mandanten |

Eine vollständige Prüfung liest jede Datei; bei mehreren Terabyte will der Rhythmus geplant sein, wie bei [Antons Integritätsprüfung](../admin/preservation.md#integritat-prufen).

Mit `--report` schreibt `lotte:verify` einen Bericht als JSON: geprüfte Kopie und Ablage, Auswahl (alle, genannte Objekte, Paket, Anteil, Stichprobe), ob `ocfl-py` mitgeprüft hat, Beginn und Ende, Zahlen und das Ergebnis je Objekt. Er ist der Nachweis auch eines Laufs ohne Befund, der in den Objekten keine Spur hinterlässt; der Betrieb legt ihn unter Git ab. `--report` geht nur ohne `--queue`: Der Cron ruft `lotte:verify` darum direkt auf, nicht über die Warteschlange, und muss so lange laufen dürfen, wie das Zwölftel braucht. Belegt ist die Prüfung erst, wenn die Berichte dieser Läufe im Betrieb unter Git liegen.

## Sicherung {#sicherung}

Ein Mandant ist gesichert, wenn zwei Dinge gesichert sind:

- seine Datenbank `<slug>_archiv`, als Dump im selben nächtlichen Lauf wie die Anton-Datenbank des Mandanten;
- sein Ordner `<basis>/<slug>/`, als Snapshot wie die Mediendateien, auf ein anderes System und an einen anderen Standort.

Unersetzlich ist `ocfl/`: Dort liegen die Master, ihre früheren Fassungen, die Metadaten-Kopien und die Erhaltungsereignisse. OCFL beschreibt sich selbst; ein gesicherter Ordner lässt sich ohne Lottes Datenbank prüfen und lesen. `derivatives/` und `text/` lassen sich neu erzeugen, `work/` enthält nur, was noch nicht abgeschlossen ist, und in `work/quarantine/` die beschädigten Objekte, die `lotte:repair` ersetzt hat. Die Datenbank enthält neben dem Index, was im Ordner nicht steht: Clients und Schlüssel, offene Pakete, Aufträge und das Änderungsfeed.

## Export {#export}

[`lotte:export`](commands.md#lotte-export) kopiert die Objekte eines Mandanten in eine eigene OCFL-Ablage an einem anderen Ort, etwa für eine Übergabe, einen Umzug auf anderen Speicher oder eine Kopie ausserhalb von Lotte. `--all` nimmt alle Objekte samt den Grabsteinen gelöschter Objekte, `--object` nur die genannten.

```bash
php artisan lotte:export beispiel --all --to=/mnt/uebergabe/beispiel --operator=<name>
```

Jedes Objekt geht mit allen Versionen hinüber, so wie es ist, und wird am Ziel mit der Bibliothek und mit `ocfl-py` geprüft und mit dem kopierten Inventar verglichen. Ein Objekt, das die Prüfung nicht besteht, wird am Ziel wieder entfernt. Liegt ein Objekt schon mit demselben Inventar dort, bleibt es; ein abweichendes wird nie überschrieben. Das Ziel ist leer, fehlt oder ist die Ablage eines früheren Exports, nie ein Ort im Ordner des Mandanten. `lotte-export.json` am Ziel hält fest, wer was exportiert hat, wann und mit welchem Ergebnis je Objekt; ein neuer Lauf ersetzt die Datei. Der Befehl endet mit 1, wenn ein Objekt nicht exportiert werden konnte.

## Überwachung {#ueberwachung}

Zwei Wege zeigen den Zustand, beide ohne Anton zu fragen:

- **`GET /health`** antwortet ohne Schlüssel nur mit dem Gesamtzustand, `{"status": "ok"}` (oder `warning`, `critical`). Weil die Adresse öffentlich ist, nennt sie weder Mandanten noch Pfade noch Meldungen. Der HTTP-Status ist 200, solange nichts kritisch ist, sonst 503.
- **[`lotte:health`](commands.md#lotte-health)** prüft dasselbe auf dem Server und nennt die Einzelheiten: den Speicherort und jeden Mandanten, bei dem etwas nicht stimmt. Es gibt eine Zeile für Nagios aus (`LOTTE OK - …`) und endet mit 0 (OK), 1 (WARNING) oder 2 (CRITICAL).

Kritisch ist: der Speicherort oder ein Bereich eines Mandanten ist nicht beschreibbar, eine Datenbank nicht erreichbar. Eine Warnung gibt es, wenn ein Auftrag länger als die eingestellte Zeit wartet (dann nimmt kein Worker Aufträge an). Ableitungen, die nach drei Fehlschlägen aufgegeben sind, nennt die Zeile als Befund (`kr: 3 derivatives given up (finding, …)`), der Zustand bleibt aber OK: Meist ist die Datei selbst kaputt, und eine Warnung bliebe stehen, bis jemand die Daten bereinigt. Welche es sind, zeigt [`lotte:derivatives <mandant> --given-up`](commands.md#lotte-derivatives). Anton erfährt jede einzeln über den Änderungsfeed (`derivative.failed` mit `given_up`).

## Betreiber-Protokoll {#betreiber-protokoll}

Jeder Befehl nimmt die Option `--operator=<name>`: die Person, die ihn ausführt. Fehlt sie, gilt `SUDO_USER`, also wer `sudo -u <konto> php artisan …` aufgerufen hat; sonst der Unix-Benutzer, auf dem Server meist nur das Dienstkonto. Jeder Lauf eines Befehls, der schreibt (Ingest, Commit, Verwerfen, Metadaten, Zurückziehen, Löschen, Reparieren, Prüfen, Ableiten, OCR, Formatmigration, `lotte:derivatives`, `lotte:prune-packages`, `lotte:rebuild-index`, Clients anlegen und sperren, Mandant einrichten und migrieren), wird festgehalten: Person, Konto, Rechner, die angegebenen Argumente und Optionen, Beginn, Ende und Exit-Code, auch wenn der Lauf scheitert. Das steht in der Tabelle `operator_actions` des Mandanten und als JSON-Zeile im Betreiber-Protokoll des Servers (`LOTTE_OPERATOR_LOG`), das auch die Läufe über mehrere Mandanten enthält. Lesende Befehle wie `lotte:show` oder `lotte:health` stehen nicht darin.

[`lotte:purge`](commands.md#lotte-purge) und [`lotte:repair`](commands.md#lotte-repair) verlangen eine Person: `--operator` oder einen Aufruf über `sudo`. Das blosse Dienstkonto genügt dort nicht.

## Wiederherstellung {#wiederherstellung}

Ein Mandant wird aus seinem Ordner und seinem Datenbank-Dump wiederhergestellt. Weil Dump und Snapshot selten im selben Augenblick entstehen, kann der Ordner neuer sein als der Index in der Datenbank, oder die Datenbank fehlt ganz. Dann baut [`lotte:rebuild-index <slug>`](commands.md#lotte-rebuild-index) den Index aus dem Ordner wieder auf: Referenz und Zustand aus `metadata/object.json`, PRONOM-ID und MIME-Typ aus der Formaterkennung in `metadata/events.json`, und den Stand der Ableitungen aus den Dateien in `derivatives/` und `text/`. Mit `--prune` entfernt er Zeilen, deren Objekt nicht mehr im Ordner liegt. Ableitungen, die fehlen, erzeugt danach `lotte:derive` oder der nächtliche `lotte:derivatives --backfill`.

```bash
php artisan lotte:rebuild-index beispiel
php artisan lotte:derive beispiel
```

`lotte:rebuild-index` schreibt keine Einträge ins Änderungsfeed. Wo er den Index geändert hat, sagt er es; die Clients gleichen diese Objekte dann neu ab. Clients, Schlüssel, offene Pakete, Aufträge und das Änderungsfeed stehen nur in der Datenbank. Fehlt sie ganz, legt `lotte:tenant:init` sie leer an, bevor `lotte:rebuild-index` läuft. Die Clients bekommen dann neue Schlüssel, setzen ihren Stand im Änderungsfeed auf 0 zurück und gleichen alle Objekte neu ab, denn das neue Feed beginnt leer.

### Ein beschädigtes Objekt reparieren {#reparatur}

Meldet `lotte:verify` ein Objekt als ungültig, holt [`lotte:repair`](commands.md#lotte-repair) es aus einer anderen Kopie zurück. `--from` nennt die Ablage einer Kopie, als entschlüsselte Ansicht (Kopie 2, sonst 3, 4); mehrere `--from` werden der Reihe nach versucht.

```bash
php artisan lotte:repair beispiel <uuid> --from=/mnt/kopie2/beispiel/ocfl --from=/mnt/kopie3/beispiel/ocfl --operator=<name>
php artisan lotte:repair beispiel <uuid> --from=/mnt/kopie2/beispiel/ocfl --from=/mnt/kopie3/beispiel/ocfl --operator=<name> --confirm
```

Genommen wird die erste Kopie, die gegen ihr Inventar und mit `ocfl-py` gültig ist, beim selben Stand (Version) steht wie der Index und denselben Master enthält; ist das Inventar des beschädigten Objekts noch intakt, muss die Kopie auch dasselbe Inventar haben. Eine Kopie mit älterem Stand wird abgelehnt, denn mit ihr gingen die Versionen seither verloren. Ohne `--confirm` sagt der Befehl nur, welche Kopie er nähme. Mit `--confirm` legt er die Kopie in `work/repair/` bereit, prüft sie dort noch einmal, verschiebt das beschädigte Objekt nach `work/quarantine/<uuid>-<zeit>` und setzt die Kopie an seine Stelle. Dann hält ein Ereignis `recovery` in einer neuen Version fest, aus welcher Kopie, wohin das beschädigte Objekt ging und wer repariert hat. Ein gesundes Objekt lässt der Befehl, wie es ist. Wann die Quarantäne geleert wird, ist noch nicht entschieden.
