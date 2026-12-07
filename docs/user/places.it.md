# Luoghi

I luoghi sono schede autonome per le indicazioni geografiche — città, corsi
d'acqua, edifici, regioni. Come gli [attori e le attrici](actors.md) vengono
registrati una volta e poi utilizzati da un numero illimitato di unità di
descrizione. Si trovano in **Admin → Luoghi**.

Un luogo si collega a un'unità di descrizione in due modi: come **parola
chiave** (il luogo compare nel contenuto) oppure tramite un
[evento](antonevents.md) (lì è stato prodotto, ricevuto o rappresentato
qualcosa). La differenza è la stessa che vale per gli attori.

## Tipi

I tipi seguono le classi di entità di GeoNames: Stato/paese/regione, corsi e
specchi d'acqua, parchi e superfici, città/villaggio, strada/linea ferroviaria,
edificio/fattoria, montagna/collina, sottomarino nonché bosco/campo. Per ogni
archivio se ne possono aggiungere altri.

## Registrare

Il formulario contiene tipo, nome, altre forme del nome, varianti,
abbreviazioni, città/comune, cantone/regione, paese, indirizzo, descrizione,
fonti, commento e le coordinate.

I luoghi possono essere creati anche direttamente dal formulario dell'oggetto
tramite il **+** accanto all'elenco di selezione.

## Ordine in un'unità di descrizione

I luoghi collegati come parole chiave a un'unità di descrizione hanno un ordine fisso. Un luogo aggiunto va in fondo. Si può modificare solo in un modulo che contiene il campo **Ordine dei luoghi**; gli admin lo aggiungono sotto **Moduli**. Se sono collegati due o più luoghi, la vista di modifica dell'unità mostra allora lì l'elenco **Ordine dei luoghi (trascinare per modificare)**; un luogo si trascina per la maniglia al suo nuovo posto. Il nuovo ordine vale subito, senza salvare. Possono modificarlo le persone con il ruolo `editor` o `admin`.

La vista di dettaglio, l'interfaccia (API) e le esportazioni riportano i luoghi in quest'ordine. Un'[importazione da tabella](import.md) in modalità «sostituire» riprende l'ordine della cella. Quando si uniscono doppioni, il luogo che resta prende il posto di quello eliminato. I luoghi collegati prima dell'introduzione dell'ordine seguono l'ordine in cui sono stati collegati.

## Geocoordinate

Se un luogo possiede coordinate, la vista di dettaglio mostra una mappa.
Nell'elenco dei luoghi è inoltre possibile visualizzare una mappa d'insieme con
**mostra mappa**; è collegata all'elenco — spostando o ingrandendo la mappa si
filtra l'elenco sulla porzione visibile.

### Tramite i dati di autorità — la via più semplice

Se nella vista di modifica un luogo viene [collegato](authorities.md) a
**GeoNames** o a **ortsnamen.ch**, Anton riprende automaticamente le coordinate.

### A mano

Nel campo **coordinate (lat lng)** di un luogo **già salvato** i valori possono
essere inseriti direttamente.

!!! warning "Non ancora al momento della creazione"
    Le coordinate inserite nel formulario di un luogo **nuovo** non vengono
    salvate. Occorre prima creare il luogo e aggiungere le coordinate in seguito
    tramite **Modifica** — oppure ricavarle subito da GeoNames.

Anton riconosce automaticamente il formato e converte in WGS84:

| Formato | Esempio |
|---|---|
| WGS84 (gradi decimali) | `47.3769 8.5417` |
| Coordinate nazionali svizzere LV95 | `2683141 1247637` oppure `2'683'141 1'247'637` |
| Coordinate nazionali svizzere LV03 | `683141 247637` |

Il segno, i separatori delle migliaia (`'` o spazio), la separazione con spazio
o virgola e i decimali sono di volta in volta facoltativi.

Se sono presenti coordinate, nella vista di modifica compare inoltre un pulsante
per eliminarle.

### Mappa di base {#kartengrundlage}

La mappa d'insieme e la mappa nella pagina di un luogo mostrano di norma OpenStreetMap. Con l'impostazione `map_tiles` = `swisstopo`, Anton vi sovrappone, all'interno della Svizzera, la carta nazionale dell'Ufficio federale di topografia swisstopo; fuori resta OpenStreetMap. L'indicazione delle fonti nella mappa nomina allora entrambe. La carta nazionale è delimitata da un rettangolo attorno alla Svizzera, non dal confine; vicino al confine appare quindi anche un po' oltre.

Il browser dei visitatori e delle visitatrici carica le tessere direttamente da swisstopo (`wmts.geo.admin.ch`). Se l'opzione è attiva, la pagina sulla protezione dei dati dell'archivio nomina quindi anche swisstopo; altrimenti no. Gli admin modificano l'impostazione sotto **Impostazioni** (ambito `theme`).

## Eliminare

Un luogo può essere eliminato solo finché **non è utilizzato**. Anton rifiuta
l'eliminazione in entrambi i casi seguenti e segnala quale ricorre:

- il luogo partecipa a un **evento**,
- oppure è registrato come **descrittore** presso un'unità di descrizione.

Se si tratta di eliminare un doppione, l'**unione** è la via preferibile
all'eliminazione: i collegamenti migrano così sulla scheda che rimane invece di
andare perduti (vedi sotto).

## Unire i doppioni

Due schede riferite allo stesso luogo possono essere unite. Eventi, link ai dati
di autorità e collegamenti alle unità di descrizione migrano sulla scheda di
destinazione. Vengono ripresi anche i campi di testo (descrizione, fonti,
commento) e le forme del nome del luogo soppresso; le sue coordinate migrano
soltanto se la scheda di destinazione non ne possiede ancora — quelle esistenti
non vengono mai sovrascritte. La vecchia scheda viene poi eliminata.

!!! note "Riservato ai superuser"
    L'unione è riservata ai superuser; con Anton as a Service se ne occupa k & r.
    Un luogo non può essere unito con sé stesso.
