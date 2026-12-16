# PDF: Formate und wesentliche Eigenschaften

Diese Seite legt für PDF fest, welche Fassungen Anton bevorzugt und akzeptiert, welche Eigenschaften eines PDF erhalten bleiben müssen und was Anton davon heute misst oder prüft. Sie gehört zur Reihe je Formatkategorie (anton#687), nach den [Bildern](formate-bild.md). Textformate wie DOCX, ODT und TXT stehen auf der Seite [Text](formate-text.md); PDF, das nur Fotos enthält, behandelt die Seite für Bilder.

Was hier steht, braucht Anton für drei Dinge: um zu dokumentieren, was ein PDF ausmacht (NDSA Cn-1.1), um zu prüfen, ob es das noch tut (Cn-2.1), und um nach einer Migration zu belegen, dass nichts Wesentliches verloren ging ([`media:migrate`](console-commands.md#mediamigrate)).

## Formate {#formate}

| Stufe | Format | Bedingung |
|---|---|---|
| bevorzugt | PDF/A-2u | |
| bevorzugt | PDF/A-2b | für Scans mit OCR |
| akzeptiert | PDF/A-1a, PDF/A-1b, PDF/A-2a | |
| akzeptiert | PDF/A-4 | ohne eingebettete Dateien (nicht 4f) |
| akzeptiert | PDF 1.0 bis 1.7, PDF 2.0 | Schriften eingebettet; ohne Passwort zu öffnen |
| nicht akzeptiert | PDF/A-3, PDF/A-4f | eingebettete Dateien beliebigen Typs |
| nicht akzeptiert | PDF, das sich nur mit Passwort öffnen lässt | |

**Bevorzugt** ist PDF/A-2u. PDF/A-2 erlaubt, was PDF/A-1 noch verbot (Transparenz, Ebenen, JPEG 2000), und «u» verlangt, dass jedes Zeichen einem Unicode-Zeichen zugeordnet ist: Der Text lässt sich dann suchen, kopieren und vorlesen, nicht nur ansehen. So empfiehlt es die KOST. Bei Scans stammt der Text aus der OCR und ist ohnehin nur so gut wie die Erkennung; dort genügt PDF/A-2b, das nur die Erscheinung der Seite sichert. Die OCR in Anton schreibt bei Scans PDF/A-2b; ein PDF, das schon Text hat, bleibt gewöhnliches PDF, damit Ghostscript Schriften und Vektortext nicht neu schreibt (anton#712). Die NARA führt PDF/A-1 und PDF/A-2 als bevorzugte Übernahmeformate.

**Akzeptiert** ist, wie bei den Bildern, was sich mit verbreiteten, quelloffenen Werkzeugen lesen lässt und voraussichtlich lesbar bleibt. Gewöhnliches PDF gehört dazu: Die NARA stuft PDF 1.7 und 2.0 mit geringem, PDF 1.0 bis 1.6 mit mittlerem Risiko ein und belässt beide, die KOST hält PDF «grundsätzlich» für archivtauglich. Anton wandelt PDF bei der Übernahme nicht nach PDF/A um. Nach den [Formatentscheiden](preservation.md#formatentscheide) migriert Anton erst, wenn sich eine Datei nicht mehr darstellen lässt, und eine Umwandlung nach PDF/A ist nach der KOST auch später «meist problemlos» möglich.

**Nicht akzeptiert** ist PDF/A-3. Es gleicht PDF/A-2, darf aber Dateien beliebigen Typs einbetten, etwa ein Word-Dokument oder eine Excel-Tabelle hinter einer Rechnung. Diese Dateien lassen sich weder erkennen noch prüfen, und Anton sieht sie nicht: Sie hätten weder PUID noch Formatprüfung noch Nutzungskopie. Die KOST lehnt PDF/A-3 aus diesem Grund ab. Dasselbe gilt für PDF/A-4f. Ablieferstellen liefern stattdessen PDF/A-2 und die eingebetteten Dateien als eigene Dateien. Kommt ein PDF/A-3 trotzdem an, nimmt Anton es an wie jedes PDF und hält eingebettete Dateien mit ihren Typen als Risiko fest. Im Bestand auf umberto ist PDF/A-3 eine Ausnahme: Am 23.10.2026 gab sich unter rund 70 000 geprüften PDF ein einziges als PDF/A-3 aus.

Ein PDF, das sich nur mit Passwort öffnen lässt, kann Anton weder prüfen noch darstellen. Ein PDF, das nur das Drucken oder Kopieren sperrt, lässt sich öffnen; es ist akzeptiert, und Anton hält die Verschlüsselung als Risiko fest.

Auch hier gilt: Ein Archiv führt [möglichst wenige Formate](formate-bild.md#formate). Wer PDF selbst erzeugt, etwa beim Scannen oder beim Export aus einer Textverarbeitung, wählt PDF/A-2. Die Ablieferstelle bettet alle Schriften ein, vermeidet JavaScript, Verschlüsselung, eingebettetes Audio und Video sowie die Kompression JBIG2: Ihre verlustbehaftete Mustererkennung kann Zeichen unbemerkt vertauschen, etwa eine 6 durch eine 8.

## Wesentliche Eigenschaften {#wesentliche-eigenschaften}

Gruppiert wie bei der NARA nach Erscheinung, Struktur, Verhalten und Kontext. Die NARA unterscheidet, ob ein Dokument wegen seines Inhalts oder als Beweis seiner Form aufbewahrt wird. Bei einem Protokoll zählt der Text, bei einer Publikation, einem Plan oder einer Urkunde auch, wie die Seite aussieht. Die Tabelle trennt darum zwei Stufen: «immer» und «bei fester Erscheinung».

| Gruppe | Eigenschaft | Stufe | Quelle |
|---|---|---|---|
| Erscheinung | Zahl und Folge der Seiten | immer | NARA |
| | Bilder und Grafiken | immer | NARA |
| | Formulare und Anmerkungen | immer | NARA |
| | Seitengrösse und Ausrichtung | bei fester Erscheinung | NARA |
| | Schriften mit Schnitt und Grösse | bei fester Erscheinung | NARA, KOST |
| | Farbe | bei fester Erscheinung | NARA, KOST |
| Struktur | Text, der sich extrahieren lässt, in Unicode | immer | NARA, KOST |
| | Lesezeichen (Gliederung) | immer | NARA |
| | eingebettete Dateien | immer | NARA, KOST |
| Verhalten | Das PDF lässt sich darstellen. | immer | NARA |
| | Verweise innerhalb des Dokuments | immer | NARA |
| Kontext | eingebettete Metadaten (XMP, Titel, Autor, Datum, Sprache) | immer | NARA |

Eingebettete Dateien stehen hier, obwohl PDF/A-3 nicht akzeptiert ist: Auch ein gewöhnliches PDF kann Anhänge tragen, und wo sie vorkommen, gehören sie zum Dokument.

Nicht erhalten werden müssen JavaScript, Aktionen, die Programme starten (`/Launch`), und Verweise auf andere Dateien (`/GoToR`) oder ins Web (`/URI`). Sie führen aus der Datei hinaus, und ihr Ziel bewahrt das Archiv nicht. Anton hält sie als Risiko fest, damit sichtbar ist, was in einer Migration wegfällt. Dasselbe gilt für die Verschlüsselung.

Die Fassung (PDF 1.4, PDF/A-2b) ist keine Eigenschaft, die erhalten bleiben muss. Sie wird festgehalten, weil sie sagt, was das PDF verspricht und wogegen es geprüft wird.

## Was Anton misst und prüft

Stand: Version 0.117.0.

| Eigenschaft | Gemessen | Geprüft |
|---|---|---|
| Fassung | PDF-Version, bei der Übernahme mit poppler | – |
| Zahl der Seiten | bei der Übernahme mit poppler, bei jeder Formatprüfung mit qpdf bzw. pdftocairo | bei der [Migration PDF/X → PDF/A-2b](#pdfx): gleich viele Seiten mit gleichen Seitenrahmen, jede Seite gleich gerendert |
| Darstellbar | – | bei der Übernahme und nächtlich mit [`media:validate-formats`](console-commands.md#mediavalidate-formats): qpdf; gründlich mit pdftocairo Seite für Seite, Fehler bei JPEG 2000 prüft MuPDF nach; auch beim Erzeugen der Nutzungskopie |
| Schriften eingebettet | Zahl der Schriften | Warnung, wo das PDF Text zeigt, der eine nicht eingebettete Schrift braucht (pdffonts) |
| Seitengrösse und Ausrichtung | häufigste Seitengrösse in mm, Zahl der verschiedenen Grössen, Seiten im Querformat und gedrehte Seiten | nein |
| Text extrahierbar | Schriften ohne Unicode-Zuordnung (ToUnicode) | nein; eine solche Schrift ist ein Merkmal, kein Risiko: Text lässt sich bei Standardkodierungen trotzdem extrahieren, nur erfüllt das PDF so nicht PDF/A-2u |
| Bilder | Zahl der Bilder | – |
| Eingebettete Dateien | Zahl und Typen | Warnung |
| JBIG2 | Zahl der Bilder mit JBIG2 | Warnung |
| Formulare und Anmerkungen | Formular (AcroForm oder XFA), Zahl der Felder und der Anmerkungen | Warnung bei einem Formular ohne Felder |
| Lesezeichen, Metadaten | nein | nein |
| JavaScript, Aktionen, Verweise | Anzahl je Art (qpdf, pdfinfo) | Warnung |
| Verschlüsselung | ja | Warnung |
| PDF/A-Konformität | Stufe, die das PDF beansprucht | mit veraPDF, wenn ein PDF sich als PDF/A ausgibt und veraPDF installiert ist; eine Abweichung ist eine Warnung |

Die Merkmale stehen am Medium unter **Technische Merkmale**; für ältere PDF trägt sie [`media:validate-formats`](console-commands.md#mediavalidate-formats) nach, sofern das Medium noch keine anderen Merkmale hat. Die Befunde stehen im Ereignis `format-validation` des Mediums und, zusammengezählt, unter [Preservation Planning → «Formatprüfung»](preservation-planning.md#formatpruefung).

## Grenzen

- Seitengrössen liest Anton nur für die ersten 2000 Seiten.
- Hat ein Medium schon andere Merkmale, etwa von einer TIFF-Regel, trägt `media:validate-formats` die PDF-Merkmale nicht nach.
- Lesezeichen und eingebettete Metadaten misst Anton nicht.
- veraPDF prüft nur, was sich als PDF/A ausgibt. Ein gewöhnliches PDF wird nicht gegen PDF/A geprüft, und ein PDF/A, das seine Kennung im XMP verloren hat, auch nicht.
- Scheitert bei der OCR im [QR-Upload](../user/qr-upload.md) die Umwandlung nach PDF/A, schreibt sie gewöhnliches PDF. Den Grund zeigen die Upload-Aktionen des Mediums (`pdfa_fallback`).
- Die Nutzungskopie (Ghostscript, `/ebook`) verkleinert Bilder für die Ansicht. Sie ist keine Normalisierung und kein Ersatz für den Master.
- «Darstellbar» heisst, die Werkzeuge lesen und rendern jede Seite ohne Fehler. Ob die Seite richtig aussieht, prüfen sie nicht.

## Migration PDF/X → PDF/A-2b {#pdfx}

PDF/X ist ein Standard der Druckvorstufe, kein Archivformat; die NARA empfiehlt für PDF/X «Transform». Seit Version 0.117.0 macht die Regel `pdfx_pdfa2b` aus einem PDF/X-1a (fmt/157), PDF/X-3:2002 (fmt/158) oder PDF/X-3:2003 (fmt/148) ein PDF/A-2b (fmt/477), **ohne den Seiteninhalt neu zu schreiben** (anton#565). Sie läuft nur über [`media:migrate`](console-commands.md#mediamigrate), nie bei der Übernahme.

Geändert wird nur, was das PDF über sich selbst sagt:

- Die PDF/X-Angabe (`GTS_PDFXVersion`, `GTS_PDFXConformance`) fällt weg, in den Dokumentinformationen und in XMP. Eine Datei, die sich zugleich als PDF/X und PDF/A ausgibt, erkennt Siegfried als PDF/X, und die Empfehlung der NARA bliebe.
- XMP erhält die Kennung PDF/A-2b und die Deklarationen, die PDF/A für Felder verlangt, die es nicht kennt; fehlt XMP, legt Anton es aus den Dokumentinformationen an.
- XMP an einzelnen Objekten, etwa an einer Seite, verliert ebenso die PDF/X-Angabe und erhält die Deklarationen. So bleiben seit Version 0.139.7 auch die Metadaten platzierter Bilder erhalten: Fotograf:in, Aufnahmedatum, Kontaktangaben, Kamera und Einstellungen. Weg fallen nur verschachtelte Bearbeitungsdaten, etwa Pinselstriche aus Camera Raw, und im Verlauf die Angabe, welcher Teil beim Speichern geändert wurde. Das XMP, das InDesign am Strukturelement des Dokuments ablegt (Bearbeitungsverlauf, verknüpfte Dateien), fällt weg: Es enthält Felder, die PDF/A-2 nicht zulässt. In der behaltenen PDF/X-Fassung steht es weiterhin.
- Das Druckprofil des PDF/X dient zusätzlich als Ausgabeprofil für PDF/A.
- Unvollständige Zeichensatzangaben der Schriften (`CharSet`, `CIDSet`) fallen weg; PDF/A-2 verlangt sie nicht.
- Bilder werden nicht mehr geglättet dargestellt (`Interpolate`).

Inhaltsströme, Schriften und Bilder bleiben byte-gleich. Das Ergebnis gilt nur, wenn veraPDF es als PDF/A-2b bestätigt und jede Seite, bei 100 dpi gerendert, genau dieselben Pixel hat wie vorher; sonst bleibt der Master unverändert. Danach erkennt Anton das Format neu und bewertet es mit NARA neu. Das PDF/X bleibt als [behaltene Fassung](preservation.md#behaltene-originale).

Nicht umgewandelt werden PDF/X, die schon PDF/A beanspruchen, verschlüsselt sind oder kein Druckprofil haben, und solche, deren Mängel im Inhalt liegen: Überdruck bei CMYK, Zeichenbreiten, die nicht zur Schrift passen, Transparenz ohne Ausgabeprofil, Bilder im Inhaltsstrom. Sie scheitern an veraPDF und bleiben; eine Umwandlung, die den Inhalt neu schreibt, gibt es dafür noch nicht.

Vor einem Lauf zeigt der Probelauf an Kopien, was geschähe:

```bash
php artisan media:migrate --env=rz --rule=pdfx_pdfa2b --probe --report=/tmp/pdfx-rz.csv
php artisan media:migrate --env=rz --rule=pdfx_pdfa2b --write --limit=20 --by="Name der Person"
```

Auf dem Server braucht die Regel qpdf, veraPDF und poppler; fehlt veraPDF, lehnt `media:migrate` sie ab.

## Was eine Migration prüfen muss

Für eine Regel, die PDF umwandelt, muss danach gelten:

- Die Zahl der Seiten ist gleich.
- Seitengrösse und Ausrichtung jeder Seite sind gleich.
- Der extrahierbare Text ist gleich, abgesehen von Leerraum.
- Alle Schriften sind eingebettet.
- veraPDF bestätigt die Ziel-Fassung.
- Formulare, Anmerkungen, Lesezeichen und Metadaten sind übernommen, oder ihr Wegfall ist im Ereignis festgehalten.
- Die abgelieferte Datei bleibt als [Original](preservation.md#behaltene-originale), denn Ghostscript schreibt Schriften und Bilder neu.

`pdfx_pdfa2b` erfüllt das so: Seitenzahl und Seitenrahmen sind gleich, jede Seite sieht pixelgleich aus; der Text ist derselbe, weil die Inhaltsströme unverändert bleiben; veraPDF bestätigt PDF/A-2b und damit auch die eingebetteten Schriften; Formulare, Anmerkungen und Lesezeichen bleiben unberührt, die geänderten Angaben stehen im Ereignis; das PDF/X bleibt als Fassung.

## Quellen

- National Archives and Records Administration (NARA), Digital Preservation Framework: [Preservation Action Plan for Textual and Word Processing](https://github.com/usnationalarchives/digital-preservation/blob/master/Digital_Preservation_Record_Categories/NARA_PreservationActionPlan_TextualAndWordProcessing.md), Plan Date 2023-11-22. Wesentliche Eigenschaften in vier Gruppen, die Unterscheidung nach Inhalt und Beweiswert, bevorzugte und akzeptierte Übernahmeformate.
- NARA: [Preservation Action Plan for Presentation and Publishing](https://github.com/usnationalarchives/digital-preservation/blob/master/Digital_Preservation_Record_Categories/NARA_PreservationActionPlan_PresentationAndPublishing.md), Plan Date 2023-12-05. Dieselben Eigenschaften für Publikationen, dazu eingebettetes Audio und Video.
- NARA: [Preservation Action Plan, Format-Tabelle](https://github.com/usnationalarchives/digital-preservation/tree/master/Digital_Preservation_Plan_Spreadsheet), Stand 2026-03-20. Risiko und Handlung je PDF-Fassung.
- NARA: [Bulletin 2014-04, Format Guidance for the Transfer of Permanent Electronic Records](https://www.archives.gov/records-mgmt/bulletins/2014/2014-04.html). Übernahmeformate, auf die sich die Pläne beziehen.
- KOST, Katalog archivischer Dateiformate (KaD), Version 7.1, Mai 2026: [Text, Zusammenfassung](https://kost-ceco.ch/cms/kad_text_intro_de.html), [PDF](https://kost-ceco.ch/cms/kad_pdf_de.html), [PDF/A-2](https://kost-ceco.ch/cms/kad_pdfa2_de.html) und [PDF/A-3](https://kost-ceco.ch/cms/kad_pdfa3_de.html). Empfohlene und akzeptierte Fassungen, PDF/A-2u, Ablehnung von PDF/A-3, Bedingungen für gewöhnliches PDF, JBIG2.
- [veraPDF](https://verapdf.org/): quelloffener Prüfer für PDF/A, von der PDF Association und der Open Preservation Foundation.
- Archivematica 1.17: [Preservation planning](https://www.archivematica.org/en/docs/archivematica-1.17/user-manual/preservation/preservation-planning/). Zum Vergleich: Die Format Policy Registry sieht für PDF eine Normalisierung nach PDF/A mit Ghostscript vor, jedes Archiv kann das ändern; wesentliche Eigenschaften legt Archivematica nicht fest, und nach der Normalisierung prüft es keine.
- NDSA: [Levels of Digital Preservation, Version 2.1](https://ndsa.org/publications/levels-of-digital-preservation/), März 2026, Anforderungen Cn-1.1 und Cn-2.1.
