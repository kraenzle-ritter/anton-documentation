# Anton Doctor

Der Anton Doctor prüft eine Installation auf Konsistenz und meldet, was nicht
stimmt. Er ist das erste Werkzeug, wenn sich Anton merkwürdig verhält —
Datensätze am falschen Ort, fehlende Vorschaubilder, ein hängender Import.

Erreichbar über die Admin-Seite; die Rolle `admin` genügt. Die Reiter sind
nicht übersetzt und erscheinen englisch.

!!! important "Der Doctor prüft Metadaten, nicht Dateien"
    Er prüft die Datenbank und ob Dateien **vorhanden** sind — er vergleicht
    **keine Prüfsummen**. Ob eine Datei unverändert ist, beantwortet
    [`media:check --levels=4`](console-commands.md#mediacheck); siehe
    [Digitales Archiv](preservation.md#integritat-prufen).

## Die Reiter

**Overview** fasst zusammen und ist der Einstieg.

**Supervisor** zeigt, ob die Hintergrundverarbeitung läuft und wie viele
Aufträge in der Warteschlange stehen. Fehlgeschlagene Aufträge lassen sich hier
einzeln oder gesammelt erneut anstossen. Das ist der erste Blick, wenn Uploads
nicht verarbeitet werden oder Konversionen ausbleiben: Steht der Supervisor,
staut sich alles.

**Derived Fields** betrifft die abgeleiteten Felder — Pfad, Tiefe, «hat
Kinder», Freigabejahr, Entstehungsdaten, Volltext und die Tektonik. Sie werden
aus anderen Daten errechnet und können nach Import oder Massenänderung
veralten. Der Reiter zeigt das Ergebnis des **letzten** Laufs aus dem
Zwischenspeicher; die Neuberechnung ist ausdrücklich anzustossen.

**Data Integrity** prüft beim Aufruf: Bestände innerhalb von Beständen, Positionskollisionen unter Geschwistern, doppelte Signaturen und Datensätze ohne die ISAD(G)-Kernelemente (Signatur, Titel, Entstehungszeitraum, Verzeichnungsstufe, Umfang, beim Bestand die Provenienzstelle als Textfeld Provenienz oder als Provenienz- oder Entstehungs-Ereignis mit Person oder Organisation). Gezählt wird, was der EAD-Export schreiben würde; Sammlungen, Beständegruppen und Klassen werden nur auf Titel und Stufe geprüft. Je Element listet die Seite die ersten 200 Datensätze mit Link, `anton:doctor --core-elements` gibt die Zahlen auf der Konsole.

**Environment** prüft Umgebungsvariablen, Einstellungen und ob die
Kundenverzeichnisse les- und schreibbar sind.

**Binaries** prüft, ob die externen Programme vorhanden sind, auf die Anton
angewiesen ist — ImageMagick, Ghostscript, ffmpeg und weitere, darunter die
Programme, die beim Hinzufügen eines Mediums laufen: `sf` (Siegfried), `ffprobe`
und `pdfinfo`. Fehlt eines, schlagen die zugehörigen Schritte still fehl. Für
Siegfried steht die Programm- und Signaturfassung dabei; eine veraltete
Signaturdatei erkennt weniger, ohne zu scheitern. `qpdf`, `ocrmypdf` und `mutool`
sind optional und erscheinen nur als Warnung. Bei fehlender Formaterkennung lohnt
hier der erste Blick.

**Disk** zeigt die Plattenbelegung.

## Auf der Kommandozeile

Dieselben Prüfungen laufen über [`anton:doctor`](console-commands.md#antondoctor),
etwa in einem wiederkehrenden Auftrag. Die Tektonik lässt sich damit auch
**reparieren** — die Prüfung meldet, der Reparaturlauf greift ein:

```bash
php artisan anton:doctor --closure --env=<slug>
php artisan anton:doctor --closure --repair --env=<slug>
```

Die Prüfung hält jeden Datensatz gegen sein Elternobjekt: Seine Vorfahren müssen genau die des Elternobjekts sein, eine Stufe tiefer. So fällt auch ein Datensatz auf, der verschoben wurde, ohne dass die Hierarchie nachgeführt wurde. Der Reparaturlauf baut einen solchen Datensatz aus seinem Elternobjekt neu auf, danach alles darunter, und führt Pfad und Bestand nach. Er läuft in einer Transaktion: Schlägt ein Schritt fehl, bleibt alles, wie es war.

!!! warning "Vor dem Reparieren sichern"
    Ein Reparaturlauf schreibt in die Datenbank. Vorher eine
    [Sicherung](restore.md) anlegen.

### Die OAI-Schnittstelle

`--oai` vergleicht die Einstellung `oai_enabled` mit dem, was die Schnittstelle
tatsächlich tut, und meldet beide Richtungen: eingeschaltet, aber stumm — und
ausgeschaltet, aber trotzdem antwortend.

```bash
php artisan anton:doctor --oai --env=<slug>
```

Diese Prüfung gibt es, weil der Fehler sich sonst nicht meldet. Bleibt die
Schnittstelle stumm, obwohl sie eingeschaltet ist, empfängt der erntende Dienst
einfach nichts mehr: keine Fehlermeldung, kein Protokolleintrag. Das Archiv
erfährt es Wochen später vom Portal. Wer geerntet wird, nimmt den Aufruf darum
in den wiederkehrenden Auftrag auf.

Die Prüfung fragt die Route über die Anwendung selbst, nicht über das Netz —
Route und Middleware stehen in Frage, und eine Maschine erreicht ihren eigenen
öffentlichen Namen nicht immer. Ein vorgelagerter Proxy kann einen erntenden
Dienst also noch abweisen, den diese Prüfung für gesund erklärt; die Meldung
nennt darum die öffentliche Adresse zum Nachprüfen von aussen.

### Das Digitale Archiv

`--archive` prüft die [Anbindung an Lotte](lotte-anbindung.md#pruefen): ob die Einstellungen zusammenpassen, ob Lotte antwortet, ob der Schlüssel zum Mandanten gehört und alle nötigen Befugnisse hat, ob das Änderungsfeed abgeholt wird und ob Medien zu lange auf die Prüfung warten. Bei einem Mandanten ohne Lotte meldet es nur, dass keines seiner Medien in Lotte liegt. `--all` enthält diese Prüfung.

```bash
php artisan anton:doctor --archive --env=<slug>
```

## Kein Automatismus

Anton führt die Prüfungen **nicht** von sich aus aus; einen eingebauten
Zeitplan gibt es nicht. Wo sie wiederkehrend laufen sollen, werden sie pro
Installation als Cronjob eingerichtet.
