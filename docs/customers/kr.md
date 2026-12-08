# Installation kr (Kränzle & Ritter Firmenarchiv)

[https://kr.anton.ch](https://kr.anton.ch) war früher das öffentliche Testarchiv von Anton. Heute ist das Demo-Archiv [https://lemusa.anton.ch](https://lemusa.anton.ch), die Zugänge dazu stehen auf [anton.ch](https://www.anton.ch/#testing). kr dient intern weiter als zweite Spielwiese; die Daten werden täglich zurückgesetzt. Die Demokonten `admin` und `editor` gibt es auf kr nicht mehr.

## Wiederherstellen

kr wird täglich mit `anton:reset` per cronjob wiederhergestellt.

```bash
1 2 * * * cd path_to_anton; \
php artisan anton:reset --env="kr" \
--dump="{path_to_anton-customers}/kr/reset_db/reset.sql.gz" \
--assets="{path_to_anton-customers}/kr/reset_assets" \
--mail >/dev/null
```

## Änderungen dauerhaft speichern

Um Änderungen dauerhaft zu speichern, ist deshalb ein Backup aus dem Datenbank-Dump `{path_to_anton-customers}/kr/reset_db/reset.sql.gz` zu machen:

```bash
php artisan anton:backup --file "{path_to_anton-customers}/kr/reset_db/reset.sql" --env kr
```

`anton:backup` hängt selbst `.gz` an, daher hier `--file …/reset.sql` (nicht `.sql.gz`) — sonst entsteht `reset.sql.gz.gz`.

Nun wird bei der nächsten Wiederherstellung das neue Backup verwendet.
