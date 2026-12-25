# Server requirements

This page lists what a server needs in order to run Anton. It is written for the IT of an institution that runs Anton on its own server ([Anton on premises](../faq/anton_on_premises.md)). With [Anton as a Service](../faq/anton_as_service.md), k & r provides the server.

Anton is a [Laravel](https://laravel.com/) 13 application written in PHP. The tables distinguish between what is mandatory and what only a single function depends on.

## Foundation

| Component | Requirement |
|---|---|
| Operating system | Linux. [Ubuntu](https://ubuntu.com/) LTS from 24.04 or [Debian](https://www.debian.org/) 13 for new servers[^OS]; Anton as a Service runs on Ubuntu 24.04 |
| [PHP](https://www.php.net/) | **8.4** or **8.5**, 64-bit, as PHP-FPM and for the command line |
| [MySQL](https://www.mysql.com/) or [MariaDB](https://mariadb.org/) | MySQL **8.0** or newer (default) or MariaDB **10.11** or newer |
| [Apache](https://httpd.apache.org/) | 2.4 with PHP-FPM, `mod_rewrite`, `mod_proxy_fcgi`, `mod_ssl` and `mod_headers`; `AllowOverride All` for the `public` directory, because Anton ships an `.htaccess` |
| TLS certificate | for every host name. k & r sets Anton up over HTTPS only; signing in with passkeys requires HTTPS |
| [Supervisor](https://supervisord.org/) | one permanently running process per archive for [background processing](#hintergrundverarbeitung) |
| Cron | for the [recurring tasks](#wiederkehrende-aufgaben) |
| [Composer](https://getcomposer.org) 2, [Git](https://git-scm.com/) | for installation and updates |
| SSH access for k & r | on premises too, k & r carries out installation and updates |
| Email dispatch | an SMTP account or a local mail server, for password emails, reports and error messages |

The server does not need Node.js: the built scripts and stylesheets come with the code.

!!! note "MariaDB"
    MariaDB is intended for new installations and is selected with `DB_CONNECTION=mariadb`. An existing archive cannot be moved from MySQL to MariaDB with a dump: the two handle the axis order of geocoordinates differently, and every place would be wrong afterwards. Anton does not support PostgreSQL.

## Processor, memory and disk space

For a new server, k & r plans at least **4 vCPUs and 8 GB of RAM**. Several archives on one server, large images and many videos need more. Two items weigh particularly heavily:

- Individual imports, exports and background jobs may use up to 4 GB of memory; Anton sets this limit itself.
- The [virus check](#optional) keeps its signatures in memory and takes 1.5 to 2 GB for them.

Disk space depends on the holdings. Allow for the masters, the derivatives (access copies and thumbnails), the database dumps and free space for work in progress: during an import, an import package is additionally held unpacked on disk, and the virus check first writes every file to `/tmp`.

The data of an archive is kept in a directory of its own, which can be outside the program code (`CUSTOMER_PATH`, see [Installation](installation.md)). The web server and the background process must both be able to write to it. What needs backing up is described under [Backup and restore](restore.md).

## PHP

### Extensions

Mandatory:

- cURL, Ctype, DOM, Exif, Fileinfo, GD, Iconv, **Imagick**, Intl, JSON, Mbstring, OpenSSL
- PDO with the MySQL driver (`pdo_mysql`), for MariaDB too
- SimpleXML, Tokenizer, XML, XMLReader, XMLWriter, Zip, Zlib

Recommended: OPcache (speed) and PCNTL (time limits for background jobs). On Ubuntu and Debian many of these are already part of PHP; the following packages are needed in addition:

```bash
apt install php8.4-{fpm,cli,mysql,xml,mbstring,curl,zip,gd,intl,opcache} php-imagick
```

Debian 13 ships PHP 8.4 itself. For Ubuntu 24.04 it comes from an additional package source ([packages.sury.org](https://packages.sury.org/php/)); there the last package is called `php8.4-imagick`.

!!! important "Imagick and ImageMagick"
    Anton needs both. The **PHP extension** Imagick renders the logo, favicons and watermarks; without it, `composer install` aborts. Access copies and thumbnails of images are produced by the **program** ImageMagick on the command line.

### Limits

PHP's defaults are too small for an archive: they allow uploads of up to 2 MB only. A file is always uploaded in a single request, so the limits must fit the largest file. k & r sets up new servers as follows:

| Value (PHP-FPM) | Setting |
|---|---|
| `upload_max_filesize`, `post_max_size` | `5000M` |
| `memory_limit` | `1024M` |
| `max_execution_time` | `600` |
| `max_input_time` | `900` |
| `max_input_vars` | `5000` |
| `request_terminate_timeout` (FPM pool) | `600` |

For an individual archive, the upload size can be restricted further with `MAX_UPLOAD_MB` in the `.env`.

Anton starts external programs. `exec`, `shell_exec` and `proc_open` must therefore not be blocked through `disable_functions`.

## Background processing {#hintergrundverarbeitung}

Conversions, format identification, imports and exports run as background jobs. The jobs are held in the database, and one process per archive works through them in order. Supervisor keeps these processes running; the configuration is described under [Installation](installation.md#configure-supervisor).

!!! warning "Without the background process, processing stands still"
    If the process is not running, Anton remains reachable, but the jobs pile up without any error message appearing. The **Supervisor** tab in [Anton Doctor](doctor.md) shows the state.

Where Supervisor cannot be installed, a cron job can work through the queue every few minutes (`queue:work --stop-when-empty`). This is only sufficient where little is processed: thumbnails and imports then wait until the next run.

## Recurring tasks {#wiederkehrende-aufgaben}

Anton does not set up any cron jobs. Each task gets its own entry per archive. Which ones are needed and how often they run depends on the archive; the usual ones are:

| Command | Task |
|---|---|
| `anton:backup` | database dump |
| `anton:prune-cache` | delete expired entries from the cache in the database |
| `anton:sips-prune` | clear away unpacked import packages and abandoned uploads |
| `anton:review-logs` | look through the security log and the holdings log |
| `anton:sitemap` | sitemap for search engines, for public archives |
| `anton:doctor` | report on the state of the installation |
| `media:snapshot --verify` | recalculate the checksums of the masters |
| `media:identify`, `media:validate-formats`, `media:watch-formats` | identify and validate formats and assess their risk |
| `media:virus-scan` | check the holdings for viruses, if ClamAV is set up |
| `media:derivatives --backfill` | produce missing access copies and thumbnails |
| `typesense:update-release` | update releases in the search index at the turn of the year, if Typesense is set up |

The commands are described in the [command reference](console-commands.md).

## Programs

Anton calls external programs and looks for them in the `PATH`. If one is missing, the corresponding processing steps do not take place, often without a message in the interface. The **Binaries** tab in [Anton Doctor](doctor.md) checks whether the programs in this table are present.

| Program | Purpose |
|---|---|
| [ImageMagick](https://imagemagick.org/) 7 (`magick`) or 6 (`convert`, `identify`) | Access copies and thumbnails of images, format validation. For HEIC, JPEG 2000 and camera raw it must be built with libheif, OpenJPEG and LibRaw. |
| [Ghostscript](https://www.ghostscript.com/) (`gs`) | Access copies of PDFs |
| [Poppler](https://poppler.freedesktop.org/) (`pdftotext`, `pdftoppm`, `pdfinfo`, `pdftocairo`, `pdffonts`, `pdfimages`; package `poppler-utils`) | Full text, thumbnail, page count and validation of PDFs |
| [FFmpeg](https://www.ffmpeg.org/) (`ffmpeg`, `ffprobe`) | Access copies and technical metadata of audio and video |
| [Siegfried](https://www.itforarchivists.com/siegfried) (`sf`) | Format identification via PRONOM and thus the risk assessment in [preservation planning](preservation-planning.md). If it is missing, uploads succeed but the PRONOM ID stays empty. Anton uses [Fido](https://github.com/openpreserve/fido) instead if it is installed. |
| [Tesseract](https://github.com/tesseract-ocr/tesseract) | Text recognition. It is called by OCRmyPDF (see [Optional](#optional)). The default language packs are `deu`, `eng`, `fra` and `ita`. |
| [img2pdf](https://gitlab.mister-muffin.de/josch/img2pdf) | Combining images into a PDF |
| `mysql`, `mysqldump` | Backup and restoration |
| `zip`, `unzip`, `tar`, `gzip` | Unpacking import packages, packing exports |
| `awk`, `du`, `git` | Operation and diagnostics |

The Doctor does not check `zip`, `tar`, `gzip` and some of the Poppler programs.

!!! note "Installing Siegfried"
    Siegfried is in neither the Ubuntu nor the Debian package archive. itforarchivists.com offers a package source; the program can also be installed as a single file together with the signature file. `sf -update` fetches new PRONOM signatures. An outdated signature file identifies fewer formats without failing.

## Optional

Anton runs without this software. In each case the function named is then missing.

| Software | Function that depends on it |
|---|---|
| [OCRmyPDF](https://ocrmypdf.readthedocs.io/) | Text recognition in PDFs and images when they are added |
| [qpdf](https://qpdf.sourceforge.io/) | Quick validation of PDFs; without qpdf Anton checks with `pdftocairo`, which takes longer |
| libtiff (`tiffinfo`, `tiffcp`; package `libtiff-tools`) | Validation of TIFF; without `tiffinfo` Anton records every TIFF as not validated. `tiffcp` is needed by the rule for lossless compression, see [Format Policy](preservation.md#regeln-fuer-dateien). |
| [ExifTool](https://exiftool.org/) | Comparison of the embedded metadata when a master is replaced; also needed for compressing TIFF |
| [veraPDF](https://verapdf.org/) (requires Java) | Validation of PDFs that claim to be PDF/A, and the [migration from PDF/X to PDF/A-2b](formate-pdf.md#pdfx) |
| [MuPDF](https://mupdf.com/) (`mutool`) | Second check of JPEG 2000 in PDFs; without `mutool` there are more warnings |
| [LibreOffice](https://www.libreoffice.org/) (`soffice`; packages `libreoffice-writer-nogui`, `libreoffice-impress-nogui`, `libreoffice-calc-nogui`) | PDF access copy and thumbnail of word processing documents and presentations (ODT, DOCX, DOC, RTF, ODP, PPTX, PPT), and the validation of DOC, XLS and PPT. Without LibreOffice such a document stays a download under "Other files". The copy is a view: fonts, page breaks and tables may differ from the original. |
| [ClamAV](https://www.clamav.net/) (`clamd`, `freshclam`) | [Virus check](preservation.md#prufungen-bei-jeder-ubernahme) of every file at ingest and of the holdings. Anton talks to `clamd` over a socket and only checks once `VIRUS_SCAN_ENABLED=true` is set. |
| [Typesense](https://typesense.org/) | The [instant search](typesense.md) and gallery V2. The classic full-text search and gallery work without it. |
| LuaLaTeX with `latexmk` ([TeX Live](https://tug.org/texlive/)) | Finding aid as a typeset PDF with `anton:latex` |
| Apache module `mod_xsendfile` | The web server delivers media files itself and takes load off PHP (`MEDIA_X_SENDFILE=true`) |

On Ubuntu and Debian most of these programs come from the distribution's package archive. It has no packages for Siegfried, veraPDF and Typesense.

## Network

From outside, the web server must be reachable over HTTPS, and SSH for k & r. The database, Typesense and ClamAV need no access from outside.

Depending on the functions in use, the server opens these outbound connections:

| Destination | Purpose |
|---|---|
| Mail server | Email dispatch |
| k & r's source code server, GitHub, packagist.org | Installation and updates |
| lobid.org (GND), Wikidata, GeoNames, Metagrid, IdRef, Dodis, ortsnamen.ch, Idiotikon | Finding and linking authority data |
| Have I Been Pwned | Checking new passwords against known leaks; only the first five characters of the hash are transmitted (`PASSWORD_CHECK_BREACHED`) |
| archives.gov | NARA's risk table (`NARA_DOWNLOAD`) |
| itforarchivists.com, database.clamav.net | Signatures for Siegfried and ClamAV |
| AI providers | [AI cataloguing](ai-cataloging.md), if switched on |
| [DIMAG](inge.md) or S3 storage | Keeping the masters outside the server, if set up |

Anton also runs on a server without internet access. Authority data search and AI cataloguing are not available there, `PASSWORD_CHECK_BREACHED` and `NARA_DOWNLOAD` should be set to `false`, and program code and signatures have to reach the server in another way. This should be agreed with k & r before installation.

[^OS]: Anton also runs on Ubuntu 22.04 and on AlmaLinux. On AlmaLinux, package names and package sources differ. What matters is that PHP 8.4 or 8.5 and the programs listed are available.
