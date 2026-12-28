# Lotte: command reference

Lotte's commands are [Laravel commands](https://laravel.com/docs/artisan) and are called with `artisan` in the application's directory. Unlike Anton, the tenant is not chosen with `--env` but named as the first argument: `<tenant>` is its slug from the tenants file.

```bash
php artisan lotte:show beispiel 01944a8e-…
```

Every operation of the [API](api.md) is also a command. Objects are named by their UUID; where a command takes several objects, the OCFL ID `urn:uuid:…` works too. How the commands work together in operation is described under [Operation](operation.md).

## By task {#nach-aufgabe}

| Task | Commands |
|---|---|
| Tenants | [`lotte:tenant:init`](#lotte-tenant-init), [`lotte:migrate`](#lotte-migrate) |
| Clients and keys | [`lotte:client:create`](#lotte-client-create), [`lotte:client:revoke`](#lotte-client-revoke) |
| Ingest | [`lotte:ingest`](#lotte-ingest), [`lotte:commit`](#lotte-commit), [`lotte:discard`](#lotte-discard), [`lotte:prune-packages`](#lotte-prune-packages) |
| Objects | [`lotte:show`](#lotte-show), [`lotte:get`](#lotte-get), [`lotte:metadata`](#lotte-metadata) |
| Derivatives and text | [`lotte:derive`](#lotte-derive), [`lotte:derivatives`](#lotte-derivatives), [`lotte:ocr`](#lotte-ocr) |
| Verification and migration | [`lotte:verify`](#lotte-verify), [`lotte:migrate-format`](#lotte-migrate-format) |
| Change feed | [`lotte:changes`](#lotte-changes) |
| Withdrawal and purge | [`lotte:withdraw`](#lotte-withdraw), [`lotte:purge`](#lotte-purge) |
| Operation | [`lotte:work`](#lotte-work), [`lotte:health`](#lotte-health), [`lotte:rebuild-index`](#lotte-rebuild-index) |

`lotte:migrate` migrates the tenants' databases, not formats; a format migration is `lotte:migrate-format`. `lotte:ocr`, `lotte:verify` and `lotte:migrate-format` create the same jobs as `POST /t/<slug>/jobs` and run them at once, with `--queue` on the tenant's queue.

!!! warning "Commands that write"
    `lotte:migrate-format` without `--probe`, `lotte:metadata` and `lotte:withdraw` add a new version; `lotte:purge --confirm` removes an object's content for good. Look first at what would happen, without `--confirm` or with `--probe`.

## Complete reference {#vollstandige-referenz}

The following sections list **all** `lotte:*` commands with their usage, arguments and options, as given in their own `--help` output.

!!! note "Generated automatically"
    This section is generated from `php artisan list lotte` (`scripts/gen-command-reference.py`); the descriptions are in the language of the code (English). Not listed are the options every Laravel command has (`--help`, `--quiet`, `--verbose` …).

<!-- BEGIN generated command reference -->

### `lotte:changes` {#lotte-changes}

List a customer's change feed after a sequence

```bash
php artisan lotte:changes [--since [SINCE]] [--limit [LIMIT]] [--] <tenant>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `--since=…` | the entries after this sequence | `0` |
| `--limit=…` | at most this many (1 to 1000) | `100` |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:client:abilities` {#lotte-client-abilities}

Show, add or remove abilities of the keys of a client of one customer

```bash
php artisan lotte:client:abilities [--add [ADD]] [--remove [REMOVE]] [--] <tenant> <name>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `<name>` |  |  |
| `--add=…` | comma-separated abilities to add |  |
| `--remove=…` | comma-separated abilities to remove |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:client:create` {#lotte-client-create}

Create a client with a key for one customer

```bash
php artisan lotte:client:create [--abilities [ABILITIES]] [--description [DESCRIPTION]] [--] <tenant> <name>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `<name>` |  |  |
| `--abilities=…` | comma-separated: read, ingest, jobs, withdraw, metadata, settings | `read` |
| `--description=…` |  |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:client:revoke` {#lotte-client-revoke}

Revoke all keys of a client of one customer

```bash
php artisan lotte:client:revoke <tenant> <name>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `<name>` |  |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:commit` {#lotte-commit}

Commit a checked package of a customer into OCFL objects

```bash
php artisan lotte:commit <tenant> <package>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `<package>` |  |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:derivatives` {#lotte-derivatives}

Keep a customer's derivative rows true to the store and make up missing or failed derivatives

```bash
php artisan lotte:derivatives [--reconcile] [--backfill] [--object [OBJECT]] [--limit [LIMIT]] [--dry-run] [--given-up] [--] <tenant>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `--reconcile` | align the derivative rows with the derivative and text store |  |
| `--backfill` | queue missing derivatives, failed ones with fewer than three attempts, and claims older than a day |  |
| `--object=…` | with --reconcile, only these objects |  |
| `--limit=…` | with --backfill, at most this many per run | `500` |
| `--dry-run` | with --backfill, count only |  |
| `--given-up` | list the derivatives failed three times, which the backfill no longer tries |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:derive` {#lotte-derive}

Queue (or with --sync make) a customer's missing derivatives and text

```bash
php artisan lotte:derive [--object [OBJECT]] [--conversion [CONVERSION]] [--retry-failed] [--sync] [--] <tenant>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `--object=…` | only these objects (UUID or urn:uuid:…) |  |
| `--conversion=…` | only this conversion (web, thumb, poster, text …) |  |
| `--retry-failed` | also what failed fewer than three times |  |
| `--sync` | make them in this process instead of queueing |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:discard` {#lotte-discard}

Discard a package of a customer

```bash
php artisan lotte:discard <tenant> <package>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `<package>` |  |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:export` {#lotte-export}

Export a customer's OCFL objects into a storage root elsewhere, checked there with ocfl-py

```bash
php artisan lotte:export [--object [OBJECT]] [--all] [--to [TO]] [--] <tenant>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `--object=…` | only these objects (UUID or urn:uuid:…) |  |
| `--all` | every object of the customer |  |
| `--to=…` | the target: empty, missing, or a storage root an earlier export made |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:format-scope` {#lotte-format-scope}

Show or set which formats a customer accepts and derives

```bash
php artisan lotte:format-scope [--accepted [ACCEPTED]] [--mode [MODE]] [--derived [DERIVED]] [--refuse-unidentified [REFUSE-UNIDENTIFIED]] [--reset] [--] <tenant>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `--accepted=…` | comma-separated PRONOM ids, MIME types or families (image/*) the customer accepts; empty: every format |  |
| `--mode=…` | refuse or warn, for a format outside the accepted ones |  |
| `--derived=…` | comma-separated formats that get derivatives; empty: every format |  |
| `--refuse-unidentified=…` | yes or no: whether a file whose format was not identified is refused in mode refuse (no: warned) |  |
| `--reset` | accept and derive every format again |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:get` {#lotte-get}

Copy a file of an OCFL object of a customer

```bash
php artisan lotte:get [--at [AT]] [--to [TO]] [--] <tenant> <object> <path>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `<object>` | the object's UUID |  |
| `<path>` | logical path, e.g. data/scan.tif |  |
| `--at=…` | version v1, v2, …; the head by default |  |
| `--to=…` | target file |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:health` {#lotte-health}

Check the storage base and, per customer, database, folder and queue; Nagios output and exit code

```bash
php artisan lotte:health
```

| Argument / option | Description | Default |
|---|---|---|
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:ingest` {#lotte-ingest}

Ingest the files of a folder as one package and check it

```bash
php artisan lotte:ingest [--reference-prefix [REFERENCE-PREFIX]] [--route [ROUTE]] [--] <tenant> <folder>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `<folder>` |  |  |
| `--reference-prefix=…` | reference = prefix + file name |  |
| `--route=…` | the route the files came by; the format policy decides by it | `upload` |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:metadata` {#lotte-metadata}

Give an object of a customer a new metadata copy (a new version)

```bash
php artisan lotte:metadata <tenant> <object> <file>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `<object>` | the object's UUID |  |
| `<file>` | a JSON file with the new metadata copy |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:migrate` {#lotte-migrate}

Migrate the customers' databases

```bash
php artisan lotte:migrate [--tenant [TENANT]] [--all]
```

| Argument / option | Description | Default |
|---|---|---|
| `--tenant=…` | only these customers |  |
| `--all` | every customer in the tenants file |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:migrate-format` {#lotte-migrate-format}

Migrate objects of a customer by a format policy rule (with --probe: only report)

```bash
php artisan lotte:migrate-format [--rule [RULE]] [--object [OBJECT]] [--package [PACKAGE]] [--probe] [--queue] [--] <tenant>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `--rule=…` | the format policy rule to apply, e.g. tiff_zip |  |
| `--object=…` | these objects (UUID or urn:uuid:…) |  |
| `--package=…` | the committed objects of this package |  |
| `--probe` | run the rule on copies and report per object; changes nothing |  |
| `--queue` | hand the job to the customer's queue instead of running it here |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:ocr` {#lotte-ocr}

Run an OCR job over objects or a package of a customer

```bash
php artisan lotte:ocr [--object [OBJECT]] [--package [PACKAGE]] [--queue] [--] <tenant>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `--object=…` | these objects (UUID or urn:uuid:…) |  |
| `--package=…` | the committed objects of this package |  |
| `--queue` | hand the job to the customer's queue instead of running it here |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:pack` {#lotte-pack}

Pack objects for export, as OCFL objects or E-ARK AIPs

```bash
php artisan lotte:pack [--object [OBJECT]] [--package [PACKAGE]] [--format [FORMAT]] [--queue] [--] <tenant>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `--object=…` | these objects (UUID or urn:uuid:…) |  |
| `--package=…` | the committed objects of this package |  |
| `--format=…` | ocfl or eark-aip | `ocfl` |
| `--queue` | hand the job to the customer's queue instead of running it here |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:prune-changes` {#lotte-prune-changes}

Remove old feed entries every reading client has read

```bash
php artisan lotte:prune-changes [--tenant [TENANT]] [--all] [--dry-run]
```

| Argument / option | Description | Default |
|---|---|---|
| `--tenant=…` | only these customers |  |
| `--all` | every customer |  |
| `--dry-run` | say how many would go, remove nothing |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:prune-exports` {#lotte-prune-exports}

Remove the packages of old export jobs

```bash
php artisan lotte:prune-exports [--tenant [TENANT]] [--all]
```

| Argument / option | Description | Default |
|---|---|---|
| `--tenant=…` | only these customers |  |
| `--all` | every customer |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:prune-packages` {#lotte-prune-packages}

Discard forgotten packages

```bash
php artisan lotte:prune-packages [--tenant [TENANT]] [--all]
```

| Argument / option | Description | Default |
|---|---|---|
| `--tenant=…` | only these customers |  |
| `--all` | every customer |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:purge` {#lotte-purge}

Purge a withdrawn or returned object's content for good (operator only; 30 days after the withdrawal or return, on a ground with evidence)

```bash
php artisan lotte:purge [--reason [REASON]] [--ground [GROUND]] [--evidence [EVIDENCE]] [--now] [--confirm] [--] <tenant> <object>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `<object>` | the object's UUID |  |
| `--reason=…` | why the content is purged (required) |  |
| `--ground=…` | data-protection, court-order, misdelivery, retention-expired or, for a returned object, returned (required) |  |
| `--evidence=…` | the written request or decision the purge rests on (required but for returned) |  |
| `--now` | skip the 30 days after the withdrawal (data-protection and court-order only) |  |
| `--confirm` | remove for real; without it only say what would be removed |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:rebuild-index` {#lotte-rebuild-index}

Rebuild a customer's object index from its OCFL storage root

```bash
php artisan lotte:rebuild-index [--prune] [--] <tenant>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `--prune` | remove index rows whose object is not in the storage root |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:repair` {#lotte-repair}

Repair a damaged object from a copy in another storage root (operator only)

```bash
php artisan lotte:repair [--from [FROM]] [--confirm] [--] <tenant> <object>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `<object>` | the object's UUID |  |
| `--from=…` | the storage root of a copy, tried in the order given |  |
| `--confirm` | repair for real; without it only say which copy would be taken |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:return` {#lotte-return}

Mark an object as returned to its client, against the SHA-512 of all its masters; the content stays until a purge

```bash
php artisan lotte:return [--digest [DIGEST]] [--] <tenant> <object>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `<object>` | the object's UUID |  |
| `--digest=…` | SHA-512 of a master the client holds; every master of the object is needed |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:show` {#lotte-show}

Show an OCFL object of a customer

```bash
php artisan lotte:show <tenant> <object>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `<object>` | the object's UUID |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:tenant:init` {#lotte-tenant-init}

Create a customer's folder and database and migrate it

```bash
php artisan lotte:tenant:init <tenant>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` | slug from the tenants file |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:tenant:reset` {#lotte-tenant-reset}

Bring a demo customer's database and folder back to its snapshot

```bash
php artisan lotte:tenant:reset [--from [FROM]] [--] <tenant>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` | a demo customer |  |
| `--from=…` | the snapshot directory (required) |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:tenant:snapshot` {#lotte-tenant-snapshot}

Keep a demo customer's database and folder as its standard state

```bash
php artisan lotte:tenant:snapshot <tenant> <path>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` | a demo customer |  |
| `<path>` | the snapshot directory; one there is replaced |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:verify` {#lotte-verify}

Validate a customer's OCFL objects (fixity), with --ocfl also with ocfl-py

```bash
php artisan lotte:verify [--ocfl] [--object [OBJECT]] [--package [PACKAGE]] [--share [SHARE]] [--sample [SAMPLE]] [--report [REPORT]] [--queue] [--] <tenant>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `--ocfl` | also validate each object with ocfl-py |  |
| `--object=…` | only these objects (UUID or urn:uuid:…) |  |
| `--package=…` | only the committed objects of this package |  |
| `--share=…` | only one Nth of the objects, never checked first, then the oldest check (12: a twelfth a month) |  |
| `--sample=…` | only N objects drawn at random |  |
| `--report=…` | write what was checked and the outcome per object to this JSON file |  |
| `--queue` | hand the job to the customer's queue instead of running it here |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:withdraw` {#lotte-withdraw}

Withdraw an object of a customer: nothing served any more, derivatives and text removed, the content kept

```bash
php artisan lotte:withdraw [--reason [REASON]] [--] <tenant> <object>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `<object>` | the object's UUID |  |
| `--reason=…` | why it is withdrawn (required) |  |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |

### `lotte:work` {#lotte-work}

Work the queue of one customer

```bash
php artisan lotte:work [--once] [--stop-when-empty] [--sleep [SLEEP]] [--] <tenant>
```

| Argument / option | Description | Default |
|---|---|---|
| `<tenant>` |  |  |
| `--once` |  |  |
| `--stop-when-empty` |  |  |
| `--sleep=…` | Seconds an idle worker waits before it looks again | `1` |
| `--operator=…` | Who runs the command (else SUDO_USER, else the Unix user) |  |
<!-- END generated command reference -->
