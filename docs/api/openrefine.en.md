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

## Using further columns

Where several records have the same name, another column of the table decides. Enter it in the dialog on the right under **As property**: type the beginning of the property and choose it from the list.

| Property | Register | Comparison |
|---|---|---|
| `gnd`, `wikidata`, `geonames` and other authority files the archive uses | all | number or web address |
| `date_start`, `date_end` (from, to) | actors | the year; where the record says «circa», ten years either way are allowed |
| `state` (canton) and `country` | places | name or abbreviation as Anton has it |

- The same identifier puts the record first, even under another name. It is matched automatically only if the name is similar.
- Another identifier or another year takes 20 points off. Such a record is never matched automatically.
- If the table or Anton lacks the information, the name alone counts.

To look for a match by hand, use **Search for match** in OpenRefine; Anton suggests records while you type.

## Fetching data from Anton into the table

After matching, details of the matched records can be fetched as new columns: in the matched column choose **Edit column → Add columns from reconciled values** and click the properties you want. Rows without a matched record stay empty.

- All registers: name, further names, type, description, permanent link and the identifiers of the authority files, such as the GND number.
- Actors: start and end date, and the gender where the archive shows it in public.
- Places: municipality, canton, country, address and coordinates.

Anton gives only what the public interface shows as well. Internal comments and locked actors are not included. Where a record has several values, OpenRefine adds further rows for them.

## Limits

- At most 50 queries per request and 25 hits per query, 5 if not specified.
- At most 100 records and 50 properties per request when fetching data.

## Querying directly

```bash
curl -X POST https://<archive>/api/actors/reconcile \
  --data-urlencode 'queries={"q0":{"query":"Muster, Anna","type":"person","limit":3}}'
```

The answer stands under the key of the query: `{"q0":{"result":[…]}}`. Without `queries` the same address returns the description of the service.
