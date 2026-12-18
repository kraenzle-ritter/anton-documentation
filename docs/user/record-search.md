# Suche über der Liste

Eine neue Suche im Archivkatalog ist im Versuch: Suche und Filter sollen in einer Zeile über der Tabelle stehen. Einzelne Archive probieren sie mit uns aus. Bis sie fertig ist, kann sich noch einiges ändern; die Beschreibung folgt danach. Wer sie ausprobieren möchte, meldet sich bei k & r.

Sonst gilt die Seite der [erweiterten Suche](search.md). Diese Seite beschreibt die Filter über den Listen.

## Filter über jeder Liste

Über jeder Liste von Verzeichnungseinheiten stehen zwei Filter:

| Filter | Wirkung |
|---|---|
| **Liste filtern** | Text, der in der Liste vorkommen muss |
| **Zeitraum** (von, bis) | Verzeichnungseinheiten, deren Entstehungszeitraum diesen Zeitraum berührt; Einheiten ohne Datierung fallen heraus |

Beide Filter grenzen nur die Liste darunter ein, nicht die übrige Seite. Den Zeitraum zeigt Anton nur, wo das Archiv ihn gewählt hat (`list_filters`, siehe [Einstellungen](#einstellungen)); sonst steht der Textfilter allein. Wie viele Zeilen eine Liste zeigt, steht nicht mehr über der Liste, sondern im [Profil](profile.md) unter «Einträge pro Seite».

## Volltext aus dem Suchindex

Archive mit [Typesense](../admin/typesense.md) können den Volltext dieser Suche aus dem Suchindex holen (`record_search_index`). Der Suchindex toleriert Tippfehler und findet Treffer im Text von Medien, etwa in PDFs. Archivbaum, Filter, Zeitraum, Sortierung und Seiten kommen weiterhin aus der Datenbank; Tabelle, Trefferzahl und Exporte zeigen darum dieselben Verzeichnungseinheiten.

Findet der Suchindex mehr als 5000 Treffer oder antwortet er nicht, sucht die Datenbank.

## Einstellungen

| Einstellung | Wirkung | Vorgabe |
|---|---|---|
| `record_search` | Neue Suche im Archivkatalog für alle einschalten; im Versuch, bitte nur nach Absprache | aus |
| `record_search_index` | Volltext dieser Suche aus dem Suchindex (setzt Typesense voraus) | aus |
| `list_filters` | Filter über den Listen für Mitarbeitende, in Reihenfolge: `search` (Text), `period` (Zeitraum); leer = keine | `search` (nur Text) |
| `list_filters_extern` | dasselbe für die Öffentlichkeit | `search` (nur Text) |
| `search_facets_extern` | Filter der Suche für die Öffentlichkeit, Schlüssel wie `search_facets` | wie `search_facets` |

Archive, deren Suche ganz auf Typesense umgestellt ist (`search_typesense_enabled`), holen den Volltext ebenfalls aus dem Suchindex.
