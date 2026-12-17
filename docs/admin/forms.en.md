# Forms and form sets

Anton does not prescribe a fixed field schema. Which fields a unit of
description has, what they are called and in what order they appear is
determined by each archive itself. This is maintained under
**Admin → Forms** and **Admin → Form types**.

How this plays out in cataloguing is described in
[Forms and fields](../user/forms.md) in the user section.

## The three levels

| Level | What it is |
|---|---|
| **Antonfield** | A field *definition* — name, type, base label. Exists once and is used by any number of forms. |
| **Form** | An ordered selection of fields for **one** view. Determines position and label per field. |
| **Form set** | Bundles five forms into one unit — the five views of the same record type. |

A field therefore does not appear «in the form» but is **linked** to it — and
the link carries the details.

## The form set and its five views

| Slot | Purpose |
|---|---|
| Internal — Edit | The cataloguing form |
| Internal — Detail | Detail view for logged-in users |
| Internal — List | Result list for logged-in users |
| External — Detail | Detail view for the public |
| External — List | Result list for the public |

There is no external edit form. The internal/external separation is the lever
that controls what outsiders see: **a field only appears if it is part of the
respective form.**

!!! warning "No substitute for protection periods"
    Removing a field from the external form hides it in the display — it is not
    access control. For anything requiring protection,
    [protection periods](protection-periods.md) and the «blocked» marker are the
    right means.

!!! note "Location not public by default"
    New installations are delivered with the **location** field removed from the
    external forms (External — Detail/List), so that the physical storage place
    does not appear in the public catalogue. Existing installations remain
    unchanged; there the field can be removed from the external forms here.

Form sets exist not only for units of description, but also for actors, places,
keywords and locations.

## Which form set applies?

Anton decides in this order:

1. If the **form set** field is set on the record, that one applies.
2. Otherwise the form set whose name corresponds to the **level of
   description** — `fonds`, `file`, `item` and so on.
3. Otherwise the default set.

For most archives it is therefore sufficient to maintain one set per level of
description. Separate sets are worthwhile when a type of holding needs
different fields — photographs, plans, films.

## Template «Publication» {#vorlage-publikation}

For the books and brochures of an archive library there is a ready form set **Publication**. It is set up on purpose in one archive, not by an update:

```bash
php artisan anton:formset-template publication --env=<slug>
```

The command creates the form set with an edit form of its own and one detail view each, internal and external; the result lists are the archive's. The form contains:

- **Reference code**, **title**, **subtitle**, **author** as an event linked to the person register, **publisher**, **place of publication**, **year of publication** (the creation event), **edition**, **series**, **ISBN**, **extent**
- level of description, object type, languages, media
- **scope and content**, actors, keywords
- protection period, locked, location, location details, Swisscovery
- general note, internal note, updates, loan

The externally visible detail view leaves out protection period, location, internal note, updates and loan. Subtitle, edition, series and ISBN are one-line text fields that exist in every archive from this version on; without a form that contains them they show nowhere.

A record becomes a publication by choosing «Publication» under **Form set** in the form; usual is a branch «Library» in the arrangement with the publications as items. The command leaves an existing form set «publication» unchanged and can be repeated. A field the archive does not have is left out and named. Afterwards the set can be adapted under **Admin → Forms** like any other.

## What can be overridden per form

The same field definition can appear differently in each form. Among the things
that can be overridden are:

- **Label** — the same field can be called something different in the edit form
  than in the detail view
- **Position** — the order
- **Value list** — which [value list](valuelists.md) feeds a selection field
- **Default value**
- **Type** — in exceptional cases

The value list is resolved in three stages: the override in the form, otherwise
the default of the field definition, otherwise a hard-coded fallback.

## Sections

Fields of type *section* are not input fields but grey intermediate headings. A
section without a visible field is omitted entirely — empty sections therefore
do not have to be removed by hand.

## Field types

Which fields are available at all and what type they have is shown by the
**Anton Fields** help page in the application. For every field it lists the
label, the type, the help text and the forms in which it occurs — and is
therefore the most reliable information about the **particular** archive.

!!! note "Do not rename standard fields — in the technical sense"
    The name and type of Anton's standard fields are fixed; code and import rely
    on them. The **label**, by contrast, is free and is preserved across
    updates.

## Result lists

The list views are only configurable to a limited extent, because there modules
pull several items into one column. For an additional preview image column
there is the setting `form-objects-list`.

## Configurable embedded tables {#konfigurierbare-eingebettete-tabellen}

The detail pages of actors, places, keywords and locations show an embedded
object list — the units of description that use the record as a descriptor. By
default this list follows a hard-coded specification.

Under **Admin → Forms** it can be adapted per archive: the section
**Configurable embedded tables** offers a **Configure** action, which converts
the built-in specification into an editable form and hands it over to the normal
column editor. From then on, columns and labels can be changed as in any other
form. Merely looking changes nothing — only **Configure** creates the editable
form.

## Relations between records {#beziehungen-zwischen-datensaetzen}

A record can be **contained in** another one, a print in a bound copy for instance, bound in or laid in loosely. The print stays where it is in the archive tree; the copy lists every such print in the module **Relations** under **contains**, with identifier, title (the parent's where the print has none) and old identifier. The print names the copy under **contained in**. Records a person may not see are left out of their list. This holds for visitors without an account too: they see a related record where it is public, the original of a copy for instance (anton#868).

This needs the setting `object_relations` under **Admin → Settings** switched on (default: off) and the module **Relations** in the detail view of the forms concerned. Anton places it in no record form by itself; add it in the form editor. The relations themselves come from imports and commands for now, not from the form (anton#706), for instance `anton:bind-sheets-to-copies` or `anton:relate-by-identifier` (see [console commands](console-commands.md)).

The setting `object_relations_order` gives the order of this list (anton#930): `identifier_old` sorts by the old identifier (default), `identifier` by the identifier. With `identifier` the prints of a copy come in the order of their plates where their identifiers are derived from the plate. Numbers count as numbers, so 2 comes before 10. Records without the chosen identifier come last.

## Default sort {#standard-sortierung}

In list forms — the object lists and the embedded tables — the column editor has
a column **Default sort**. Choose **ascending** or **descending** for a column,
and the table shows its entries in that order until someone sorts otherwise. At
most one column per form applies: choosing a new one removes the previous one.

Without a choice the built-in default applies: the date of the event for the
objects under events, the creation date for the objects under descriptors. For
the embedded tables, the form has to be created with **Configure** first.

## Search forms of the registers {#suchformulare-der-register}

Which fields a search in the registers of actors, places and keywords covers
is set per register in a **search form**. What a detail form shows is therefore
not searched automatically: sources, for instance, can be shown without a
search hitting them.

A search reaches a register in three ways:

| Way | Where |
|---|---|
| **List in the browser** | the search field above the register list |
| **Selection fields while cataloguing** | the suggestions when linking an actor, place or keyword |
| **API** | `/api/actors`, `/api/places`, `/api/keywords` |

Under **Admin → Forms**, section **Search forms of the registers**:

- **Search form → Configure** creates the register's search form. It applies
  to all three ways. As long as it is missing, the built-in default applies:
  ID, name, type, alternative names, variants, abbreviations and description
  (for places also city, state, country and address; for keywords ID, name and
  description).
- **List in the browser**, **Selection fields while cataloguing** and **API** →
  **Add** creates a form for that way only. It starts with the fields of the
  search form and then replaces it for that way. **Remove** returns the way to
  the search form.

Only the fields in the form that can be searched are searched; the editor lists
them. Anton searches the **comment** for internal roles only, even if it is in
the form.

The **Default sort** column sets the order when the request specifies none:
**ascending**, **descending** or **relevance**. Relevance puts the best matches
first when searching (see [Weighted search](weighted-search.md)) and sorts by
the column without a search term. A sort in the request (`sortField`,
`weighted=1`) takes precedence.
