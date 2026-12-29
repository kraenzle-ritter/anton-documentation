# API-Authentifizierung

## Übersicht

Anton verwendet **API-Tokens** für die Authentifizierung von externen Anfragen. Dies ermöglicht es anderen Systemen, sicher auf die Anton-API zuzugreifen.

## API-Token erstellen

1. Als Admin einloggen
2. **Benutzerverwaltung** öffnen
3. Benutzer:in auswählen → **Anzeigen**
4. Im Abschnitt **API-Tokens** eine **Bezeichnung** eingeben, die sagt, wofür der
   Token ist (z. B. «Skript Nachtexport»), bei Bedarf ein **Ablaufdatum**
   (leer lassen für einen unbefristeten Token; höchstens 18.01.2038)
5. **API-Token erstellen** klicken

Der Token wird **einmal** angezeigt, direkt nach dem Erstellen. Kopieren Sie ihn
dann. Anton speichert nur einen Hash und kann den Token später nicht mehr
zeigen. Geht er verloren, erstellen Sie einen neuen und widerrufen den alten.

Ein Konto kann mehrere Tokens haben, etwa einen pro Skript oder System. Jeder
Token hat die Rechte seines Kontos.

## Tokens verwalten

Die Detailseite des Kontos listet seine Tokens mit Bezeichnung, «Zuletzt benutzt»
und Ablaufdatum. **Widerrufen** macht einen Token sofort ungültig. Ein
abgelaufener Token ist als «abgelaufen» markiert und wird abgewiesen.

- **Bisheriger API-Token:** Ein Token, der vor Anton v0.100.0 erstellt wurde,
  funktioniert unverändert weiter. Er erscheint in der Liste als «Bisheriger
  API-Token» und lässt sich widerrufen, aber nicht mehr anzeigen.
- **agate-handoff:** Ein Klick auf «In agate öffnen» erzeugt einen eigenen Token
  für diese Übergabe, 12 Stunden gültig. Abgelaufene Übergabe-Tokens räumt Anton
  bei der nächsten Übergabe weg.
- Tokens eines Superuser-Kontos erstellt und widerruft nur ein Superuser.
- Das Konto selbst sieht seine Tokens, kann aber keine erstellen oder
  widerrufen.

## API-Anfrage mit Token

### Bearer-Token 

Der Token wird als **Bearer-Token** im `Authorization`-Header übergeben:

```bash
curl -X GET "https://ihre-anton-instanz.ch/api/objects" \
  -H "Authorization: Bearer IHR_API_TOKEN" \
  -H "Accept: application/json"
```

### Basic Auth für Werkzeuge ohne eigenen Header

Manche Werkzeuge können keinen `Authorization`-Header setzen, etwa ein XSLT in Oxygen XML Editor, das Normdaten-Listen mit `document()` lädt. Für sie nimmt Anton den Token auch als **Passwort der HTTP-Basic-Authentifizierung** an. Als Benutzername gilt der Benutzername oder die E-Mail-Adresse des Kontos, dem der Token gehört; ein anderer Name wird abgewiesen.

Ruft das Werkzeug die URL ohne Zugangsdaten auf, antwortet Anton mit **401** und dem Header `WWW-Authenticate: Basic realm="Anton API"`. Oxygen fragt dann selbst nach Benutzername und Passwort und merkt sich beides. Der Token steht so weder in der URL noch im Stylesheet.

```bash
curl -u "benutzername:IHR_API_TOKEN" "https://ihre-anton-instanz.ch/api/actors?type=Person"
```

Skripte der Weboberfläche, die JSON verlangen (`Accept: application/json` oder `X-Requested-With`), erhalten den Header nicht; der Browser zeigt ihnen keinen Anmeldedialog.

### Kein Token in der URL

Der Query-Parameter `?api_token=` wird nicht mehr angenommen. Eine Anfrage, die `api_token` in der URL oder im Formular mitschickt, erhält **401** mit dem Hinweis, den Token im Header zu senden — auch wenn sie zusätzlich einen gültigen Header trägt:

```json
{"error": "The api_token parameter is no longer accepted. Send the token in the header: Authorization: Bearer <token>"}
```

Tokens in der URL landen in Web-Server-Access-Logs, im Browser-Verlauf und in Referer-Headern; der Bearer-Header hat keines dieser Probleme. Anton protokolliert jede solche Anfrage (ohne Token-Inhalt), damit eine übersehene Integration auffällt.

### Beispiele

**Objekte abrufen (Bearer):**
```bash
curl "https://ihre-anton-instanz.ch/api/objects" \
  -H "Authorization: Bearer IHR_API_TOKEN"
```

**Einzelne Akteur:in abrufen:**
```bash
curl "https://ihre-anton-instanz.ch/api/actors/123" \
  -H "Authorization: Bearer IHR_API_TOKEN"
```

**Suche mit zusätzlichen Parametern:**
```bash
curl "https://ihre-anton-instanz.ch/api/actors?search=Müller" \
  -H "Authorization: Bearer IHR_API_TOKEN"
```

### Beispiel mit JavaScript

```javascript
const apiToken = 'IHR_API_TOKEN';

fetch('https://ihre-anton-instanz.ch/api/objects', {
  headers: {
    'Authorization': `Bearer ${apiToken}`,
    'Accept': 'application/json'
  }
})
.then(response => response.json())
.then(data => console.log(data));
```

### Beispiel mit Python

```python
import requests

api_token = 'IHR_API_TOKEN'
url = 'https://ihre-anton-instanz.ch/api/objects'

headers = {
    'Authorization': f'Bearer {api_token}',
    'Accept': 'application/json'
}

response = requests.get(url, headers=headers)
data = response.json()
```

## Token nur für Rechnungsdaten

`php artisan contract:read-token --env=<slug> --days=365` erzeugt ein Token, das nur `GET /api/billing-address` und `GET /api/usage-statements` öffnet. Auf jeder anderen Route hinter dem Token antwortet es mit **403**, gleich was sein Konto darf. Es hängt am Dienstkonto `svc-contract-read`, das sich nicht anmelden kann. Der Klartext erscheint einmal in der Ausgabe; gespeichert wird nur der Hash. Abgelaufen antwortet das Token mit **401**.

## Token nur für die Erhaltungsstrategie

`php artisan preservation:read-token --env=<slug> --days=365` erzeugt auf dieselbe Art ein Token, das nur `GET /api/preservation-strategy` und `GET /api/preservation-strategy/document` öffnet. Es hängt am Dienstkonto `svc-preservation-read`. Die Strategie kann Signaturen gesperrter Bestände nennen; ausser diesem Token liest sie nur die Administration, auch wenn die API des Archivs öffentlich ist.

## Sicherheitshinweise

| Empfehlung | Beschreibung |
|------------|--------------|
| **Token nur im Header** | Ein Token in der URL wird abgewiesen (401) |
| **Token geheim halten** | Tokens niemals in öffentlichem Code oder Repositories speichern |
| **HTTPS verwenden** | API-Anfragen immer über verschlüsselte Verbindungen senden |
| **Ein Token pro Zweck** | Pro Skript oder System ein eigener Token, damit sich einer allein widerrufen lässt |
| **Ablaufdatum setzen** | Für befristete Zugänge; bei Verdacht auf Kompromittierung den Token sofort widerrufen |
| **Minimale Rechte** | API-Benutzer:innen nur mit notwendigen Berechtigungen ausstatten |

## Öffentliche API

Falls das Setting `public_api` aktiviert ist, können bestimmte Endpunkte ohne Token abgefragt werden — **nur lesend** (`GET`, `HEAD`). Die geschützten Endpunkte erfordern weiterhin Authentifizierung. Ohne `public_api` antwortet auch ein lesender Aufruf ohne Token mit **401**, eine Sitzung ohne passende Rolle mit **403**, beides als JSON (anton#822).

**Schreiben verlangt immer ein Token mit Rolle Redaktor:in oder höher**, auch bei aktivierter öffentlicher API: Personen und Organisationen anlegen und ändern (`POST /api/actors`, `PUT /api/actors/{id}`), Orte (`POST /api/places`, `POST /api/places/{id}`), SIP-Ablieferungen (`POST /api/sips/import`), Ingest-Rückmeldungen (`POST /api/ingest/confirm|failed/{id}`) und `POST /api/ai-cataloging/usage`. Ohne Token antworten sie mit `401`, mit dem Token eines Kontos ohne diese Rolle mit `403`.

TEI-Exporte neu erzeugen (`GET /api/tei/refresh`, `?ids=` an `/api/tei/actors|places|keywords`) verlangt ein Token, gleich welcher Rolle; ohne antworten sie mit `401`.

`/api/tei/refresh` baut die TEI-Dateien neu und antwortet, wenn sie geschrieben sind; die Dateien lassen sich direkt danach abholen. Es läuft ein Neuaufbau zur Zeit: Ein Aufruf, während einer läuft oder über die Admin-Seite eingereiht ist, bekommt `429` mit `Retry-After`. `?ids=` erzeugt die Datei weiterhin sofort, für höchstens 1 000 Ids (`EXPORT_SYNC_RECORDS`); mehr beantwortet die API mit `422`.

Die Normdaten-Endpunkte `/api/actors`, `/api/places` und `/api/keywords` (Listen, Auswahl, TEI, Beacon, Abgleich) beantworten Anfragen ohne Token, solange das Archiv öffentlich ist (`public_access`). Ist es geschlossen, verlangen auch sie einen Token oder eine Anmeldung; ohne antworten sie mit `401`.
