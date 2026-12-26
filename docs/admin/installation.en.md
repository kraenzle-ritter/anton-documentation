# Installation

Every `customer` has an identifier, the `customer-slug`. In what follows, "besenval" is used as an example customer slug.

## Setting up a new customer

Setting up a new `customer` requires command-line access.

### Creating config.php in bootstrap/

If the environment does not correspond to the subdomain, a `config.php` file has to be created that defines an array `$slugArray`. This maps the URL of the Anton installation to a `customer`:

```php
$slugArray = ['besenval.anton' => 'besenval'];
```

Here the `key` consists of the subdomain and domain, and the `value` contains the `customer-slug`, that is, the suffix of the `.env` file — in this case `.env.besenval`.


### Adapting the environment (.env)

The environment variables are stored in `.env.besenval` in the root directory of the Anton installation. Further variables are then stored in the database in the settings.

#### General environment variables

Example Besenval: 

```
APP_ENV=besenval
APP_URL=http://besenval.anton.ch
APP_DEBUG=false
DEBUGBAR_ENABLED=false
APP_KEY=AppKey
APP_LOG_LEVEL=debug
EMAIL_EXCEPTION_ENABLED=true
```

Error mails: with `EMAIL_EXCEPTION_ENABLED=true`, exceptions are mailed to `EMAIL_EXCEPTION_TO`. The same exception (class, file, line, message) is mailed at most once per `EMAIL_EXCEPTION_DEDUP_MINUTES` (default 60, `0` turns it off), also while the database is down. `php artisan anton:exception-mail-test --env=<slug>` sends a test mail.

#### Database credentials
```
DB_HOST=127.0.0.1
DB_DATABASE=datenbankname
DB_USERNAME=username
DB_PASSWORD=passwort
```

### Drivers

```
CACHE_DRIVER=file
SESSION_DRIVER=database
QUEUE_DRIVER=database
```

!!! note "Important"
    Important: for the first commands, the cache driver in `.env.besenval` has to be set to file:

    ```
    CACHE_DRIVER=file
    ```

    After the basic installation (that is, after the database migration), this value should be changed to 'database'.

#### Email

```
MAIL_DRIVER
MAIL_HOST
MAIL_PORT
MAIL_USERNAME
MAIL_PASSWORD
MAIL_FROM
MAIL_NAME
```

Testing email dispatch is straightforward:
```bash
php artisan anton:doctor --all --env kr --mail 'kraenzle@k-r.ch'
```

#### Customers path
The variable `CUSTOMER_PATH` can also be set (it has to contain an absolute path). If `CUSTOMER_PATH` is not set, a `customers` folder is created in the Anton folder and used.


#### Geolocation 

Searching for places in Geonames requires a Geonames account. Its user name goes into this variable:

```
GEONAMES_USERNAME
```

The maps come from OpenStreetMap or swisstopo and need no key (see [base map](../user/places.md#kartengrundlage)).


#### Self-repair from the local backup {#selbstreparatur-aus-der-lokalen-sicherung}

Optional. [`media:repair`](console-commands.md#mediarepair) brings media files
that fail the integrity check back from a local rsnapshot backup (see
[digital archive](preservation.md#wenn-die-prufung-anschlagt)). Only
useful where that backup contains the media files.

```
MEDIA_REPAIR_BACKUP_ROOT=/path/to/mount         # read-only mount of the backup versions
# MEDIA_REPAIR_BACKUP_HOST=localhost            # prefix of the backup points (default)
# MEDIA_REPAIR_QUARANTINE=/path                  # default: storage/app/quarantine
# MEDIA_REPAIR_MAX=10                           # more deviations in one run: repair nothing
```

The application may only read the backup. What works: close the level above
the versions to everyone but root (`0700`) and make the versions reachable
through a second, **read-only bind mount** that only the application user's
group can reach. A write attempt there fails with «Read-only file system».
`media:repair` runs as the application user and refuses to repair if the backup
is not readable or is writable. Without `MEDIA_REPAIR_BACKUP_ROOT` the command
reports «no local backup set up» and does nothing.

## Creating the MySQL database

Log in as root:

```sql
mysql -u root -p
```

Create an empty MySQL database anton_"slug".

```sql
CREATE DATABASE anton_besenval;
```

Create a dedicated DB user:

```sql
CREATE USER 'anton_besenval'@'localhost' IDENTIFIED BY 'user_password';
```

Replace `user_password` with the password.

Grant all rights to this user:

```sql
GRANT ALL PRIVILEGES ON database_name.* TO 'anton_besenval'@'localhost';
GRANT RELOAD, PROCESS ON *.* to 'anton_besenval'@'localhost';
```

## Basic installation

```bash
php artisan anton:install -vv --env=besenval
```

The necessary `migrations` now run and the database is supplied with the base data.

The cache in `.env.besenval` can now be set to 'database'.

## Creating the data directory

The customer data is stored in `customers/slug`, that is, `customers/besenval`. The directory including the necessary subdirectories can easily be created with `anton:customdir`:

```bash
php artisan anton:customdir -vv --create --env=besenval
```

Now make the directory writable as `root`:

```
chmod -R 775 customers/besenval
```

## Copying the logo

If no logo is available, the Anton logo can be copied:

```bash
php artisan anton:install --logo -vv --env=besenval
```

## Integrating Matomo

The [`matomo`](console-commands.md#matomo) command sets up all three — the site
in Matomo, a user with view access to exactly that site, and a token for it —
and writes `analytics_id` and `analytics_auth_token` into the tenant's settings:

```bash
php artisan matomo --env=<slug>
php artisan matomo --env=<slug> --show-sites   # only list what Matomo knows
```

It needs `APP_URL`, `MATOMO_ADMIN_AUTH_TOKEN` and `MATOMO_EMAIL` in the
tenant's `.env`. `MATOMO_URL` is optional and defaults to
`https://matomo.anton.ch`; `analytics.anton.ch` is the same installation under a
second name.

Every tenant gets a token **of its own**, with view access to its own site. One
shared master key would be more convenient and is deliberately not offered: a
Matomo token with superuser rights deletes a site and its entire reporting
history through `SitesManager.deleteSite` without being asked for a password.

Doing it by hand still works: log in to Matomo, add a website under "All
websites", set up a user with view access to it, and enter `analytics_id` and
`analytics_auth_token` in the Anton settings.

### What the statistics page shows

The "Anton Analytics" page fetches the figures from Matomo server-side and
renders them itself: visits, unique visitors, page views, average time on site,
bounce rate, the ten most viewed pages, where visitors come from, and the search
terms. Day, week, month and year can be switched at the top.

The token does not leave the server. Up to version 0.93.0 Matomo's own reporting
frame was embedded, and its address carried the token — which put it in the page
source, the browser history and Matomo's own access log.

If a tenant has no `analytics_id` or no token, the page says so. It used to show
nothing at all, silently.

## Configure Supervisor

As `root`, open the configuration file `etc/supervisor/supervisor.conf` and set up a new `customer`.

```
[program:laravel-worker-besenval]
process_name=%(program_name)s_%(process_num)02d
command=%(ENV_SPRVS_PHP)s %(ENV_SPRVS_ANTON)s/artisan queue:work database --tries=3 --timeout=6000 --env=besenval
autostart=true
autorestart=true
startretries=10
user=%(ENV_SPRVS_USER)s
numprocs=1
redirect_stderr=true
stdout_logfile=%(ENV_SPRVS_LOG)s/worker-besenval.log
```
Then create an `environment` file in the same directory and fill in the variables:

```
SPRVS_PHP=
SPRVS_LOG=
SPRVS_USER=
SPRVS_ANTON=
```

Then restart the supervisor as `root`:

```bash
supervisorctl stop
supervisorctl reread
supervisorctl update
supervisorctl restart
```
