# Namen abgleichen mit OpenRefine

Anton bietet für Akteur:innen, Orte und Schlagwörter je einen Abgleichdienst nach der [Reconciliation-API](https://www.w3.org/community/reports/reconciliation/CG-FINAL-specs-0.2-20230410/) (Version 0.2). So lassen sich Namen aus einer Tabelle in [OpenRefine](https://openrefine.org/) den Einträgen eines Archivs zuordnen.

## Einrichten

1. In OpenRefine in der Spalte mit den Namen **Reconcile → Start reconciling** wählen.
2. **Add standard service** wählen und die Adresse für das gewünschte Register eintragen:

    | Register | Adresse |
    |---|---|
    | Akteur:innen | `https://<archiv>/api/actors/reconcile` |
    | Orte | `https://<archiv>/api/places/reconcile` |
    | Schlagwörter | `https://<archiv>/api/keywords/reconcile` |

3. Den Typ wählen und **Start reconciling** drücken. Der allgemeine Typ (**Akteur:in**, **Ort**, **Schlagwort**) sucht im ganzen Register. Ein engerer wie **Person** lässt alle anderen Einträge weg, auch solche ohne Typ.

Gesucht wird nur in den Einträgen dieses Archivs. Bei einem öffentlichen Archiv braucht es keine Anmeldung; ist es nicht öffentlich, antwortet der Dienst mit 401.

## Ergebnis

Je Zeile schlägt Anton Einträge mit einer Punktzahl von 0 bis 100 vor. Automatisch zugeordnet wird nur ein eindeutiger, exakter bester Treffer, alle anderen Zeilen entscheidet man in OpenRefine. Gibt es zwei Einträge mit demselben Namen, ordnet Anton keinen davon zu. Der Name eines Vorschlags führt zur Seite des Eintrags.

Verglichen werden die Bezeichnung in allen Sprachen, alternative Namen, Varianten und Abkürzungen sowie die Form, in der Anton den Eintrag anzeigt, bei Orten etwa «Bahnhof / Zürich (ZH)». Gross- und Kleinschreibung, Akzente und die Reihenfolge der Wörter zählen nicht.

## Weitere Spalten einbeziehen

Heissen mehrere Einträge gleich, entscheidet eine weitere Spalte der Tabelle. Man trägt sie im Dialog rechts unter **As property** ein: den Anfang der Eigenschaft tippen und sie aus der Liste wählen.

| Eigenschaft | Register | Vergleich |
|---|---|---|
| `gnd`, `wikidata`, `geonames` und andere Normdateien, die im Archiv vorkommen | alle | Nummer oder Webadresse |
| `date_start`, `date_end` (Von, Bis) | Akteur:innen | das Jahr; bei «ca.» im Eintrag sind zehn Jahre Abstand erlaubt |
| `state` (Kanton) und `country` (Land) | Orte | Name oder Kürzel, wie es in Anton steht |

- Dieselbe Kennung stellt den Eintrag an die erste Stelle, auch wenn er anders heisst. Automatisch zugeordnet wird er nur, wenn der Name ähnlich ist.
- Eine andere Kennung oder ein anderes Jahr zieht 20 Punkte ab. Ein solcher Eintrag wird nie automatisch zugeordnet.
- Fehlt die Angabe in der Tabelle oder in Anton, zählt der Name allein.

Einen Treffer von Hand sucht man in OpenRefine mit **Search for match**; Anton schlägt beim Tippen Einträge vor.

## Daten aus Anton in die Tabelle holen

Nach dem Abgleich lassen sich Angaben der zugeordneten Einträge als neue Spalten holen: in der abgeglichenen Spalte **Edit column → Add columns from reconciled values** wählen und die gewünschten Eigenschaften anklicken. Leer bleiben Zeilen ohne zugeordneten Eintrag.

- Alle Register: Name, weitere Namen, Typ, Beschreibung, dauerhafter Link und die Kennungen der Normdateien, etwa die GND-Nummer.
- Akteur:innen: Anfangs- und Enddatum, dazu das Geschlecht, sofern das Archiv es öffentlich zeigt.
- Orte: Gemeinde, Kanton, Land, Adresse und Koordinaten.

Anton gibt nur aus, was auch die öffentliche Schnittstelle zeigt. Interne Kommentare und gesperrte Akteur:innen sind nicht dabei. Hat ein Eintrag mehrere Werte, legt OpenRefine dafür weitere Zeilen an.

## Grenzen

- Höchstens 50 Abfragen je Anfrage und 25 Treffer je Abfrage, ohne Angabe 5.
- Höchstens 100 Einträge und 50 Eigenschaften je Anfrage beim Holen von Daten.

## Direkt abfragen

```bash
curl -X POST https://<archiv>/api/actors/reconcile \
  --data-urlencode 'queries={"q0":{"query":"Muster, Anna","type":"person","limit":3}}'
```

Die Antwort steht unter dem Schlüssel der Abfrage: `{"q0":{"result":[…]}}`. Ohne `queries` liefert dieselbe Adresse die Beschreibung des Dienstes.
