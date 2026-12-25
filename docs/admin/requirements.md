# Serveranforderungen

Diese Seite nennt, was ein Server für Anton mitbringen muss. Sie richtet sich an die IT einer Institution, die Anton auf einem eigenen Server betreibt ([Anton on premises](../faq/anton_on_premises.md)). Bei [Anton as a Service](../faq/anton_as_service.md) stellt k & r den Server.

Anton ist eine [Laravel](https://laravel.com/)-13-Anwendung in PHP. Die Tabellen unterscheiden zwischen dem, was zwingend ist, und dem, wovon nur eine einzelne Funktion abhängt.

## Grundlage

| Baustein | Anforderung |
|---|---|
| Betriebssystem | Linux. [Ubuntu](https://ubuntu.com/) LTS ab 24.04 oder [Debian](https://www.debian.org/) 13 für neue Server[^OS]; Anton as a Service läuft auf Ubuntu 24.04 |
| [PHP](https://www.php.net/) | **8.4** oder **8.5**, 64 Bit, als PHP-FPM und für die Kommandozeile |
| [MySQL](https://www.mysql.com/de/) oder [MariaDB](https://mariadb.org/) | MySQL **8.0** oder neuer (Vorgabe) oder MariaDB **10.11** oder neuer |
| [Apache](https://httpd.apache.org/) | 2.4 mit PHP-FPM, `mod_rewrite`, `mod_proxy_fcgi`, `mod_ssl` und `mod_headers`; `AllowOverride All` für das Verzeichnis `public`, weil Anton eine `.htaccess` mitbringt |
| TLS-Zertifikat | für jeden Hostnamen. k & r richtet Anton nur über HTTPS ein; die Anmeldung mit Passkeys setzt HTTPS voraus |
| [Supervisor](https://supervisord.org/) | ein dauernd laufender Prozess je Archiv für die [Hintergrundverarbeitung](#hintergrundverarbeitung) |
| Cron | für die [wiederkehrenden Aufgaben](#wiederkehrende-aufgaben) |
| [Composer](https://getcomposer.org) 2, [Git](https://git-scm.com/) | für Installation und Aktualisierung |
| SSH-Zugang für k & r | Installation und Updates macht auch on premises k & r |
| E-Mail-Versand | ein SMTP-Konto oder ein lokaler Mailserver, für Passwort-Mails, Berichte und Fehlermeldungen |

Node.js braucht der Server nicht: Die gebauten Skripte und Stylesheets liegen dem Code bei.

!!! note "MariaDB"
    MariaDB ist für Neuinstallationen vorgesehen und wird mit `DB_CONNECTION=mariadb` gewählt. Ein bestehendes Archiv lässt sich nicht mit einem Dump von MySQL auf MariaDB umziehen: Die beiden behandeln die Achsenreihenfolge von Geokoordinaten unterschiedlich, und alle Orte lägen danach falsch. PostgreSQL unterstützt Anton nicht.

## Prozessor, Arbeitsspeicher und Speicherplatz

Für einen neuen Server setzt k & r mindestens **4 vCPU und 8 GB RAM** an. Mehrere Archive auf einem Server, grosse Bilder und viele Videos brauchen mehr. Zwei Posten fallen besonders ins Gewicht:

- Einzelne Importe, Exporte und Hintergrundaufträge dürfen bis zu 4 GB Arbeitsspeicher belegen; Anton setzt diese Grenze selbst.
- Die [Virenprüfung](#optional) hält ihre Signaturen im Arbeitsspeicher und belegt dafür 1,5 bis 2 GB.

Der Speicherplatz richtet sich nach dem Bestand. Zu rechnen ist mit den Mastern, den Ableitungen (Nutzungskopien und Vorschaubilder), den Datenbank-Dumps und freiem Platz für laufende Arbeiten: Ein Importpaket liegt während des Imports zusätzlich entpackt auf der Platte, und die Virenprüfung schreibt jede Datei zuerst nach `/tmp`.

Die Daten eines Archivs liegen in einem eigenen Verzeichnis, das ausserhalb des Programmcodes liegen kann (`CUSTOMER_PATH`, siehe [Installation](installation.md)). Webserver und Hintergrundprozess müssen beide darin schreiben können. Was zu sichern ist, steht unter [Sicherung und Wiederherstellung](restore.md).

## PHP

### Extensions

Zwingend sind:

- cURL, Ctype, DOM, Exif, Fileinfo, GD, Iconv, **Imagick**, Intl, JSON, Mbstring, OpenSSL
- PDO mit MySQL-Treiber (`pdo_mysql`), auch für MariaDB
- SimpleXML, Tokenizer, XML, XMLReader, XMLWriter, Zip, Zlib

Empfohlen sind OPcache (Geschwindigkeit) und PCNTL (Zeitgrenzen für Hintergrundaufträge). Auf Ubuntu und Debian ist ein grosser Teil davon schon in PHP enthalten; dazu kommen diese Pakete:

```bash
apt install php8.4-{fpm,cli,mysql,xml,mbstring,curl,zip,gd,intl,opcache} php-imagick
```

Debian 13 bringt PHP 8.4 selbst mit. Für Ubuntu 24.04 kommt es aus einer zusätzlichen Paketquelle ([packages.sury.org](https://packages.sury.org/php/)); dort heisst das letzte Paket `php8.4-imagick`.

!!! important "Imagick und ImageMagick"
    Anton braucht beides. Die **PHP-Extension** Imagick rechnet Logo, Favicons und Wasserzeichen; ohne sie bricht `composer install` ab. Nutzungskopien und Vorschaubilder von Bildern erzeugt das **Programm** ImageMagick auf der Kommandozeile.

### Grenzwerte

Die Vorgaben von PHP sind für ein Archiv zu klein: Sie lassen nur Uploads bis 2 MB zu. Eine Datei wird immer in einer einzigen Anfrage hochgeladen, die Grenzen müssen also zur grössten Datei passen. k & r richtet neue Server so ein:

| Wert (PHP-FPM) | Einstellung |
|---|---|
| `upload_max_filesize`, `post_max_size` | `5000M` |
| `memory_limit` | `1024M` |
| `max_execution_time` | `600` |
| `max_input_time` | `900` |
| `max_input_vars` | `5000` |
| `request_terminate_timeout` (FPM-Pool) | `600` |

Für ein einzelnes Archiv lässt sich die Upload-Grösse mit `MAX_UPLOAD_MB` in der `.env` enger fassen.

Anton startet externe Programme. `exec`, `shell_exec` und `proc_open` dürfen darum nicht über `disable_functions` gesperrt sein.

## Hintergrundverarbeitung {#hintergrundverarbeitung}

Konversionen, Formaterkennung, Importe und Exporte laufen als Hintergrundaufträge. Die Aufträge liegen in der Datenbank, und je Archiv arbeitet sie ein eigener Prozess der Reihe nach ab. Supervisor hält diese Prozesse am Laufen; die Konfiguration steht unter [Installation](installation.md#configure-supervisor).

!!! warning "Ohne Hintergrundprozess steht die Verarbeitung still"
    Läuft der Prozess nicht, bleibt Anton erreichbar, aber die Aufträge stauen sich, ohne dass eine Fehlermeldung erscheint. Der Reiter **Supervisor** im [Anton Doctor](doctor.md) zeigt den Zustand.

Wo sich Supervisor nicht installieren lässt, kann ein Cronjob die Warteschlange alle paar Minuten abarbeiten (`queue:work --stop-when-empty`). Das genügt nur, wo wenig verarbeitet wird: Vorschaubilder und Importe warten dann bis zum nächsten Lauf.

## Wiederkehrende Aufgaben {#wiederkehrende-aufgaben}

Anton richtet keine Cronjobs ein. Jede Aufgabe bekommt je Archiv einen eigenen Eintrag. Welche nötig sind und wie oft sie laufen, hängt vom Archiv ab; üblich sind:

| Befehl | Aufgabe |
|---|---|
| `anton:backup` | Dump der Datenbank |
| `anton:prune-cache` | abgelaufene Einträge aus dem Cache in der Datenbank löschen |
| `anton:sips-prune` | entpackte Importpakete und verlassene Uploads aufräumen |
| `anton:review-logs` | Sicherheits- und Bestandsprotokoll durchsehen |
| `anton:sitemap` | Sitemap für Suchmaschinen, bei öffentlichen Archiven |
| `anton:doctor` | Bericht über den Zustand der Installation |
| `media:snapshot --verify` | Prüfsummen der Master nachrechnen |
| `media:identify`, `media:validate-formats`, `media:watch-formats` | Formate erkennen, prüfen und ihr Risiko bewerten |
| `media:virus-scan` | Bestand auf Viren prüfen, wenn ClamAV eingerichtet ist |
| `media:derivatives --backfill` | fehlende Nutzungskopien und Vorschaubilder nachholen |
| `typesense:update-release` | Freigaben zum Jahreswechsel im Suchindex nachführen, wenn Typesense eingerichtet ist |

Die Befehle beschreibt die [Befehlsreferenz](console-commands.md).

## Programme

Anton ruft externe Programme auf und sucht sie im `PATH`. Fehlt eines, fallen die zugehörigen Verarbeitungsschritte aus, oft ohne Meldung in der Oberfläche. Der Reiter **Binaries** im [Anton Doctor](doctor.md) prüft, ob die Programme dieser Tabelle vorhanden sind.

| Programm | Wofür |
|---|---|
| [ImageMagick](https://imagemagick.org/) 7 (`magick`) oder 6 (`convert`, `identify`) | Nutzungskopien und Vorschaubilder von Bildern, Formatprüfung. Für HEIC, JPEG 2000 und Kamera-RAW muss es mit libheif, OpenJPEG und LibRaw gebaut sein. |
| [Ghostscript](https://www.ghostscript.com/) (`gs`) | Nutzungskopien von PDF |
| [Poppler](https://poppler.freedesktop.org/) (`pdftotext`, `pdftoppm`, `pdfinfo`, `pdftocairo`, `pdffonts`, `pdfimages`; Paket `poppler-utils`) | Volltext, Vorschaubild, Seitenzahl und Prüfung von PDF |
| [FFmpeg](https://www.ffmpeg.org/) (`ffmpeg`, `ffprobe`) | Nutzungskopien und technische Metadaten von Audio und Video |
| [Siegfried](https://www.itforarchivists.com/siegfried) (`sf`) | Formaterkennung nach PRONOM und damit die Risikobewertung im [Preservation Planning](preservation-planning.md). Fehlt es, gelingt der Upload, aber die PRONOM-ID bleibt leer. Als Ersatz nutzt Anton [Fido](https://github.com/openpreserve/fido), wenn es installiert ist. |
| [Tesseract](https://github.com/tesseract-ocr/tesseract) | Texterkennung. OCRmyPDF (siehe [Optional](#optional)) ruft es auf. Vorgabe sind die Sprachpakete `deu`, `eng`, `fra` und `ita`. |
| [img2pdf](https://gitlab.mister-muffin.de/josch/img2pdf) | Bilder zu einem PDF zusammenfassen |
| `mysql`, `mysqldump` | Sicherung und Wiederherstellung |
| `zip`, `unzip`, `tar`, `gzip` | Importpakete entpacken, Exporte packen |
| `awk`, `du`, `git` | Betrieb und Diagnose |

`zip`, `tar`, `gzip` und einzelne Poppler-Programme prüft der Doctor nicht.

!!! note "Siegfried installieren"
    Siegfried ist weder bei Ubuntu noch bei Debian im Paketbestand. Es gibt eine Paketquelle von itforarchivists.com; das Programm lässt sich auch als einzelne Datei zusammen mit der Signaturdatei ablegen. Neue PRONOM-Signaturen holt `sf -update`. Eine veraltete Signaturdatei erkennt weniger Formate, ohne zu scheitern.

## Optional

Anton läuft ohne diese Software. Es fehlt dann jeweils die genannte Funktion.

| Software | Funktion, die davon abhängt |
|---|---|
| [OCRmyPDF](https://ocrmypdf.readthedocs.io/) | Texterkennung in PDF und Bildern beim Hinzufügen |
| [qpdf](https://qpdf.sourceforge.io/) | Schnelle Prüfung von PDF; ohne qpdf prüft Anton mit `pdftocairo`, das länger braucht |
| libtiff (`tiffinfo`, `tiffcp`; Paket `libtiff-tools`) | Prüfung von TIFF; ohne `tiffinfo` vermerkt Anton jedes TIFF als nicht geprüft. `tiffcp` braucht die Regel zur verlustfreien Kompression, siehe [Format Policy](preservation.md#regeln-fuer-dateien). |
| [ExifTool](https://exiftool.org/) | Vergleich der eingebetteten Metadaten, wenn ein Master ersetzt wird; ebenfalls nötig für die Kompression von TIFF |
| [veraPDF](https://verapdf.org/) (benötigt Java) | Prüfung von PDF, die sich als PDF/A ausgeben, und die [Migration von PDF/X nach PDF/A-2b](formate-pdf.md#pdfx) |
| [MuPDF](https://mupdf.com/) (`mutool`) | Zweitprüfung bei JPEG 2000 in PDF; ohne `mutool` gibt es mehr Warnungen |
| [LibreOffice](https://www.libreoffice.org/) (`soffice`; Pakete `libreoffice-writer-nogui`, `libreoffice-impress-nogui`, `libreoffice-calc-nogui`) | PDF-Nutzungskopie und Vorschaubild von Textdokumenten und Präsentationen (ODT, DOCX, DOC, RTF, ODP, PPTX, PPT) sowie die Prüfung von DOC, XLS und PPT. Ohne LibreOffice bleibt ein solches Dokument ein Download unter «Weitere Dateien». Die Kopie ist eine Ansicht: Schriften, Seitenumbrüche und Tabellen können vom Original abweichen. |
| [ClamAV](https://www.clamav.net/) (`clamd`, `freshclam`) | [Virenprüfung](preservation.md#prufungen-bei-jeder-ubernahme) jeder Datei bei der Übernahme und des Bestands. Anton spricht `clamd` über einen Socket an und prüft erst, wenn `VIRUS_SCAN_ENABLED=true` gesetzt ist. |
| [Typesense](https://typesense.org/) | Die [schnelle Suche](typesense.md) und die Galerie V2. Die klassische Volltextsuche und Galerie funktionieren ohne. |
| LuaLaTeX mit `latexmk` ([TeX Live](https://tug.org/texlive/)) | Findbuch als gesetztes PDF mit `anton:latex` |
| Apache-Modul `mod_xsendfile` | Der Webserver liefert Mediendateien selbst aus und entlastet PHP (`MEDIA_X_SENDFILE=true`) |

Auf Ubuntu und Debian kommen die meisten Programme aus dem Paketbestand der Distribution. Für Siegfried, veraPDF und Typesense gibt es dort keine Pakete.

## Netzwerk

Von aussen muss der Webserver über HTTPS erreichbar sein, dazu SSH für k & r. Datenbank, Typesense und ClamAV brauchen keinen Zugang von aussen.

Nach aussen baut der Server je nach genutzten Funktionen diese Verbindungen auf:

| Ziel | Zweck |
|---|---|
| Mailserver | E-Mail-Versand |
| Quellcode-Server von k & r, GitHub, packagist.org | Installation und Updates |
| lobid.org (GND), Wikidata, GeoNames, Metagrid, IdRef, Dodis, ortsnamen.ch, Idiotikon | Normdaten suchen und verknüpfen |
| Have I Been Pwned | neue Passwörter gegen bekannte Lecks prüfen; übertragen werden nur die ersten fünf Zeichen des Hashwerts (`PASSWORD_CHECK_BREACHED`) |
| archives.gov | Risikotabelle der NARA (`NARA_DOWNLOAD`) |
| itforarchivists.com, database.clamav.net | Signaturen für Siegfried und ClamAV |
| KI-Anbieter | [KI-Erschliessung](ai-cataloging.md), wenn eingeschaltet |
| [DIMAG](inge.md) oder S3-Speicher | Ablage der Master ausserhalb des Servers, wenn eingerichtet |

Anton läuft auch auf einem Server ohne Internetzugang. Die Normdatensuche und die KI-Erschliessung stehen dort nicht zur Verfügung, `PASSWORD_CHECK_BREACHED` und `NARA_DOWNLOAD` gehören auf `false`, und Programmcode und Signaturen müssen auf einem anderen Weg auf den Server kommen. Das ist vor der Installation mit k & r abzusprechen.

[^OS]: Anton läuft auch auf Ubuntu 22.04 und auf AlmaLinux. Paketnamen und Paketquellen weichen auf AlmaLinux ab. Massgeblich ist, dass PHP 8.4 oder 8.5 und die genannten Programme zur Verfügung stehen.
