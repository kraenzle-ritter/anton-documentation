## Résumé
L'import de tableaux amène dans Anton des unités de description et leurs fichiers (médias) à partir d'un tableau Excel, ODS ou CSV. Le chemin a cinq étapes : choisir s'il faut créer ou modifier, téléverser le tableau, téléverser ses médias, contrôler, importer. L'aide dans Anton (Import de tableaux → « Documentation », `/import/excel/documentation`) montre la même liste de colonnes que cette page, avec les valeurs et les séparateurs de votre archive.

## Import de données `/import`

Toutes les voies d'import partent de **Admin → Import / Export → Import de données** (`/import`). La page montre une tuile par voie :

| Tuile | Contenu |
|---|---|
| **Import de tableaux** | Tableau Excel, ODS ou CSV avec unités et médias (le sujet de cette page). Cinq étapes avec une barre d'étapes ; documentation et listes de valeurs en liens. |
| **SIP eCH-0160** | Paquets de versement selon eCH-0160, voir [SIP Ingest](../admin/sip-ingest.md). |
| **Import de répertoire** | Import d'une arborescence (ZIP/GZ). |
| **Import Agate Sipline** | seulement là où il est configuré : paquets d'agate, voir [agate SIP](../admin/agate-sip.md). |
| **Liste de contrôle des propositions**, **Imports**, **Connexion à DIMAG** | selon les droits et la configuration : contrôler des propositions, le [journal des imports](#import-protokoll), vérifier qu'Anton atteint Inge et DIMAG. La fiche de chaque média indique l'état de son transfert vers DIMAG. |

Les anciennes adresses comme `/import/validation`, `/import/ingest`, `/import/documentation` ou `/sip/validation` mènent à l'import de tableaux ou à cette vue d'ensemble.

### Vue de détail dans la boîte d'entrée

Pour chaque SIP en attente dans la boîte d'entrée, il existe un lien **Détails**. Derrière se trouve une page d'inspection qui ne lit que le `metadata.json` du paquet (sans décompresser les médias) et affiche :

- le contrôle du paquet : BagIt (manifeste, sommes de contrôle) ou E-ARK (validation E-ARK)
- le nombre de notices dans le SIP
- les catégories de types d'objets NARA — avec une indication si le tenant ne connaît aucun type approprié pour une catégorie
- le titre de la notice la plus élevée

On peut ainsi voir avant l'import si le SIP est pertinent, si le vocabulaire du tenant convient, et le cas échéant écarter le SIP avant que quoi que ce soit n'arrive dans la base de données.

### Progression en direct

Tous les imports s'exécutent **de manière asynchrone en arrière-plan**. Après un clic sur «&nbsp;Importer&nbsp;», on arrive sur une page de progression qui actualise l'état courant toutes les quelques secondes : phase (lecture, contrôle, sauvegarde de la base, création des notices, reprise des fichiers médias, terminé), lignes traitées, et à la fin un lien vers l'**exécution dans le journal des imports**.

Cela vaut pour toutes les voies — Excel, SIP, répertoire et finalisation de la boîte d'entrée.

### Une cote pour chaque import

Chaque import (quelle que soit la voie) reçoit une cote `IMPORT-{aaaa}-{NNN}` et une entrée dans le journal des imports. L'entrée consigne :

- le nom de fichier d'origine
- la somme de contrôle MD5
- le moment de l'import
- la voie d'import (Excel / SIP / répertoire / agate)
- les **réglages utilisés** (voir ci-dessous)
- le résultat, et le message en cas d'échec

<!-- v0.88.0 : accusés dans les archives d'accroissement supprimés, les existants migrés dans le journal -->
!!! info "Pas d'accusé dans les archives d'accroissement"
    Un import ne crée pas d'unité de description en guise d'accusé. Les archives d'accroissement restent réservées aux véritables accroissements — arrivés physiquement, pas encore décrits — et leurs cotes ne sont pas consommées par des imports.

La cote est attribuée au démarrage. Une exécution échouée la conserve donc et reste dans le journal avec son erreur — un versement échoué doit rester distinguable d'un versement qui n'a jamais eu lieu.

### Journal des imports {#import-protokoll}

Sous **`/import/audit`** se trouve la liste de toutes les exécutions d'import : cote, fichier source, moment, nombre de notices créées et langue de contenu utilisée. Il s'agit d'un tableau Anton ordinaire — triable, avec une longueur de page paramétrable, et les colonnes peuvent être adaptées sous *Admin → Formulaires* comme pour n'importe quelle autre liste.

Les exécutions réussies sont affichées par défaut ; un filtre révèle celles qui ont échoué ou été interrompues. Rien n'est jamais supprimé.

Le lien **Détails** conduit à l'exécution : fichier source, somme de contrôle, réglages utilisés avec leur provenance, qui l'a déclenchée, et les notices qu'elle a créées.

**Transfert vers DIMAG.** Dans une archive avec DIMAG, chaque import montre deux choses séparément : son propre résultat (« Réussi » dès que les notices sont dans Anton) et, en dessous, l'état du transfert de ses médias, par exemple « DIMAG : 12 sur 14 transférés, 11 vérifiés, 2 échoués · confirmé le … ». La liste a pour cela la colonne **DIMAG** ; la page de l'import nomme les médias qui demandent une action, avec leur [état](../admin/dimag-uploads.md). Les admins peuvent y renvoyer vers DIMAG les médias échoués et ceux pas encore transférés avec **Transférer à nouveau ceux qui ont échoué** ; cela se fait en arrière-plan. Une livraison n'est confirmée que lorsque tous ses médias sont dans DIMAG, et une seule fois.

Le fichier importé est conservé. Après une exécution réussie, il passe dans `metadata_imported/` — afin de ne plus figurer dans la liste de sélection — et l'entrée indique où il se trouve.

Les réglages sont consignés en clair, une ligne par réglage avec sa valeur et sa provenance. Ils y restent durablement — même un an plus tard, il est ainsi possible de retracer sous quelles hypothèses un versement est entré.

## Déroulement (import de tableaux)

L'import de tableaux est un chemin en cinq étapes ; la barre d'étapes en haut montre où l'on en est et ramène à chaque étape déjà ouverte. La documentation et les listes de valeurs sont des liens à côté du titre.

1. **Créer ou modifier.** La page de départ `/import/excel` demande ce qu'il faut faire : créer de nouvelles notices ou modifier des notices existantes (voir [plus bas](#mettre-a-jour-des-notices-existantes-mise-a-jour-via-le-navigateur)). On y trouve aussi le modèle, avec un commentaire par colonne, des listes de choix et une feuille « Guide », ainsi qu'un tableau d'exemple avec des lignes valides de votre archive. En dessous figurent les **imports commencés** : tableaux téléversés et pas encore importés, avec leur état (téléversé, contrôlé, import en cours, import échoué) ; un clic mène à l'étape ouverte. Un tableau modifié après son contrôle redevient « téléversé ».
2. **Téléverser le tableau** (`.xlsx`, `.ods` ou `.csv` ; Anton ne lit pas les anciens fichiers `.xls`). Seule la première feuille est lue. Le tableau apparaît dans la liste ; un clic dessus mène plus loin.
3. **Médias.** La page du tableau indique d'abord comment il a été lu : lignes, colonnes, colonnes inconnues avec une proposition, feuilles ignorées. Elle compare ensuite les fichiers que le tableau cite (colonnes `media` et `private_media`) avec ce qui est prêt : combien sont présents, lesquels **manquent**, et quels fichiers du dossier ne sont cités par aucune ligne. Les médias vont dans un **dossier de ce tableau**. L'import trouve toujours les médias de l'ancien dossier commun ; ils sont signalés comme tels. Si le tableau ne cite aucun média, on passe directement à la suite.
4. **Contrôler :** colonnes reconnues et ignorées, erreurs, avertissements, ce qui serait créé et avec quels réglages (voir [aperçu](#apercu-ce-que-limport-creerait)).
5. **Importer.** Une fois le contrôle réussi, « Importer » lance l'exécution en arrière-plan.

**Rejeter** supprime le tableau avec son dossier de médias, de même que la suppression dans la liste. Après une exécution réussie, les médias sont dans Anton ; un dossier de médias vide est supprimé, les fichiers qu'aucune ligne ne citait restent.

**Si un seul fichier échoue.** Le fichier reste dehors, par exemple parce qu'il est endommagé, contient un virus ou que son format n'est pas admis. Tout le reste est repris. L'exécution se termine par « Terminé avec des erreurs » et indique le fichier et la raison. Le fichier d'un tableau se trouve toujours dans le dossier de médias de celui-ci. Pour un SIP ou un ZIP, il se trouve dans le paquet conservé. On le corrige et on le téléverse sur la notice ; un second import n'est pas nécessaire. Cela vaut pour tous les imports.

**Si un import échoue.** Anton retire les notices et supprime les médias déjà repris pendant cette exécution. Les fichiers se trouvent toujours dans le dossier de médias du tableau : Anton ne les en retire qu'une fois l'import entièrement terminé. Après la correction, le tableau peut être importé sans nouveau téléversement.

**Espace disque.** Pendant l'import, les médias d'un tableau se trouvent en double sur le serveur. Si la place ne suffit pas, Anton s'arrête avant le premier fichier et indique l'espace nécessaire et l'espace libre. Importer alors le tableau en plusieurs parties ou libérer de l'espace.

Seul « Modifier des notices existantes » modifie des unités existantes, jamais un nouvel import : le contrôle refuse une ligne dont l'`id` existe déjà.

## Langue de contenu de l'import

Les champs traduisibles — titres, champs de texte, mots-clés, acteur·trice·s, lieux et lieux de conservation nouvellement créés — ont besoin d'une langue. Il s'agit d'une décision délibérée, visible avant l'exécution.

<!-- v0.87.0 : langue de contenu explicite ; auparavant l'import suivait la langue de l'interface -->
!!! note "La langue de l'interface ne joue aucun rôle"
    La langue affichée par l'interface n'a aucune influence sur l'import. Seule compte la langue de contenu de l'exécution.

La langue de contenu est déterminée dans cet ordre — la première valeur définie l'emporte :

1. le choix pour cette exécution (`--locale` en ligne de commande)
2. le réglage d'archive `import_options.locale`
3. la première langue de `locales` — la langue principale du service

Avant le démarrage, la page d'inspection indique la langue en vigueur **et sa provenance** («&nbsp;choisie pour cette exécution&nbsp;», «&nbsp;réglage d'archive&nbsp;», «&nbsp;valeur par défaut&nbsp;»). Après l'exécution, la même indication figure dans l'entrée du journal (voir [Journal des imports](#import-protokoll)).

Une colonne comportant un code de langue (`title_fr`) l'emporte sur ce choix pour son propre champ — voir [colonnes multilingues](#colonnes-multilingues).

### Pourquoi la langue compte aussi lors de la recherche

La langue de contenu détermine non seulement où l'écriture a lieu, mais aussi **dans quoi Anton recherche les acteur·trice·s et lieux existants**. Si l'on choisit une langue dans laquelle le fonds n'est pas décrit, le rapprochement ne trouve rien — et, si la création est activée, crée une nouvelle notice pour chaque nom.

Anton effectue donc la recherche en deux tours : d'abord dans la langue de l'exécution, puis dans la langue principale du service. Un résultat issu du second tour est consigné dans le journal. Et l'aperçu (voir ci-dessous) indique le nombre de créations avant que quoi que ce soit ne soit écrit — si la langue ne correspond pas au fonds, presque tous les acteur·trice·s y apparaissent d'emblée comme «&nbsp;nouveaux&nbsp;».

### Où se trouvent les réglages

Les réglages d'import relèvent du service (`import_options`) et sont consultés là où ils agissent : sur la page d'inspection du fichier téléversé, chacun avec la **valeur en vigueur**, sa provenance et une explication. Sont affichés la langue de contenu et les interrupteurs déterminant si les acteur·trice·s, lieux, mots-clés, lieux de conservation et types d'objets inconnus sont créés.

Il n'existe délibérément **aucun** second emplacement dans le profil utilisateur : une valeur dont on n'a besoin qu'à l'import appartient à un seul endroit — et cet endroit la nomme avec sa provenance, au lieu de dire simplement «&nbsp;valeur par défaut&nbsp;».

## Aperçu : ce que l'import créerait

Avant le démarrage, la page d'inspection indique combien d'entrées d'autorité **distinctes** l'exécution créerait : acteur·trice·s, lieux, mots-clés, lieux de conservation, types d'objets. Ainsi que les noms eux-mêmes.

Le nombre compte des entrées distinctes, non des lignes : une actrice inconnue apparaissant dans 500 lignes constitue **une** création.

Les noms importent plus que le nombre. Un séparateur erroné se manifeste par le fait que «&nbsp;Muster, Hans; Beispiel, Anna&nbsp;» figure comme *un seul* nom dans la liste — dans un simple nombre, cela resterait invisible.

Si la création est désactivée pour une catégorie, les mêmes entrées apparaissent comme **non attribuables**, avec l'indication que ces liens seront purement et simplement abandonnés lors de l'exécution. C'est là aussi un résultat que l'on veut connaître d'avance.

Si le nombre de créations d'une catégorie dépasse la moitié des lignes, un **avertissement** apparaît. Cela signale plus souvent un problème de séparateur, de langue ou de colonne qu'un accroissement réel. L'avertissement ne bloque rien — l'exécution peut être lancée.

!!! note "L'aperçu n'écrit rien"
    Il ne fait que lire. Aucune notice n'est créée, pas même une qu'il faudrait supprimer ensuite.

## Colonnes

Sont obligatoires `parent` et `level_of_description` pour une nouvelle unité, `id` ou `uuid` pour une mise à jour. L'ordre des colonnes ne joue aucun rôle, la casse de la ligne d'en-tête non plus. Une colonne qu'Anton ne connaît pas n'est pas importée ; le contrôle la nomme et propose un nom proche. Un texte plus long que ce que la base contient interrompt l'import avec un message au lieu d'être coupé en silence.

« Aussi lu comme » indique d’autres noms sous lesquels Anton lit aussi une colonne. Un champ ne peut toutefois figurer qu’une fois : si `media` et `bilder`, ou `schlagworte` et `sachschlagworte`, figurent dans la même liste, le contrôle la refuse et nomme les deux colonnes. Jusqu’à Anton 0.130, la colonne suivante écrasait la précédente sans avertissement, même vide.

Dans un tableau `.xlsx`, aucune cellule d'une colonne importée ne doit commencer par « = ». Anton ne peut pas distinguer un tel texte d'une formule sans résultat (jamais calculée ou avec une erreur comme `#DIV/0!`) ; le contrôle refuse le tableau et nomme la colonne et les lignes. Les formules avec un résultat sont permises, c'est le résultat qui est importé. Si un texte doit vraiment commencer par « = », téléverser le tableau en `.csv` ou `.ods` : Anton l'y reprend tel quel. La même règle vaut pour le tableau des pages d'une unité et pour les listes d'acteurs, de lieux et de mots-clés (`/admin/descriptors`) ; le tableau des pages n'existe qu'en `.xlsx`.

Le tableau est produit par Anton (`anton:import-columns`), à partir des règles mêmes du contrôle. Les séparateurs sont ceux d'une nouvelle installation ; chaque archive peut les changer, l'aide dans Anton montre les siens.

<!-- BEGIN generated import columns -->

| Colonne | Contenu | Type | Nouveau | Mise à jour | Aussi lu comme |
|---|---|---|---|---|---|
| `id` | ID interne de l'unité. Clé d'un tableau de mise à jour ; un nouvel import refuse les lignes dont l'ID existe déjà. | clé | – | id ou uuid |  |
| `uuid` | Identifiant durable (UUID) de l'unité, clé du tableau de mise à jour comme id. | clé | – | id ou uuid |  |
| `parent` | Unité supérieure : sa cote ou son ID. Elle doit exister dans le fonds ou figurer plus haut dans le même tableau ; un nombre seul est lu comme ID. | cote ou ID | obligatoire | – | `parent id`, `parent-id` |
| `identifier` | Cote, 100 caractères au plus, unique. Vide, Anton la déduit de l'unité supérieure, sauf pour les groupes de fonds et les classes. | texte, unique | oui | oui | `signatur` |
| `identifier_old` | Ancienne cote, libre. | texte | oui | oui | `altsignatur` |
| `title` | Titre dans la langue de l'import. | texte | oui | oui | `titel` |
| `title_<lang>` | Titre dans une autre langue de l'archive, p. ex. title_fr. | texte | oui | oui |  |
| `level_of_description` | Niveau de description de la liste de valeurs : libellé, nom ou ID. | liste de valeurs | obligatoire | oui | `verzeichnungsstufe` |
| `object_type` | Type d'objet de la liste de valeurs. Un type inconnu n'est créé que si le réglage d'import create-object-types est activé. | liste de valeurs | oui | oui | `objekttyp` |
| `object_count` | Nombre d'unités. | nombre entier | oui | oui | `umfang_zahl` |
| `extent_cm` | Métrage linéaire en mètres, p. ex. 2.5 ou 2,5 ; Anton l'enregistre en centimètres. Le nom trompe : la colonne prend des mètres. | nombre | oui | oui | `extent_lfm`, `extent_rm` |
| `creation_date_start` | Début de la création : année, mois ou jour (1900, 1900-03, 1900-03-12, aussi 12.03.1900) ; « ca. » devant vaut 1 dans creation_date_start_ca. Vide signifie pas de date. Formater la cellule en texte. | date | oui | – | `datum_von` |
| `creation_date_start_ca` | 1 si le début est approximatif (ca.) ; sinon 0 ou vide. | 0 ou 1 | oui | – | `datum_von_ca` |
| `creation_date_end` | Fin de la création, date comme creation_date_start ; pas avant le début (une année vaut l'année entière). Pour un instant, mettre début et fin identiques. | date | oui | – | `datum_bis` |
| `creation_date_end_ca` | 1 si la fin est approximative (ca.) ; sinon 0 ou vide. | 0 ou 1 | oui | – | `datum_bis_ca` |
| `creation_actors` | Acteur·trice·s de la création : nom, ID ou identifiant d'autorité (gnd:…). Les inconnu·e·s sont créé·e·s si le réglage create-actors est activé, sinon le contrôle les signale comme erreurs. | acteur·trice·s (séparés par `::` `;`) | oui | – | `provenienz_autor` |
| `creation_place` | Lieux de la création : nom, « nom / ville », ID ou geonames:…. Les inconnus sont créés si create-places est activé. | lieux (séparés par `::` `;`) | oui | – |  |
| `creation_event_details` | Précisions sur l'événement de création, libre. | texte | oui | – |  |
| `<event>_actors` | Acteur·trice·s d'un autre événement ; <event> est l'un des types d'événement (liste dans la documentation). | acteur·trice·s (séparés par `::` `;`) | oui | – |  |
| `<event>_place` | Lieux d'un autre événement. | lieux (séparés par `::` `;`) | oui | – |  |
| `<event>_date_start` | Début d'un autre événement, date comme ci-dessus ; avec <event>_date_start_ca. | date | oui | – |  |
| `<event>_date_end` | Fin d'un autre événement, date comme ci-dessus ; avec <event>_date_end_ca. | date | oui | – |  |
| `<event>_event_details` | Précisions sur un autre événement, libre. | texte | oui | – |  |
| `note.<name>` | Champ de texte du formulaire selon son nom, p. ex. note.scopecontent ou scopecontent ; avec un suffixe de langue (_fr) pour d'autres langues. | texte | oui | oui |  |
| `languages` | Langues du contenu, en codes des langues configurées dans l'archive. | codes de langue (séparés par `::`) | oui | oui | `sprache`, `sprachen` |
| `keywords_terms` | Mots-clés matière : nom ou ID. Les inconnus sont créés si create-keywords est activé. | mots-clés (séparés par `::` `,` `;`) | oui | oui | `keywords`, `sachschlagworte`, `schlagworte` |
| `keywords_actors` | Acteur·trice·s comme mots-clés, comme creation_actors. | acteur·trice·s (séparés par `::` `;`) | oui | oui | `schlagworte_akteure`, `schlagworte_names` |
| `keywords_places` | Lieux comme mots-clés, comme creation_place. | lieux (séparés par `::` `;`) | oui | oui | `schlagworte_orte`, `schlagworte_places` |
| `digitisation_actors` | Qui a numérisé, acteur·trice·s comme creation_actors. | acteur·trice·s (séparés par `::` `;`) | oui | oui | `digitalisiert_von` |
| `location` | Lieu de conservation : libellé ou ID. Un lieu inconnu n'est créé que si create-locations est activé. | lieu de conservation | oui | oui | `standort` |
| `location_id` | Lieu de conservation par ID uniquement. | nombre entier | oui | oui |  |
| `formset` | Jeu de formulaires : nom ou ID. | jeu de formulaires | oui | oui | `formularsatz` |
| `formset_id` | Jeu de formulaires par ID uniquement. | nombre entier | oui | oui |  |
| `period_of_protection` | Délai de protection de la liste de valeurs : libellé, nom ou ID ; vide signifie aucun. | liste de valeurs | oui | oui | `schutzfrist` |
| `status_of_description` | Statut de la description de la liste de valeurs : libellé, nom ou ID. | liste de valeurs | oui | oui | `status_beschreibung` |
| `detail_of_description` | Niveau de détail de la liste de valeurs : libellé, nom ou ID. | liste de valeurs | oui | oui | `detail_beschreibung` |
| `vacat` | Vacat de la liste de valeurs : libellé ou ID ; 0 et 1 d'anciens tableaux sont encore compris. | liste de valeurs | oui | oui | `fehlt` |
| `private` | 1 verrouille l'unité et tout ce qui est en dessous pour le public ; 0 ou vide non. | 0 ou 1 | oui | oui | `privat` |
| `media` | Noms des fichiers, exactement comme téléversés à l'étape « Médias » du tableau. Un fichier manquant est une erreur du contrôle. | noms de fichiers (séparés par `::` `,` `;`) | oui | oui | `bilder` |
| `private_media` | Comme media, mais les médias ne sont visibles que pour les comptes connectés autorisés. | noms de fichiers (séparés par `::` `,` `;`) | oui | oui | `private_bilder` |
| `loan` | Emprunteur·euse : « Nom, Prénom » ou ID d'utilisateur. | utilisateur·trice | oui | oui |  |

<!-- END generated import columns -->

### Colonnes multilingues

Le champ peut contenir du texte libre.

Le titre est un **champ traduisible**. La langue dans laquelle il est écrit est déterminée par la [langue de contenu de l'import](#langue-de-contenu-de-limport) — ou, plus précisément, par la désignation de la colonne elle-même :

| Colonne | écrit vers |
|---|---|
| `titel` ou `title` | la langue de contenu de l'exécution |
| `title_de`, `title_fr`, `title_it`, `title_en` | exactement la langue indiquée |

Des titres multilingues peuvent donc être importés : une colonne par langue. Les deux formes peuvent coexister ; la colonne comportant un code de langue est l'indication la plus précise et l'emporte, et la page d'inspection le signale.

Il en va de même pour les **champs de texte** : `scopecontent` écrit dans la langue de contenu, `scopecontent_fr` spécifiquement en français, sans toucher aux autres langues du même champ.

!!! note "Uniquement les langues configurées"
    Un code de langue n'est reconnu que s'il figure dans le réglage `locales` du service (voir [configuration linguistique](languages.md)). `title_es` dans un service sans espagnol n'est pas une indication de langue mais une colonne inconnue — et l'inspection la signale comme telle.

### Événements

Les événements relient une unité à des acteur·trice·s, des lieux et une période. Un groupe de colonnes appartient à un type d'événement : le type précède les noms de champ `actors`, `place`, `date_start`, `date_start_ca`, `date_end`, `date_end_ca`, `event_details`, pour la création donc `creation_actors`, `creation_place`, `creation_date_start`, `creation_date_start_ca`, `creation_date_end`, `creation_date_end_ca`, `creation_event_details`.

Types d'événement : `creation`, `acquisition`, `reproduction`, `digitisation`, `ingest`, `reception`, `performance`, `provenance`, `loaned`, `preservation`, `engravation`, `writing`, `coloring`, `edition`, `production`, `other`, `text_author`. L'aide dans Anton montre la liste actuelle.

Les colonnes de date prennent une année, un mois ou un jour : `1900`, `1900-03`, `1900-03-12`, aussi `12.03.1900`. « ca. » devant la date (`ca. 1900`) pose la marque ca. comme un 1 dans la colonne `…_ca`. Le contrôle signale une date illisible et une date de fin antérieure à la date de début ; une année vaut l'année entière, `1923` ne finit donc pas avant `1923-05-15`. Un champ vide signifie : pas de date.

#### Acteur·trice·s (p. ex. creation_actors)

Un·e acteur·trice est trouvé·e par son nom, son ID ou un identifiant d'autorité préfixé, en minuscules avec deux-points sans espace : `gnd:118519522`. Un deux-points dans le nom lui-même est permis. Les dates d'existence entre parenthèses sont possibles mais pas nécessaires ; les parenthèses rondes ne doivent pas servir à autre chose. Plusieurs acteur·trice·s sont séparé·e·s par le séparateur de l'archive (par défaut `::` ou `;`) :

```
Müller, Martina (1934-1977) :: Service juridique
```

La création d'un·e acteur·trice inconnu·e dépend du réglage d'import `create-actors` : activé (par défaut dans le navigateur), il ou elle est créé·e, avec un identifiant GND à partir des données de la GND ; désactivé, le contrôle le signale comme erreur. Le contrôle signale toujours les ID et les autres identifiants inconnus, car rien ne peut être créé à partir d'eux ; cela vaut aussi pour les lieux. En ligne de commande, la création n'a lieu qu'avec `--create-actors`.

#### Lieux (p. ex. creation_place)

Un lieu est trouvé par son nom, son ID ou un identifiant comme `geonames:2954172`. La création d'un lieu inconnu dépend du réglage d'import `create-places`.
Le champ peut contenir un lieu ou un places-id (integer). Réglage d'import `create-places` : les lieux sont créés s'ils ne sont pas trouvés dans Anton. Si un lieu est déjà enregistré dans Anton, il peut aussi être référencé par son ID (integer).

Les lieux peuvent contenir les éléments suivants :  
- le nom (séparé par «&nbsp;/&nbsp;»)  
- la ville / commune  
- le canton / land (placé entre parenthèses après la commune)

### Colonnes avec listes de valeurs

Plusieurs colonnes n'acceptent que des valeurs définies dans le service :
`verzeichnungsstufe`, `objekttyp`, `schutzfrist`, `status_of_description`,
`detail_of_description` et `vacat`.

Elles acceptent toutes **trois formes**, de manière équivalente :

| Forme | Exemple |
|---|---|
| Désignation | `Bestand` |
| Nom interne | `fonds` |
| ID | `3` |

L'ID est la forme la plus stable — elle survit à un changement de nom. Là où
une désignation ressemble par hasard à un nombre, la désignation l'emporte.

!!! tip "Les valeurs admises figurent dans le message d'erreur"
    Lorsqu'une valeur n'est pas reconnue, le contrôle nomme non seulement le
    problème, mais aussi la solution :

    > «&nbsp;Schachtel&nbsp;» ne figure pas dans la liste de valeurs. Sont
    > admis : Archiv (collection), Bestandsgruppe (recordgroup), Bestand
    > (fonds), Klasse (class), Dossier (file), Einzelstück (item), Serie
    > (series)

    La désignation vient en premier, le nom interne entre parenthèses. Il n'est
    donc pas nécessaire de consulter les listes au préalable.

#### Consulter toutes les listes de valeurs

Une vue d'ensemble de toutes les listes de valeurs est disponible sous
**Import de tableau → Listes de valeurs** (`/valuelists`) :
pour chaque entrée la désignation, le nom interne et l'ID, ainsi que la colonne
d'import à laquelle la liste appartient. Un champ de recherche filtre toutes
les listes simultanément.

La page est en lecture seule et ouverte à toutes les personnes autorisées à
importer. Les listes modifiables sous *Admin → Listes de valeurs* exigent en
revanche le droit de **modifier** une liste — en dehors de l'administration du
système, peu de personnes en disposent, et seulement pour deux des dix-sept
listes. Qui voulait simplement consulter se heurtait auparavant à une porte
fermée.

Également sur la page : les **ID des lieux de conservation** pour la colonne
`location_id` du tableau de mise à jour.

Les mots-clés, acteur·trice·s et lieux n'y figurent *pas* — ce sont des notices
d'autorité dotées de leurs propres pages interrogeables, non des listes à
parcourir.

### vacat

Indique si l'unité de description est un espace réservé (une lacune dans la
numérotation à laquelle ne correspond aucun document).

La colonne porte en interne des identifiants de termes. Sont acceptés la
désignation (`vacat`), l'ID (`56` pour vacat, `57` pour non vacat) et — issus
de tableaux plus anciens — `1` et `0`.

Ce qui est **exporté** est la désignation : `vacat` pour un espace réservé,
sinon une cellule vide. Les tableaux plus anciens comportant `56`/`57` peuvent
continuer d'être utilisés sans modification.

### Autres champs

Les autres champs sont des champs de texte libre ::

    Neuzugänge (note.accruals)
    Bewertung und Kassation (note.appraisal)
    Informationen des Bearbeiters (note.archivists_notes)
    Ordnung und Klassifikation (note.arrangement)
    Verwaltungsgeschichte / Biographie (note.bioghist)
    Zugangsbedingungen (note.condition_of_access)
    Reproduktionsbestimmungen (note.condition_of_reproduction)
    Bestandsgeschichte (note.custod_hist)
    Kommentar zur Datierung (note.date_comment)
    Umfang (Beschreibung) (note.extent_text)
    Findmittel (note.finding_aids)
    Allgemeine Anmerkungen (note.general_note)
    Archivinterne Bemerkungen (note.internal_note)
    Sprache/Schrift (note.language_script)
    Standort (Detail) (note.location_details)
    Physische Beschaffenheit und technische Anforderungen (note.physical_description)
    Provenienz (note.provenance)
    Publikationen (note.publications)
    Verwandte Verzeichnungseinheiten (note.related_units)
    Kopien/Reproduktionen (note.reproductions)
    Verzeichnungsgrundsätze (note.rules_note)
    Form und Inhalt (note.scopecontent)

## Mettre à jour des notices existantes (mise à jour via le navigateur)

!!! warning "Fonction expérimentale"
    La mise à jour des données est signalée comme **expérimentale** (badge dans l'onglet et sur la page de téléversement). Elle modifie directement des notices existantes. Anton crée donc **automatiquement une sauvegarde de la base de données avant chaque mise à jour** (voir ci-dessous) ; contrôlez néanmoins le résultat par échantillonnage.

Outre la création de nouvelles notices, les unités de description existantes peuvent aussi être mises à jour directement via le navigateur. Un onglet propre **«&nbsp;Update&nbsp;»** existe à cet effet sous **Import de tableau** (après *Métadonnées* et *Médias*). Y téléverser le tableau — les fichiers de mise à jour ont leur propre liste, distincte de l'import normal — et l'ouvrir avec l'icône en forme d'œil. Le fichier est contrôlé directement en mode mise à jour, et le bouton **«&nbsp;Charger comme mise à jour&nbsp;»** apparaît.

Comme l'onglet *Update* contrôle le fichier exclusivement en tant que mise à jour, un tableau de mise à jour pur (uniquement `id` + les colonnes à modifier, sans `parent`) n'exige aucun détour : la colonne `parent`, nécessaire à la création, n'est pas requise ici. L'onglet *Métadonnées* régulier reste inchangé pour la création.

Une mise à jour écrase les champs des notices existantes «&nbsp;sur place&nbsp;» — **aucune nouvelle notice n'est créée** dans ce processus. Pour qu'une mise à jour reste sûre et prévisible, trois conditions s'appliquent. Si l'une d'elles est violée, le fichier est bloqué et le motif est affiché sur la page d'inspection :

1. **Chaque ligne nomme son unité par `id` ou `uuid`.** L'`id` d'une unité de description est visible dans le `permalink` ; le tableau de mise à jour issu de la liste de résultats contient les deux.
2. **Pas de colonne `parent` (ni `parent_id`).** Une mise à jour ne doit pas déplacer de notices. Pour modifier la hiérarchie, rattacher les notices ailleurs dans Anton de manière régulière.
3. **Pas de colonnes d'événement (Antonevents).** Les colonnes telles que `creation_actors`, `creation_date_start` etc. ne sont pas admises dans une mise à jour, afin qu'aucun événement en double ne soit créé. Gérer les liens vers les acteur·trice·s et les lieux dans Anton.

Ce qu'écrit une mise à jour :

- **Seuls les champs remplis sont écrasés.** Les cellules vides laissent la valeur existante intacte — il est donc possible de ne mettre à jour que certaines colonnes (p. ex. uniquement `titel` ou uniquement `schutzfrist`).
- **Les mots-clés, acteur·trice·s, lieux, langues et champs de texte sont remplacés.** Une cellule remplie constitue la *nouvelle liste complète* : qui supprime une entrée de la cellule dissout du même coup le lien sur la notice. Une cellule vide ne change rien. (Lors de l'import normal — donc à la création — les mots-clés continuent d'être uniquement ajoutés.)
- Les **médias** continuent d'être ajoutés.

Le même fichier peut être chargé plusieurs fois comme mise à jour ; le blocage des doublons applicable par ailleurs (même fichier = même somme de contrôle MD5) ne s'applique pas aux mises à jour, une mise à jour étant répétable.

Après le démarrage, la page de progression affiche la mise à jour comme **«&nbsp;mise à jour de données&nbsp;»** (et non comme import) et indique à la fin combien de notices ont été *mises à jour*.

**Sauvegarde automatique.** Avant qu'une mise à jour n'écrive ne serait-ce qu'une ligne, Anton crée un dump de la base de données (la même sauvegarde que `anton:backup`, déposée sous `db_backup/`). L'étape apparaît dans l'affichage de progression comme phase *backup* ; le nom du fichier du dump est consigné sur l'exécution. Si la sauvegarde ne peut pas être créée, **la mise à jour est interrompue** et rien n'est modifié. La sauvegarde n'a lieu qu'une fois le tableau lu et contrôlé ; un tableau avec des erreurs n'en déclenche aucune. La sauvegarde est également imposée lorsque `no-backup` est par ailleurs défini pour le mandant — cette option est prévue pour des *créations* de masse rapides, où le retour en arrière est trivial.

Chaque exécution de mise à jour figure — comme un import — dans le journal des imports, mais avec une **série de cotes propre `UPDATE-{aaaa}-{NNN}`** au lieu de `IMPORT-{aaaa}-{NNN}`. Une mise à jour n'est pas un accroissement — rien de nouveau n'entre dans les archives — et la série distincte rend visible d'un coup d'œil quelles entrées sont des mises à jour. Le compteur est indépendant de la série d'import et est réinitialisé à chaque année civile.

### Télécharger un tableau adéquat

Pour ne pas devoir composer une mise à jour à la main, la **liste de résultats courante peut être téléchargée directement comme tableau de mise à jour** : dans la liste des objets, en haut à droite, le symbole Excel à côté de l'aperçu avant impression. Le téléchargement reprend exactement les filtres actuellement affichés.

Le fichier ne contient que des colonnes qu'une mise à jour est autorisée à écrire — `id`, les colonnes de champs, les langues, le lieu de conservation (`location_id`), les mots-clés / acteur·trice·s / lieux (sous forme d'ID) et les colonnes de champs de texte `note.*`. Ne sont délibérément **pas** inclus `parent` ni les colonnes d'événement, qui bloqueraient la mise à jour. La colonne `identifier` ne sert qu'à l'orientation : la mise à jour trouve les notices par l'`id`, n'écrit jamais la cote et ignore une cote modifiée. Pour les unités sans cote (classes, groupes de fonds), la cellule reste vide.

!!! tip "Services multilingues : une colonne de titre par langue"
    Si le service tient plusieurs langues de contenu, le tableau de mise à jour contient, au lieu de `titel`, une colonne `title_de`, `title_fr` etc. Ce n'est qu'ainsi que l'aller-retour est sans perte : avec une unique colonne de titre, la langue de l'exécution devrait décider, au chargement, vers quel champ la valeur retourne — et un titre français aboutirait dans le champ allemand.

    Les services monolingues conservent la colonne habituelle `titel` ; il n'y a rien à distinguer. Les tableaux plus anciens comportant `titel` restent chargeables en toute hypothèse.

!!! tip "Modifier les lieux de conservation"
    Pour le lieu de conservation, il existe **deux colonnes**, et le nom indique dans chaque cas ce qui doit y figurer :

    | Colonne | Contenu |
    |---|---|
    | `location_id` | **uniquement l'ID** du lieu de conservation (figure sous *Admin → Lieux de conservation*) |
    | `location` | ID **ou** désignation |

    Le tableau de mise à jour téléchargé utilise `location_id`. Qui préfère travailler avec des désignations renomme la colonne en `location` ; les deux formes y sont acceptées. Une désignation doit être écrite exactement comme dans la gestion des lieux de conservation, majuscules et minuscules comprises — l'ID est donc la voie sûre.

    Une **cellule vide laisse le lieu de conservation inchangé** — pour un déménagement, ne modifier donc que les lignes réellement concernées. Un lieu de conservation qui n'existe pas encore doit être créé au préalable sous *Admin → Lieux de conservation* ; sinon l'inspection le signale comme inconnu et la mise à jour ne s'exécute pas.

Au clic s'ouvre une boîte de dialogue permettant de **sélectionner les colonnes**. C'est plus qu'une commodité : ce qui ne figure pas dans le fichier, une mise à jour ne peut pas non plus l'écrire. Qui veut seulement corriger un titre isolé sélectionne `id` et `titel` — rien d'autre ne peut alors être endommagé au chargement. `id` est toujours inclus et ne peut pas être désélectionné.

!!! warning "Le tableau est un instantané"
    Le moins de temps possible devrait s'écouler entre le téléchargement et la mise à jour. Le fichier contient l'état au moment du téléchargement. S'il n'est chargé que quelques jours plus tard, ses anciennes valeurs écrasent tout ce qui a été modifié entre-temps sur ces notices — y compris les modifications que d'autres personnes ont apportées délibérément et qui doivent être conservées. Ne pas conserver un tableau téléchargé pour le réutiliser plus tard, mais l'exporter à nouveau pour chaque série de corrections. Moins de colonnes sont sélectionnées, plus le risque est faible.

    **Anton le contrôle.** Lors de l'export, le moment est inscrit dans le fichier (dans les propriétés du document, non dans une colonne — il survit aussi au changement de nom). La page d'inspection le compare à la date de modification des notices concernées et indique concrètement lesquelles ont été éditées depuis : *«&nbsp;3 notices ont été éditées depuis l'export du tableau (20.07.2026 08:30) — la mise à jour écraserait ces modifications : SIG-1, SIG-7, …&nbsp;»*. Cela ne bloque pas la mise à jour ; il peut y avoir de bonnes raisons de la charger malgré tout. Si aucun moment ne peut être déterminé (par exemple pour un tableau créé à la main), la page le dit également — l'absence d'indication ne signifie donc jamais automatiquement «&nbsp;tout est en ordre&nbsp;».

Le bouton est réservé aux administrateur·trice·s et peut être masqué dans son propre profil sous *Paramètres*. À côté figure l'**export Excel complet** (tous les champs, y compris `parent` et les colonnes d'événement) — celui-ci est destiné aux analyses et *ne peut pas* être rechargé comme mise à jour.

### Pourquoi les événements ne suivent pas dans une mise à jour

Les colonnes d'événement (`creation_actors`, `creation_date_start`, `acquisition_place` …) sont **verrouillées** dans une mise à jour. La raison réside dans la structure : dans Anton, un événement est un tuple *acteur·trice, lieu, période et type* — une ligne par acteur·trice. Un tableau ne peut en représenter, par objet et par type d'événement, qu'**une seule combinaison** : un lieu, une période, un texte de détail, partagés par un nombre quelconque d'acteur·trice·s.

Il en découle trois choses qu'un tableau ne peut pas assurer :

- **Plusieurs événements du même type.** Si un objet a été traité en 1920 à Zurich *et* en 1925 à Berne, cela ne peut pas s'exprimer dans un seul jeu de colonnes. Dans l'export Excel complet, les colonnes de ce type sont donc omises. **Une cellule d'événement vide signifie donc deux choses :** soit aucun événement n'est enregistré — soit il y en a plus que cette forme de tableau ne peut en porter. La boîte de dialogue de téléchargement le signale. Le tableau de mise à jour ne contient aucune colonne d'événement et n'est pas concerné.
- **Supprimer des événements.** L'import ne fait que créer ou mettre à jour des événements ; il n'existe aucun moyen d'en supprimer un via le tableau.
- **Décaler une date.** Le rapprochement s'effectue par *type + objet + acteur·trice + date de début*. Si la date est modifiée dans le tableau, un **second** événement apparaît et l'existant subsiste.

Ce sont surtout les deux derniers points qui rendent les événements inutilisables dans une mise à jour : on ne pourrait qu'ajouter, jamais corriger — et un chargement répété multiplierait les événements. Les événements sont donc gérés dans Anton même, non via le tableau.

Ne sont en outre pas représentés le champ de datation en texte libre (`datierung_text`, dans aucun sens) et l'adresse du lieu (`<typ>_place_address`, uniquement à l'import et uniquement si le réglage `import_addresses` est défini).

!!! note "Via l'`id` ou l'`uuid`"
    La mise à jour dans le navigateur trouve les notices par l'`id` interne ou, si le tableau n'a pas de colonne `id`, par l'`uuid`, jamais par la cote. Une ligne avec un `id` ou un `uuid` inconnu, ou avec deux valeurs désignant des notices différentes, est refusée ; une mise à jour ne crée rien. Les fichiers que la notice porte déjà ne sont pas joints une nouvelle fois ; le même tableau peut donc être relancé. Une mise à jour par la cote n'est possible qu'en ligne de commande (`--update --default-excel-column=identifier`, voir ci-dessous).

## Import en ligne de commande


### Import simple

Pour le client (slug) «&nbsp;besenval&nbsp;» et le fichier Excel «&nbsp;test.xlsx&nbsp;», la commande d'import est :

```bash
php artisan anton:import test.xlsx --env=besenval --import
```

On suppose que `test.xlsx` se trouve dans le dossier `customers/besenval/metadata_to_import/`. Les fichiers à importer avec lui (médias) doivent se trouver dans le dossier `customers/besenval/assets_to_import/`.

Sans l'option `--import`, le fichier est uniquement validé.

### Options

La commande `anton:import` offre plusieurs options qui peuvent être utiles dans des situations spécifiques.

| Option|Description|
|:---   | :----------|
|--no-backup | dont backup the database before import |
|--import                  |really start import|
|--locale=                 |langue de contenu de l'exécution (p. ex. `de`, `fr`). Sans indication, le réglage d'archive s'applique, sinon la langue principale du service — voir [langue de contenu de l'import](#langue-de-contenu-de-limport)|
|--update                  |mettre à jour des notices existantes au lieu d'en créer ; rapprochement par défaut via l'`id`|
|--default-excel-column=   |`id` (par défaut), `uuid` ou `identifier` — détermine, avec `--update`, par quoi les notices sont trouvées|
|--no-validation           |do not validate the file|
|--skip-parent-validation  |to build hierarchies with one excel file|
|--create-actors           |create new actors if they dont exist|
|--create-keywords         |create new keywords if they dont exist|
|--create-places           |create new places if they dont exist|
|--create-locations        |create new locations if they dont exist|
|--create-object-types     |create new object_type terms if they dont exist|
|--show-rules              |show rules for this file|
|--show-columns            |show the original columns of this file|
|--show-column-mapping     |show columns with mapping|
|--show-possible-columns   |show all possible column names|
|--show-mapping            |show mapping for this file|
|--show-separators         |show separators|
|--from-ead                |import file is an EAD 2002 or EAD3 file (use with --parent)|
|--parent=                  |the record the fonds goes under (id, UUID or signature)|
|--no-ead-validation        |do not check the EAD file against its schema before the import|
|--show-ead                 |show the rows the EAD file makes|
|--no-ead-import            |check and show only, import nothing|

Exemple
```bash
php artisan anton:import test_2-ead.xml --from-ead --create-actors --create-places --create-keywords --parent=1 --env=kr --import
```

Le fichier se trouve dans `metadata_to_import`, comme un tableau Excel. Anton lit
ce qu'écrivent ses exports EAD 2002 et EAD3 : toutes les notes ISAD(G) (en
Markdown), les points d'accès comme mots-clés, acteur·rices et lieux, les
langues, la datation, l'étendue, les titres dans d'autres langues. Un·e
acteur·rice déjà présent·e dans l'archive sous le même numéro GND est repris·e
au lieu d'être créé·e à nouveau. Le fichier est contrôlé par rapport à son
schéma avant l'import ; un fichier non valide n'importe rien.
`anton:import-ead <fichier>` contrôle un fichier et affiche ses lignes sans
importer.

## Comparer des cotes {#signaturenabgleich}

Sous **Admin → Import / Export → Comparaison de cotes**, une liste de cotes peut être comparée avec le fonds : collez-la ou téléversez un tableau (CSV, Excel, ODS, la première colonne est lue), au plus 50 000 cotes. Le résultat figure sur la page ou se télécharge en CSV. Ce que vous ne pouvez pas voir compte comme introuvable.
