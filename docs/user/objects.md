# Verzeichnungseinheiten

Die Verzeichnungseinheit ist der zentrale Datensatz in Anton. Sie steht immer an
einer Stelle der [Tektonik](hierarchy.md) — als Archiv, Bestand, Serie, Dossier
oder Einzelstück.

## Neue Datensätze anlegen

Anton kennt kein leeres Formular «Neuer Datensatz». Ausgangspunkt ist immer ein
bestehender Datensatz: Von dort aus wird festgelegt, wo die neuen Einheiten
eingehängt werden.

1. Auf der Detail- oder Bearbeitungsansicht die Taste **Neu** anklicken. Es
   öffnet sich das Fenster «Neue Datensätze erstellen».
2. **Anzahl** angeben — mehrere Geschwister lassen sich in einem Schritt anlegen, höchstens 500.
3. **Position** wählen: **vor**, **in** oder **nach** dem aktuellen Datensatz.
   Bei «in» wird der aktuelle Datensatz zum übergeordneten, bei «vor» und «nach»
   entsteht ein Geschwister.
4. **Verzeichnungsstufe** wählen. Das Auswahlfeld erscheint erst, nachdem eine
   Position gewählt wurde, und enthält nur die an dieser Stelle zulässigen
   Stufen — unter einem Dossier also nur Dossier und Einzelstück.

![Fenster «Neue Datensätze erstellen»](images/erschliessen-neu.png)

Mit **Anlegen** vergibt Anton die [Signatur](identifiers.md) automatisch und
öffnet direkt die Bearbeitungsmaske des ersten neuen Datensatzes.

!!! note "Archive anlegen"
    Ein Archiv auf oberster Ebene lässt sich über diesen Weg nicht erstellen, da
    er einen bestehenden Datensatz voraussetzt. Die Ersteinrichtung erfolgt durch
    die Administration.

## Bearbeiten

Die Bearbeitungsmaske ist eine durchgehende Liste, gegliedert durch grau
hinterlegte Abschnitte:

![Bearbeitungsmaske einer Verzeichnungseinheit](images/erschliessen-edit.png)

Welche Abschnitte und Felder erscheinen, hängt vom
[Formularsatz](forms.md) ab und ist pro Archiv konfigurierbar. Im
Standardformular sind es: Identifikation, Kontext, Inhalt und innere Ordnung,
Zugangs- und Benutzungsbestimmungen, Sachverwandte Unterlagen, Anmerkungen und
Verzeichnungskontrolle. Nicht jede Verzeichnungsstufe zeigt alle Abschnitte — beim
Einzelstück fehlt «Kontext».

Jeder Abschnitt hat rechts eine eigene Taste **Speichern**; zusätzlich steht eine
am Ende des Formulars. Gespeichert wird jeweils das ganze Formular, nicht nur der
Abschnitt. Nach dem Speichern wechselt Anton in die Detailansicht.

!!! warning "Signaturen sind nicht eindeutig"
    Anton erzwingt keine eindeutigen Signaturen. Wird eine bereits vergebene
    Signatur eingetragen, erscheint beim Speichern ein Hinweis mit Verweis auf
    die betroffenen Datensätze — gespeichert wird trotzdem. Der Hinweis ist
    bewusst nicht blockierend, weil Dubletten in der Praxis vorkommen.

## Kopieren

Auf der Detailansicht — nicht in der Bearbeitungsmaske — steht die Taste
**Kopieren**. Im Fenster «Datensatz kopieren» wird die Anzahl Kopien angegeben, höchstens 500.
Kopiert werden Titel, Textfelder, Ereignisse, Akteur:innen, Orte und Schlagwörter;
die Kopie wird als Geschwister direkt hinter dem Original eingehängt und erhält
eine neue Signatur. Medien werden nicht mitkopiert.

## Löschen

Die Taste **Löschen** öffnet das Fenster «Datensatz löschen» mit der Rückfrage «Diesen Datensatz wirklich löschen?». Zur Bestätigung ist das **eigene Passwort** einzugeben.

Im Feld **Grund der Löschung** lässt sich festhalten, warum der Datensatz gelöscht wird und auf wessen Entscheid, etwa «Kassation nach Entscheid vom …» oder «Dublette von …». Das Feld ist freiwillig. Der Grund bleibt mit Signatur, Titel, Textfeldern und den Prüfsummen der Medien im Bestandsprotokoll (**Administration → Protokolle**), auch wenn der Datensatz gelöscht ist.

Hat der Datensatz untergeordnete Datensätze, nennt das Fenster, wie viele mitgelöscht werden und wie viele Dateien mit welcher Grösse. Zur Bestätigung ist dann zusätzlich die **Signatur** des Datensatzes einzutippen, ohne Signatur die Anzahl der Datensätze. Bearbeiter:innen dürfen höchstens so viele Datensätze auf einmal löschen, wie die Einstellung `delete_max_records` erlaubt (Vorgabe 5); eine grössere Löschung nimmt ein Admin vor. Auf der **obersten Stufe** lässt sich ein Archiv löschen, wenn es leer ist (keine Datensätze darunter, keine Dateien) und noch ein anderes besteht. Alles andere löscht dort nur ein Superuser; andere sehen die Taste dann nicht.

!!! danger "Löschen ist endgültig"
    Anton führt keinen Papierkorb. Gelöscht werden der Datensatz, alle
    untergeordneten Verzeichnungseinheiten und deren Medien samt Dateien. Ein
    Wiederherstellen ist nur über eine [Sicherung](../admin/restore.md) möglich.
