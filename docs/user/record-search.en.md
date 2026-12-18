# Search above the list

A new search in the catalogue is on trial: search and filters are to stand in one row above the table. Some archives are trying it out with us. Until it is finished, things may still change; the description follows then. If you would like to try it, contact k & r.

Otherwise the page of the [advanced search](search.md) applies. This page describes the filters above the lists.

## Filters above every list

Above every list of records there are two filters:

| Filter | Effect |
|---|---|
| **Filter list** | Text that must occur in the list |
| **Time range** (from, to) | Records whose period of creation touches this period; records without a date drop out |

Both filters narrow only the list below them, not the rest of the page. Anton shows the time range only where the archive has chosen it (`list_filters`, see [Settings](#settings)); otherwise the text filter stands alone. How many rows a list shows is no longer chosen above the list but in the [profile](profile.md) under «Items per page».

## Full text from the search index

Archives with [Typesense](../admin/typesense.md) can take the full text of this search from the search index (`record_search_index`). The search index tolerates typos and finds hits in the text of media, such as PDFs. Archive tree, filters, period, sort order and pages still come from the database; table, number of hits and exports therefore show the same records.

If the search index finds more than 5000 hits or does not answer, the database searches.

## Settings

| Setting | Effect | Default |
|---|---|---|
| `record_search` | Switch on the new search in the catalogue for everybody; on trial, please only by arrangement | off |
| `record_search_index` | Full text of this search from the search index (requires Typesense) | off |
| `list_filters` | Filters above the lists for staff, in order: `search` (text), `period`; empty = none | `search` (text only) |
| `list_filters_extern` | the same for the public | `search` (text only) |
| `search_facets_extern` | Filters of the search for the public, keys as in `search_facets` | as `search_facets` |

Archives whose search is switched over to Typesense entirely (`search_typesense_enabled`) also take the full text from the search index.
