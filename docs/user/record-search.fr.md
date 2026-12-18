# Recherche au-dessus de la liste

Une nouvelle recherche dans le catalogue est à l’essai : la recherche et les filtres doivent figurer sur une ligne au-dessus du tableau. Quelques services d’archives l’essaient avec nous. Elle peut encore changer jusqu’à son achèvement ; la description suivra. Si vous souhaitez l’essayer, contactez k & r.

Sinon, la page de la [recherche avancée](search.md) s’applique. Cette page décrit les filtres au-dessus des listes.

## Filtres au-dessus de chaque liste

Au-dessus de chaque liste d’unités de description figurent deux filtres :

| Filtre | Effet |
|---|---|
| **Filtrer la liste** | Texte qui doit figurer dans la liste |
| **Période** (de, à) | Unités dont la période de création touche cette période ; les unités sans date sont écartées |

Les deux filtres ne restreignent que la liste en dessous, pas le reste de la page. Anton n’affiche la période que là où l’archive l’a choisie (`list_filters`, voir [Paramètres](#parametres)) ; sinon, le filtre de texte reste seul. Le nombre de lignes d’une liste ne se choisit plus au-dessus de la liste, mais dans le [profil](profile.md) sous « Éléments par page ».

## Texte intégral depuis l’index de recherche

Les archives équipées de [Typesense](../admin/typesense.md) peuvent tirer le texte intégral de cette recherche de l’index de recherche (`record_search_index`). L’index tolère les fautes de frappe et trouve des résultats dans le texte des médias, par exemple des PDF. Arborescence, filtres, période, tri et pages proviennent toujours de la base de données ; le tableau, le nombre de résultats et les exports montrent donc les mêmes unités.

Si l’index trouve plus de 5000 résultats ou ne répond pas, la base de données effectue la recherche.

## Paramètres

| Paramètre | Effet | Défaut |
|---|---|---|
| `record_search` | Activer la nouvelle recherche du catalogue pour tout le monde ; à l’essai, uniquement après entente | désactivé |
| `record_search_index` | Texte intégral de cette recherche depuis l’index (requiert Typesense) | désactivé |
| `list_filters` | Filtres au-dessus des listes pour le personnel, dans l’ordre : `search` (texte), `period` (période) ; vide = aucun | `search` (texte seul) |
| `list_filters_extern` | idem pour le public | `search` (texte seul) |
| `search_facets_extern` | Filtres de la recherche pour le public, clés comme dans `search_facets` | comme `search_facets` |

Les archives dont la recherche est entièrement passée à Typesense (`search_typesense_enabled`) tirent elles aussi le texte intégral de l’index.
