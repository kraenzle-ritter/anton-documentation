# Console commands

Anton's commands are [Laravel commands](https://laravel.com/docs/artisan) and are
called via `artisan`.

This page describes the commands most important in operation, with context. A
**complete, automatically generated list** of all commands is at the end under
[Complete reference](#vollstandige-referenz).

The commands of Lotte, the digital archive service beside Anton, are in a [command reference](../lotte/commands.md) of their own.

## Basics

Most commands expect an environment to be specified, that is, a customer slug:

```bash
php artisan anton:command --env=besenval
```

Anton commands only output something on `stdout` when the verbosity is
increased: `-v` shows `info` messages, `-vv` additionally `debug` messages.
Without a flag they run silently. Errors and warnings always go to `stderr`
([ottosmops/consoleoutput](https://github.com/ottosmops/consoleoutput)).

For a cron job this means: no output and exit code 0 is the normal case, not a
run that did not happen. If you need evidence in the log, call the command
with `-v`.

!!! warning "Back up before writing commands"
    Commands that write to the database — repairs, merges, reset — should never
    run unsecured on a production archive. First
    [`anton:backup`](#sicherung-und-wiederherstellung), then act.

## Installation and updating

| Command | Purpose |
|---|---|
| `anton:install --env=<slug>` | Set up a new installation from a `.env` file |
| `anton:customdir` | Create the customer directory including subfolders (see [installation](installation.md)) |
| `anton:update --env=<slug>` | Update to the latest stable version — runs migrations and seeders without overwriting labels |
| `anton:setting` / `anton:home` | Read or set a setting or a home page entry |
| **`matomo --env=<slug>`**{#matomo} | Register the tenant with Matomo: site, a user with view access to it, and a token, and write the two settings `analytics_id` and `analytics_auth_token` (see [installation](installation.en.md#integrating-matomo)) |

## Backup and restoration {#sicherung-und-wiederherstellung}

**`anton:backup`** creates a database dump. Without `--target-dir` it ends up in
the customer directory (`db_backup`). For rotating backups, `--hourly`,
`--weekly`, `--monthly`, `--yearly` prepare the file names (e.g.
`00_backup_besenval-daily-19.sql.gz`); `--file` specifies a name of your own.

```bash
php artisan anton:backup --env=besenval
```

!!! note "The database only"
    `anton:backup` does **not** back up media files. A complete backup concept is
    covered by [backup and restoration](restore.md); what each backup contains is
    shown by the [export matrix](export-matrix.md).

**`anton:restore`** restores the most recent backup by default.
**`anton:reset`** resets an installation (database and assets) to a defined
state — the basis of the test archive that is reset daily.

## Media and integrity

**`media:check`**{#mediacheck} checks the consistency between the Anton
database, the local file system, Inge and DIMAG. Six check levels, individually
or combined:

```bash
php artisan media:check --levels=1,5,6 --env=besenval -vv
```

```
    --levels=               Check levels (1-6), comma-separated
    --sip=                  Only media of a particular SIP (AntonObject ID)
    --fix-cloud-status      Repairs cloud_status in the DB (level 5)
    --delete-local-masters  Deletes local masters after cloud verification (level 5)
    --delete-from-system    Deletes file system entries without a DB counterpart (level 3)
    --delete-from-inge      Deletes orphans from Inge/DIMAG (level 6)
```

Level 4 verifies the **checksum** of every file against the database (SHA-512
where available, MD5 otherwise) — the actual fixity check, with the same logic
as `media:snapshot --verify`. On DIMAG installations it is skipped (the masters are held
there). For details see [Inge and DIMAG](inge.md) and
[digital archive](preservation.md#integritat-prufen).

**`media:snapshot`**{#mediasnapshot} combines two jobs in one pass:

- **Lists of the reference checksums** of all media from the database, without
  reading a file: `<date>.sha512` and `<date>.md5`, checkable with
  `sha512sum -c` or `md5sum -c`. With `--git` they go into a local Git
  repository; its history shows when a reference changed. A switch from MD5 to
  SHA-512 appears as `UPGRADED`, not `CHANGED`.
- **Checking the files** against their reference, like `media:check --levels=4`:
  all with `--verify`, or with `--oldest=N` the N checked longest ago — so a
  nightly run walks through the whole holding over time. Every check is an
  event [`media:repair`](#mediarepair) builds on; findings go to
  `logs/findings_<date>.txt`, and the command then exits with 1.

```bash
php artisan media:snapshot --env=besenval --oldest=2000 --git
```

Every run leaves a line in `logs/runs.log`, even when nothing changed. A medium
without a reference checksum is reported, not given one from today's file.
Anton does not run the command by itself; it is set up per installation as a
cron job.

**`media:checksum`**{#mediachecksum} computes SHA-512 for media that have none
yet (uploaded before version 0.98). Every file is read once and first checked
against its stored MD5: if it deviates, that is an integrity finding and no
SHA-512 is stored from the file. Local masters only; an interrupted run carries
on at the next call. `--dry-run` only compares, `--limit` and `--ids` narrow it
down.

**`media:repair`**{#mediarepair} brings media whose integrity check failed back
from the local backup: the first version whose checksum matches the reference
replaces the file; the damaged version goes to quarantine.

```bash
php artisan media:repair --env=besenval --dry-run
```

```
    --from=     Backup root (default: MEDIA_REPAIR_BACKUP_ROOT)
    --dry-run   Only report
    --max=      Repair nothing if there are more findings (default 10)
    --ids=      Only these media
```

Exit 0: nothing to do or all repaired; 1: not repairable or threshold exceeded
(then nothing was repaired); 2: backup missing, empty or writable. Setup see
[Installation](installation.md#selbstreparatur-aus-der-lokalen-sicherung),
procedure see [digital archive](preservation.md#wenn-die-prufung-anschlagt).

**`media:identify`**{#mediaidentify} determines the file format
(Siegfried/Fido → PRONOM ID) and derives the NARA risk assessment from it. With
new uploads this runs automatically; the command serves to supply the data
retrospectively for existing holdings. Without `--force`, only media without
identification data; with `--force` it identifies media again that are
identified already and records the previous PRONOM ID in the event.
`--oldest=N` takes the N media identified longest ago, those without an
identification event first: a nightly run with a fixed portion thus works
through the whole holding, picks up where it stopped and later identifies again
with newer signatures. For the evaluation see
[preservation planning](preservation-planning.md).
Where the master is only in DIMAG or S3, the command skips the medium and says
at the start how many there are; with `--from-cloud` it fetches such masters
temporarily, checks the checksum and deletes the copy afterwards. This puts load
on INGE — run it at a quiet time.

**`media:validate-formats`**{#mediavalidate-formats} checks the media of the
holdings with the tool for their format: PDF with qpdf and pdftocairo (plus
veraPDF for a claimed PDF/A, if installed), TIFF with `tiffinfo -D`, other images
with ImageMagick, audio and video with a full ffmpeg decode; text, office
documents and packages by their structure (encoding, CSV, XML and JSON; OOXML
and ODF as ZIP, DOC, XLS and PPT with LibreOffice; ZIP, TAR and GZ with their
own checksums). A shorter form of
the same check already runs at ingest. Every result is recorded as an event on
the medium (valid, invalid, not checked), as are contradictions between
extension, format and PRONOM ID and, for PDF, preservation risks (fonts not
embedded, encryption, JavaScript, references outside the file). `--oldest=N` takes the N media checked
longest ago — so the holdings are worked through in portions at night, as with
[`media:snapshot`](#mediasnapshot). `--from-cloud` as above. Exit 1 when
invalid files were found.

```bash
php artisan media:validate-formats --env=besenval --oldest=500
```

**`media:watch-formats`**{#mediawatch-formats} watches the formats for
obsolescence (anton#675). When the NARA table differs from the one of the last
run (compared by its SHA-256), it assesses every format of the holdings again
and records a `risk-assessment` event with the old and the new value at each
medium whose rating changes; media without a rating are assessed in any case.
It compares the format names with PRONOM in the release `sf -version` names,
fetching that signature file once from The National Archives
(`PRONOM_DOWNLOAD=false` on servers without internet; then place the file in
`storage/app/pronom/`). `--dry-run` only says what would change, `--force`
assesses again also with an unchanged table. With the same table the run is
short; it belongs in a per-tenant cron in anton-ansible.

```bash
php artisan media:watch-formats --env=besenval
```

**`media:virus-scan`**{#mediavirus-scan} scans the masters and kept versions of
the holdings with ClamAV, against the latest signatures. Every file is scanned
at ingest anyway; the command reaches what came before clamd was set up, and
old files for which there are new signatures since. It moves nothing: a finding
is recorded as an event on the medium, written to the security log and
reported; the file stays where it is. `--oldest=N` takes the N scanned longest
ago, never scanned first; `--from-cloud` as above. If clamd does not answer in
time for a file, it is recorded as not checked and the run goes on;
`--timeout=` sets the wait for the run, otherwise `CLAMD_TIMEOUT` applies; it
grows with the size, by `VIRUS_SCAN_SECONDS_PER_GB` (240 s) per GB.
Masters over 512 MB (`VIRUS_SCAN_WHOLE_MAX_SIZE`) are scanned in overlapping
parts at once (`VIRUS_SCAN_PART_SIZE`, 256 MB; `VIRUS_SCAN_PART_OVERLAP`,
1 MB), smaller ones too where clamd stops at `MaxScanSize` or `MaxFileSize`,
and counted apart as «clean, scanned in parts».
Exit 1 on a finding, exit 2 when the virus check is off or clamd no longer
answers.

```bash
php artisan media:virus-scan --env=besenval --oldest=500
```

**`media:add`** attaches a medium to a record from the command line — useful
when a file is too large for the browser upload:

```bash
php artisan media:add file.jpg --env=besenval --id=123
```

**`media:check-names`**{#mediacheck-names} lists media whose file is not named after the reference code of their record. When someone changes a reference code, Anton renames the files itself; the command finds older deviations. `--fix` renames them after a confirmation and keeps the image numbers. Look through the list first and agree it with the archive: some names may come from an earlier rule for file names. Masters in the cloud or the digital archive are listed but not renamed. The command also lists file names and image numbers that several media of one record have; `--fix` does not rename these. (From the version after v0.140.2; until then an import on the command line gave a number twice when locked media hung at the record.)

```bash
php artisan media:check-names --env=besenval
php artisan media:check-names --env=besenval --fix
```

**`media:rename`**{#mediarename} renames all media of an archive: after the reference code with `--to-identifier`, after the original file name with `--to-original`. `--dry-run` only shows the names. A full run with `--to-original` turns `keep_original_filenames` on, so that new media keep their names too.

**`storage:audit`** checks local master files and SIP directories;
`--clean-sips` and `--clean-masters` tidy up.

**`format-policy:list`**{#format-policylist} shows the format rules Anton
applies when a file comes in: the default, this archive's switch, whether the
rule is in force and whether its tools are present on the server.
**`format-policy:enable`** and **`format-policy:disable`** switch a rule on or
off for one archive, regardless of its default:

```bash
php artisan format-policy:enable tiff_zip --env=gosteli
```

The first rule, `tiff_zip`, repacks TIFF files losslessly as Deflate with
predictor 2; it is off everywhere and does not apply to SIPs. The second,
`pdfx_pdfa2b`, turns PDF/X into PDF/A-2b and applies only to `media:migrate`. Admins can also
switch the rules in the interface, under
[Format Policy](preservation.md#regeln-fuer-dateien). Under the preservation mandate «Technical care» every switch, here
or in the interface, writes a new version of the
[strategy document](preservation-mandate.md#strategy-document), without a new confirmation.

**`format-policy:list --json`** tells for each rule what it acts on, what comes out and whether it applies when a file comes in. **`format-list:show`**{#format-listshow} shows the archive's [format list](formatliste.md). **`preservation:strategy`**{#preservationstrategy} shows the [preservation mandate](preservation-mandate.md) in force with its strategy; `--output=<file>` writes the document unchanged to a file. With `--json` all three answer as the [API](../api/index.md) does.

**`media:migrate`**{#mediamigrate} applies one of these rules to media already
in Anton — TIFF masters ingested as LZW before the rule existed, say. The rule
applies whether or not it is switched on for new files; repacking and
verification are exactly as at ingest.

```bash
php artisan media:migrate --env=gosteli --rule=tiff_zip --collection=image
php artisan media:migrate --env=gosteli --rule=tiff_zip --collection=image --write --limit=50
```

```
    --rule=              The rule (required)
    --ids=               Only these media
    --collection=        Only media of this collection
    --filename-pattern=  Only file names like this pattern, e.g. %.tif
    --limit=             At most this many media the rule applies to
    --discard-original   Discard the original instead of keeping it (only rules
                         that may replace it, e.g. tiff_zip)
    --probe              Try the rule on copies of the masters, report per
                         medium; changes nothing
    --report=            With --probe: write the report as CSV as well
    --request-approval   Ask the archive by mail to approve this measure;
                         changes nothing
    --approval=          With --write: the id of the confirmed approval
    --agreement=         With --write: where an agreement made outside Anton
                         is recorded, e.g. "mail of 02.11.2026"
    --write              Repack (without: report only)
```

**Only on a ground.** Since v0.118.0 `--write` runs only when something covers the measure (anton#807):

- the [preservation mandate](preservation-mandate.md) «Technical care». It covers a measure that keeps the original (or discards it, if the archive included that), leaves out excluded formats and fonds and holds only while the booked storage (`maximum_storage`) suffices. The additional storage is estimated as the size of the masters concerned when the original is kept;
- an order from the archive for exactly these media, asked for by mail with `--request-approval` and confirmed by a contact person (`--approval=<id>`). The request goes to the contacts for digital preservation, to the overall responsibility when the measure goes beyond the booked storage;
- an agreement made outside Anton, which the run names with `--agreement`.

Without a ground the command stops and changes nothing. Each event names the ground under `migration.authorization`; the [monthly report](protokolle.md) counts the measures per rule and ground.

Without `--write` the command only says how many media the rule would touch.
With `--write` it puts the result next to the master, verifies it, and swaps
file and checksums in one step; if anything fails, the old master stays. Every
repacked medium gets a `format-normalization` event (category `migration`) with
the tool versions and the checksums before and after. When the rule changes the
format, as `pdfx_pdfa2b` does (PDF/X → PDF/A-2b, [PDF](formate-pdf.md#pdfx)),
Anton identifies the format again afterwards and assesses it with NARA anew.

`--probe` applies the rule to copies of the masters and writes a line per
medium: would be taken, fails with a finding, size before and after, PRONOM ID
after; at the end it says how much room the kept originals need. The probe
writes no events and no versions and checks afterwards that every master is
unchanged. `--report=<file>` stores the same lines as CSV.

**The original stays.** It moves to the medium's `original/` folder and is kept and checked as a [kept original](preservation.md#behaltene-originale); what counts is the file as it was taken over. Only a rule that may replace the original discards it, and only with `--discard-original`: today `tiff_zip`, which verifies every pixel. A discarded original remains only in the local [backup](#sicherung-und-wiederherstellung) until its yearly snapshots rotate; its checksums are in the event. For any other rule the command refuses `--discard-original`. `--keep-original`, the way to keep it up to version 0.113, is still accepted and no longer changes anything.

Consequences worth knowing:

- While a `--write` run lasts, [`media:check --check-integrity`](#mediasnapshot)
  and [`media:repair`](#mediarepair) skip their runs for this archive; the other
  way round, `media:migrate --write` does not start while either is running.
- The next [`media:snapshot`](#mediasnapshot) reports the repacked media as
  CHANGED; the event on the medium records why.
- Until the next backup run, no backup snapshot matches the new checksum;
  `media:repair` would have no replacement for these media until then.

**`media:replace`**{#mediareplace} replaces masters by files made outside Anton: repacked TIFFs, corrected metadata, a page turned. The medium keeps its ID, name and record; Anton updates size, checksums and technical characteristics.

```bash
php artisan media:replace --env=gosteli --list=/path/list.csv --reason="Copyright note corrected" --report=/tmp/report.csv
php artisan media:replace --env=gosteli --list=/path/list.csv --reason="Copyright note corrected" --agreement="Mail of 02.11.2026" --by="Name of the person" --write
```

The list is a CSV file with a header. `master_checksum` is the checksum (MD5 or SHA-512) of the master the new file was made from:

```
media_id,file,master_checksum
7630,new/agof_110-fs-1346-0001.tif,9e107d9d372bb6826bd81d3542a419d6
```

Without `--write` the command only checks. It refuses a file that was made from another master, has another format, fails the virus or format check, or shows other pixels (audio and video: other streams). A master that does not match its own checksum is left alone as well. The report names, per medium, which embedded metadata are added, removed or read differently.

```
    --list=              The list (required)
    --reason=            Why the files are replaced (required); stands in every event
    --pixels-changed     The picture is meant to look different, e.g. turned;
                         the access copies are made anew
    --discard-original   Discard the old master instead of keeping it; not
                         together with --pixels-changed
    --report=            Write the report as CSV
    --agreement=         With --write: where the agreement is recorded
    --by=                With --write: who sets the run off
    --write              Replace (without: only check)
```

`--write` needs a ground, as [`media:migrate`](#mediamigrate) does: the preservation mandate or an agreement. The old master stays as a [kept version](preservation.md#behaltene-originale). The medium then shows the event «File replaced» with reason, person, both checksums and the changed metadata, also in the PREMIS export. A run that broke off can be repeated with the same list. Masters in DIMAG, S3 or the Digital Archive are not replaced.

**`media:register-originals`**{#mediaregister-originals} registers originals
that already lay in `original/` folders before version 0.105, as
[kept originals](preservation.md#behaltene-originale). Without `--write` it only
gives the count; the checksum is the one taken on the day of registration.
**`media:versions-to-cloud`**{#mediaversions-to-cloud} hands kept originals to
DIMAG where the installation provides for it (see
[Inge and Dimag](inge.md#originale-in-dimag)).

Recommended sequence: dry run, then `--write --limit=50`, spot checks in the viewer
and with `media:check --check-integrity --ids=…`, then the rest. Archives on
DIMAG or S3 are excluded.

**`media:derivatives`**{#mediaderivatives} keeps track of each medium's derivatives: access copy, thumbnail, poster. Anton makes them in the queue after ingest, never while a page loads. If one is missing when it is asked for, the page shows a placeholder and queues it; a PDF says it is being prepared.

```bash
php artisan media:derivatives --reconcile --env=besenval
php artisan media:derivatives --backfill --limit=500 --env=besenval
```

`--reconcile` aligns the record with the files: a file on disk means the derivative is there, none means it is missing. Run it once after updating to the version with this command, later only when files were moved by hand; `--ids` and `--collection` narrow it down. `--backfill` queues missing derivatives, failed ones with fewer than three attempts and those waiting for more than a day, at most `--limit` per run; `--dry-run` only counts. It runs nightly as a cron job.

What could not be made three times Anton no longer tries: something is wrong with the medium. Such derivatives are listed in preservation planning under «Derivatives», in the monthly report as a finding and in `anton:doctor --media`.

### Digital archive: Lotte {#digitales-archiv-lotte}

For tenants connected to [Lotte](lotte-anbindung.md), or moving there:

**`archive:pull-changes`**{#archivepull-changes} applies the entries of Lotte's change feed since the last run: withdrawn objects, new versions, text for the search, the state of derivatives. Runs as a cron job every minute; two runs for the same tenant never overlap. `--limit` (default 500) and `--batches` (20) bound one run; the next one goes on.

```bash
php artisan archive:pull-changes --env=besenval
```

**`archive:push-format-scope`**{#archivepush-format-scope} sends Lotte the archive's format list: the accepted formats, whether files outside them are refused or taken with a notice, and the formats with a web version. It happens by itself after each change on the Format list and Format Policy pages; by hand after the setup, or when `anton:doctor --archive` reports the two apart. See [Format list and web version](lotte-anbindung.md#formate).

```bash
php artisan archive:push-format-scope --env=besenval
```

**`archive:move-to-lotte`**{#archivemove-to-lotte} moves the masters still on the Anton server to Lotte, each checked against Anton's SHA-512 before sending and after the commit, with a protocol per run. Without `--delete-local` the local master stays. Details in [Moving existing masters](lotte-anbindung.md#bestehende-master-umziehen).

```bash
php artisan archive:move-to-lotte --env=besenval --dry-run
php artisan archive:move-to-lotte --env=besenval --limit=100
```

**`archive:delete-local-masters`**{#archivedelete-local-masters} deletes the masters still on the Anton server after a move without `--delete-local`. Each file is fetched from Lotte first and its SHA-512 compared with the local one. Without `--write` the command only checks. Details in [Deleting local masters after the move](lotte-anbindung.md#lokale-master-loeschen).

```bash
php artisan archive:delete-local-masters --env=besenval
php artisan archive:delete-local-masters --env=besenval --write
```

**`archive:move-from-lotte`**{#archivemove-from-lotte} takes masters and their earlier versions back from Lotte to the Anton server, each file checked, with a protocol per run. With `--confirm` it fetches nothing and confirms to Lotte the files taken back earlier, which is needed before a purge in Lotte. Details in [Back to the Anton server](lotte-anbindung.md#zurueckholen).

```bash
php artisan archive:move-from-lotte --env=besenval --dry-run
php artisan archive:move-from-lotte --env=besenval --ids=12,13
```

## Search (Typesense)

The [instant search](typesense.md) maintains its own index. In case of problems
or after larger data changes, it is rebuilt:

| Command | Purpose |
|---|---|
| `typesense:status` | Show the state of the collections |
| `typesense:reindex` | Rebuild all collections of an archive (setup + objects + full text + gallery) |
| `typesense:reindex-all-tenants` | The same across all installations |
| `typesense:flush` | Remove all documents from the collection |

## Import and export

| Command | Purpose |
|---|---|
| `anton:import` | Excel import; the defaults are deliberately defensive (see [data import](../user/import.md)) |
| `anton:import-native` / `anton:export-native` | Lossless round trip of a subtree (backup, re-importable) |
| `anton:export` | EAD/EAD3 export |
| `anton:export-rdf` | RDF export in three profiles (see below) |
| `anton:latex` | Finding aid of a holding as a PDF, typeset with LuaLaTeX (only where LaTeX is installed, see below) |
| `resources:sync` | [Authority data synchronisation](authorities.md) with GND, Wikidata, Metagrid |
| `anton:sips-prune` | Clear away unpacked SIPs no import needs any more; mark hung checks as broken off; delete uploads abandoned in `limbo/` after `--limbo-days` (2) (as a cron; `--dry-run` first) |

**`anton:import`** checks a table; with `--import` it starts the import. That runs in the queue, so the command ends before it does and names the page of the run. With `--wait` it stays until the import has ended, with `--json` it prints the run (number, identifier, status, error, address) for a script:

```bash
php artisan anton:import table.xlsx --env=besenval --import --wait --json
```

The exit code says how it went: 0 started or ended well, 1 refused or failed, 2 the same file is imported already or right now, 3 the run had not ended after four hours of `--wait`, 4 ended, but some files could not be taken in; the run names them.

**`anton:export-rdf`** exports a fonds — or the whole tenant if `--root=` is
missing — as RDF:

```bash
php artisan anton:export-rdf --env=kr --root=42 --profile=a-plus --format=turtle > fonds.ttl
```

- `--profile=a-plus` (default) — CIDOC CRM + RiC-O; `turtle`, `jsonld`,
  `rdfxml`, `ntriples`
- `--profile=ric` — pure RiC-O 1.1, default `jsonld`
- `--profile=memobase` — Memobase JSON-LD

Details under [RDF export](download-rdf.md). The output goes to `stdout`.

**`anton:latex`** writes the finding aid of a holding as a LaTeX document and typesets it as a PDF with LuaLaTeX (through `latexmk`): title page, contents, general description, the arrangement as headings and every unit of description below. Locked records are included and marked as locked; the finding aid is meant for the archive itself, for instance when it leaves Anton, not for publication.

```bash
php artisan anton:latex --env=kr --ids=42
```

- `--ids=` — the holdings, one finding aid each (`findbuch-<id>/findbuch.pdf`)
- `--target-dir=` — target folder, by default the tenant's export folder
- `--tex-only` — write the `.tex` file only, do not typeset it
- `--binary=latexmk`, `--timeout=1800` — the program and the seconds per finding aid

Where LaTeX is missing (in DDEV, for instance), the command writes the `.tex` file and prints the call that typesets it on a machine with LaTeX. Text from the records is escaped; TeX runs without shell escape.

## Maintenance and repair

These commands restore the consistency of derived fields. Why they exist —
materialised fields in a closure table — is explained by
[concurrency](../developer/events-jobs.md).

| Command | Purpose |
|---|---|
| `anton:repair-closure-table` | Check and repair the consistency of the hierarchy table |
| `anton:reorder-positions` | Reorder the position field of siblings; `anton:restore-positions` undoes it from a snapshot |
| `anton:update-fulltext` | Rebuild the full-text index (necessary after language changes, for example) |
| `anton:update-dates` / `anton:update-all-dates` | Recalculate the aggregated dating |
| `anton:update-release-year` | Materialise the effective «Open from» year |
| `anton:access-labels` | List the archive's own labels and help texts of «Record withheld», «Closure period» and «Open from» next to the standard; `--adopt` takes over the standard |
| `anton:merge <type> <target_id>` | Merge actors, places or keywords |
| `anton:repair-content-locale --from=<language>` | Move titles and text fields an import filed under the wrong language into the archive's content language |
| `anton:audit-orphans` | Report rows whose record no longer exists, and remove them on request |
| `media:audit-orphan-folders` | Report media folders no media row owns, and remove them on request |

`anton:repair-content-locale` concerns archives that imported **before 15 August
2026**: until then an import wrote the application's default language rather than
the archive's. A title filed under a language the archive does not keep shows on
the detail page but leaves an empty cell in every list.

Without `--write` the command only reports what it would move. `--from` is
required, `--to` defaults to the archive's first configured language. Records
that already carry the target language are listed rather than overwritten. A
`--from` that is one of the archive's own configured languages is refused unless
`--force` — content in a configured language is not misfiled.

`anton:audit-orphans` looks for rows pointing at a record that is no longer
there. Anton keeps text fields, external identifiers, comments, term values,
upload tokens and relations in polymorphic tables; when the owner goes, nothing
takes them with it. None of it is visible — nothing renders a row whose owner is
missing — which is exactly why it has to be looked for.

Since anton#821 this includes `anton image`: an image link on a keyword, person or
place whose record was deleted. No new ones arise, a delete takes them along.

Without `--write` it only reports. `--only=` narrows it to one place, and every
finding comes with the first few ids so you can look before deciding. **Media is
reported and never removed**: a media row is the registration of a file on disk,
and dropping the row loses the trail to the file rather than the file.

`media:audit-orphan-folders` looks for the opposite: media folders that no media
row owns any more. Up to Anton 0.104.2, deleting a record left them behind with
the view images, some with the original as well. The report groups them by
content (empty, view images only, original).

Without `--write` it only reports; `--ids=` narrows it to single media. A folder
changed within the last day is not removed — it may belong to a medium being
written. On archives with DIMAG the command asks Inge first: if DIMAG still
holds the medium, the folder stays and the report names the AID, which then has
to be deleted in DIMAG first. If Inge cannot be reached, the folder stays too.

`anton:bind-sheets-to-copies` links sheets to the copy they are bound into. It derives a sheet's identifier from its plate, sets the relation «is bound in» (`isBoundIn`) to the copy, and turns the copy's name in the text field into a link where the text already names it. It finds the copy by the sheet's inventory number (equal, or by its stem, `3.29-12` → `3.29`), otherwise by a link to the copy in the text. What cannot be matched unambiguously is reported, not guessed. It can be run again, for instance for newly catalogued sheets.

With `--dry-run` it writes nothing, `--output=` saves the report as Markdown, `--under=` limits it to one subtree. While relations between records (`object_relations`) are off it writes nothing. It changes the rest of the text field's wording only with `--replace=OLD=NEW`.

`anton:relate-by-identifier` relates the records of two holdings that carry the same number, for instance a print to its glass plate («copy of», `isCopyOf`) or an index card to the negatives it shows. `--source=` and `--target=` name the two holdings (record ids); regular expressions with a group `(?<n>…)` read the number from the identifier (`--source-pattern`, `--target-pattern`) or the old identifier (`--source-old-pattern`, `--target-old-pattern`). A group `(?<to>…)` makes a range, each number in it counts; a range that runs backwards or is longer than `--max-range` (50) is taken for a typing error and reported. Numbers are compared without leading zeros. Where more than one target carries the number, nothing is related and the case is reported. `--type=` chooses the relation (default `isCopyOf`), `--skip-if=` leaves records that already have such a relation, for instance to relate a print to its card (`isRelatedTo`) only where no original was found.

```bash
php artisan anton:relate-by-identifier --env=kr --source=120 --target=118 \
  --source-old-pattern='#\bB\.?\s*(?<n>\d+)#' --target-pattern='#/(?<n>\d+)$#' --dry-run --output=report.md
```

With `--dry-run` it writes nothing, `--output=` saves the report as Markdown (related, already related, ambiguous, without target, range rejected). It writes only where `object_relations` is on and can be run again without relating twice.

`anton:fill-gender` fills the empty field **Gender** of persons ([actors](../user/actors.md#geschlecht)) from what the archive already holds: a comment «Geschlecht: …», the stored GND and Wikidata data and, with `--first-names`, first names and salutations. A first name is used only where at least three known persons of the archive carry it and at least 95 % of them have the same gender. The command asks no service and writes only empty fields, each value with its source. Where the hints disagree the field stays empty, and `--output=` lists the cases in a Markdown report. With `--dry-run` it writes nothing.

```bash
php artisan anton:fill-gender --env=kr --first-names --dry-run --output=gender.md
```

**`record:find`**{#recordfind} finds records by the same conditions as the [advanced search](../user/search.md) and lists them, or with `--ids` gives the selection for `record:edit`. The command only reads.

```bash
php artisan record:find letter --env=besenval --below="AFG 12"
php artisan record:find --env=besenval --where="level=file" --where="location=Magazin 2" --where="title contains Photo"
php artisan record:edit $(php artisan record:find --env=besenval --where="title contains Photo" --ids) \
  --env=besenval --search="Photo" --replace="Foto"
```

| Option | Selection |
|---|---|
| Words without an option | in the full text, as in the search field of the catalogue |
| `--where="field comparison value"` | one condition; several all apply |
| `--below` | only records below this one (id, UUID or identifier), without itself |
| `--actor`, `--place` | linked to this person, body or place, in an event or as a descriptor; id or label, with several one is enough |
| `--from`, `--to` | date of creation: a year, `1925-03` or `16.03.1925` |

The fields are those of the search form, and for staff every text field besides; they go by their internal names, such as `title`, `identifier`, `level`, `location`, `keywords`, `scopecontent`, `private`, `digitized`, `updated_at`. Depending on the field the comparison is `=`, `<>`, `>`, `>=`, `<`, `<=`, `contains`, `contains_not`, `starts_with`, `ends_with`, `is_not_empty`, `in` or `not_in`. Put comparisons with `<` and `>` in quotation marks, or the shell takes them for a redirection. Values of lists, keywords, persons and places go by id or label.

An unknown field, an unknown name, an empty value or a call without any condition is refused, so that the selection never grows beyond what was meant. `--as` searches with other eyes as in [`record:show`](#recordshow), `--json` gives data for scripts. 50 records are listed, with `--limit` more or fewer, with `--limit=0` all; `--ids` without `--limit` always gives all. When nothing is found the command exits with 1. (From the next version after v0.141.4.)

**`record:edit`**{#recordedit} is the [bulk edit](../user/selection.md#sammelbearbeitung) on the command line: one change to the records named (id, UUID or identifier) or, with `--below`, to every record under one. Without `--write` the command only lists what would change. With `--write` it takes a backup first and then writes; without a backup it writes nothing. The limit is the same as on the page (500, `BULK_EDIT_MAX`).

```bash
php artisan record:edit "AFG 12/3" "AFG 12/4" --env=besenval --set="location=Magazin 2"
php artisan record:edit --below=143 --env=besenval --search="Photo" --replace="Foto" --whole-word
php artisan record:edit 143 --env=besenval --text="scopecontent=Digitised 2026." --append --lang=en --write
```

| Option | Change |
|---|---|
| `--set="field=value"` | Set a value list: `location`, `object_type`, `status_of_description`, `detail_of_description`, as far as the field is in the archive's form; the value is an id or a label |
| `--text="field=text"` | Set a text field, or add to it with `--append`; the field goes by its internal name, such as `scopecontent` |
| `--clear=field` | Empty a value list or a text field |
| `--add-keyword`, `--remove-keyword` | Add or remove a keyword, by id or label; the command creates no new keywords |
| `--search` with `--replace` | Search and replace literally, in the title or with `--in=field` in a text field; also `--case-sensitive` and `--whole-word` |

`--only-empty` makes `--set` and `--text` change only what is still empty. `--lang` chooses the language of the text and of the labels. An unknown field, an ambiguous value or an empty text after the equals sign is refused, not guessed.

The status of description of a fonds also applies to every record below it; the preview gives their number. The history names the account on the server, such as `muster@cli:record:edit`. (From the next version after v0.141.3.)

## Diagnosis

**`record:access`**{#recordaccess} says who sees a record and its media, and which rule keeps the others out: the archive is closed to guests, the record is locked (with the topmost locked record above it) or a draft, a protection period is running (with its year and origin), single media are locked. It also names the accounts that see the record through an assigned subtree, and points out contradictions, such as an open record below a locked one. It only reads.

```bash
php artisan record:access "AFG 12/3" --env=besenval
```

**`record:show`**{#recordshow} shows a record with the fields of its detail page and its media, by default as the staff sees it. `--as` shows it through other eyes: `guest`, a role (`user`, `user_intern`, `editor`, `admin`) or a username. `--lang` sets the language, `--json` gives data for scripts. Gallery, comments and loans exist only on the page; `--json` lists such fields under `not_described`. This command only reads, too.

```bash
php artisan record:show 143 --env=besenval
php artisan record:show 143 --env=besenval --as=guest
```

Both take an id, a UUID or a reference code. Digits alone are read as an id. Where several records have the same reference code, the command lists them instead of choosing one. (Both from v0.141.0.)

**`anton:doctor`**{#antondoctor} checks an installation for consistency — the
same checks as the interface under [Anton Doctor](doctor.md), only scriptable:

```bash
php artisan anton:doctor --env=besenval --all -vv
```

```
    --all           check everything
    --archive       connection to Lotte (digital archive)
    --binaries      external programs
    --closure       closure table (repair with --repair)
    --database      position collisions
    --disk          storage space
    --environment   environment variables, settings
    --jobs          is the supervisor running?
    --media         problematic media
```

Further diagnostic commands: **`anton:check-disk-space`** (identical to
`anton:doctor --disk`; warns from 80 % of the quota stored in
`maximum_storage`), **`anton:db-info`** (active driver and version),
**`sip:reconcile`** (SIP status across Anton, Inge and DIMAG),
**`inge:check-infrastructure`** (connection to Inge/DIMAG). The `anton:audit-*`
commands report duplicates in reference codes and positions without changing
anything.

**`sip:restore-titles <run>`** gives documents from an eCH-0160 import their delivered titles back where Anton cut them. Imports made with v0.50.0 to v0.142.6 while `import-dossier-from-directory` was on can be affected. The command needs the original delivery and only shows what it would change. With `--write` it takes a backup and writes. Titles somebody has changed since stay as they are. `--tidied` also includes titles whose spelling alone was changed («Muster Gmb H» instead of «Muster GmbH»).

## Notifications

**`notification:send`** creates a [system notification](notifications.md) in one
or all installations:

```bash
php artisan notification:send --title="Wartung" --body="Details." --env=besenval
php artisan notification:send --title="Update" --all --audience=editors
```

`--title` (mandatory) and `--body` accept a string or JSON for several
languages; `--audience` restricts to `editors` or `admins`.

## Complete reference {#vollstandige-referenz}

The following table lists **all** admin-relevant commands with the description
from their own `--help` output. It is generated from `php artisan list` and kept
up to date with every change to the commands.

!!! note "Automatically generated"
    This section is generated; the descriptions are in the language of the code
    (English). Not included are internal developer commands (`boost:`,
    `debugbar:`, `ide-helper:` …) and customer-specific namespaces (`gf:`,
    `gosteli:`, `ballyana:`).


<!-- BEGIN generated command reference -->

### anton: (72)

| Command | Description |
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

| Command | Description |
|---|---|
| `archive:delete-local-masters` | Delete the local masters of media in Lotte, each after fetching it from there and comparing th… |
| `archive:move-from-lotte` | Take masters and their earlier versions back from Lotte to this server, each checked by SHA-51… |
| `archive:move-to-lotte` | Move the masters kept on this server to Lotte, each checked against Anton's SHA-512, with a pr… |
| `archive:pull-changes` | Apply the entries of Lotte's change feed after the tenant's cursor (digital archive, #857) |
| `archive:push-format-scope` | Hand the format scope (format list, refuse or warn, formats with an access copy) to Lotte (#881) |

### contract: (2)

| Command | Description |
|---|---|
| `contract:read-token` | Create an API token that reads only the billing address and the usage statements. |
| `contract:usage-statement` | Write the monthly usage statement for the invoice: storage, media, accounts, AI cost, booked i… |

### format-list: (1)

| Command | Description |
|---|---|
| `format-list:show` | Show the format list in force: which formats this archive prefers, accepts and does not accept |

### format-policy: (3)

| Command | Description |
|---|---|
| `format-policy:disable` | Switch a format rule off for this archive (over its default) |
| `format-policy:enable` | Switch a format rule on for this archive (over its default) |
| `format-policy:list` | List the format rules (preingest): default, this archive's switch, whether in force, and wheth… |

### inge: (3)

| Command | Description |
|---|---|
| `inge:check-infrastructure` | Check connectivity between Anton and Inge (and Dimag via Inge /status). On failure, reports a … |
| `inge:retry-handovers` | Hand over to DIMAG again the media whose hand-over failed, with their local master (#753) |
| `inge:unconfirmed-masters` | List media whose md5 check was deferred and never passed, and whether the local master is gone… |

### matomo (1)

| Command | Description |
|---|---|
| `matomo` | Register this tenant with Matomo (site, user, token) and store analytics_id. Needs MATOMO_ADMI… |

### media: (25)

| Command | Description |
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

| Command | Description |
|---|---|
| `notification:digest` | Summarise the quiet release reports into one announcement. |
| `notification:release` | Create the quiet release report for a version from its German news file. |
| `notification:send` | Create a system notification in one or all tenant databases. |

### preservation: (2)

| Command | Description |
|---|---|
| `preservation:read-token` | Create an API token that reads only the preservation strategy. |
| `preservation:strategy` | Show the preservation mandate in force and its strategy, or write the strategy to a file |

### record: (4)

| Command | Description |
|---|---|
| `record:access` | Say who sees a record and its media, and which rule keeps the others out |
| `record:edit` | Edit records from the command line: a value list, a text field, a keyword, or search and repla… |
| `record:find` | Find records by full text, fields, place in the archive, actors, places and period; --ids give… |
| `record:show` | Show the fields and media of one record as its detail page does, for staff or with --as as som… |

### resources: (2)

| Command | Description |
|---|---|
| `resources:sync` | Anton-specific resources (external links) management |
| `resources:test-resources` | Check that every configured resource provider still answers |

### sip: (6)

| Command | Description |
|---|---|
| `sip:check` | Some function for debugging the SIP-Ingest / import array. It checks the package (zip) and sho… |
| `sip:check-import` | Check the import of a SIP after it was done. Revert it if something failed downstream (INGE, D… |
| `sip:import-agate` | Run an agate-driven SIP import for an existing Importevent (issue #190). |
| `sip:import-file` | Import a large package in anton-import-format that lies on the server (#818). |
| `sip:reconcile` | Reconcile SIP state across Anton DB, Inge and Dimag. Shows per-run media counts and flags disc… |
| `sip:restore-titles` | Give documents of an eCH-0160 import the titles of their delivery back where the import cut th… |

### storage: (3)

| Command | Description |
|---|---|
| `storage:audit` | Audit local storage: count master files on disk, list SIP archives vs. unpacked directories. |
| `storage:link` | Create the symbolic links configured for the application |
| `storage:unlink` | Delete existing symbolic links configured for the application |

### typesense: (10)

| Command | Description |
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
