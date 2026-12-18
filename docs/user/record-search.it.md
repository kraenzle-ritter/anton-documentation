# Ricerca sopra l’elenco

Una nuova ricerca nel catalogo è in prova: ricerca e filtri staranno in una riga sopra la tabella. Alcuni archivi la stanno provando con noi. Fino al completamento può ancora cambiare; la descrizione seguirà. Chi desidera provarla può contattare k & r.

Altrimenti vale la pagina della [ricerca avanzata](search.md). Questa pagina descrive i filtri sopra gli elenchi.

## Filtri sopra ogni elenco

Sopra ogni elenco di unità di descrizione ci sono due filtri:

| Filtro | Effetto |
|---|---|
| **Filtrare la lista** | Testo che deve comparire nell’elenco |
| **Periodo** (da, a) | Unità il cui periodo di creazione tocca questo periodo; le unità senza data vengono escluse |

Entrambi i filtri restringono solo l’elenco sottostante, non il resto della pagina. Anton mostra il periodo solo dove l’archivio l’ha scelto (`list_filters`, vedi [Impostazioni](#impostazioni)); altrimenti il filtro di testo resta da solo. Il numero di righe di un elenco non si sceglie più sopra l’elenco, ma nel [profilo](profile.md) alla voce «Elementi per pagina».

## Testo completo dall’indice di ricerca

Gli archivi con [Typesense](../admin/typesense.md) possono prendere il testo completo di questa ricerca dall’indice di ricerca (`record_search_index`). L’indice tollera gli errori di battitura e trova risultati nel testo dei media, per esempio nei PDF. Albero archivistico, filtri, periodo, ordinamento e pagine provengono sempre dalla banca dati; tabella, numero di risultati ed esportazioni mostrano quindi le stesse unità.

Se l’indice trova più di 5000 risultati o non risponde, cerca la banca dati.

## Impostazioni

| Impostazione | Effetto | Predefinito |
|---|---|---|
| `record_search` | Attivare per tutti la nuova ricerca nel catalogo; in prova, solo previo accordo | disattivato |
| `record_search_index` | Testo completo di questa ricerca dall’indice (richiede Typesense) | disattivato |
| `list_filters` | Filtri sopra gli elenchi per il personale, nell’ordine: `search` (testo), `period` (periodo); vuoto = nessuno | `search` (solo testo) |
| `list_filters_extern` | lo stesso per il pubblico | `search` (solo testo) |
| `search_facets_extern` | Filtri della ricerca per il pubblico, chiavi come in `search_facets` | come `search_facets` |

Gli archivi la cui ricerca è passata interamente a Typesense (`search_typesense_enabled`) prendono anch’essi il testo completo dall’indice.
