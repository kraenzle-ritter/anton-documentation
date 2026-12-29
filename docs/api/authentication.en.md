# API authentication

## Overview

Anton uses **API tokens** to authenticate external requests. This allows other systems to access the Anton API securely.

## Creating an API token

1. Log in as an admin
2. Open the **user administration**
3. Select the user → **Show**
4. In the **API tokens** section, enter a **name** that says what the token is
   for (e.g. "nightly export script"), and an **expiry date** if needed
   (leave it empty for a token without expiry; 18 January 2038 at the latest)
5. Click **Create API token**

The token is shown **once**, right after it was created. Copy it then. Anton
stores only a hash and cannot show the token again later. If it is lost, create
a new one and revoke the old one.

An account can have several tokens, for instance one per script or system. Each
token has the rights of its account.

## Managing tokens

The account's detail page lists its tokens with name, "Last used" and expiry
date. **Revoke** invalidates a token immediately. An expired token is marked
"expired" and refused.

- **Legacy API token:** A token created before Anton v0.100.0 keeps working
  unchanged. It appears in the list as "Legacy API token" and can be revoked,
  but no longer displayed.
- **agate-handoff:** A click on "Open in agate" creates a token of its own for
  that handoff, valid for 12 hours. Anton removes expired handoff tokens at the
  next handoff.
- Only a superuser creates and revokes the tokens of a superuser account.
- The account itself sees its tokens but cannot create or revoke any.

## API request with a token

### Bearer token 

The token is passed as a **bearer token** in the `Authorization` header:

```bash
curl -X GET "https://your-anton-instance.ch/api/objects" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Accept: application/json"
```

### Basic Auth for tools without a header of their own

Some tools cannot set an `Authorization` header, for example an XSLT in Oxygen XML Editor that loads authority lists with `document()`. For them Anton also accepts the token as the **password of HTTP Basic Authentication**. The user name is the username or the e-mail address of the account the token belongs to; any other name is refused.

When the tool calls the URL without credentials, Anton answers **401** with the header `WWW-Authenticate: Basic realm="Anton API"`. Oxygen then asks for user name and password itself and remembers both. The token appears neither in the URL nor in the stylesheet.

```bash
curl -u "username:YOUR_API_TOKEN" "https://your-anton-instance.ch/api/actors?type=Person"
```

Scripts of the web interface that ask for JSON (`Accept: application/json` or `X-Requested-With`) do not get the header; the browser shows them no sign-in dialog.

### No token in the URL

The query parameter `?api_token=` is no longer accepted. A request that sends `api_token` in the URL or in a form receives **401** with a note to send the token in the header — even if it also carries a valid header:

```json
{"error": "The api_token parameter is no longer accepted. Send the token in the header: Authorization: Bearer <token>"}
```

Tokens in the URL end up in web server access logs, in browser histories and in referer headers; the bearer header has none of these problems. Anton logs every such request (without the token content), so that an integration that was missed shows up.

### Examples

**Retrieving objects (bearer):**
```bash
curl "https://your-anton-instance.ch/api/objects" \
  -H "Authorization: Bearer YOUR_API_TOKEN"
```

**Retrieving a single actor:**
```bash
curl "https://your-anton-instance.ch/api/actors/123" \
  -H "Authorization: Bearer YOUR_API_TOKEN"
```

**Search with additional parameters:**
```bash
curl "https://your-anton-instance.ch/api/actors?search=Müller" \
  -H "Authorization: Bearer YOUR_API_TOKEN"
```

### Example with JavaScript

```javascript
const apiToken = 'YOUR_API_TOKEN';

fetch('https://your-anton-instance.ch/api/objects', {
  headers: {
    'Authorization': `Bearer ${apiToken}`,
    'Accept': 'application/json'
  }
})
.then(response => response.json())
.then(data => console.log(data));
```

### Example with Python

```python
import requests

api_token = 'YOUR_API_TOKEN'
url = 'https://your-anton-instance.ch/api/objects'

headers = {
    'Authorization': f'Bearer {api_token}',
    'Accept': 'application/json'
}

response = requests.get(url, headers=headers)
data = response.json()
```

## A token for billing data only

`php artisan contract:read-token --env=<slug> --days=365` creates a token that opens only `GET /api/billing-address` and `GET /api/usage-statements`. On every other route behind the token it answers **403**, whatever its account may do. It hangs on the service account `svc-contract-read`, which cannot sign in. The plain text appears once in the output; only the hash is stored. Once expired the token answers **401**.

## A token for the preservation strategy only

`php artisan preservation:read-token --env=<slug> --days=365` creates, in the same way, a token that opens only `GET /api/preservation-strategy` and `GET /api/preservation-strategy/document`. It hangs on the service account `svc-preservation-read`. The strategy may name reference codes of closed holdings; apart from this token only admins read it, even where the archive's API is public.

## Security notes

| Recommendation | Description |
|------------|--------------|
| **Token in the header only** | A token in the URL is refused (401) |
| **Keep tokens secret** | Never store tokens in public code or repositories |
| **Use HTTPS** | Always send API requests over encrypted connections |
| **One token per purpose** | A token of its own per script or system, so that one can be revoked alone |
| **Set an expiry date** | For temporary access; revoke the token immediately if compromise is suspected |
| **Minimal rights** | Equip API users only with the permissions they need |

## Public API

If the setting `public_api` is activated, certain endpoints can be queried without a token — **for reading only** (`GET`, `HEAD`). The protected endpoints continue to require authentication. Without `public_api`, a read without a token too is answered **401**, and a session without the role **403**, both as JSON (anton#822).

**Writing always takes the token of an account with the editor role or higher**, public API or not: creating and changing persons and organisations (`POST /api/actors`, `PUT /api/actors/{id}`), places (`POST /api/places`, `POST /api/places/{id}`), SIP submissions (`POST /api/sips/import`), ingest callbacks (`POST /api/ingest/confirm|failed/{id}`) and `POST /api/ai-cataloging/usage`. Without a token they answer `401`, with the token of an account lacking that role `403`.

Regenerating the TEI exports (`GET /api/tei/refresh`, `?ids=` on `/api/tei/actors|places|keywords`) takes a token of any role; without one they answer `401`.

`/api/tei/refresh` rebuilds the TEI files and answers once they are written; they can be fetched right afterwards. One rebuild runs at a time: a call while one runs or is queued from the admin page gets `429` with `Retry-After`. `?ids=` still builds the file at once, for at most 1,000 ids (`EXPORT_SYNC_RECORDS`); more is answered with `422`.

The authority endpoints `/api/actors`, `/api/places` and `/api/keywords` (lists, selection, TEI, Beacon, reconciliation) answer without a token as long as the archive is public (`public_access`). When it is closed, they too require a token or a login; without one they answer `401`.
