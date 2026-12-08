# Open Source Packages für ANTON

Für Anton entwickeln wir kontinuierlich Open Source Pakete, die wir unter einer Open Source Lizenz (meist MIT) veröffentlichen: 

## kraenzle-ritter Packages

### [kraenzle-ritter/format-validation](https://github.com/kraenzle-ritter/format-validation)

Prüft, ob eine Datei ist, was sie zu sein vorgibt, und ob sie unversehrt ist: PDF mit qpdf und veraPDF, TIFF und andere Bilder, Audio und Video mit ffprobe, Text, CSV, XML, JSON, Office- und OpenDocument-Dateien. Bestimmt dazu Merkmale wie Zeichenkodierung von Texten oder Dauer und Codecs von Audio und Video. Anton und Lotte, das Digitale Archiv zu Anton, prüfen damit gleich.

### [kraenzle-ritter/markdown-to-xml](https://github.com/kraenzle-ritter/markdown-to-xml)

Konvertiert Markdown in XML für Archive und Editionen: TEI, EAD 2002 und EAD3 aus einem Parser, je Projekt einstellbar und um eigene Schreibweisen erweiterbar. Anton erzeugt damit die Notizen und Transkriptionen in seinen TEI- und EAD-Exporten. Ersetzt markdown-to-tei und markdown-to-ead.

### [kraenzle-ritter/media-conversions](https://github.com/kraenzle-ritter/media-conversions)

Erzeugt Nutzungskopien und Vorschaubilder aus den Mastern: eine Tabelle der Umwandlungen je Formatgruppe (Bilder, PDF, Office-Dateien, Video, Audio, Text), jeder Lauf mit Zeitgrenze, der Master wird nur gelesen, das Ergebnis vor dem Ersetzen geprüft. Gemeinsam genutzt von Anton und Lotte.

### [kraenzle-ritter/nara-risk](https://github.com/kraenzle-ritter/nara-risk)

Implementiert die NARA (US National Archives and Records Administration) Risikobewertung für digitale Dateiformate. Bewertet Dateiformate (Pronom ID) nach ihrer Nachhaltigkeit und ihrem Risiko für die Langzeitarchivierung.

### [kraenzle-ritter/puidentify](https://github.com/kraenzle-ritter/puidentify)

PHP-Wrapper für Siegfried und/oder Fido zur Identifikation von Dateiformaten mittels PRONOM IDs. Ermöglicht die präzise Bestimmung von Dateiformaten für die digitale Langzeitarchivierung.

### [kraenzle-ritter/resources](https://github.com/kraenzle-ritter/resources)

Package für die Speicherung/Verwaltung von Links auf Authority Files/Databases (like GND, Geonames, Wikipedia, Metagrid). 

### [kraenzle-ritter/sipper](https://github.com/kraenzle-ritter/sipper)

SIP (Submission Information Package) Parser (eCH-0160).

### [kraenzle-ritter/text-extraction](https://github.com/kraenzle-ritter/text-extraction)

Holt den Text aus den Mastern, in UTF-8, für die Volltextsuche: PDF über die Textebene (pdftotext), Text und CSV nach der erfassten Kodierung, Office- und OpenDocument-Dateien über office2text, Scans und Bilder per OCR. Am Zeilenende getrennte Wörter werden wieder zusammengefügt. Gemeinsam genutzt von Anton und Lotte.

### [kraenzle-ritter/timelogger](https://github.com/kraenzle-ritter/timelogger)

Logging-Utility für Performance-Monitoring und Zeitmessung in ANTON. 

## ottosmops Packages

### [ottosmops/antondate](https://github.com/ottosmops/antondate)

Datumsverarbeitung und -validierung speziell für ANTON. Unterstützt verschiedene Datumsformate und unscharfe Datierungen (z.B. "ca. 1920", "1920-1930").

### [ottosmops/consoleoutput](https://github.com/ottosmops/consoleoutput)

Utility für Konsolenausgaben in Laravel Artisan Commands. 

### [ottosmops/ids](https://github.com/ottosmops/ids)

Utility für das Parsen numerischer Angaben mit Trenn- und Biszeichen.

### [ottosmops/office2text](https://github.com/ottosmops/office2text)

Extraktion von Textinhalten aus Microsoft Office Dateien (Word, Excel, PowerPoint) für die Volltextindexierung. Ermöglicht die Durchsuchbarkeit von Office-Dokumenten in ANTON.

### [ottosmops/pdftotext](https://github.com/ottosmops/pdftotext)

Extraktion von Textinhalten aus PDF-Dateien für die Volltextindexierung. PHP-Wrapper für das pdftotext Command-Line Tool.

### [ottosmops/pdftothumb](https://github.com/ottosmops/pdftothumb)

Generierung von Thumbnail-Bildern aus PDF-Dateien. Erstellt Vorschaubilder für die Darstellung in ANTON.

### [ottosmops/pdfunite](https://github.com/ottosmops/pdfunite)

Zusammenführen mehrerer PDF-Dateien zu einem einzelnen Dokument. PHP-Wrapper für das pdfunite Command-Line Tool.

### [ottosmops/pdfvalidate](https://github.com/ottosmops/pdfvalidate)

Validierung von PDF-Dateien auf strukturelle Integrität und Konformität mit PDF-Standards. Erkennt beschädigte oder problematische PDFs vor der Archivierung.

### [ottosmops/settings](https://github.com/ottosmops/settings)

Zentrale Verwaltung von Konfigurationseinstellungen für ANTON. Ermöglicht kundenspezifische Konfigurationen und Anpassungen.

### [ottosmops/xmltoolkit](https://github.com/ottosmops/xmltoolkit)

Toolkit für die Verarbeitung und Transformation von XML-Dokumenten.

### [ottosmops/xmlvalidator](https://github.com/ottosmops/xmlvalidator)

Validierung von XML-Dokumenten gegen XML-Schemas (XSD). Stellt sicher, dass exportierte XML-Daten den archivalischen Standards entsprechen.

## ritterg Packages

### [ritterg/sru-ao](https://github.com/ritterg/sru-ao)

SRU (Search/Retrieve via URL) Client für Archives Online (Swiss Archives Portal). Ermöglicht die Suche und den Datenaustausch mit dem Schweizer Archivportal und anderen SRU-kompatiblen Systemen.

---

Stand: November 2025
