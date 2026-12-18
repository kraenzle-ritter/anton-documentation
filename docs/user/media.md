# Medien 

Bei Import von Medien erstellt Anton normalerweise eine Benutzungskopie. Diese ist für die Verwendung im Web optimiert. Wenn sie nicht aus anderen Gründen gesperrt sind, haben externe User nur Zugriff auf diese Webversion.

## Medienformate

Grundsätzlich empfiehlt es sich, als Eingangsformate möglichst wenig verschiedene Formate zu verwenden. Das macht die Handhabung und langfristige Pflege überschaubarer und einfacher. Ausserdem gibt es Dateiformate, die für die Archivierung besser geeignet sind als andere. Darüber informieren zahlreiche staatliche Archive und auf digitale Langzeitarchivierung spezialisierte Stellen.  

Für die folgenden Formate werden in Anton Benutzungskopien angefertigt; eine Erweiterung ist bei Bedarf jederzeit einfach implementierbar. Der Import anderer Formate ist möglich, sollte aber wenn möglich getestet werden. Manche Formate werden nicht konvertiert (z.B. DOCX, XLSX, TXT, ZIP).

### Foto  
- TIFF  
- JPEG2000  
- PNG  
- JPEG

### Dokumente  
- PDF/A
- PDF

### Video
- MP4  
- Quicktime

### Audio
- WAV  
- MPEG  
- MP3  

## Technische Metadaten (AV)

Anton misst Ton und Video bei der Übernahme mit `ffprobe` und zeigt die
Werte am Medium unter «Technische Merkmale»: Container, Dauer, Bitrate,
Bild (Codec, Grösse, Seitenverhältnis, Bildrate) und Ton (Codec, Kanäle,
Abtastrate, Bittiefe). Für ältere Medien trägt der nächtliche Lauf der
Formatprüfung die Merkmale nach.

Die Werte gehen auch in den RDF-Export (Memobase-, RiC- und A+-Profil) als
EBUcore-Properties, siehe [RDF-Export](../admin/download-rdf.md). Bei Fotos
geht nur die Bildgrösse mit.

## Alternativtext {#alternativtext}

Auf der Medienseite des Datensatzes lässt sich zu jedem Bild ein Alternativtext je Sprache eintragen. Er beschreibt das Bild für Menschen, die es nicht sehen, etwa mit einem Screenreader. Ohne Eintrag gilt der Titel des Datensatzes.

## Reihenfolge der Medien ändern

Die Reihenfolge der Medien einer Verzeichnungseinheit lässt sich ändern,
ohne sie löschen und neu hochladen zu müssen.

Im **Medien-Reiter** der Verzeichnungseinheit steht bei jedem Medium ein Paar
Pfeiltasten (↑ ↓). Ein Klick verschiebt das Medium um eine Position innerhalb
seiner Sammlung. Beim ersten und beim letzten Medium ist die jeweilige Taste
deaktiviert.

Die Reihenfolge gilt für die Galerie der Verzeichnungseinheit und für das Vorschaubild in der Liste: Beide beginnen mit dem ersten Medium. Ein neu hochgeladenes Medium kommt ans Ende.

Die allgemeine Galerie über alle Verzeichnungseinheiten zeigt das Neueste zuerst. Das Vorschaubild in den Suchergebnissen von Suche V2 folgt den Pfeiltasten noch nicht.

Bilder und Dokumente werden getrennt sortiert: Ein Bild kann nicht mit einem
Dokument den Platz tauschen.

Das Umsortieren ist eine sichtbare Änderung und wird entsprechend am
Datensatz vermerkt (Änderungsdatum, bearbeitende Person,
Bearbeitungsprotokoll). Nötig ist dafür dieselbe Berechtigung wie zum
Löschen eines Mediums.


## Originalmedien bereitstellen
Um für Kundinnen die originalen Medien bereitzustellen, kann man in einer Verzeichnungseinheit den Medien-Reiter aufrufen:

![Medienreiter](images/transfer-ordner-1.png)
 
Dort die Taste «Kopiere Master in den Transferordner» anklicken.

![Kopiere Master in den Transferordner](images/transfer-ordner-2.png)

Mit Klick auf «Link in die Zwischenablage kopieren» den Link kopieren.

![Kopiere Master in den Transferordner](images/transfer-ordner-3.png)

Den Link der Kund:in per Email zukommen lassen. Der Link ist eine Woche gültig, danach wird die kopierte Datei automatisch gelöscht. Jede Kopie bekommt einen eigenen Link, der sich nicht erraten lässt. Wer den Link hat, kann die Datei ohne Anmeldung herunterladen: Er gehört nur an die Person, für die er bestimmt ist.
