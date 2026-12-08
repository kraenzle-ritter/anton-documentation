# Paquets open source pour ANTON

Nous développons en continu des paquets open source pour Anton et les publions sous une licence libre (le plus souvent MIT) :

## Paquets kraenzle-ritter

### [kraenzle-ritter/format-validation](https://github.com/kraenzle-ritter/format-validation)

Vérifie si un fichier est bien ce qu'il prétend être et s'il est intact : PDF avec qpdf et veraPDF, TIFF et autres images, audio et vidéo avec ffprobe, texte, CSV, XML, JSON, fichiers Office et OpenDocument. Détermine aussi des caractéristiques comme l'encodage des textes ou la durée et les codecs de l'audio et de la vidéo. Anton et Lotte, l'archive numérique d'Anton, vérifient ainsi les fichiers de la même manière.

### [kraenzle-ritter/markdown-to-xml](https://github.com/kraenzle-ritter/markdown-to-xml)

Convertit du Markdown en XML pour les archives et les éditions : TEI, EAD 2002 et EAD3 à partir d'un seul analyseur, configurable par projet et extensible avec des notations propres. Anton l'utilise pour les notes et les transcriptions de ses exports TEI et EAD. Remplace markdown-to-tei et markdown-to-ead.

### [kraenzle-ritter/media-conversions](https://github.com/kraenzle-ritter/media-conversions)

Produit les copies de consultation et les vignettes à partir des masters : une table de conversions par groupe de formats (images, PDF, fichiers Office, vidéo, audio, texte), chaque exécution avec un délai maximal, le master seulement lu, le résultat vérifié avant de remplacer le précédent. Partagé par Anton et Lotte.

### [kraenzle-ritter/nara-risk](https://github.com/kraenzle-ritter/nara-risk)

Met en œuvre l'évaluation des risques de la NARA (US National Archives and Records Administration) pour les formats de fichiers numériques. Évalue les formats (identifiant PRONOM) selon leur pérennité et leur risque pour l'archivage à long terme.

### [kraenzle-ritter/puidentify](https://github.com/kraenzle-ritter/puidentify)

Wrapper PHP pour Siegfried et/ou Fido permettant d'identifier les formats de fichiers au moyen des identifiants PRONOM. Permet une détermination précise des formats pour l'archivage numérique à long terme.

### [kraenzle-ritter/resources](https://github.com/kraenzle-ritter/resources)

Paquet pour l'enregistrement et la gestion de liens vers des fichiers et bases de données d'autorité (GND, Geonames, Wikipedia, Metagrid, etc.).

### [kraenzle-ritter/sipper](https://github.com/kraenzle-ritter/sipper)

Analyseur de SIP (Submission Information Package) selon eCH-0160.

### [kraenzle-ritter/text-extraction](https://github.com/kraenzle-ritter/text-extraction)

Extrait le texte des masters, en UTF-8, pour la recherche plein texte : PDF par leur couche de texte (pdftotext), texte et CSV selon l'encodage enregistré, fichiers Office et OpenDocument par office2text, numérisations et images par OCR. Les mots coupés en fin de ligne sont recollés. Partagé par Anton et Lotte.

### [kraenzle-ritter/timelogger](https://github.com/kraenzle-ritter/timelogger)

Utilitaire de journalisation pour le monitoring des performances et la mesure des temps dans ANTON.

## Paquets ottosmops

### [ottosmops/antondate](https://github.com/ottosmops/antondate)

Traitement et validation des dates spécifiquement pour ANTON. Prend en charge différents formats de date et les datations approximatives (p. ex. «&nbsp;ca. 1920&nbsp;», «&nbsp;1920-1930&nbsp;»).

### [ottosmops/consoleoutput](https://github.com/ottosmops/consoleoutput)

Utilitaire pour les sorties console dans les commandes Artisan de Laravel.

### [ottosmops/ids](https://github.com/ottosmops/ids)

Utilitaire pour l'analyse d'indications numériques comportant des séparateurs et des caractères d'intervalle.

### [ottosmops/office2text](https://github.com/ottosmops/office2text)

Extraction du contenu textuel de fichiers Microsoft Office (Word, Excel, PowerPoint) pour l'indexation en texte intégral. Rend les documents Office consultables dans ANTON.

### [ottosmops/pdftotext](https://github.com/ottosmops/pdftotext)

Extraction du contenu textuel de fichiers PDF pour l'indexation en texte intégral. Wrapper PHP pour l'outil en ligne de commande pdftotext.

### [ottosmops/pdftothumb](https://github.com/ottosmops/pdftothumb)

Génération de vignettes à partir de fichiers PDF. Crée les images de prévisualisation affichées dans ANTON.

### [ottosmops/pdfunite](https://github.com/ottosmops/pdfunite)

Fusion de plusieurs fichiers PDF en un seul document. Wrapper PHP pour l'outil en ligne de commande pdfunite.

### [ottosmops/pdfvalidate](https://github.com/ottosmops/pdfvalidate)

Validation de fichiers PDF quant à leur intégrité structurelle et leur conformité aux normes PDF. Détecte les PDF endommagés ou problématiques avant l'archivage.

### [ottosmops/settings](https://github.com/ottosmops/settings)

Gestion centralisée des paramètres de configuration d'ANTON. Permet des configurations et adaptations propres à chaque client·e.

### [ottosmops/xmltoolkit](https://github.com/ottosmops/xmltoolkit)

Boîte à outils pour le traitement et la transformation de documents XML.

### [ottosmops/xmlvalidator](https://github.com/ottosmops/xmlvalidator)

Validation de documents XML par rapport à des schémas XML (XSD). Garantit que les données XML exportées respectent les normes archivistiques.

## Paquets ritterg

### [ritterg/sru-ao](https://github.com/ritterg/sru-ao)

Client SRU (Search/Retrieve via URL) pour Archives Online (portail suisse des archives). Permet la recherche et l'échange de données avec le portail suisse des archives et d'autres systèmes compatibles SRU.

---

État : novembre 2025
