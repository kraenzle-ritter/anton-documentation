# Export-Matrix

Übersicht, welche Anton-Daten über welches Export-Format ausgegeben werden — und
welche sich nur über den vollständigen SQL-Dump rekonstruieren lassen.

Wozu welches Artefakt taugt, ordnet [Digitales Archiv: Überblick](preservation.md)
ein. Die Kurzfassung: **Nativer Round-Trip und SQL-Dump sind Sicherungen, alles
andere sind Publikations- und Austauschsichten.**

!!! info "Stand"
    Diese Matrix bildet den Stand vom **17. Dezember 2026** ab. Sie wird
    zusammen mit den Exportern gepflegt.

## Verfügbare Formate

| Format | Standard | Umfang | Einstieg |
|---|---|---|---|
| EAD 2002 | apeEAD (`ead.xsd` + `apeEAD.xsd`) | Objekt-Baum ab Bestand | Admin → Export |
| EAD3 | `ead3.rng` | Objekt-Baum ab Bestand | Admin → Export |
| EAD Holding Guide | apeEAD `type=holdings_guide` | Bestandsübersicht | Admin → Export |
| TEI – Normdaten-Listen | TEI-P5 `standOff` | Akteur:innen / Orte / Schlagwörter (gesamt) | `/api/tei/{actors,places,keywords}` |
| TEI – pro Objekt | TEI-P5 | ein Datensatz | API mit `?format=tei` |
| SKOS – Schlagwörter | SKOS (Turtle, RDF/XML, N-Triples) | alle Schlagwörter, ein Schlagwort mit allem darunter oder ein Begriffsschema (mit Notation und der URI im Thesaurus): Bezeichnungen, Ober- und Unterbegriffe, «siehe auch», Normdaten-Abgleich⁵ | Schlagwortliste und Schlagwort → «SKOS herunterladen», Admin → Begriffsschemata, `/skos/keywords.{ttl,rdf,nt}`, `/skos/schemes/{id}.{ttl,rdf,nt}`; nur mit `keyword_relations` |
| RDF «A+» | CIDOC CRM + RiC-O (dual) | Objekt-Baum, alle Entitäten | Admin → Export, `anton:export-rdf` |
| RDF RiC | reines RiC-O 1.1 (JSON-LD) | Objekt-Baum | Admin → Export |
| RDF Memobase | RiC-O-Subset (JSON-LD) | Objekt-Baum (verlustbehaftet) | Admin → Export |
| RDF «A+» Bundle | CIDOC CRM + RiC-O **+ Mediendateien** als ZIP | Objekt-Baum, offline anzeigbar ohne Anton; mit `--include-protected --include-originals` ein **Migrationspaket** (siehe unten) | Admin → Export, `anton:export-rdf --profile=a-plus-bundle` |
| **Nativer Round-Trip** | `anton-import-format` v0.13 (JSON) **+ Master-Medien** als ZIP | Objekt-Baum, **verlustfrei re-importierbar** | `anton:export-native` / `anton:import-native` |
| Dublin Core | OAI-DC | pro Objekt (nur eingebettet) | Baustein in DIP / OCFL |
| DIP | BagIt | Paket: Medien + Metadaten (Teilbaum) | Taste «DIP» am Datensatz |
| E-ARK DIP | E-ARK DIP 2.2.0 (CSIP) | Paket ab Datensatz samt Teilbaum: *Zugang* = öffentliche Sicht mit Nutzungskopien, *vollständig* = alles mit Mastern und Originalen | Taste «E-ARK DIP» am Datensatz (Zugang), `anton:export-dip --format=eark [--full]` |
| OCFL | Oxford Common File Layout | Paket: Medien + Metadaten (Objekt/Teilbaum) | Taste am Datensatz |
| Excel (voll) | XLSX | aktuelle Trefferliste, alle Felder | Trefferliste → Export |
| Excel (Update-Tabelle) | XLSX | Trefferliste, **nur beschreibbare Felder**, wieder einspielbar | Trefferliste → Export → Update |
| Word / PDF | DOCX / PDF | Findbuch pro Objekt | Taste am Datensatz |
| LaTeX-Findbuch | PDF, mit LuaLaTeX gesetzt (dazu die `.tex`-Datei) | Findbuch ab Bestand: Titelblatt, Inhaltsverzeichnis, allgemeine Angaben, Gliederung als Überschriften, jede Verzeichnungseinheit; gesperrte Datensätze sind enthalten und als «gesperrt» markiert | `anton:latex --ids=…`, nur wo LaTeX installiert ist |
| Paper | HTML-Druckansicht | Trefferliste (max. 1000) | Trefferliste |
| Erhaltungsstrategie | `preservation-strategy` Schema 1 (JSON) | eine Festlegung des Erhaltungsauftrags, **Bytes wie bestätigt**, mit SHA-256 | Admin → Digitale Archivierung → Erhaltungsauftrag |
| **SQL-Dump** | mysqldump (gzip) | **ganze Mandanten-Datenbank** — ohne Sitzungen, Warteschlangen und Zwischenspeicher, API- und Upload-Tokens leer | Admin → Export |

## Entitäts-Matrix

Legende: ● voll · ◐ teilweise / eingebettet · ○ nicht enthalten

| Entität | EAD2002 | EAD3 | TEI | RDF A+ | RiC | Memobase | DC | DIP/OCFL | Excel voll | Excel Update | SQL-Dump |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Verzeichnungseinheit | ● | ● | ◐ | ● | ● | ● | ● | ● | ● | ◐ | ● |
| Hierarchie | ● | ● | ○ | ● | ● | ● | ◐ | ● | ◐ | ○ | ● |
| Medien (Metadaten) | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ● | ○ | ○ | ● |
| Medien (Dateien) | ○ | ○ | ○ | ◐¹ | ○ | ○ | ○ | ● | ○ | ○ | ○ |
| Volltext / OCR | ○ | ○ | ○ | ●¹ | ○ | ○ | ○ | ○ | ○ | ○ | ● |
| Akteur:innen (eingebettet) | ● | ● | ◐ | ● | ● | ○ | ◐ | ◐ | ◐ | ◐ | ● |
| Akteur:innen (Normdatei) | ○ | ○ | ● | ◐ | ◐ | ○ | ○ | ○ | ○ | ○ | ● |
| Geschlecht (Personen)⁶ | ○ | ○ | ◐ | ◐ | ◐ | ○ | ○ | ◐ | ○ | ○ | ● |
| Orte (eingebettet) | ◐ | ◐ | ◐ | ● | ● | ○ | ◐ | ◐ | ◐ | ◐ | ● |
| Orte (Normdatei) | ○ | ○ | ● | ◐ | ◐ | ○ | ○ | ○ | ○ | ○ | ● |
| Schlagwörter | ● | ● | ● | ● | ● | ○ | ◐ | ◐ | ◐ | ◐ | ● |
| Schlagwort-Beziehungen⁵ | ○ | ○ | ○ | ○ | ◐ | ○ | ○ | ○ | ○ | ○ | ● |
| Ereignisse (Graph) | ◐ | ◐ | ◐ | ● | ● | ○ | ○ | ○ | ◐ | ○ | ● |
| Textfelder (ISAD-Felder) | ● | ● | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ● | ● | ● |
| Termselect-Werte | ◐ | ○ | ○ | ● | ○ | ○ | ○ | ◐ | ○ | ○ | ● |
| Seiten / Editionen | ○ | ○ | ○ | ◐ | ○ | ○ | ○ | ○ | ○ | ○ | ● |
| Sprachen / Anzeige-Datum | ● | ● | ○ | ● | ● | ○ | ○ | ○ | ◐ | ◐ | ● |
| Standort (physisch) | ◐² | ◐² | ○ | ● | ○ | ○ | ○ | ○ | ● | ● | ● |
| Schutzfrist (strukturiert) | ◐² | ◐² | ○ | ● | ○ | ○ | ○ | ○ | ● | ● | ● |
| Kommentare (intern) | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ●³ |
| Benutzerkonten | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ● |
| Einstellungen / Formulare | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ● |
| KI-Erschliessungsdaten | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ● |
| Datei-Provenienz (PRONOM/NARA) | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ◐⁴ | ○ | ○ | ● |

² **EAD 2002 und EAD3** schreiben die Schutzfrist als Satz in `<accessrestrict>`,
mit dem Jahr, ab dem die Unterlagen frei sind, neben dem Textfeld
«Zugangsbedingungen». apeEAD lässt dafür kein eigenes, auswertbares Element zu.
Das Textfeld «Standort (Detail)» geht als `<physloc>` hinaus, der Standort-Verweis
nicht.

³ **Kommentare** sind interne Arbeitsnotizen und erscheinen bewusst in keinem
Publikationsformat — auch nicht im nativen Round-Trip. Sie liegen ausschliesslich
im SQL-Dump. Das ist kein Umsetzungsstand, sondern eine Festlegung: Sie werden in
einer eigenen Tabelle geführt, die kein Exporter kennt, damit sie auch nicht
versehentlich in eine Publikation geraten können. Siehe [Kommentare](comments.md).

¹ Nur im **A+ Bundle**: Der reine A+-Export liefert bundle-relative Medien-Verweise,
Bildmasse, AV-Dauer und OCR-Volltext im Graphen; das ZIP legt zusätzlich die
Derivate (`thumb`/`web`) daneben — im Standardfall **nicht die Master**. Mit
`--include-originals` kommen die Master-Dateien dazu, siehe
[Migrations-Export](#migrations-export-das-bundle-als-weg-hinaus).

⁵ **Ober- und Unterbegriffe, «siehe auch»** (anton#706, #707) gibt vollständig nur der **SKOS-Export** aus, zwischen Schlagwörtern: jeder Oberbegriff, nicht nur die Hauptstelle, `skos:related` für «siehe auch», `skos:exactMatch` für verknüpfte Normdateien (Wikidata, GND, LCNAF, VIAF, BnF, IdRef, GeoNames, SUDOC; Lexika, Wikipedia und Bilder nicht). Begriffs-URI ist die bleibende Adresse `/id/{uuid}`. Der **RiC-Export** schreibt `skos:broader`, `skos:narrower` und `skos:related` zwischen den Begriffen, die er enthält, und nimmt die Oberbegriffe der verwendeten Schlagwörter mit. Der **native Round-Trip** (ab Format v0.10) nimmt alle Beziehungen zwischen Schlagwörtern, Akteur:innen, Orten und Datensätzen verlustfrei mit; ein Teilbaum die Beziehungen dessen, was er enthält, samt den Oberbegriffen darüber. Beziehungen zu Seiten stehen nur im SQL-Dump.

⁴ **PREMIS 3** je Datensatz mit Medien (anton#661): Formate (PRONOM), Prüfsummen,
behaltene Originale und alle Ereignisse an den Medien mit Werkzeug und Version.
Nicht enthalten ist die NARA-Risikobewertung. Gilt auch für den nativen
Round-Trip, nicht für die ZH-Variante des DIP.

⁶ **Geschlecht von Personen** (anton#867): Die Publikationssichten — TEI, RDF «A+» (`crm:P2_has_type`), RiC (`rico:hasOrHadDemographicGroup` mit einer `rico:DemographicGroup` je Wert), die API für Gäste und die MCP-Schnittstelle — geben es nur aus, wenn das Archiv das Feld «Geschlecht» ins öffentliche Detailformular der Akteur:innen setzt. TEI schreibt nur weiblich und männlich (`gender="W"`/`"M"`). Mit `--include-protected` und im vollständigen E-ARK DIP kommt es immer mit, ebenso im nativen Round-Trip, dort samt Herkunft (von Hand, Kommentar, GND, Wikidata, Vorname, Import). EAD 2002 und EAD3 kennen kein Geschlecht. Die Excel-Tabelle der Akteur:innen (Admin → Deskriptoren) führt es in der Spalte `gender` und nimmt eine Änderung zurück.

## Gut abgedeckt

**Verzeichnungseinheiten** sind breit unterstützt. **EAD2002** ist das
vollständigste Format: Titel auch in den weiteren Sprachen, Signatur, Datierung
mit Kommentar, Stufe, Umfang, Sprachen und Schrift, Schutzfrist und die
ISAD(G)-Textfelder, die das Formular des Datensatzes öffentlich zeigt.
Zugangspunkte stehen nach Typ (`persname`, `corpname`, `famname`, `subject`,
`geogname`) mit der GND-Nummer, wo eine verknüpft ist. Digitalisate gehen als
Webansicht und Vorschaubild hinaus, nie als Master. Jede Datei wird beim
Schreiben gegen `ead.xsd` und `apeEAD.xsd` geprüft, auch im nächtlichen Lauf; ein
Befund steht im Log und in der Ausgabe von `anton:export`.
Nicht möglich sind mehrsprachige Textfelder: apeEAD erlaubt jedes Textfeld nur
einmal und kennt keine Sprachangabe daran. Hinaus geht die Fassung in der
Hauptsprache des Archivs. **RDF A+** typisiert dasselbe doppelt (CIDOC CRM
*und* RiC-O), inklusive mehrsprachiger Titel.

**Normdaten** haben genau einen strukturierten, eigenständigen Export: die
**TEI-Normdatenlisten** mit allen Namensformen, Lebensdaten, Koordinaten,
Beschreibung, Quellen und externen Links. Zwei Einschränkungen: Nur **freie**,
nicht an Objekte gebundene Normdatensätze werden ausgegeben, und Akteur:innen oder
Orte ohne Typ werden übersprungen. Sonst erscheinen Normdaten nur eingebettet in
Objektexporten.

**Datierungen** von Akteur:innen gehen so genau hinaus, wie sie erfasst sind: ein
Jahr als Jahr, ein Monat als Monat. Eine Zirka-Angabe trägt TEI als
`cert="medium"`, CIDOC CRM über die inneren Grenzen (P81), RiC-O im lesbaren
`expressedDate`. Der native Round-Trip und die Excel-Tabelle der Akteur:innen
nehmen sie mit. CIDOC CRM gibt bei Körperschaften Gründung und Auflösung aus
(ab Anton v0.103.0).

## Nur im SQL-Dump

Diese Daten überleben **keinen** Formatexport:

- **Benutzerkonten und Authentifizierung** — gehört auch nicht in einen Archivexport
- **Einstellungen, Formulardefinitionen, Standorte, Bestellungen, Nachrichten** — bei Standorten auch die Gliederung des Magazins: Stufen, übergeordneter Platz und Kapazität (anton#832)
- **NARA-Risikobewertung** der Dateien — die übrige Datei-Provenienz (Formate,
  Prüfsummen, Ereignisse) reist seit anton#661 als PREMIS in DIP, OCFL und nativem
  Round-Trip mit
- **KI-Erschliessungsdaten** — Profile, Verbrauch, Budgets, Audit-Stichproben
- **Editionen** und **Korrespondenzen**
- **Volltext-Index**
- **Beziehungen zu Seiten** — die übrigen Beziehungen trägt der native Round-Trip (anton#706)
- **Der Ereignis-Graph als Relation** — Ereignisse erscheinen nur abgeflacht (Excel)
  oder implizit (EAD, RDF)

## Migrations-Export: das Bundle als Weg hinaus

Die Matrix oben beschreibt den **Standardfall**. Der RDF-Export kennt zwei Schalter,
die ihn aus der Publikationsecke herausheben:

| Schalter | Wirkung |
|---|---|
| `--include-protected` | umgeht den Datenschutzfilter — gesperrte Datensätze, private Akteur:innen, nur interne Medien und interne Textfelder kommen mit, jeweils mit einer Zugangsregel vom Typ `access/internal` («Internal in Anton: not published, for staff only»), gebaut wie die Regel einer Schutzfrist (anton#894). Wirkt bei `a-plus`, `ric` und `a-plus-bundle`, **nicht** bei `memobase`. Vor v0.133.0 fehlten private Akteur:innen und private Medien in diesem Paket trotz des Schalters. |
| `--include-originals` | nur `a-plus-bundle`: packt die **Original-Master** ins ZIP, nicht nur `web`/`thumb` |

```bash
php artisan anton:export-rdf --env=<slug> --root=<id> \
    --profile=a-plus-bundle --include-protected --include-originals
```

Das Ergebnis ist ein standardkonformes Paket aus CIDOC-CRM/RiC-O-Graph, gesperrten
Daten und Originaldateien — geeignet, um einen Bestand in ein **anderes System** zu
überführen. Für den Rückweg nach Anton gibt es kein fertiges Werkzeug — dafür bleibt der
native Round-Trip zuständig. Und es enthält personenbezogene Daten: nicht öffentlich hosten.

## Wer welches Artefakt auslösen kann

| Artefakt | Selfservice in der Oberfläche |
|---|---|
| SQL-Dump | **ja** — Admin → Export |
| EAD, TEI, RDF (Standard), A+ Bundle (Standard), DIP, E-ARK DIP (Zugang), OCFL, Excel, Word/PDF | **ja** |
| Erhaltungsstrategie (JSON) | **ja** — alle Admins, Admin → Digitale Archivierung → Erhaltungsauftrag |
| E-ARK DIP vollständig (`--full`) | **nein** — nur CLI |
| A+ Bundle mit `--include-protected` / `--include-originals` | **nein** — die UI und die API reichen die Schalter nicht durch, nur CLI |
| Nativer Round-Trip (`anton:export-native` / `anton:import-native`) | **nein** — reines CLI-Kommando |
| LaTeX-Findbuch (`anton:latex`) | **nein** — nur CLI, auf einem Rechner mit LaTeX |

Bei *Anton as a Service* erzeugt k & r die CLI-Artefakte auf Anfrage; *on premises*
laufen die Kommandos bei der betreibenden Institution.

## Format-Einschränkungen im Einzelnen

**EAD3** enthält dasselbe wie EAD2002, in EAD3 geschrieben und beim Schreiben
gegen `ead3.rng` geprüft: Umfang und Datierung strukturiert, Namen mit
`@identifier` und `@source` des Normdatensatzes, Titel in den weiteren Sprachen
mit `@lang`. Textfelder gehen wie in EAD2002 in der Hauptsprache hinaus. Die
Validierungsseite prüft auch EAD3-Dateien.

**EAD Holding Guide** liefert eine flache Bestandsübersicht ohne Textfelder pro
Knoten.

**Memobase-RDF** ist bewusst verlustbehaftet: keine Akteur:innen, Orte, Schlagwörter
oder Ereignisse — nur Institution, Objekte, Instantiations und rund acht
Textfeldtypen. Eine Instantiation beschreibt die **Zugangskopie** (Link, Dateityp,
Grösse, Bildmasse), nicht den Master: keine Prüfsumme des Originals, und ohne
Zugangskopie kein Link. Ein Export ab einem Teilbaum liefert die übergeordneten
RecordSets mit.

**TEI pro Objekt** kennt keinen Gesamtexport, keine Hierarchie und kaum Medien.

**E-ARK DIP** (anton#697) gibt es in zwei Umfängen. *Zugang* ist eine Publikationssicht: Was ein Gast sehen darf, gleich wer exportiert — gesperrte Datensätze und Entwürfe fehlen samt Teilbaum, Datensätze mit laufender Schutzfrist behalten ihre Beschreibung, aber nicht ihre Medien, private Medien fehlen. Die Medien liegen als Nutzungskopien (`web`) in der Repräsentation `access`, beschrieben in EAD3 oder EAD 2002 (Einstellung `eark_dip_ead`), auf Wunsch zusätzlich RiC-O und CIDOC CRM als Turtle (`eark_dip_rdf`). PREMIS nennt die Funktion jeder Repräsentation und die Herkunft jeder Datei, ohne Ereignisse und ohne Personen. *Vollständig* (`--full`, nur CLI) ist eine Übergabe wie DIP und OCFL: alle Datensätze, Master in `master`, behaltene Originale in `original`, dazu das native Format (`anton-native`), PREMIS je Datensatz und das Word-Findbuch. Jedes Paket wird vor der Auslieferung geprüft; ein ungültiges wird nicht ausgeliefert. Siehe [DIP Download](download-dip.md#e-ark-dip).

**DIP, OCFL und nativer Round-Trip** führen seit anton#661 je Datensatz mit Medien eine **PREMIS-3-Datei** mit (DIP: `data/meta/<Datensatz>.premis.xml`, OCFL: `metadata/premis.xml`, nativ: `premis/<Datensatz>.xml`). Darin stehen die Dateien und behaltenen Originale mit MD5/SHA-512, Grösse und PRONOM-Format, alle Ereignisse an den Medien (Virenprüfung, Integritäts- und Formatprüfung, Formaterkennung, Formatregeln, Übergabe an die Cloud, Übernahme mit der handelnden Person) und die beteiligten Werkzeuge mit Version. Eine Formatregel bei der Übernahme ist eine *normalization* und nennt als ausführende Person, wer das Medium hinzugefügt hat; `media:migrate` ist eine *migration* und nennt das Konto, unter dem der Lauf gestartet wurde, als `<konto>@cli`. Jedes andere Ereignis nennt seit Version 0.117.0, wer es ausgelöst hat (Person, `<konto>@cli:<befehl>` oder `job:<klasse>`); ältere Ereignisse nennen nur das Werkzeug (anton#794). Eine Datei, die eine Formatregel ersetzt und nicht behalten hat, steht als eigenes Objekt ohne Datei darin, mit den Prüfsummen, der Grösse und dem Format, die die Regel vor der Umwandlung festgehalten hat; das Medium verweist auf sie als Quelle (anton#751). Seit Version 0.118.0 steht zu jeder Migration ein Rechte-Eintrag (*rightsStatement*, Handlung «migrate») mit der Grundlage: Erhaltungsauftrag, Bestätigung per Mail oder Vereinbarung ausserhalb von Anton, verknüpft mit den migrierten Dateien, dem Archiv als gewährender und Kränzle & Ritter als berechtigter Stelle (anton#807). Seit Version 0.119.0 nennt ein Eintrag auf Grund des Erhaltungsauftrags auch Fassung und SHA-256 des Strategiedokuments, das zum Zeitpunkt der Migration galt (`strategy <Fassung> sha256 <Prüfsumme>`); bei Festlegungen ohne Dokument fehlt die Angabe. METS gibt es nicht. Die ZH-Variante des DIP enthält nur Mediendateien, keine Metadaten und kein PREMIS.

**Die beiden Excel-Exporte verfolgen entgegengesetzte Zwecke.** Der *volle*
Export ist eine Auswertungssicht: er nimmt alles mit, was sich flach darstellen
lässt, und lässt sich **nicht** wieder einspielen. Die *Update-Tabelle* ist das
Gegenteil — sie enthält bewusst nur, was ein Datenupdate auch schreiben darf, und
lässt Hierarchie (`parent`) und Ereignisse weg, weil diese beim Zurückspielen
blockiert würden. Der Standort ist enthalten: er wird beim Update
geschrieben, und Umräumen im Magazin ist einer der häufigsten Gründe für ein
Massen-Update. Die Update-Tabelle führt ihn als ID, der volle Export seit Version 0.123.0 als Pfad im Magazin («Raum 1 › Regal 3 › Fach 4»), bei flachen Standorten wie bisher als Name (anton#832). Wer die schmalere Datei
nimmt, verliert also keine Information versehentlich, sondern begrenzt absichtlich
den Wirkungsbereich; im Download-Dialog lässt sich das noch weiter einschränken.

Die Ereignis-Spalten des vollen Exports führen Akteur:innen und Ort als ID (`creation_actors`, `creation_place` …). Seit Version 0.139.0 steht neben jeder dieser Spalten eine mit den Namen (`creation_actors_label`, `creation_place_label` …), in der Sprache der Oberfläche, mehrere durch «|» getrennt in der Reihenfolge der IDs (anton#908). Der Import übergeht die Namensspalten mit einem Hinweis.

Die Update-Tabelle eines **mehrsprachigen** Archivs führt den Titel
in je einer Spalte pro Inhaltssprache (`title_de`, `title_fr` …) statt in einer
einzigen. Damit ist der Round-Trip auch mehrsprachig verlustfrei: Mit einer
Spalte müsste beim Zurückspielen die Sprache des Laufs entscheiden, wohin der
Wert gehört, und ein französischer Titel landete im deutschen Feld. Einsprachige
Archive behalten die bare Spalte `titel`. Der *volle* Export gibt den Titel
weiterhin einsprachig aus — er ist eine Lesesicht, kein Rückweg.

Beides sind **keine Sicherungen**: Auch der volle Excel-Export führt weder Medien
noch Normdateien noch Formulare. Für einen Rückweg dienen der native Round-Trip
oder der SQL-Dump (siehe unten).

## RDF A+ und nativer Round-Trip sind zwei Produkte

Der **A+-Graph ist eine Discovery-Sicht, kein Backup.** Aus dem Bundle allein
lässt sich kein Anton-Mandant rekonstruieren: Es fehlen die UUIDs, der
Formularsatz, die Rohwerte und die Schutzfristen.

Für den verlustfreien Weg gibt es den **nativen Round-Trip**
(`anton:export-native` → `anton:import-native`): ein Paket im
`anton-import-format` v0.11 samt Master-Medien, das Anton wieder einliest.
Verankert über UUIDs (unbekannt → neu anlegen, bekannt → überspringen, mit
`--update` aktualisieren), Hierarchie über die UUID der übergeordneten Einheit,
alle Sprachen, Ereignisse, Textfelder **aller** Träger einschliesslich privater,
Akteur:innen als Schlagwort (anton#825; vorher gingen sie beim Re-Import verloren),
Termselect-Werte, Formularsatz, Schutzfrist, Standort samt Magazin-Pfad, Status und Detailstufe der Verzeichnung (anton#897; vorher fehlten diese vier ohne Meldung) und die Wiederanbindung der Medien. Vor jedem
Schreibvorgang wird das ganze Paket validiert; schlägt es fehl, wird
zurückgerollt.

Auch Akteur:innen, Orte und Schlagwörter tragen eine portable UUID — ein
Re-Import verankert sie daran, statt gleichnamige Normdatensätze zu verschmelzen.

Seit anton#706 kommen die Normdatensätze vollständig zurück: weitere Namen, Varianten und Abkürzungen, Typ und Untertyp, die verknüpften Normdaten (GND, Wikidata …), die Begriffsschemata mit URI und Notation, das Merkmal «vorläufig», bei Akteur:innen «privat» und die Datumsart, bei Orten Land und Koordinaten. Dazu die Beziehungen zwischen ihnen und zu Datensätzen. Vorher fehlten diese Felder, und **private Akteur:innen** gingen beim Export ganz verloren, aus Ereignissen wie aus den Deskriptoren, weil der Export auf der Konsole ohne Anmeldung läuft. Sicherungen, die vor v0.124.0 mit `anton:export-native` geschrieben wurden, haben diese Lücke.

Die Master nimmt der native Export mit, wo sie auch liegen: auf dem Anton-Server, in DIMAG oder S3, oder in [Lotte](lotte-anbindung.md). Was nicht auf der Platte liegt, holt er als Kopie, prüft sie gegen die gespeicherte Prüfsumme und bricht ab, wenn sie nicht passt. Fehlt einem Medium in Lotte die MD5 (nach einer neuen Version in Lotte), rechnet er sie aus dem Master nach. OCFL und der vollständige E-ARK DIP verfahren ebenso. Bis zur nächsten Version nannte der native Export einen Master aus DIMAG oder S3 zwar im ZIP, aber nicht im Eintrag des Mediums, und `anton:import-native` hängte ihn nicht wieder an; solche Sicherungen lassen sich nur mit den Dateien aus dem ZIP von Hand vervollständigen.

Seit anton#298 wird der Weg in eine fremde Installation mit einem ganzen Archiv automatisch geprüft. Dabei zeigten sich Lücken, die behoben sind: Das Paket hält jetzt fest, welche Medien **gesperrt** und welche in der Galerie ausgeblendet sind, dazu Reihenfolge, UUID und ursprünglichen Dateinamen der Medien sowie Links von Normdaten ohne Kennung.

!!! danger "Ältere Pakete: gesperrte Medien kommen offen an"
    Pakete, die mit v0.139.10 oder früher geschrieben wurden, sagen nicht, welche Medien gesperrt waren. Nach dem Import sind alle Medien offen. `anton:import-native` weist darauf hin; die Sperren sind vor der Veröffentlichung von Hand zu setzen. Wer noch solche Pakete als Sicherung aufbewahrt, schreibt sie besser neu.

Der Export des ganzen Archivs (ohne `--root`) nimmt seit anton#932 auch Akteur:innen, Orte und Schlagwörter mit, die kein Datensatz und keine Beziehung verwendet. Beim Export eines Teilbaums fehlen sie. Zwei Einträge mit derselben Kennung, etwa derselben GND-Nummer, bleiben zwei. Ein Paket aus dieser Version nimmt eine ältere Anton-Installation nicht an.

!!! warning "Kommentare gehen beim Round-Trip verloren"
    «Verlustfrei» bezieht sich auf die Erschliessung. Interne
    [Kommentare](comments.md) sind davon ausgenommen: Sie werden in
    einer eigenen Tabelle geführt, die kein Exporter kennt — auch der native
    nicht —, damit sie nicht versehentlich in eine Publikation geraten. Ein
    Export-Import-Zyklus lässt sie zurück.

    Wer sie mitnehmen muss, braucht den **SQL-Dump**. Das ist die Sicherung,
    die wirklich alles enthält.

Nicht enthalten und damit weiterhin SQL-Dump: Benutzerkonten, Einstellungen,
Formulardefinitionen und die KI-Daten.

## Datenschutz-Filter

RDF, TEI und EAD filtern gesperrte Datensätze und Akteur:innen, nur interne
Medien sowie interne Textfeldtypen (Archivinterne Bemerkungen, Informationen des Bearbeiters,
Kommentar) heraus.

**EAD** zeigt immer die öffentliche Sicht, wer die Datei auch erzeugt: keine
gesperrten Verzeichnungen und Entwürfe samt allem, was darunter liegt, keine
gesperrten Akteur:innen, auch nicht als Urheber:in. Die Datei eines öffentlichen
Bestands liefert Anton über OAI-PMH an alle aus. Bis v0.100.0 enthielt sie, was
die erzeugende Person sehen durfte, und immer auch die gesperrten Urheber:innen
(anton#616).

!!! warning "Reine Flag-Logik"
    Der Filter wertet das `private`-Kennzeichen aus — er ist **keine
    Rollenprüfung**. Der Download einer erzeugten RDF-Datei prüft ausser dem
    Dateinamen keine weiteren Berechtigungen.

## Dauerhafte Adresse

Seit anton#784 nennen die Exporte einen Datensatz bei seiner dauerhaften Adresse `https://<archiv>/id/<uuid>` statt bei der Seite seiner Datenbank-Nummer: EAD 2002 (`eadid/@url`, `unitid/extptr`), EAD3 (`recordid/@instanceurl`, `unitid/@identifier`), Dublin Core über OAI-PMH (`dc:identifier`, `dc:relation`), Memobase (`sameAs`), PREMIS (ein zweiter `objectIdentifier` vom Typ `URI`) und die API (`permalink`, auch bei Akteur:innen). RDF A+ und RiC-O behalten ihre eigenen IRIs und verweisen mit `rdfs:seeAlso` auf die Adresse, bei Datensätzen, Akteur:innen, Orten und Schlagworten. Der TEI-Export von zbz bleibt bei seinem Zitierformat.

## Medien ohne Datensatz

Alle Exporte gehen nach Datensätzen. Ein Medium, dessen Datensatz gelöscht ist, das aber noch in der Datenbank und auf der Platte liegt, steht deshalb in keinem Paket. Damit es nicht still fehlt, legt Anton neben einen Export des ganzen Mandanten oder eines ganzen Baums eine Liste `…-media-without-record.csv` (Medien-ID, Datei, Grösse, Prüfsummen, Pfad, ob die Datei noch da ist; anton#786):

- `anton:export-native` ohne `--root` oder mit einem Datensatz an der Spitze eines Baums: neben dem ZIP.
- RDF-Bündel (`a-plus-bundle`) ebenso, auch wenn es über die Export-Seite entsteht; dort ist die Liste in der Dateiliste herunterzuladen.
- `anton:export-dip --format=eark --full`: einmal je Lauf im Zielordner, `<slug>-media-without-record.csv`.

Gibt es keine solchen Medien, entsteht keine Liste. Was mit den Dateien geschieht, entscheidet das Archiv; `anton:audit-orphans --only=media` zeigt sie jederzeit, und der tägliche Bericht `anton:review-logs` meldet Medien, die nach dem Löschen ihres Datensatzes übrig bleiben.

**Erhaltungsstrategie** (anton#807): Zu jeder Festlegung des [Erhaltungsauftrags](preservation-mandate.md#strategiedokument) gibt Anton das Strategiedokument als JSON heraus, Byte für Byte, wie es bestätigt wurde; der Kopf `X-Content-SHA256` trägt die Prüfsumme, die auch im PREMIS-Rechte-Eintrag steht. Das Dokument beschreibt die Festlegung, nicht den Bestand, und ist darum keine Sicherung der Daten. Die Bestätigung selbst (wer, wann) steht nur in der Datenbank.

## Kernaussage

**Beschreibungsmetadaten** sind über offene Standards exzellent abgedeckt und
paketierbar. **Normdaten** haben genau einen eigenständigen Export (TEI).
**Datei-Provenienz** reist als PREMIS in DIP, OCFL und nativem Round-Trip mit.
**Ereignisgraph, Benutzer:innen, Konfiguration und KI-Daten** haben keinen
standardbasierten Export und lassen sich nur über den vollständigen SQL-Dump
sichern.
