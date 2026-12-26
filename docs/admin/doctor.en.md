# Anton Doctor

Anton Doctor checks an installation for consistency and reports what is not
right. It is the first tool to reach for when Anton behaves oddly — records in
the wrong place, missing preview images, a stalled import.

Reachable from the admin page; the `admin` role is sufficient. The tabs are not
translated and appear in English.

!!! important "Doctor checks metadata, not files"
    It checks the database and whether files are **present** — it does **not**
    compare checksums. Whether a file is unchanged is answered by
    [`media:check --levels=4`](console-commands.md#mediacheck); see
    [digital archive](preservation.md#integritat-prufen).

## The tabs

**Overview** summarises and is the entry point.

**Supervisor** shows whether background processing is running and how many jobs
are in the queue. Failed jobs can be restarted here individually or as a group.
This is the first thing to look at when uploads are not being processed or
conversions fail to appear: if the supervisor is down, everything piles up.

**Derived Fields** concerns the derived fields — path, depth, «has children»,
release year, creation dates, full text and the archival arrangement. They are
calculated from other data and can become stale after an import or a bulk
change. The tab shows the result of the **last** run from the cache;
recalculation has to be triggered explicitly.

**Data Integrity** checks on invocation: fonds within fonds, position collisions among siblings, duplicate reference codes and records without the ISAD(G) core elements (reference code, title, dates, level of description, extent, for a fonds the name of the creator, as the provenance text field or a provenance or creation event with a person or organisation). It counts what the EAD export would write; collections, record groups and classes are checked for title and level only. Per element the page lists the first 200 records with a link; `anton:doctor --core-elements` prints the counts on the console.

**Environment** checks environment variables, settings and whether the customer
directories are readable and writable.

**Binaries** checks whether the external programs Anton depends on are present —
ImageMagick, Ghostscript, ffmpeg and others, including the programs that run
when a medium is added: `sf` (Siegfried), `ffprobe` and `pdfinfo`. If one is
missing, the corresponding steps fail silently. For Siegfried, the program and
signature version are shown as well; an outdated signature file identifies less
without failing. `qpdf`, `ocrmypdf` and `mutool` are optional and only appear
as a warning. When format identification is missing, this is the first place to look.

**Disk** shows the disk usage.

## On the command line

The same checks run via [`anton:doctor`](console-commands.md#antondoctor), in a
recurring job for example. The archival arrangement can also be **repaired**
with it — the check reports, the repair run intervenes:

```bash
php artisan anton:doctor --closure --env=<slug>
php artisan anton:doctor --closure --repair --env=<slug>
```

The check holds every record against its parent: its ancestors must be exactly the parent's, one level further down. A record that was moved without the hierarchy being updated shows up this way too. The repair run rebuilds such a record from its parent, then everything below it, and updates the path and the fonds. It runs in one transaction: if a step fails, everything stays as it was.

!!! warning "Back up before repairing"
    A repair run writes to the database. Create a [backup](restore.md)
    beforehand.

### The OAI endpoint

`--oai` compares the `oai_enabled` setting with what the endpoint actually
does, and reports both directions: switched on but silent — and switched off
but answering all the same.

```bash
php artisan anton:doctor --oai --env=<slug>
```

The check exists because this failure does not announce itself. If the endpoint
stays silent while the setting says otherwise, the harvester simply stops
receiving: no error, no log entry. The archive hears about it from the portal
weeks later. An archive that is harvested therefore adds the call to its
recurring job.

The check asks the route through the application itself rather than over the
network — the route and its middleware are what is in question, and a machine
cannot always reach its own public name. A proxy in front of Anton can still
refuse a harvester that this check calls healthy, which is why the message
names the public address to try from outside.

### The digital archive

`--archive` checks the [connection to Lotte](lotte-anbindung.md#pruefen): whether the settings fit together, whether Lotte answers, whether the key belongs to the tenant and has every ability needed, whether the change feed is collected and whether media wait too long for the check. For a tenant without Lotte it only says that none of its media is in Lotte. `--all` includes this check.

```bash
php artisan anton:doctor --archive --env=<slug>
```

## No automatism

Anton does **not** run the checks of its own accord; there is no built-in
schedule. Where they are meant to run recurrently, they are set up per
installation as a cron job.
