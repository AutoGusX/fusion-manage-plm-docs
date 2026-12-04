---
title: Configuration API (v1)
description: The undocumented v1 API (plm360 or plm360-ft, per tenant) behind the Fusion Manage admin UI. It creates, updates, and deletes workspaces, sections, item and grid fields, and picklists. Confirmed live 2026-11-02.
---

<!-- verification-badge:begin -->
<p style="margin:0 0 1rem"><span style="display:inline-block;padding:.25rem .6rem;border-radius:999px;font-size:.75rem;font-weight:600;line-height:1.4;background:var(--sl-color-green-low);color:var(--sl-color-green-high)">Verified against a live tenant</span></p>
<!-- verification-badge:end -->

Fusion Manage's admin UI now saves workspace configuration through a separate API
on the APS gateway, not the tenant host. It isn't in Autodesk's Postman collection
or developer docs. It was found in the browser's network tab while editing a
workspace description, then probed end to end against a live tenant.

What it gives an integration that v3 doesn't: **write access to configuration.**
A web app that needs a field can create it, instead of failing with "field X is
missing, ask your admin."

:::caution[Undocumented API]
Everything here was observed, not published. Autodesk can change or withdraw it
without notice. Probe for what you need at startup and degrade gracefully if it
404s, rather than assuming this page still describes production.
:::

## Base URL and tenant

```
{ADSK_API_BASE_URL}{ADSK_FLC_CONTEXT}/v1/{resource}
```

**Don't hardcode the base URL.** Both halves vary by tenant, and the admin UI
doesn't hardcode them either. It reads two tenant configuration keys from v3 on
the tenant host first, then joins them:

```
GET https://{tenant}.autodeskplm360.net/api/v3/configurations/ADSK_API_BASE_URL
GET https://{tenant}.autodeskplm360.net/api/v3/configurations/ADSK_FLC_CONTEXT
```

Each returns the value in `value`:

```json
{
  "__self__": "/api/v3/configurations/adsk_flc_context",
  "urn": "urn:adsk.plm:tenant.configuration:ACMECORP.adsk_flc_context",
  "name": "adsk_flc_context",
  "value": "/plm360",
  "scope": null,
  "type": "CONFIG",
  "config": true,
  "feature": false
}
```

The rest of this page writes paths as `/{context}/v1/…`, where `{context}` is the
`ADSK_FLC_CONTEXT` value without its leading slash.

:::tip[Confirmed live — 2026-11-03: the context differs between tenants]
Two tenants, one token, both in the US region:

| Key | Production tenant | Sandbox tenant |
|---|---|---|
| `ADSK_API_BASE_URL` | `https://api.aps.usa.autodesk.com` | `https://api.aps.usa.autodesk.com` |
| `ADSK_FLC_CONTEXT` | `/plm360` | `/plm360-ft` |
| `ADSK_REGION` | `US` | `US` |
| `ENVIRONMENT` | `production` | `sandbox` |

The joined URL returned `200` on both tenants. Each refuses the other's context
with `400` **"The specified tenant is invalid"**, the same error as an unknown
tenant name, even though the tenant name is right. If you get that error for a
tenant you know exists, check the context before anything else. Configuration API
pages before 2026-11-03 described only `/plm360-ft`, because they were tested on
a sandbox tenant.
:::

**Confirmed live — 2026-11-03, the `configurations` endpoint:**

- `GET /api/v3/configurations/{key}` needs only the usual v3 bearer token. The key
  is case-insensitive: `adsk_api_base_url` returns the same record, and
  `__self__` and `name` always come back lowercase.
- An unknown key returns `404` with
  `"message": "Configured key NO_SUCH_KEY is not available"`.
- No token returns `401` `SEC_UNAUTHORIZED`.
- Responses carry `Cache-Control: max-age=3600`. Reading the keys once per session
  is enough.
- `GET /api/v3/configurations` (no key) returns a bare array of every key, with
  each value in `title`: 131 and 137 entries on the two tenants tested. It
  includes unrelated settings, so read only the keys you need.

:::caution[Attempted, inconclusive: tenants outside the US]
Both tenants tested were in the US region. The guess is that a tenant in another
region, Germany for example, returns a different `ADSK_API_BASE_URL` and
`ADSK_REGION`, and a client that reads the keys handles that automatically. That
hasn't been observed. On 2026-11-03, `api.aps.aus.autodesk.com` resolved in DNS
and `api.aps.eu.autodesk.com` didn't, so the EMEA host isn't simply `eu`
substituted for `usa`. Read the key rather than building the host from
`ADSK_REGION`. The `adsk-plm-tenant` header rules below were tested on the US host
only.
:::

The tenant is **not** in the host or the path. It goes in a header:

```
adsk-plm-tenant: ACMECORP
Authorization: Bearer {token}
Accept: application/json
```

:::tip[Confirmed live — 2026-11-02: how the tenant header behaves]
| Request | Result |
|---|---|
| Header omitted | `400` "The specified tenant is invalid" |
| Unknown tenant name | `400`, same message, and the body echoes `"tenant": "NOSUCHTENANT"` |
| Lowercase tenant name | `200`. The header is case-insensitive |

Response URNs always carry the uppercased tenant, for example
`urn:adsk.plm:tenant.workspace:ACMECORP.{ws}`.
:::

## Authentication

A 3-legged APS bearer token, the same kind the Fusion Manage web client already
holds. The token used in testing carried `data:read data:write data:create
data:search user:read`.

The same token also works against v3 on the tenant host
(`https://{tenant}.autodeskplm360.net/api/v3/...`), so one token covers both
surfaces. See [Authentication](/concepts/authentication/) for getting one.

:::caution[Attempted, inconclusive: who is allowed to write]
Testing used a **tenant administrator's** token, issued to the Fusion Manage web
client's own APS app. Two things remain unknown:

- Whether a token from **your own** APS app is accepted. Only the web client's
  token was tried.
- Whether a **non-admin** user is refused writes, and with what status.

Until those are tested, treat config writes as admin-only and check for a `403`.
:::

## Conventions

These apply to every resource below.

- **CORS is open.** `access-control-allow-origin: *` with `PATCH` and `DELETE`
  allowed, and `adsk-plm-tenant` is in the allowed-headers list. Browser apps can
  call it directly. `OPTIONS` is answered for CORS only and returns no `Allow`
  header, so it can't be used to discover methods.
  **Confirmed live — 2026-11-02:** a preflight from a tenant origin for `PATCH`
  with `authorization`, `adsk-plm-tenant`, and `content-type` returns `200`.
  `access-control-expose-headers` lists only `retry-after` and `x-request-id`, so
  **a browser can't read the `Location` header** on a create. Take the new ID
  from the response body (sections, picklist values) or the `fieldId`/`systemName`
  you sent (fields, picklists), not from `Location`.
- **`PATCH` needs the record's identity in the body.** A body without it, such as
  `{"description": "..."}`, returns `400` with `id must not be null`. Field
  `PATCH` similarly demands `workspace` and `fieldId`. Pages before 2026-11-13
  said `PATCH` needed the **whole object**. That was too strong for workspaces
  and sections:
  **Confirmed live — 2026-11-13:** `{ "id": {ws}, "description": "" }` on a
  workspace and `{ "id": {sectionId}, "collapse": false }` on a section both
  returned `200`, and a before/after `GET` showed no other key changed. The same
  `id`-plus-changes pattern worked on delegations, BOM units, categories, and
  reports. Item fields were only ever tested with full bodies, so for them, `GET`
  the field, change what you need, and send it all back. For fields, first change
  a blank `defaultValue` to `null` (see
  [Blank default values on number fields](#blank-default-values-on-number-fields)).
- **The gateway routes each method separately.** A path can answer `PATCH` and
  `DELETE` while its `GET` returns the gateway's `404` (delegations do exactly
  this). A gateway `404` on one method doesn't mean the path is missing. Probe
  with a harmless body (`POST {}`, or `PATCH`/`DELETE` on an ID that doesn't
  exist): an API-shaped `400`/`404` means the route is live.
- **Empty bodies are self-documenting.** `POST {}` returns every missing required
  field in one `400`. This is the fastest way to learn a payload shape. The
  required-field lists below were found this way.
- **Status codes:** create returns `201` with a `Location` header. Update returns
  `200` with the full object. Delete returns `204`.
- **`null` and `""` both mean empty.** A record created through this API comes back
  with `null` for `description`, `displayOrder`, `defaultValue`, and `derived`.
  The same keys on a record created in the admin UI hold `""`, a number, or
  `false`. A tool that compares configuration across workspaces or tenants should
  treat `null` and `""` alike, or every API-created record shows up as changed.
- **No rate-limit headers.** No response carried `Retry-After` or any
  `ratelimit` header. Responses do set AWS load-balancer sticky cookies
  (`AWSALB`, `AWSALBCORS`).
- **No published spec.** `openapi.json`, `swagger.json`, `v3/api-docs`,
  `api-docs`, and `docs` all return `404`, both at the root and under `/v1`.

:::note[Windows PowerShell 5.1 misreports `204`]
`Invoke-WebRequest` in Windows PowerShell 5.1 throws on a `204 No Content` and
reports status `0`, even though the delete succeeded. Re-`GET` the resource, or
use `curl.exe` or PowerShell 7.
:::

### Error envelope

Validation and not-found errors use a new shape, so add this one to the
[existing list](/concepts/errors/):

```json
{
  "statusCode": 400,
  "title": "Bad Request",
  "detail": "Validation failed",
  "errors": [ { "field": "id", "message": "must not be null" } ],
  "time": "2026-11-02T22:26:20.735842806Z",
  "requestId": "f70686fd-…",
  "tenant": "ACMECORP"
}
```

A path that doesn't exist at all returns the APS gateway's envelope instead:
`{ "developerMessage": "The requested resource does not exist.", "moreInfo": "…", "errorCode": "" }`.
A few unknown paths return an empty `404` body. Don't parse the body to decide
whether a route exists.

Some refusals carry only `detail`, with no `errors[]`. Changing a field to an
incompatible data type returns `400` with `"detail": "Data loss is not allowed"`
(see [Changing a field](#changing-a-field)). Show `detail` when `errors[]` is
absent.

:::caution[Attempted, inconclusive: intermittent gateway 404s on picklist routes]
On 2026-11-02, on a `/plm360-ft` tenant, `GET /{context}/v1/picklists/{systemName}/values` returned the
gateway's "The requested resource does not exist." `404` in windows of roughly
30 to 60 seconds. `POST` on the same route did too, and once so did
`GET /{context}/v1/picklists/{systemName}`. It happened four times, usually
right after a value write, including one that had just returned `201`. During
those windows, sections, item fields, validators, and workspaces kept answering
`200`. It isn't deterministic: two values added back to back straight after the
picklist was created gave no `404`s. The cause is unknown.

Until it's explained, treat a gateway-envelope `404` on a route you know exists
as transient. Retry with backoff for up to 60 to 90 seconds. Before retrying a
`POST`, re-read the collection to check whether the first attempt landed: value
adds aren't deduplicated (see [Picklists](#picklists)), so a blind retry can
create a duplicate.
:::

### Pagination and filtering

Most lists return a wrapper:

```json
{ "pagination": { "totalResults": 126, "offset": 0, "limit": 3, "nextUrl": "/v1/workspaces?sort=id&offset=3&limit=3" }, "results": [ … ] }
```

`limit` defaults to `100`. `nextUrl` is present only when more pages exist, and it's
relative to the context root (for example `/plm360-ft/v1/…` on a sandbox tenant). Scope a list with `filter[path]=value`, for example
`filter[workspace.id]={ws}` or `filter[section.id]={sectionId}`.

Some metadata lists (`field-data-types`, `validators`, `categories`,
`category-icons`, `workspace-types`, and tabs) return a **bare array** with no
wrapper and ignore `limit`.

## Workspaces

| Purpose | Endpoint |
|---|---|
| List workspaces | `GET /{context}/v1/workspaces?offset={n}&limit={n}` |
| Get a workspace | `GET /{context}/v1/workspaces/{ws}` |
| Create a workspace | `POST /{context}/v1/workspaces` |
| Update a workspace | `PATCH /{context}/v1/workspaces/{ws}` |
| Delete a workspace | `DELETE /{context}/v1/workspaces/{ws}` |

:::tip[Confirmed live — 2026-11-02: full create, update, and delete]
A scratch workspace was created (`201`), had a section and fields added, and was
deleted (`204`). A follow-up `GET` returned `404` "No workspace found with id …".
On a real workspace, a description `PATCH` returned `200` and was reverted.

**Delete cascades.** Deleting a workspace that still held two fields and a
section succeeded and removed them, even though the section itself couldn't be
deleted while those fields existed (see [Sections](#sections)).
:::

Create requires `name`, `systemName`, `type`, `category`, `controlled`,
`expireFromDashboardDays`, and `showOnlyLatestVersionForRelationships`:

```json
{
  "name": "Test Workspace",
  "systemName": "WS_TEST_WORKSPACE",
  "description": "",
  "type": { "id": 1 },
  "category": { "id": 12 },
  "displayOnDashboard": false,
  "expireFromDashboardDays": 99999,
  "controlled": false,
  "showOnlyLatestVersionForRelationships": false
}
```

`type.id` comes from `GET /{context}/v1/workspace-types` (`1` is "Basic
Workspace"). `category.id` comes from `GET /{context}/v1/categories`. A response
links to the workspace's other config collections:

```json
{
  "id": 1200,
  "name": "Test Workspace",
  "systemName": "WS_TEST_WORKSPACE",
  "displayOrder": null,
  "controlled": false,
  "type": { "id": 1, "urn": "…", "url": "/v1/workspace-types/1" },
  "category": { "id": 12, "urn": "…", "url": "/v1/categories/12" },
  "pendingConfigurationTasksUrl": "/v1/workspaces/1200:get-pending-configuration-tasks",
  "sectionsUrl": "/v1/sections?filter[workspace.id]=1200",
  "tabsUrl": "/v1/workspaces/1200/tabs",
  "itemFieldsUrl": "/v1/item-fields?filter[workspace.id]=1200",
  "gridFieldsUrl": "/v1/grid-fields?filter[workspace.id]=1200",
  "bomFieldsUrl": "/v1/bom-fields?filter[workspace.id]=1200",
  "linkedFieldsUrl": "/v1/linked-fields?filter[workspace.id]=1200",
  "sourcingFieldsUrl": "/v1/sourcing-fields?filter[workspace.id]=1200",
  "url": "/v1/workspaces/1200"
}
```

A new Basic workspace starts with **no sections and no fields**, but with its
default tabs already present.

:::caution[Confirmed live — 2026-11-03: what a new workspace doesn't get]
A workspace copied field by field from another tenant came out without three
things:

- **Role permissions.** v3 calls that read records, such as
  `GET /api/v3/workspaces/{ws}/sections`, returned `403`
  `access VIEW_ITEMS denied. WS: {ws}` for the tenant admin who created it. The
  workspace record and its field list were readable. This API has no permissions
  route (see [Read-only and lightly tested collections](#read-only-and-lightly-tested-collections)),
  so create a role and put it in a group, through v3 (see
  [Creating a role](/api/v3/users-groups-roles/#creating-a-role), confirmed live
  2026-11-03) or in the admin UI, before anyone uses it.
- **Relationships.** The source workspace had a `BOM` relationship to itself.
  `GET /{context}/v1/workspaces/{ws}/relationships` on the new one returned `204`
  with no body, not an empty array. Since 2026-11-13, relationships can be
  written with `PUT` (see [Workspace setup](/api/config/workspace-setup/#relationships)),
  so a port can restore them. Whether a
  [workspace clone](/api/config/workspace-setup/#cloning-a-workspace) with
  `cloneRelationships: true` copies them is untested (the source used had none).
- **Category.** Category IDs are per tenant. Match them by name, or choose one in
  the target.
:::

:::tip[Confirmed live — 2026-11-02: what an update body needs]
A workspace `PATCH` returned `200` with the `GET` response sent back unchanged
apart from `description`. It also returned `200` with `urn`, `url`, and every
`*Url` key removed and `type` and `category` reduced to `{ "id": … }`. The link
keys are output only, so a tool can strip them before sending.
:::

## Sections

| Purpose | Endpoint |
|---|---|
| List a workspace's sections | `GET /{context}/v1/sections?filter[workspace.id]={ws}` |
| Get a section | `GET /{context}/v1/sections/{sectionId}` |
| Create a section | `POST /{context}/v1/sections` |
| Update a section | `PATCH /{context}/v1/sections/{sectionId}` |
| Delete a section | `DELETE /{context}/v1/sections/{sectionId}` |

Create requires `name`, `workspace`, and `type`:

```json
{ "name": "Details", "workspace": { "id": 1200 }, "type": "FIELDCONTAINER", "displayOrder": 1, "collapse": false, "workflowLocking": false }
```

:::tip[Confirmed live — 2026-11-02]
Create returned `201` with `Location: …/v1/sections/{sectionId}`. Left out of
the create body, `displayOrder` and `description` come back `null`. A full-body
`PATCH` (rename plus `collapse: true`) returned `200`, and a second one set
`displayOrder` and `description`. `DELETE` on a section that still contains
fields returns `400` with
`sectionId: must not be referenced by any other resource`. Delete or move its
fields first. `DELETE` on an **empty** section returns `204`, and a follow-up
`GET` returns `404` "No section found with id …".
:::

A section `GET` returns:

```json
{
  "id": 2400,
  "name": "Details",
  "description": "",
  "displayOrder": 1,
  "workflowLocking": false,
  "collapse": false,
  "type": "FIELDCONTAINER",
  "workspace": { "id": 1200, "urn": "…", "url": "/v1/workspaces/1200" },
  "itemFieldsUrl": "/v1/item-fields?filter[section.id]=2400",
  "urn": "urn:adsk.plm:tenant.workspace.section:ACMECORP.1200.2400",
  "url": "/v1/sections/2400"
}
```

`POST /{context}/v1/sections` with `{}` lists `name`, `workspace`, and `type` as
required.

Only `FIELDCONTAINER` was seen and tested. Other section types (classification,
matrix) weren't tried.

## Item fields

| Purpose | Endpoint |
|---|---|
| List a workspace's fields | `GET /{context}/v1/item-fields?filter[workspace.id]={ws}` |
| List a section's fields | `GET /{context}/v1/item-fields?filter[section.id]={sectionId}` |
| Get a field | `GET /{context}/v1/workspaces/{ws}/item-fields/{fieldId}` |
| Create a field | `POST /{context}/v1/item-fields` |
| Update a field | `PATCH /{context}/v1/workspaces/{ws}/item-fields/{fieldId}` |
| Delete a field | `DELETE /{context}/v1/workspaces/{ws}/item-fields/{fieldId}` |

Two different path shapes, and neither works in the other's place: create and
list use the flat `/v1/item-fields` collection, and a single field lives under
its workspace. `GET /v1/workspaces/{ws}/item-fields` (no field ID),
`POST /v1/workspaces/{ws}/item-fields`, and `PATCH /v1/item-fields/{fieldId}` all
return `404`.

:::tip[Confirmed live — 2026-11-02: create, update, and delete]
Fields of type single-line text, float, checkbox, and picklist were created
(`201`). A field `PATCH` renamed one and added a `required` validator (`200`).
`DELETE` returned `204`, and a repeat `DELETE` returned `404`. New fields appeared
in v3 at once (`GET /api/v3/workspaces/{ws}/fields` on the tenant host listed them
with no delay).
:::

Create requires `workspace`, `fieldId`, `name`, `dataType`, `visible`,
`editable`, `matrix`, `matrixEnd`, `newline`, and `preview`. `section` places it.

```json
{
  "workspace": { "id": 1200 },
  "section": { "id": 2400 },
  "fieldId": "UNIT_COST",
  "name": "Unit cost",
  "dataType": { "id": 2 },
  "length": 7,
  "precision": 2,
  "displayLength": 9,
  "visible": "ALWAYS",
  "editable": "ALWAYS",
  "matrix": false,
  "matrixEnd": false,
  "newline": false,
  "preview": true,
  "validators": [ { "validator": { "id": "floatPrecision" }, "values": [] } ]
}
```

A field created through this API without a `displayOrder` gets
**`displayOrder: null`**. Whether create honours one you send wasn't tested. A field `PATCH` sent without `displayOrder` also came back with a different
value. To control field order, `PATCH` each field afterwards with an explicit
`displayOrder` (full body, validator instance IDs kept).

:::caution[Confirmed live — 2026-11-03: null order shows up in v3]
Six fields created in a new workspace all had `displayOrder: null`. The admin UI
listed them alphabetically, not in creation order. While they were `null`,
`GET /api/v3/workspaces/{ws}/fields` on the tenant host returned `500` "HTTP 500
Internal Server Error". After one full-body `PATCH` per field that set
`displayOrder` (`200`, value echoed back), the same v3 call returned `200` with all
six fields. That points at the `null` order as the cause, but it was seen once and
not reproduced, so treat it as likely rather than proven. Either way, set the
order before you hand the workspace over.
:::

A field `GET` returns every key below. This one was created in the admin UI. A
field created through the API returns `null` for `description`, `displayOrder`,
`defaultValue`, and `derived`.

```json
{
  "workspace": { "id": 1200, "urn": "…", "url": "/v1/workspaces/1200" },
  "fieldId": "PART_COUNT",
  "name": "Part count",
  "description": "",
  "displayOrder": 1,
  "label": null,
  "length": 10,
  "precision": null,
  "displayLength": 100,
  "defaultValue": "",
  "uom": null,
  "formula": null,
  "derived": false,
  "visible": "ALWAYS",
  "editable": "ALWAYS",
  "picklistFieldId": null,
  "dataType": { "id": 30, "urn": "…", "url": "/v1/field-data-types/30" },
  "picklist": null,
  "descriptorOrder": null,
  "workflowMailOrder": null,
  "newline": false,
  "matrix": false,
  "matrixColumnName": null,
  "matrixRowName": null,
  "matrixEnd": false,
  "preview": false,
  "pivotPicklist": null,
  "sourceField": null,
  "section": { "id": 2400, "urn": "…", "url": "/v1/sections/2400" },
  "validators": [
    { "id": 5700, "validator": { "id": "long", "urn": "…", "url": "/v1/validators/long" }, "values": [] }
  ],
  "urn": "urn:adsk.plm:tenant.workspace.item-field:ACMECORP.1200.PART_COUNT",
  "url": "/v1/workspaces/1200/item-fields/PART_COUNT"
}
```

Each validator entry has its own instance `id`, unique to that field.

- **Create:** send entries without it, so strip it when copying a field to another
  workspace or tenant. **Strip it from each entry in `values[]` too.** Validator
  parameter values carry their own `id`, and a create that keeps it returns `400`
  `validators[0].values[0].id: must be null`. Send `{ "varId": …, "value": … }`
  only. **Confirmed live — 2026-11-03:** copying a paragraph field's `maxlength`
  validator with its value `id` got that `400`. The same body without the value
  `id` returned `201`, and the new field's `maxlength` value matched the source.
- **`PATCH`:** a validator type the field **already has** must keep its instance
  `id`. Re-sending it without the `id` returns `400` with
  `validators[0]: must not add a new validator of any type already assigned to the field`.
  A type the field doesn't have yet goes without an `id` (`200`), and leaving a
  type out removes it.

**Confirmed live — 2026-11-02:** a `PATCH` that re-sent a field's existing `long`
validator without its `id` got that `400`. The same `PATCH` with the `id` returned
`200`, and the instance `id` was unchanged afterwards.

### Blank default values on number fields

Fields created in the admin UI store `"defaultValue": ""`. The API refuses that on
number types. **Confirmed live — 2026-11-02:**

- Creating a float field with `"defaultValue": ""` returned `400`
  `defaultValue: must be a valid floating point number`.
- `PATCH`ing a UI-created long field with its own unchanged `GET` body returned `400`
  `defaultValue: must be a valid long integer number`. A body you just read can't
  always be sent back as is.
- The same requests with `"defaultValue": null` returned `201` and `200`.

Send `null`, not `""`, for an empty `defaultValue`. Once it's `null`, the API
can't set it back to `""`; the two mean the same thing to users.

### Changing a field

:::tip[Confirmed live — 2026-11-02: what a field PATCH can and can't change]
All on a workspace with no records, using a full-body `PATCH`:

| Change | Result |
|---|---|
| Move to another section (change `section.id`) | `200`. The field moved |
| Rename | `200` |
| Send `validators: []` on a field that had `required` | `200`. `required` was removed |
| Change `fieldId` | `400`, `fieldId: must match in path and body`. `fieldId` is immutable |
| Single-line text (4) to integer (1) | `400`, `"detail": "Data loss is not allowed"` and no `errors[]` |
| Single-line text (4) to paragraph (8), with a `maxlength` validator | `200` |
| `length` 40 to 10, and 40 to 80 | `200` both ways |
:::

**`validators` is replaced, not merged.** The array you send becomes the field's
complete validator list. To add one validator, send the existing ones plus the
new one.

:::caution[Attempted, inconclusive: narrowing a field that holds data]
The length shrink and both data-type changes were tried on a workspace with no
records. Whether a shorter `length` is refused, or truncates existing values,
on a workspace with data is unknown. The "Data loss is not allowed" refusal came
back with no records present, so it looks like a rule based on type pairs rather
than a check of actual values. Only the two type changes in the table were
tried.
:::

### Implicit validators are required

Some data types require specific validators on the field. Omit them and create
fails with `validators: must include every validator implicit for the field's
data type`. The list isn't hardcoded anywhere you need to copy: every validator in
`GET /{context}/v1/validators` carries `dataTypes[]`, each with an `implicit`
flag. Build the set from that. On the tenant tested, it came out as:

| Data type (id) | Implicit validator |
|---|---|
| Integer (1) | `integer` |
| Float (2) | `floatPrecision` |
| Date (3) | `date` |
| Money (5) | `money` |
| Paragraph (8), paragraph without line breaks (17) | `maxlength` |
| Checkbox (9) | `byte` |
| URL (16) | `url` |
| Email (18) | `email` |
| Filtered picklist (29) | `dropdownSelectionValidOrNone` |
| Long (30) | `long` |
| Extended money (31) | `moneyExtended` |
| Single-line text (4), picklist (20), and the rest | none |

A validator entry is `{ "validator": { "id": "…" }, "values": [] }`. Validators
that take a parameter list it in their `vars[]`. For example `maxlength` takes
`"values": [ { "varId": "maxlength", "value": "10000" } ]`.

Confirmed implicit-validator creates: float with `floatPrecision` and checkbox
with `byte`. The other rows come from the validator metadata and weren't created.

### Data types

`GET /{context}/v1/field-data-types` returns 31 types. Each carries
`disabledItem`, `disabledGrid`, `disabledBom`, `disabledLinked`, and
`disabledSourcing`, which say where the type is allowed. For example auto-number
(11) is item-only. `GET /{context}/v1/field-data-types/{id}` returns `404`, so
read the list.

| id | Type | id | Type |
|---|---|---|---|
| 1 | Integer | 17 | Paragraph without line breaks |
| 2 | Float | 18 | Email |
| 3 | Date | 19 | CSV |
| 4 | Single-line text | 20 | Picklist |
| 5 | Money | 21 | Flash |
| 6 | Picklist (first value default) | 22 | Linking picklist (latest version) |
| 7 | Linking picklist (first value default) | 23 | Linking picklist |
| 8 | Paragraph | 24 | Picklist (LRL) |
| 9 | Checkbox | 25 | Linking radio button |
| 10 | Radio button | 26 | Linking picklist (search filter) |
| 11 | Auto number | 27 | Linking multiselect |
| 12 | Read-only auto text | 28 | BOM UOM picklist |
| 13 | Multiselect | 29 | Filtered picklist |
| 14 | Picklist with filter | 30 | Long |
| 15 | Image | 31 | Extended money |
| 16 | URL | 32 | Derived |

Type names are inferred from each entry's `nameKey` (for example
`data.type.paragraph.no.line.breaks`). The API returns keys, not display names.

### Picklist fields

A picklist field also needs `displayLength` (create fails with `displayLength:
must not be null` otherwise), plus the picklist by system name:

```json
{ "dataType": { "id": 20 }, "displayLength": 30, "picklist": { "systemName": "CUSTOM_LOOKUP_DEPARTMENT" } }
```

Most linking picklist types weren't tested. Derived fields can't be built here: see
[Derived fields](#derived-fields-dont-create-them-here).

:::tip[Confirmed live — 2026-11-20: field shapes from a 214-field build]
- **Names are capped at 50 characters**, for fields and for sections. Longer
  names are rejected.
- **Auto-number (type 11):** the formula must be written **without outer
  parentheses**: `AUTONUMBER('CR-', NUMBER__AUTO_INC, 6)`. The `GET` shows the
  formula wrapped in parentheses, and sending it that way fails with "formula
  must be valid". A cross-workspace `:clone` of an auto-number field fails the
  same way, so create it instead.
- **Required picklist:** the validator is `dropDownSelection`, not `required`.
- **User field:** a picklist field on `CUSTOM_LOOKUP_ALL_USERS_VIEW` with
  `"picklistFieldId": "-1"`.
- **Link to a record in another workspace:** first create a picklist of
  `"type": "WORKSPACE"` with `"workspace": { "id": … }`, then a picklist field on
  it. Scripts can then read the linked record's fields (`item.LINK_FIELD.FIELD`).
- Create the auto-number field before setting the descriptor; a descriptor
  `PUT` that names a field that doesn't exist yet fails.
:::

### Derived fields: don't create them here

A derived field copies a value from the record chosen in a linking pick list
field. It needs two things besides `"derived": true`: the pick list field it
follows (the pivot) and the field it copies from the linked workspace (the
source). The gateway doesn't expose either.

:::danger[Confirmed live — 2026-12-03: a derived field made by API is corrupted]
- `GET` returns `"pivotPicklist": null` and `"sourceField": null` for every
  derived field, including ones that work.
- `POST` with `"derived": true`, and a `PATCH` that switches a plain field to
  `"derived": true`, both return success. The field is stored as derived with
  **no source**.
- Sending `"pivotPicklist": { "systemName": "<pick list>" }` and
  `"sourceField": { "fieldId": "…", "workspace": { "id": … } }` passes
  validation (`201` on create, `200` on `PATCH`) but stores nothing. Other
  shapes are refused with `400`.
- **Effect:** the field can't be opened in the admin field editor (it reports
  an error), and once a user can see the field's section, `GET
  /api/v3/workspaces/{ws}/items/{id}` returns `500 "Unknown error."` for every
  record in the workspace. Each field value still reads one by one, and the v1
  record read still works, so the cause is easy to miss.
- **How to spot one:** `GET /api/v3/workspaces/{ws}/views/1/fields/{fieldId}`
  shows `"derived": true` with no `derivedFieldSource`. A healthy derived field
  names its pivot field there.
- **Repair without deleting:** full-body `PATCH` with `"derived": false` and
  `"editable": "ALWAYS"`. The setup log records the change, and the field opens
  in the admin editor again as a plain field. Set it up as derived there, by
  hand. The v3 record reads recovered about ten minutes after the `PATCH`, when
  v3 caught up with the change.
:::

When copying a workspace's fields from one tenant to another, skip derived
fields and list them as a manual step.

:::caution[Observed: v3 field metadata lags these writes]
After a field `PATCH`, the gateway's own `GET` shows the new values at once, but
`/api/v3/workspaces/{ws}/views/1/fields/{fieldId}` kept showing the old
`derived` flag, editability, and position for ten minutes or more. Don't judge
a field write by a v3 read taken straight after it.
:::

### Matrix sections take their rows from field order

Fields in a matrix section are laid out by `displayOrder`. Creating fields one
by one at their target positions shifts the neighbours each time, so rows end up
interleaved (seen 2026-12-03: one row of one cell and one of seven in a
four-column matrix). Create the fields first, then set positions in ascending
order, and check the row lengths with `GET
/api/v3/workspaces/{ws}/sections/{sectionId}/matrices/1`.

## Picklists

| Purpose | Endpoint |
|---|---|
| List picklists | `GET /{context}/v1/picklists?offset={n}&limit={n}` |
| Get a picklist | `GET /{context}/v1/picklists/{systemName}` |
| Create a picklist | `POST /{context}/v1/picklists` |
| Update a picklist | `PATCH /{context}/v1/picklists/{systemName}` |
| Delete a picklist | `DELETE /{context}/v1/picklists/{systemName}` |
| List values | `GET /{context}/v1/picklists/{systemName}/values` |
| Get a value | `GET /{context}/v1/picklists/{systemName}/values/{id}` |
| Add a value | `POST /{context}/v1/picklists/{systemName}/values` |

Picklist create requires `systemName`, `name`, `type`, `filterByOwnership`,
`includeInactive`, and `includeDeleted`:

```json
{ "systemName": "CUSTOM_LOOKUP_DEPARTMENT", "name": "Department", "description": "", "type": "MANUAL", "filterByOwnership": false, "includeInactive": false, "includeDeleted": false }
```

Adding a value requires `value` and `picklist`:

```json
{ "value": "Receiving", "picklist": { "systemName": "CUSTOM_LOOKUP_DEPARTMENT" } }
```

:::tip[Confirmed live — 2026-11-02]
Picklist create returned `201`, each value add returned `201` with an
incrementing `id`, and the picklist appeared at once in v3 as
`GET /api/v3/lookups/{systemName}` with both values. `DELETE` on the picklist
returned `204` and removed its values with it.
:::

:::tip[Confirmed live — 2026-11-02: updates, values, and duplicates]
- A full-body picklist `PATCH` (rename) returned `200`. `PUT` on the same path
  returns the gateway `404`.
- `GET …/values/{id}` returns the single value: `id`, `value`, `picklist`, `urn`,
  and `url`. Value IDs are per picklist and start at `1`.
- `POST …/values` with `{}` returns `400` listing `value` (must not be blank) and
  `picklist` (must not be null).
- **A duplicate value is accepted.** Adding a value that already exists returned
  `201` with a new `id`. The server doesn't deduplicate, and the API can't remove
  a value (below). Check the current values before adding one, and never retry a
  failed add without re-reading them first.
:::

A picklist `GET` returns `systemName`, `name`, `description`, `type`,
`filterByOwnership`, `includeInactive`, `includeDeleted`,
`showLatestRevisionOnly`, `showDeleted`, `reportId`, `workspace`, `urn`,
`valuesUrl`, and `url`. The last four were `null` on a `MANUAL` picklist.

:::caution[Attempted, inconclusive: editing or removing a single value]
`PATCH /{context}/v1/picklists/{systemName}/values/{id}`,
`PUT /{context}/v1/picklists/{systemName}/values/{id}`,
`DELETE /{context}/v1/picklists/{systemName}/values/{id}`, and `PATCH` on the
`/values` collection all return the gateway's `404` "The requested resource does
not exist". That includes a value whose `url` field points at exactly that path
and whose `GET` returns `200`. The value-level write route may live elsewhere or
may not exist. On 2026-11-02, the `PUT` was sent straight after a `200` `GET`
of the same value. Even so, the intermittent `404`s described under
[Error envelope](#error-envelope) mean these `404`s don't prove the routes are
absent. Only
`MANUAL` picklists were tried; workspace-backed picklists (`workspace`,
`reportId`) weren't.

**Update 2026-11-13:** the admin UI's JavaScript bundle calls `PATCH` and
`DELETE` on `/v1/picklists/{systemName}/values/{id}`, so the UI expects these
routes to exist. That's evidence from client source, not a live result. They
weren't re-probed.
:::

### Where a picklist is used

```
GET /{context}/v1/picklists/{systemName}:get-where-used
```

Returns a bare array grouped by reference type:

```json
[ { "reference": "ITEM", "fields": [ { "workspaceId": 1200, "fieldId": "DEPARTMENT" } ] } ]
```

**Confirmed live — 2026-11-13:** `200` on a real picklist, and `404` "No picklist
found with system name …" for an unknown one. Only the `ITEM` reference type was
observed. Check this before deleting a picklist, since delete cascades its
values.

## Grid fields

| Purpose | Endpoint |
|---|---|
| List a workspace's grid fields | `GET /{context}/v1/grid-fields?filter[workspace.id]={ws}` |
| Get a grid field | `GET /{context}/v1/workspaces/{ws}/grid-fields/{fieldId}` |
| Create a grid field | `POST /{context}/v1/grid-fields` |
| Update a grid field | `PATCH /{context}/v1/workspaces/{ws}/grid-fields/{fieldId}` |
| Delete a grid field | `DELETE /{context}/v1/workspaces/{ws}/grid-fields/{fieldId}` |

Grid fields use the same two path shapes as item fields: a flat collection for
create and list, and a single field under its workspace. `POST {}` lists
`workspace`, `fieldId`, `name`, `dataType`, `visible`, and `editable` as
required. There's no `section`, `matrix`, `newline`, or `preview`.

```json
{ "workspace": { "id": 1200 }, "fieldId": "LINE_NOTE", "name": "Line note", "dataType": { "id": 4 }, "length": 20, "displayLength": 20, "visible": "ALWAYS", "editable": "ALWAYS", "validators": [] }
```

A grid field response has the item-field core (`fieldId`, `name`, `length`,
`dataType`, `picklist`, `validators`, and so on) plus `sortByOrder`,
`sortDescending`, `assigned`, `aggregationType`, `aggregationCaption`, and
`groupableBySorting`.

:::tip[Confirmed live — 2026-11-02: create, update, and delete]
A single-line text grid field was created (`201`, `Location:
…/v1/workspaces/{ws}/grid-fields/{fieldId}`). A full-body `PATCH` renamed it
(`200`), and `DELETE` returned `204`. A follow-up `GET` returned `404`. Other data
types and the grid-specific keys (`aggregationType`, sorting) weren't tried.
:::

## Read-only and lightly tested collections

| Endpoint | What was observed |
|---|---|
| `GET /{context}/v1/validators` | 45 validators with `vars[]` and per-type `implicit` flags. Bare array |
| `GET /{context}/v1/field-data-types` | 31 types (see above). Bare array |
| `GET /{context}/v1/workspace-types` | Workspace types with `allowWorkflow`. `/workspace-types/{id}` returns `404` despite being linked |
| `GET /{context}/v1/categories` | Workspace categories with icons. `/categories/{id}` works. Writes: see [Workspace setup](/api/config/workspace-setup/#categories) |
| `GET /{context}/v1/category-icons` | Icon catalogue |
| `GET /{context}/v1/workspaces/{ws}/tabs` | Tabs with `key` and `displayOrder`. The per-tab `url` it returns gives `404`. `PUT`: see [Workspace setup](/api/config/workspace-setup/#tabs) |
| `GET /{context}/v1/workspaces/{ws}/relationships` | Relationship config. `PUT` is writable: see [Workspace setup](/api/config/workspace-setup/#relationships) |
| `GET /{context}/v1/grid-fields` | Grid field definitions across workspaces. Accepts `filter[workspace.id]`. Writes: see [Grid fields](#grid-fields) |
| `GET /{context}/v1/linked-fields` | Linked field definitions |
| `GET /{context}/v1/sourcing-fields` | Sourcing field definitions |
| `GET /{context}/v1/reports` | Report definitions. Full coverage: [Report definitions](/api/config/reports/) |
| `GET /{context}/v1/aggregation-types` | Sum, Count, Average. Bare array. Confirmed live 2026-11-13 |
| `GET /{context}/v1/workspaces/{ws}:get-pending-configuration-tasks` | `204` when nothing is pending, otherwise the setup checklist. See [Workspace setup](/api/config/workspace-setup/#pending-setup-tasks) |

More v1 surfaces have their own pages: [Delegations](/api/config/delegations/),
[Units of measure](/api/config/units-of-measure/) (`bom-uoms` and `uoms`),
[Report definitions](/api/config/reports/), and
[Workspace setup](/api/config/workspace-setup/) (workspace and field clone, tabs,
descriptor, relationships, categories).

`GET /{context}/v1/bom-fields` returns the gateway `404` with or without a filter,
even though every workspace links to `bom-fields?filter[workspace.id]={ws}`.
The filtered form was confirmed `404` on 2026-11-02, and again on 2026-11-13 with
exactly the query the admin UI builds
(`sort=displayOrder asc&filter[workspace.id]={ws}&limit=max`). `POST` and the
per-field routes are `404` too. BOM field configuration isn't reachable here yet.
The admin UI creates BOM fields through a browser-only form post. BOM **views**
(which fields a BOM shows) are writable through a legacy JSON route instead; see
[BOM views](/api/config/bom-views/).

Workflows aren't on this API either, but the workflow editor saves JSON that a
bearer token can write; see [Workflow definitions](/api/config/workflow-definitions/).
For which admin screens have an API at all, see
[Admin UI coverage](/guides/admin-ui-coverage/).

These guessed names all returned `404` under `/v1`: `workflows`,
`workflow-states`, `workflow-transitions`, `scripts`, `users`, `groups`, `roles`,
`permissions`, `views`, `units-of-measure`, `lookups`, `tenant`, `settings`,
`dashboards`, `notifications`, and, under a workspace, `workflow`, `scripts`,
`permissions`, and `sections`. A wider sweep on 2026-11-13 added `fields`,
`units`, `charts`, `lifecycles`, `lifecycle-states`, `revision-schemes`,
`behaviors`, `tabs`, `tableaus`, `relationships`, `classifications`,
`print-views`, `email-templates`, `escalations`, `configurations`, `licenses`,
`features`, `currencies`, `languages`, `jobs`, `tasks`, and `approval-lists`.
Workflow, script, and permission configuration isn't reachable here yet.

### In the admin UI, but not on the gateway

On 2026-11-13 every `/v1/` call in the admin UI's JavaScript bundle
(`/plm/js/app-react.js`, build 3.32.52) was extracted and probed. These routes
appear in the UI's source but returned the **gateway's** `404` for every method
tried, with the same base URL and headers the UI sends. They're probably shipped
ahead of the gateway config or behind a feature flag. Recheck them before
concluding they don't exist.

| Route in the UI source | Methods the UI uses |
|---|---|
| `/v1/bom-fields`, `/v1/workspaces/{ws}/bom-fields/{fieldId}`, `…:clone` | `GET`, `POST`, `PATCH` |
| `/v1/matrix-fields`, `/v1/workspaces/{ws}/matrix-fields/{id}` | `POST`, `DELETE` |
| `/v1/workspaces/{ws}/sections/{sectionId}/groups`, `…/groups/{id}` | `GET`, `POST`, `DELETE` |
| `/v1/report-filters`, `/v1/report-filters/{id}` | `POST`, `GET`, `PATCH` |
| `/v1/import-projects`, `/v1/import-projects/{id}` | `GET`, `DELETE` |
| `/v1/print-views?filter[workspace.id]={ws}` | `GET` |
| `/v1/static-fields`, `/v1/system-fields` | `GET` |
| `/v1/field-data-types/{id}/filter-types` | `GET` |

The delegation manager isn't in that bundle (it's behind a feature flag), and
neither are `bom-uoms` calls, but both are live; see their pages.

## Not yet tested

- BOM, linked, and sourcing field **writes**. Grid field writes were confirmed
  for single-line text only
- Formula and linking-picklist fields. Derived fields were tested and can't be
  created correctly (see above)
- Data-type changes other than text to integer (refused) and text to paragraph
  (accepted), and any type change on a workspace with records
- Shrinking a field's `length` on a workspace that holds data
- Changing a workspace's `systemName`
- Partial `PATCH` on item fields (workspaces and sections accept it)
- Why picklist value routes return intermittent `404`s (see
  [Error envelope](#error-envelope))
- Tokens from a non-admin user or a third-party APS app (see [Authentication](#authentication))
- Tenants outside the US region: what `ADSK_API_BASE_URL` returns there, and
  whether the `adsk-plm-tenant` rules are the same (see [Base URL and tenant](#base-url-and-tenant))
- Whether a null `displayOrder` reliably makes v3's field list return `500`
- Whether a v1 relationship write shows up in v3 `related-workspaces`

See [Recipe: create a missing field](/recipes/create-a-missing-field/) for the
discovery-and-create flow this enables.
