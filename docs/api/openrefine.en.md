# Matching names with OpenRefine

Anton offers a matching service each for actors, places and keywords, following the [Reconciliation API](https://www.w3.org/community/reports/reconciliation/CG-FINAL-specs-0.2-20230410/) (version 0.2). It lets you assign names from a table in [OpenRefine](https://openrefine.org/) to an archive's records.

## Setting up

1. In OpenRefine, in the column with the names, choose **Reconcile → Start reconciling**.
2. Choose **Add standard service** and enter the address for the register:

    | Register | Address |
    |---|---|
    | Actors | `https://<archive>/api/actors/reconcile` |
    | Places | `https://<archive>/api/places/reconcile` |
    | Keywords | `https://<archive>/api/keywords/reconcile` |

3. Choose the type and press **Start reconciling**. The general type (actor, place, keyword) searches the whole register. A narrower one such as person leaves out all other records, also those without a type.

Only the records of this archive are searched. A public archive needs no sign-in; if it is not public, the service answers 401.

## Result

For each row Anton proposes records with a score from 0 to 100. Only an unambiguous, exact top hit is matched automatically; all other rows are decided in OpenRefine. If two records have the same name, Anton matches neither. The name of a proposal leads to the record's page.

Compared are the label in all languages, alternative names, variants and abbreviations, and the form in which Anton shows the record, for places for instance «Bahnhof / Zürich (ZH)». Case, accents and the order of the words do not count.

## Limits

- At most 50 queries per request and 25 hits per query, 5 if not specified.
- The service compares the name only: other columns such as life dates or a GND number are not used.
- Fetching data from Anton into the table (Data Extension) and suggestions while typing (Suggest) do not exist.

## Querying directly

```bash
curl -X POST https://<archive>/api/actors/reconcile \
  --data-urlencode 'queries={"q0":{"query":"Muster, Anna","type":"person","limit":3}}'
```

The answer stands under the key of the query: `{"q0":{"result":[…]}}`. Without `queries` the same address returns the description of the service.
