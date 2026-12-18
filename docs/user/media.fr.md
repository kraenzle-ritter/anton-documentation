# Médias

Lors de l'import de médias, Anton crée normalement une copie de consultation. Celle-ci est optimisée pour un usage web. À moins d'être bloqués pour d'autres motifs, les utilisateur·trice·s externes n'ont accès qu'à cette version web.

## Formats de médias

De manière générale, il est recommandé d'utiliser aussi peu de formats d'entrée différents que possible. Cela rend la manipulation et la maintenance à long terme plus lisibles et plus simples. Il existe en outre des formats de fichiers mieux adaptés à l'archivage que d'autres. De nombreuses archives publiques et des services spécialisés dans l'archivage numérique à long terme donnent des informations à ce sujet.

Pour les formats suivants, Anton produit des copies de consultation ; une extension est facilement implémentable à tout moment si nécessaire. L'import d'autres formats est possible, mais devrait si possible être testé. Certains formats ne sont pas convertis (p. ex. DOCX, XLSX, TXT, ZIP).

### Photo  
- TIFF  
- JPEG2000  
- PNG  
- JPEG

### Documents  
- PDF/A
- PDF

### Vidéo
- MP4  
- Quicktime

### Audio
- WAV  
- MPEG  
- MP3  

## Métadonnées techniques (AV)

Anton mesure le son et la vidéo avec `ffprobe` lors de l'intégration et
affiche les valeurs sur le média sous « Caractéristiques techniques » :
conteneur, durée, débit, image (codec, taille, format d'image, fréquence
d'images) et son (codec, canaux, fréquence d'échantillonnage, profondeur de
bits). Pour les médias plus anciens, le contrôle de format nocturne complète
les caractéristiques.

Les valeurs sont aussi livrées dans l'export RDF (profils Memobase, RiC et A+)
sous forme de propriétés EBUcore, voir [Export RDF](../admin/download-rdf.md).
Pour les photographies, seule la taille de l'image est livrée.

## Texte alternatif {#alternativtext}

Sur la page des médias de la notice, un texte alternatif peut être saisi pour chaque image, un par langue. Il décrit l’image pour les personnes qui ne la voient pas, par exemple avec un lecteur d’écran. À défaut, le titre de la notice est utilisé.

## Modifier l'ordre des médias

L'ordre des médias d'une unité de description peut être modifié sans devoir
les supprimer et les téléverser à nouveau.

Dans l'**onglet des médias** de l'unité de description, chaque média dispose
d'une paire de flèches (↑ ↓). Un clic déplace le média d'une position à
l'intérieur de sa collection. Pour le premier et le dernier média, la flèche
correspondante est désactivée.

L'ordre s'applique à la galerie de l'unité de description et à la vignette dans la liste : toutes deux commencent par le premier média. Un média nouvellement téléversé se place à la fin.

La galerie générale de toutes les unités de description affiche les plus récents en premier. La vignette dans les résultats de la recherche V2 ne suit pas encore les flèches.

Les images et les documents sont triés séparément : une image ne peut pas
échanger sa place avec un document.

Le réordonnancement est une modification visible et est consigné en conséquence
sur la notice (date de modification, personne ayant modifié, journal des
modifications). Il requiert la même autorisation que la suppression d'un média.


## Mettre les médias originaux à disposition
Pour mettre les médias originaux à la disposition de la clientèle, on ouvre l'onglet des médias dans une unité de description :

![Onglet des médias](images/transfer-ordner-1.png)
 
Y cliquer sur le bouton «&nbsp;Copier le master dans le dossier de transfert&nbsp;».

![Copier le master dans le dossier de transfert](images/transfer-ordner-2.png)

Copier le lien en cliquant sur «&nbsp;Copier le lien dans le presse-papiers&nbsp;».

![Copier le master dans le dossier de transfert](images/transfer-ordner-3.png)

Transmettre le lien à la personne concernée par courriel. Le lien est valable une semaine, après quoi le fichier copié est automatiquement supprimé. Chaque copie reçoit son propre lien, impossible à deviner. Toute personne disposant du lien peut télécharger le fichier sans se connecter : ne le transmettre qu'à la personne concernée.
