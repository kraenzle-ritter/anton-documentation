# Anbindung an Lotte

[Lotte](../lotte/index.md) ist der Dienst für das Digitale Archiv neben Anton. Ein Mandant, der an Lotte angebunden ist, übergibt jede neue Mediendatei an Lotte; Lotte bewahrt den Master als OCFL-Objekt auf, prüft ihn, erkennt sein Format und erzeugt bei Bedarf Ableitungen und Text. Anton behält die Erschliessung, das Medium als Zeile mit der Nummer des Objekts in Lotte, und entscheidet weiterhin, wer was sehen darf (anton#857).

!!! note "Pilot"
    Die Anbindung ist entwickelt und gegen ein lokales Lotte erprobt, aber noch bei keinem Mandanten eingeschaltet. Ein Pilot geht dem ersten produktiven Einsatz voraus; bis dahin arbeiten alle Mandanten wie unter [Digitales Archiv: Überblick](preservation.md) beschrieben.

## Was sich für einen Mandanten ändert

| | ohne Lotte | mit Lotte |
|---|---|---|
| neuer Master | liegt auf dem Anton-Server | liegt in Lotte, nicht mehr auf dem Anton-Server |
| Prüfungen bei der Übernahme | Anton | Lotte, mit denselben Prüfungen |
| Prüfsummen, Format, PRONOM-ID | von Anton bestimmt | von Lotte übernommen (SHA-512) |
| Integritätsprüfung der Master | `media:check`, `media:snapshot` | Lotte (`lotte:verify`); Antons Befehle lassen diese Medien aus |
| Nutzungskopien `web`, `thumb`, `poster` | Anton | Anton (Vorgabe) oder Lotte, siehe [Ableitungen](#ableitungen) |
| Volltext aus den Dateien | Anton | Lotte; der Text kommt über das Änderungsfeed in Antons Suche |
| Medium löschen | löscht die Datei | zieht das Objekt in Lotte zurück, mit Grund |

Medien, die vor dem Umstellen hinzugefügt wurden, bleiben auf dem Anton-Server, bis sie [umgezogen](#bestehende-master-umziehen) werden. Anton führt beide Arten nebeneinander: Für jedes Medium gilt das Archiv, das seinen Master hält.

## Übernahme in zwei Schritten {#uebernahme}

Wer ein Medium hochlädt, importiert oder über ein SIP einspielt, merkt zunächst keinen Unterschied. Im Hintergrund geht die Datei in zwei Schritten an Lotte:

1. Anton beschreibt die Datei, lädt sie in Teilen hoch und lässt sie prüfen. Das Medium ist sofort am Datensatz, mit dem Zustand **«Wird vom Digitalen Archiv geprüft»**. Die gelieferte Datei wird danach auf dem Anton-Server gelöscht.
2. Hat Lotte die Datei angenommen, schliesst ein Hintergrundauftrag die Übernahme ab: Das Medium bekommt die SHA-512, das Format und die Nummer des Objekts in Lotte und ist dann **«Im Digitalen Archiv»**. Erst jetzt entstehen die Nutzungskopien. Weist Lotte die Datei ab, etwa wegen eines Virenfunds, steht das Medium als **«Vom Digitalen Archiv abgelehnt»** mit dem Grund von Lotte da. Die Admins bekommen dazu eine Nachricht im Nachrichtencenter, mit Datensatz, Datei und Grund; die Prüfung läuft ja erst nach dem Hochladen, wenn niemand mehr hinschaut.

Den Zustand zeigt die Medienkarte am Datensatz, Superuser sehen dort auch die Nummer des Objekts. Im [Preservation Planning](preservation-planning.md) lassen sich die Medien nach diesem Zustand filtern, etwa um alle abgelehnten zu finden.

Ist Lotte nicht erreichbar, legt Anton kein Medium an und meldet, dass das Digitale Archiv nicht erreichbar ist; das Hochladen lässt sich später wiederholen. Bricht ein Import ab und wird zurückgerollt, verwirft Anton auch das Paket in Lotte.

## Ableitungen {#ableitungen}

Die Einstellung `derivatives_location` legt fest, wer die Nutzungskopien der Medien in Lotte macht:

- **`anton`** (Vorgabe): Anton holt den Master einmal aus Lotte, prüft ihn gegen die SHA-512, macht `web`, `thumb` und `poster` wie bisher und löscht die Kopie wieder. Wasserzeichen und Untertitel bleiben, wie sie sind.
- **`lotte`**: Lotte macht die Nutzungskopien. Anton prüft bei jedem Aufruf wie bisher, ob die Person das Medium sehen darf, und leitet dann auf eine kurzlebige signierte Adresse von Lotte weiter. Solange Lotte eine Ableitung noch erzeugt, zeigt Anton einen Platzhalter.

Ein Mandant mit Wasserzeichen bleibt bei `anton`: Lotte kennt die Wasserzeichen nicht, und Anton liefert in diesem Fall kein unmarkiertes Bild aus. [`anton:doctor --archive`](#pruefen) meldet die Kombination als Fehler.

## Lesen und Exportieren

Wo Anton den Master braucht, beim Herunterladen, beim Kopieren in den Transfer-Ordner, im DIP, in OCFL, im E-ARK DIP und im [nativen Export](export-matrix.md), holt es eine Kopie aus Lotte, prüft sie gegen die SHA-512 und löscht sie danach wieder. Eine Kopie, die nicht passt, wird nicht ausgeliefert, und ein Export bricht dann ab, statt eine Sicherung ohne die Datei zu schreiben. Ein Export eines grossen Bestands in Lotte dauert entsprechend länger als einer von der lokalen Platte.

## Was Lotte meldet: das Änderungsfeed {#aenderungsfeed}

Lotte ruft Anton nie auf. Was in Lotte geschieht, holt Anton selbst ab, über das [Änderungsfeed](../lotte/index.md#aenderungsfeed) des Mandanten:

```bash
php artisan archive:pull-changes --env=<slug>
```

Der Befehl liest die Einträge nach dem gemerkten Stand (`lotte_feed_cursor`) in Portionen und übernimmt sie:

- Ein Objekt ist **zurückgezogen** oder **gelöscht**: Das Medium zeigt den Zustand, das Bestandsprotokoll hält es fest.
- Eine **neue Version** des Masters, etwa nach einer Formatmigration in Lotte: SHA-512, Format und MIME-Typ werden nachgeführt, und das Bestandsprotokoll hält es fest. Eine MD5 kennt Lotte nicht; Anton rechnet sie bei Bedarf aus dem Master nach.
- Der **Text** einer Datei ist bereit: Er kommt in Antons Volltextsuche.
- Eine **Ableitung** ist bereit oder fehlgeschlagen (nur mit `derivatives_location = lotte`).
- Ein **Paket wurde verworfen**: Ein noch wartendes Medium gilt dann als abgelehnt.

Der Betrieb lässt den Befehl jede Minute laufen, für jeden Mandanten an Lotte. Zwei Läufe für denselben Mandanten überschneiden sich nie; der zweite meldet das und endet. Bei einem Mandanten ohne Lotte und ohne Medien in Lotte tut der Befehl nichts.

Lotte entfernt Einträge, die älter als ein Jahr sind und die alle Clients schon gelesen haben. Hat Anton so lange nicht gelesen, fehlen ihm Einträge: Lotte meldet das, statt sie stillschweigend zu überspringen. Anton gleicht dann jedes seiner Medien in Lotte mit dem Zustand dort ab (zurückgezogen, gelöscht, neue Version, Text, Ableitungen) und liest danach ab dem ersten noch vorhandenen Eintrag weiter. Der Abgleich läuft über die Queue, 200 Medien je Auftrag; das Anwendungsprotokoll hält fest, wann er angestossen wurde und was er bei welchem Medium geändert hat.

## Formatliste und Web-Fassung {#formate}

Welche Formate das Archiv annimmt und welche eine Web-Fassung bekommen, stellt es in Anton ein: auf der Seite [Formatliste](formatliste.md) die Liste und ob Dateien ausserhalb davon abgewiesen oder mit einem Hinweis angenommen werden, auf der Seite Format-Policy die Formate mit Web-Fassung. Lotte bekommt nach jeder Änderung eine Kopie davon und prüft neue Dateien danach. Mit `archive:push-format-scope` lässt sich die Kopie auch von Hand schicken, etwa nach dem Einrichten oder nach einem Update, das die vorgegebene Formatliste geändert hat.

## Metadaten-Kopie

Jedes Objekt in Lotte trägt eine Kopie der Erschliessung seines Datensatzes, so wie der native Export sie schreibt, mit dem Pfad der übergeordneten Datensätze. So lässt sich ein Objekt auch ohne Anton einordnen. Ändert jemand einen Datensatz mit Medien in Lotte, schickt Anton eine Viertelstunde später eine neue Kopie; alle Änderungen dieser Viertelstunde gehen mit der einen Kopie. Lotte legt dafür jeweils eine neue Version des Objekts an.

## Bestehende Master umziehen {#bestehende-master-umziehen}

`archive:move-to-lotte` bringt die Master, die noch auf dem Anton-Server liegen, nach Lotte:

```bash
php artisan archive:move-to-lotte --env=<slug> --dry-run
php artisan archive:move-to-lotte --env=<slug> --limit=100
php artisan archive:move-to-lotte --env=<slug> --ids=12,13 --delete-local
```

Für jedes Medium:

1. Anton liest den Master und vergleicht ihn mit seiner gespeicherten SHA-512 (bei alten Medien ohne SHA-512 mit der MD5). Stimmt er nicht, geht nichts hinaus; das Medium zählt als **Abweichung**.
2. Anton übergibt ihn auf dem Weg `move`. Lotte prüft ihn wie jede Übernahme, wendet aber keine Format-Regel an und weist ihn nie wegen seines Formats ab: Der Master bleibt bitgenau, wie Anton ihn hatte.
3. Nach dem Abschluss vergleicht Anton die Prüfsumme, die Lotte nennt, mit seiner eigenen. Weichen sie ab, zieht Anton das Objekt in Lotte zurück, das Medium bleibt lokal und zählt als Abweichung.
4. Erst dann gilt das Medium als «Im Digitalen Archiv», und das Bestandsprotokoll hält den Umzug fest. Mit `--delete-local` löscht Anton danach den lokalen Master; ohne die Option bleibt er liegen, wird aber nicht mehr gelesen.

Jeder Lauf schreibt ein Protokoll, eine JSON-Zeile je Medium, davor Mandant, Lotte-Adresse, Person und Auswahl, am Ende die Zahlen: umgezogen, schon in Lotte, ausgelassen, fehlgeschlagen und die Abweichungen. Es liegt im Protokollordner des Mandanten (`lotte-move-<slug>-<zeit>.jsonl`), mit `--report=<datei>` anderswo. Schlägt ein Medium fehl, endet der Befehl mit Rückgabewert 1; ein zweiter Lauf lässt die schon umgezogenen Medien aus.

| Option | Bedeutung |
|---|---|
| `--dry-run` | nur zählen, nichts senden |
| `--ids=` | nur diese Medien |
| `--limit=` | höchstens so viele Medien in diesem Lauf |
| `--delete-local` | den lokalen Master löschen, sobald Lotte ihn mit gleicher Prüfsumme hält |
| `--wait=` | Sekunden, die Anton je Medium auf die Prüfung in Lotte wartet (Vorgabe 3600) |
| `--report=` | Pfad des Protokolls |

!!! warning "Noch nicht für alle Mandanten"
    Medien mit behaltenen Fassungen (`original/`) lässt der Befehl aus und nennt sie im Protokoll: Wie diese Fassungen in Lotte abgelegt werden, ist noch nicht entschieden. Ein Mandant mit DIMAG- oder S3-Anbindung kann noch nicht umziehen; der Befehl lehnt ab.

!!! tip "Erst ohne `--delete-local`"
    Ein erster Umzug läuft ohne `--delete-local`. Die lokalen Master lassen sich später löschen, wenn Lotte eine Weile ohne Befund gelaufen ist.

## Einrichtung {#einrichtung}

Die Anbindung richtet der Betrieb ein, je Mandant:

1. In Lotte einen Client für den Mandanten anlegen ([`lotte:client:create`](../lotte/commands.md#lotte-client-create)), mit den Befugnissen `read`, `ingest`, `withdraw`, `metadata` und `settings`. Ohne `settings` bekommt Lotte die Formatliste nicht.
2. In der `.env` des Mandanten:

    | Variable | Bedeutung |
    |---|---|
    | `LOTTE_URL` | Adresse von Lotte, ohne `/t/<mandant>` |
    | `LOTTE_KEY` | der Schlüssel des Clients |
    | `LOTTE_TENANT` | der Mandant in Lotte; Vorgabe: der Slug in Anton |

3. Die Einstellungen setzen (nicht in der Oberfläche, nur mit `anton:setting`):

    | Einstellung | Werte | Vorgabe |
    |---|---|---|
    | `digital_archive` | `local`, `lotte` | `local` |
    | `derivatives_location` | `anton`, `lotte` | `anton` |

    ```bash
    php artisan anton:setting --set --key=digital_archive --value=lotte --env=<slug>
    ```

4. `archive:pull-changes` als Cronjob jede Minute einrichten.
5. Die Formatliste an Lotte schicken: `php artisan archive:push-format-scope --env=<slug>`.
6. Mit `anton:doctor --archive` prüfen.

Lotte und eine Cloud-Anbindung (`cloud` = `inge` oder `s3`) schliessen sich aus: Ist beides gesetzt, lehnt Anton jede neue Datei ab, statt sie an den falschen Ort zu legen. Wird `digital_archive` auf `local` zurückgestellt, gehen neue Dateien wieder auf den Anton-Server; die Medien in Lotte bleiben dort, und `archive:pull-changes` folgt ihnen weiter.

## Prüfen {#pruefen}

```bash
php artisan anton:doctor --archive --env=<slug>
```

Der Doctor meldet als Fehler: Einstellungen, die nicht zusammenpassen (Lotte mit Cloud, Lotte-Ableitungen mit Wasserzeichen), eine fehlende Konfiguration, ein Lotte, das nicht antwortet, und einen Schlüssel, der für einen anderen Mandanten gilt oder dem eine Befugnis fehlt. Als Warnung: eine Formatliste in Lotte, die nicht mehr der in Anton entspricht, oder einen Schlüssel ohne `settings`; einen Eintrag im Änderungsfeed, der seit mehr als einer Stunde auf das Abholen wartet (läuft der Cronjob?), und Medien, die länger als einen Tag auf die Prüfung warten (läuft die Warteschlange?). Dazu nennt er, wie viele Medien in Lotte liegen und wie viele Lotte abgelehnt hat. `anton:doctor --all` enthält diese Prüfung.
