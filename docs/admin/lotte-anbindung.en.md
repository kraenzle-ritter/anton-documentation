# Connecting to Lotte

[Lotte](../lotte/index.md) is the digital archive service beside Anton. A tenant connected to Lotte hands every new media file to Lotte; Lotte keeps the master as an OCFL object, checks it, identifies its format and makes derivatives and text where needed. Anton keeps the description, the medium as a row with the number of its object in Lotte, and still decides who may see what (anton#857).

!!! note "Pilot"
    The connection is built and tried against a local Lotte, but not yet switched on for any tenant. A pilot comes before the first production use; until then every tenant works as described in [Digital archive: overview](preservation.md).

## What changes for a tenant

| | without Lotte | with Lotte |
|---|---|---|
| new master | on the Anton server | in Lotte, no longer on the Anton server |
| checks on ingest | Anton | Lotte, with the same checks |
| checksums, format, PRONOM ID | determined by Anton | taken from Lotte (SHA-512) |
| integrity check of the masters | `media:check`, `media:snapshot` | Lotte (`lotte:verify`); Anton's commands leave these media out |
| access copies `web`, `thumb`, `poster` | Anton | Anton (default) or Lotte, see [Derivatives](#ableitungen) |
| full text from the files | Anton | Lotte; the text reaches Anton's search through the change feed |
| deleting a medium | deletes the file | withdraws the object in Lotte, with a reason |

Media added before the switch stay on the Anton server until they are [moved](#bestehende-master-umziehen). Anton keeps both kinds side by side: each medium goes to the archive that holds its master.

## Ingest in two steps {#uebernahme}

Uploading, importing or ingesting a SIP looks the same as before. In the background the file goes to Lotte in two steps:

1. Anton describes the file, uploads it in parts and has it checked. The medium is on the record at once, in the state **«Being checked by the digital archive»**. The delivered file is then removed from the Anton server.
2. Once Lotte has accepted the file, a background job completes the ingest: the medium gets the SHA-512, the format and the number of its object in Lotte, and is then **«In the digital archive»**. Only now are the access copies made. If Lotte refuses the file, for a virus for instance, the medium shows **«Refused by the digital archive»** with Lotte's reason.

The media card on the record shows the state; superusers also see the object's number there. In [Preservation planning](preservation-planning.md) media can be filtered by this state, for instance to find all refused ones.

If Lotte cannot be reached, Anton creates no medium and says that the digital archive is unavailable; the upload can be repeated later. If an import fails and is rolled back, Anton discards its package in Lotte too.

## Derivatives {#ableitungen}

The setting `derivatives_location` decides who makes the access copies of media in Lotte:

- **`anton`** (default): Anton fetches the master from Lotte once, checks it against the SHA-512, makes `web`, `thumb` and `poster` as before and removes the copy again. Watermarks and subtitles stay as they are.
- **`lotte`**: Lotte makes the access copies. On every request Anton checks, as before, whether the person may see the medium, and then redirects to a short-lived signed Lotte URL. While Lotte is still making a derivative, Anton shows a placeholder.

A tenant with a watermark stays with `anton`: Lotte knows nothing of watermarks, and Anton never serves an unmarked image in that case. [`anton:doctor --archive`](#pruefen) reports the combination as an error.

## Reading and exporting

Wherever Anton needs the master — download, copy to the transfer folder, DIP, OCFL, E-ARK DIP and the [native export](export-matrix.md) — it fetches a copy from Lotte, checks it against the SHA-512 and removes it afterwards. A copy that does not match is not served, and an export then stops rather than writing a backup without the file. Exporting a large holding kept in Lotte takes correspondingly longer than one from the local disk.

## What Lotte reports: the change feed {#aenderungsfeed}

Lotte never calls Anton. Anton collects what happens in Lotte itself, through the tenant's [change feed](../lotte/index.md#aenderungsfeed):

```bash
php artisan archive:pull-changes --env=<slug>
```

The command reads the entries after the stored position (`lotte_feed_cursor`) in batches and applies them:

- An object was **withdrawn** or **purged**: the medium shows the state, the holdings log records it.
- A **new version** of the master, after a format migration in Lotte for instance: SHA-512, format and MIME type are updated, and the holdings log records it. Lotte keeps no MD5; Anton computes it from the master when needed.
- The **text** of a file is ready: it goes into Anton's full-text search.
- A **derivative** is ready or failed (only with `derivatives_location = lotte`).
- A **package was discarded**: a medium still waiting then counts as refused.

Operations run the command every minute, for each tenant on Lotte. Two runs for the same tenant never overlap; the second says so and ends. For a tenant without Lotte and without media in Lotte the command does nothing.

## Format list and web version {#formate}

Which formats the archive accepts and which get a web version is set in Anton: on the [Format list](formatliste.md) page the list and whether files outside it are refused or taken with a notice, on the Format Policy page the formats with a web version. Lotte gets a copy after each change and checks new files by it. `archive:push-format-scope` sends the copy by hand, for instance after the setup or after an update that changed the default format list.

## Metadata copy

Every object in Lotte carries a copy of its record's description, as the native export writes it, with the path of the records above. An object can thus be placed even without Anton. When someone changes a record with media in Lotte, Anton sends a new copy a quarter of an hour later; all changes of that quarter-hour go with the one copy. Lotte adds a new version of the object for it.

## Moving existing masters {#bestehende-master-umziehen}

`archive:move-to-lotte` takes the masters still on the Anton server to Lotte:

```bash
php artisan archive:move-to-lotte --env=<slug> --dry-run
php artisan archive:move-to-lotte --env=<slug> --limit=100
php artisan archive:move-to-lotte --env=<slug> --ids=12,13 --delete-local
```

For each medium:

1. Anton reads the master and compares it with its stored SHA-512 (for old media without one, with the MD5). If it does not match, nothing is sent; the medium counts as a **deviation**.
2. Anton hands it over on the route `move`. Lotte checks it like any ingest, but applies no format rule and never refuses it for its format: the master stays bit for bit as Anton had it.
3. After the commit Anton compares the checksum Lotte reports with its own. If they differ, Anton withdraws the object in Lotte, the medium stays local and counts as a deviation.
4. Only then is the medium «in the digital archive», and the holdings log records the move. With `--delete-local` Anton then deletes the local master; without the option it stays, but is no longer read.

[Kept versions](preservation.md#behaltene-originale) (`original/`) go along with their master and become earlier versions of the same object. Anton checks each against its own checksum; if one does not match or is missing, the whole medium stays on the Anton server.

Every run writes a protocol, one JSON line per medium, preceded by tenant, Lotte URL, person and selection, followed by the counts: moved, already in Lotte, skipped, failed and the deviations. It goes to the tenant's log folder (`lotte-move-<slug>-<time>.jsonl`), or elsewhere with `--report=<file>`. If a medium fails, the command ends with exit code 1; a second run leaves out the media already moved. It also completes what an interrupted run left open on a medium.

| Option | Meaning |
|---|---|
| `--dry-run` | only count, send nothing |
| `--ids=` | only these media |
| `--limit=` | at most this many media in this run |
| `--delete-local` | delete the local master and its kept versions once Lotte holds them with equal checksums |
| `--wait=` | seconds Anton waits per medium for Lotte's check (default 3600) |
| `--report=` | path of the protocol |

!!! warning "Not yet for every tenant"
    A tenant connected to DIMAG or S3 cannot move yet; the command refuses.

!!! tip "First without `--delete-local`"
    A first move runs without `--delete-local`. Once Lotte has run for a while without findings, [`archive:delete-local-masters`](#lokale-master-loeschen) deletes the local masters.

## Deleting local masters after the move {#lokale-master-loeschen}

After a move without `--delete-local` the masters lie in both places. `archive:delete-local-masters` deletes the files on the Anton server:

```bash
php artisan archive:delete-local-masters --env=<slug> --limit=100
php artisan archive:delete-local-masters --env=<slug> --write
```

For each medium in Lotte that still has files on the Anton server:

1. Anton fetches the master and every kept version from Lotte and compares the SHA-512 with the local file. If Lotte has changed the master to another format since, the local file is an earlier version there and is compared with that one.
2. If all of them match, Anton deletes the local files and records an event for each. If one differs, all files of the medium stay, and it counts as a **deviation**.

Without `--write` the command makes the same checks and deletes nothing. Access copies stay in any case. Since every file is transferred from Lotte once, large holdings take their time; `--limit` does it in parts. The protocol lies beside the one of the move (`lotte-local-masters-<slug>-<time>.jsonl`), and `--ids` and `--report` work as they do there.

!!! warning "Afterwards there is no master on the Anton server"
    Before the run with `--write`, the [backup of Lotte](../lotte/operation.md#sicherung) must be in place. A deleted master comes back only from Lotte.

## Back to the Anton server {#zurueckholen}

`archive:move-from-lotte` takes masters back from Lotte to the Anton server, single ones or all:

```bash
php artisan archive:move-from-lotte --env=<slug> --dry-run
php artisan archive:move-from-lotte --env=<slug> --ids=12,13
php artisan archive:move-from-lotte --env=<slug>
```

If the whole tenant is to come back, set `digital_archive` to `local` first, so that no new files go to Lotte. For each medium:

1. Anton fetches the earlier versions and the master and compares each file with the SHA-512 in Lotte, the master also with its own. Earlier versions become kept versions, including those Lotte made in a migration.
2. Only when all files lie on the Anton server is the medium local again, and the holdings log records the return. Until then it stays in Lotte.
3. Last, Anton names to Lotte the SHA-512 of every file taken over. The object is **returned** there. If Lotte cannot be reached at that moment, the next run catches up on this step.

An interrupted run can be repeated; it goes on where the last one stopped. `--limit` and `--report` work as for the move, and the protocol is called `lotte-return-<slug>-<time>.jsonl`.

Lotte keeps a returned object. If the medium moves again later, the same object becomes active again, with its whole history. If its content is to be purged in Lotte, that is possible 30 days after the return at the earliest, and only if Anton has confirmed its files within the last seven days:

```bash
php artisan archive:move-from-lotte --env=<slug> --confirm
```

The command reads the returned files once more and names their SHA-512 to Lotte. An operator can then purge the object with [`lotte:purge --ground=returned`](../lotte/index.md#zurueckziehen-und-loeschen).

## Setup {#einrichtung}

Operations set up the connection, per tenant:

1. In Lotte, create a client for the tenant ([`lotte:client:create`](../lotte/commands.md#lotte-client-create)) with the abilities `read`, `ingest`, `withdraw`, `metadata` and `settings`. Without `settings` Lotte does not get the format list.
2. In the tenant's `.env`:

    | Variable | Meaning |
    |---|---|
    | `LOTTE_URL` | Lotte's address, without `/t/<tenant>` |
    | `LOTTE_KEY` | the client's key |
    | `LOTTE_TENANT` | the tenant in Lotte; default: the slug in Anton |

3. Set the settings (not in the interface, only with `anton:setting`):

    | Setting | Values | Default |
    |---|---|---|
    | `digital_archive` | `local`, `lotte` | `local` |
    | `derivatives_location` | `anton`, `lotte` | `anton` |

    ```bash
    php artisan anton:setting --set --key=digital_archive --value=lotte --env=<slug>
    ```

4. Set up `archive:pull-changes` as a cron job every minute.
5. Send the format list to Lotte: `php artisan archive:push-format-scope --env=<slug>`.
6. Check with `anton:doctor --archive`.

Lotte and a cloud connection (`cloud` = `inge` or `s3`) exclude each other: with both set, Anton refuses every new file rather than putting it in the wrong place. When `digital_archive` goes back to `local`, new files go to the Anton server again; the media in Lotte stay there until they are [taken back](#zurueckholen), and `archive:pull-changes` keeps following them.

## Checking {#pruefen}

```bash
php artisan anton:doctor --archive --env=<slug>
```

The doctor reports as errors: settings that do not fit together (Lotte with a cloud, Lotte's derivatives with a watermark), missing configuration, a Lotte that does not answer, and a key that belongs to another tenant or lacks an ability. As warnings: a format list in Lotte that no longer matches Anton's, or a key without `settings`; an entry of the change feed that has waited more than an hour to be collected (is the cron job running?) and media waiting more than a day for the check (is the queue running?). It also says how many media are in Lotte and how many Lotte refused. `anton:doctor --all` includes this check.
