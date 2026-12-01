---
title: Endpoint Index
description: Every documented Fusion Manage endpoint in one table, grouped by API surface and linked to its reference page.
---

Every endpoint documented on this site, in one place. The topic pages are the
better read; this is for when you already have an endpoint and want to find
where it is explained — or when an agent wants the whole surface in one fetch.

:::note
Generated from the reference pages by `prototypes/01-endpoint-index/generate-endpoint-index.mjs`.
Don't edit by hand — it is rewritten on every build.
:::

## v3 — `/api/v3/…`

The primary modern surface.

| Method | Path | Documented in |
|---|---|---|
| `GET` | `/api/v3/classifications/{classId}/fields` | [Classifications](/api/v2/classifications/) |
| `GET` | `/api/v3/configurations` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/api/v3/configurations/{key}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `POST` | `/api/v3/groups` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `DELETE` | `/api/v3/groups` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/groups?offset={n}&limit={n}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/groups/{groupId}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `POST` | `/api/v3/groups/{groupId}/roles` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/groups/{groupId}/roles?offset={n}&limit={n}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `DELETE` | `/api/v3/groups/{groupId}/roles/{roleId}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/groups/{groupId}/users` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `POST` | `/api/v3/groups/{groupId}/users` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/groups/{groupId}/workspaces` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `DELETE` | `/api/v3/groups/{groupId}/workspaces/{workspaceId}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/licenses` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/lookups/{systemName}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/api/v3/lookups/CUSTOM_LOOKUP_0CWS_{PROPERTY_NAME_UPPERCASE}_{classificationId}?asc=title&filter=&limit=200&offset=0` | [Property Instances](/api/v2/property-instances/) |
| `GET` | `/api/v3/permissions` | [Record Visibility and Section Security](/api/v3/record-visibility-and-section-security/) |
| `GET` | `/api/v3/permissions?limit={n}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `POST` | `/api/v3/roles` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `DELETE` | `/api/v3/roles` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/roles?offset={n}&limit={n}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/roles?offset=&limit=` | [API Versions: v1, v2, and v3](/concepts/versioning/) |
| `GET` | `/api/v3/roles/{roleId}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `PUT` | `/api/v3/roles/{roleId}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `PATCH` | `/api/v3/roles/{roleId}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `DELETE` | `/api/v3/roles/{roleId}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `POST` | `/api/v3/roles/{roleId}/permissions` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `POST` | `/api/v3/roles/{roleId}/permissions:batch-delete` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `DELETE` | `/api/v3/roles/{roleId}/permissions/{permissionId}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/scripts` | [Scripts](/api/v3/scripts/) |
| `POST` | `/api/v3/scripts` | [Scripts](/api/v3/scripts/) |
| `GET` | `/api/v3/scripts/{scriptId}` | [Scripts](/api/v3/scripts/) |
| `GET` | `/api/v3/search-results` | [Pagination](/concepts/pagination/) |
| `GET` | `/api/v3/search-results?query={grammar}&revision={1` | [Search](/api/v3/search/) |
| `GET` | `/api/v3/search-results?query=ITEM_DETAILS:TITLE=*CO-00123*&revision=1&limit=10&offset=0&page=1` | [Recipe: release an item through a change order](/recipes/release-item-via-change-order/) |
| `GET` | `/api/v3/search-results?query=ITEM_DETAILS:TITLE=*Power*&revision=1&limit=5&offset=0&page=1` | [Search](/api/v3/search/) |
| `GET` | `/api/v3/search-results?query=ITEM_DETAILS:TITLE=*your` | [Change Orders and Workflow](/guides/change-orders-and-workflow/) |
| `GET` | `/api/v3/search-results?query=workspaceId={ws}` | [Record Visibility and Section Security](/api/v3/record-visibility-and-section-security/) |
| `GET` | `/api/v3/tenant` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/tenants/{TENANT_UPPERCASE}/general-settings?offset={n}&limit={n}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/tenants/{TENANT_UPPERCASE}/setup-logs?offset={n}&limit={n}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/tenants/{TENANT_UPPERCASE}/setup-logs?offset=0&limit=10` | [Admin and Config](/guides/admin-and-config/) |
| `GET` | `/api/v3/tenants/{TENANT_UPPERCASE}/system-logs?offset={n}&limit={n}[&type=item]` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/tenants/{TENANT_UPPERCASE}/system-logs?offset=0&limit=250` | [Admin and Config](/guides/admin-and-config/) |
| `GET` | `/api/v3/tenants/{TENANT}/setup-logs?offset=0&limit=20` | [Admin UI coverage](/guides/admin-ui-coverage/) |
| `POST` | `/api/v3/users` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/users?filter[loginName]={loginName}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/users?sort=displayName&activeOnly={bool}&mappedOnly={bool}&offset={n}&limit={n}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `PATCH` | `/api/v3/users/{userId}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `POST` | `/api/v3/users/{userId}/groups` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `PATCH` | `/api/v3/users/{userId}/licenses` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/users/@me` | [Admin Impersonation](/api/v3/admin-impersonation/) |
| `GET` | `/api/v3/users/@me/available-charts` | [Reports, Dashboards, Bookmarks, and Recently-Viewed](/api/v3/reports-dashboards/) |
| `GET` | `/api/v3/users/@me/bookmarks` | [Reports, Dashboards, Bookmarks, and Recently-Viewed](/api/v3/reports-dashboards/) |
| `POST` | `/api/v3/users/@me/bookmarks` | [Reports, Dashboards, Bookmarks, and Recently-Viewed](/api/v3/reports-dashboards/) |
| `DELETE` | `/api/v3/users/@me/bookmarks/{dmsId}` | [Reports, Dashboards, Bookmarks, and Recently-Viewed](/api/v3/reports-dashboards/) |
| `GET` | `/api/v3/users/@me/dashboard-charts` | [Reports, Dashboards, Bookmarks, and Recently-Viewed](/api/v3/reports-dashboards/) |
| `GET` | `/api/v3/users/@me/outstanding-work` | [Reports, Dashboards, Bookmarks, and Recently-Viewed](/api/v3/reports-dashboards/) |
| `GET` | `/api/v3/users/@me/recently-viewed` | [Reports, Dashboards, Bookmarks, and Recently-Viewed](/api/v3/reports-dashboards/) |
| `GET` | `/api/v3/workspaces` | [Workspace setup (v1)](/api/config/workspace-setup/) |
| `GET` | `/api/v3/workspaces?offset={n}&limit={n}` | [Workspaces](/api/v3/workspaces/) |
| `GET` | `/api/v3/workspaces?offset=&limit=` | [Pagination](/concepts/pagination/) |
| `GET` | `/api/v3/workspaces?offset=0&limit=200` | [Admin and Config](/guides/admin-and-config/) |
| `POST` | `/api/v3/workspaces/{coWs}/items/{coId}/affected-items` | [Relationships and Affected Items](/api/v3/relationships-and-affected-items/) |
| `PUT` | `/api/v3/workspaces/{coWs}/items/{coId}/views/11/affected-items/{itemId}` | [Relationships and Affected Items](/api/v3/relationships-and-affected-items/) |
| `DELETE` | `/api/v3/workspaces/{coWs}/items/{coId}/views/11/affected-items/{itemId}` | [Relationships and Affected Items](/api/v3/relationships-and-affected-items/) |
| `GET` | `/api/v3/workspaces/{coWs}/items/{coId}/views/11/affected-items/{itemId}/transitions` | [Relationships and Affected Items](/api/v3/relationships-and-affected-items/) |
| `GET` | `/api/v3/workspaces/{coWs}/items/{coId}/views/11/fields` | [Relationships and Affected Items](/api/v3/relationships-and-affected-items/) |
| `GET` | `/api/v3/workspaces/{coWs}/items/{coId}/workflows/1/history` | [Recipe: release an item through a change order](/recipes/release-item-via-change-order/) |
| `POST` | `/api/v3/workspaces/{coWs}/items/{coId}/workflows/1/transitions` | [Recipe: release an item through a change order](/recipes/release-item-via-change-order/) |
| `GET` | `/api/v3/workspaces/{coWsId}/items/{coId}/views/11` | [Relationships and Affected Items](/api/v3/relationships-and-affected-items/) |
| `GET` | `/api/v3/workspaces/{itemWs}/items/{itemId}/logs?offset=0&limit=100&desc=timeStamp` | [Recipe: release an item through a change order](/recipes/release-item-via-change-order/) |
| `POST` | `/api/v3/workspaces/{workspaceId}/items` | [Items](/api/v3/items/) |
| `GET` | `/api/v3/workspaces/{ws}` | [Workspaces](/api/v3/workspaces/) |
| `GET` | `/api/v3/workspaces/{ws}/clone-options` | [Workspaces](/api/v3/workspaces/) |
| `GET` | `/api/v3/workspaces/{ws}/fields` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/api/v3/workspaces/{ws}/items?offset={n}&limit={n}` | [Workspaces](/api/v3/workspaces/) |
| `GET` | `/api/v3/workspaces/{ws}/items?offset=0&limit=50` | [Recipe: bulk-create items from a spreadsheet](/recipes/bulk-create-items-from-a-spreadsheet/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}` | [Fusion Components (Manufacturing GraphQL)](/api/v3/fusion-components/) |
| `PUT` | `/api/v3/workspaces/{ws}/items/{itemId}` | [Items](/api/v3/items/) |
| `PATCH` | `/api/v3/workspaces/{ws}/items/{itemId}` | [Classifications](/api/v2/classifications/) |
| `PATCH` | `/api/v3/workspaces/{ws}/items/{itemId}?deleted=false` | [Items](/api/v3/items/) |
| `PATCH` | `/api/v3/workspaces/{ws}/items/{itemId}?deleted=true` | [Items](/api/v3/items/) |
| `POST` | `/api/v3/workspaces/{ws}/items/{itemId}/attachments` | [Attachments](/api/v3/attachments/) |
| `PATCH` | `/api/v3/workspaces/{ws}/items/{itemId}/attachments` | [Attachments](/api/v3/attachments/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/attachments?asc=name` | [Attachments](/api/v3/attachments/) |
| `POST` | `/api/v3/workspaces/{ws}/items/{itemId}/attachments/{attachmentId}` | [Attachments](/api/v3/attachments/) |
| `PATCH` | `/api/v3/workspaces/{ws}/items/{itemId}/attachments/{attachmentId}` | [Attachments](/api/v3/attachments/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/attachments/{attachmentId}/history` | [Attachments](/api/v3/attachments/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/attachments/{attId}` | [Attachment viewer and markups](/api/v3/attachment-markups-and-viewer/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/attachments/{attId}/markups` | [Attachment viewer and markups](/api/v3/attachment-markups-and-viewer/) |
| `POST` | `/api/v3/workspaces/{ws}/items/{itemId}/attachments/{attId}/markups` | [Attachment viewer and markups](/api/v3/attachment-markups-and-viewer/) |
| `PUT` | `/api/v3/workspaces/{ws}/items/{itemId}/attachments/{attId}/markups/{n}` | [Attachment viewer and markups](/api/v3/attachment-markups-and-viewer/) |
| `DELETE` | `/api/v3/workspaces/{ws}/items/{itemId}/attachments/{attId}/markups/{n}` | [Attachment viewer and markups](/api/v3/attachment-markups-and-viewer/) |
| `POST` | `/api/v3/workspaces/{ws}/items/{itemId}/bom-items` | [BOM](/api/v3/bom/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/bom-items?depth={n}&revisionBias=release&viewDefId={bomViewId}&rootId={itemId}` | [BOM](/api/v3/bom/) |
| `PATCH` | `/api/v3/workspaces/{ws}/items/{itemId}/bom-items/{rowId}` | [BOM](/api/v3/bom/) |
| `DELETE` | `/api/v3/workspaces/{ws}/items/{itemId}/bom-items/{rowId}` | [BOM](/api/v3/bom/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/bom?depth={n}&revisionBias=release&viewDefId={bomViewId}&rootId={itemId}` | [BOM](/api/v3/bom/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/designs` | [Fusion Components (Manufacturing GraphQL)](/api/v3/fusion-components/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/logs?offset=&limit=&desc=timeStamp` | [Items](/api/v3/items/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/owners` | [Items](/api/v3/items/) |
| `PUT` | `/api/v3/workspaces/{ws}/items/{itemId}/owners` | [Record Visibility and Section Security](/api/v3/record-visibility-and-section-security/) |
| `POST` | `/api/v3/workspaces/{ws}/items/{itemId}/scripts/{scriptId}` | [Scripts](/api/v3/scripts/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/tabs` | [Items](/api/v3/items/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/versions` | [Items](/api/v3/items/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/views/{gridViewId}/rows` | [Views, Fields, Tableaus, Grid/Project Tabs, and Picklists](/api/v3/views-fields-tableaus/) |
| `POST` | `/api/v3/workspaces/{ws}/items/{itemId}/views/{gridViewId}/rows` | [Views, Fields, Tableaus, Grid/Project Tabs, and Picklists](/api/v3/views-fields-tableaus/) |
| `PUT` | `/api/v3/workspaces/{ws}/items/{itemId}/views/{gridViewId}/rows/{rowId}` | [Views, Fields, Tableaus, Grid/Project Tabs, and Picklists](/api/v3/views-fields-tableaus/) |
| `DELETE` | `/api/v3/workspaces/{ws}/items/{itemId}/views/{gridViewId}/rows/{rowId}` | [Views, Fields, Tableaus, Grid/Project Tabs, and Picklists](/api/v3/views-fields-tableaus/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/views/10` | [Relationships and Affected Items](/api/v3/relationships-and-affected-items/) |
| `POST` | `/api/v3/workspaces/{ws}/items/{itemId}/views/10` | [Relationships and Affected Items](/api/v3/relationships-and-affected-items/) |
| `PUT` | `/api/v3/workspaces/{ws}/items/{itemId}/views/10/relationships/{relationshipId}` | [Relationships and Affected Items](/api/v3/relationships-and-affected-items/) |
| `DELETE` | `/api/v3/workspaces/{ws}/items/{itemId}/views/10/relationships/{relationshipId}` | [Relationships and Affected Items](/api/v3/relationships-and-affected-items/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/views/16` | [Views, Fields, Tableaus, Grid/Project Tabs, and Picklists](/api/v3/views-fields-tableaus/) |
| `POST` | `/api/v3/workspaces/{ws}/items/{itemId}/views/16` | [Views, Fields, Tableaus, Grid/Project Tabs, and Picklists](/api/v3/views-fields-tableaus/) |
| `DELETE` | `/api/v3/workspaces/{ws}/items/{itemId}/views/16/project-items/{entryId}` | [Views, Fields, Tableaus, Grid/Project Tabs, and Picklists](/api/v3/views-fields-tableaus/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/views/2` | [Items](/api/v3/items/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/views/8/suppliers` | [Suppliers](/api/v3/suppliers/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/views/8/suppliers/{supplierId}/quotes` | [Suppliers](/api/v3/suppliers/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/where-used?depth={n}` | [BOM](/api/v3/bom/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/workflows/{workflowId}/history` | [Workflow](/api/v3/workflow/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/workflows/{workflowId}/transitions` | [Workflow](/api/v3/workflow/) |
| `POST` | `/api/v3/workspaces/{ws}/items/{itemId}/workflows/{workflowId}/transitions` | [Workflow](/api/v3/workflow/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{itemId}/workflows/1/transitions` | [Items](/api/v3/items/) |
| `GET` | `/api/v3/workspaces/{ws}/items/{sourceId}/bom-items?depth=1&revisionBias=release&viewDefId={bomViewId}&rootId={sourceId}` | [Recipe: clone an assembly with its BOM](/recipes/clone-an-assembly-with-its-bom/) |
| `POST` | `/api/v3/workspaces/{ws}/scripts` | [Scripts](/api/v3/scripts/) |
| `GET` | `/api/v3/workspaces/{ws}/sections` | [Configuration API (v1)](/api/config/configuration-api/) |
| `POST` | `/api/v3/workspaces/{ws}/sections/{id}/permissions` | [Record Visibility and Section Security](/api/v3/record-visibility-and-section-security/) |
| `GET` | `/api/v3/workspaces/{ws}/tableaus` | [Views, Fields, Tableaus, Grid/Project Tabs, and Picklists](/api/v3/views-fields-tableaus/) |
| `POST` | `/api/v3/workspaces/{ws}/tableaus` | [Views, Fields, Tableaus, Grid/Project Tabs, and Picklists](/api/v3/views-fields-tableaus/) |
| `GET` | `/api/v3/workspaces/{ws}/tableaus/{tableauId}` | [Views, Fields, Tableaus, Grid/Project Tabs, and Picklists](/api/v3/views-fields-tableaus/) |
| `DELETE` | `/api/v3/workspaces/{ws}/tableaus/{tableauId}` | [Views, Fields, Tableaus, Grid/Project Tabs, and Picklists](/api/v3/views-fields-tableaus/) |
| `GET` | `/api/v3/workspaces/{ws}/tableaus/{tableauId}?page={n}` | [Views, Fields, Tableaus, Grid/Project Tabs, and Picklists](/api/v3/views-fields-tableaus/) |
| `GET` | `/api/v3/workspaces/{ws}/transitions` | [Items](/api/v3/items/) |
| `GET` | `/api/v3/workspaces/{ws}/users/@me/permissions` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/workspaces/{ws}/views` | [BOM](/api/v3/bom/) |
| `GET` | `/api/v3/workspaces/{ws}/views/{gridViewId}/fields` | [Views, Fields, Tableaus, Grid/Project Tabs, and Picklists](/api/v3/views-fields-tableaus/) |
| `GET` | `/api/v3/workspaces/{ws}/views/{viewId}/fields/{fieldId}` | [Items](/api/v3/items/) |
| `GET` | `/api/v3/workspaces/{ws}/views/10/related-workspaces` | [Relationships and Affected Items](/api/v3/relationships-and-affected-items/) |
| `GET` | `/api/v3/workspaces/{ws}/views/5` | [BOM](/api/v3/bom/) |
| `GET` | `/api/v3/workspaces/{ws}/views/5/viewdef/{bomViewId}` | [BOM](/api/v3/bom/) |
| `GET` | `/api/v3/workspaces/{ws}/views/5/viewdef/{bomViewId}/fields` | [BOM](/api/v3/bom/) |
| `GET` | `/api/v3/workspaces/{ws}/workflows/{workflowId}/states` | [Workflow](/api/v3/workflow/) |
| `GET` | `/api/v3/workspaces/{ws}/workflows/{workflowId}/transitions` | [Workflow](/api/v3/workflow/) |
| `GET` | `/api/v3/workspaces/{ws}/workflows/1/states` | [Workflow definitions](/api/config/workflow-definitions/) |
| `GET` | `/api/v3/workspaces/{ws}/workflows/1/states/{stateId}/events` | [Workflow](/api/v3/workflow/) |
| `GET` | `/api/v3/workspaces/{ws}/workflows/1/transitions` | [Workflow](/api/v3/workflow/) |
| `GET` | `/api/v3/workspaces/{wsId}/items/{dmsId}/users/@me/permissions` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/workspaces/{wsId}/roles` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `POST` | `/api/v3/workspaces/{wsId}/roles` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/v3/workspaces/{wsId}/scripts` | [Scripts](/api/v3/scripts/) |

## v2 — `/api/v2/…`

The classification / parts-attribute subsystem.

| Method | Path | Documented in |
|---|---|---|
| `POST` | `/api/v2/classifications` | [Classifications](/api/v2/classifications/) |
| `GET` | `/api/v2/classifications?size={n}&page={n}` | [Classifications](/api/v2/classifications/) |
| `PUT` | `/api/v2/classifications/{classId}/property-instances/{propertyId}` | [Classifications](/api/v2/classifications/) |
| `PUT` | `/api/v2/classifications/{parentId}/children/{childId}` | [Classifications](/api/v2/classifications/) |
| `GET` | `/api/v2/classifications/{rootId}/graphs/adjacency-set` | [Classifications](/api/v2/classifications/) |
| `POST` | `/api/v2/enumerations` | [Classifications](/api/v2/classifications/) |
| `GET` | `/api/v2/parts?referenceUrn={referenceUrn}` | [Parts and Classifications](/api/v2/parts-and-classifications/) |
| `GET` | `/api/v2/parts/{partId}/classifications` | [Parts and Classifications](/api/v2/parts-and-classifications/) |
| `POST` | `/api/v2/properties` | [Classifications](/api/v2/classifications/) |
| `GET` | `/api/v2/property-instances?classification={classificationId}&inherited=true&page=1&size=100` | [Property Instances](/api/v2/property-instances/) |
| `GET` | `/api/v2/property-instances/{instanceId}/properties` | [Property Instances](/api/v2/property-instances/) |
| `GET` | `/api/v2/schedulers/eventCategory/WORKFLOW/resource/{stateId}` | [Workflow definitions](/api/config/workflow-definitions/) |

## v1 and legacy — `/api/rest/…`

Legacy, but still load-bearing for several operations, including workflow definitions and BOM views.

| Method | Path | Documented in |
|---|---|---|
| `GET` | `/api/rest/v1/permissions` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/rest/v1/reports` | [Reports, Dashboards, Bookmarks, and Recently-Viewed](/api/v3/reports-dashboards/) |
| `GET` | `/api/rest/v1/reports/{reportId}` | [Reports, Dashboards, Bookmarks, and Recently-Viewed](/api/v3/reports-dashboards/) |
| `GET` | `/api/rest/v1/reports/dashboard` | [Reports, Dashboards, Bookmarks, and Recently-Viewed](/api/v3/reports-dashboards/) |
| `GET` | `/api/rest/v1/roles` | [API Versions: v1, v2, and v3](/concepts/versioning/) |
| `DELETE` | `/api/rest/v1/roles/{roleId}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `GET` | `/api/rest/v1/setups/bomAvailableFields.json?workspaceId={ws}` | [BOM views](/api/config/bom-views/) |
| `GET` | `/api/rest/v1/setups/picklists` | [Views, Fields, Tableaus, Grid/Project Tabs, and Picklists](/api/v3/views-fields-tableaus/) |
| `GET` | `/api/rest/v1/setups/picklists/{picklistId}` | [Views, Fields, Tableaus, Grid/Project Tabs, and Picklists](/api/v3/views-fields-tableaus/) |
| `PUT` | `/api/rest/v1/setups/viewdefs.json?workspaceId={ws}` | [BOM views](/api/config/bom-views/) |
| `GET` | `/api/rest/v1/setups/viewdefs.json?workspaceId={ws}&tab=BOM` | [BOM views](/api/config/bom-views/) |
| `GET` | `/api/rest/v1/users/{userId}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `PUT` | `/api/rest/v1/users/{userId}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `DELETE` | `/api/rest/v1/users/{userId}/groups/{groupId}` | [Users, Groups, and Roles](/api/v3/users-groups-roles/) |
| `PUT` | `/api/rest/workflows/{ws}` | [Workflow definitions](/api/config/workflow-definitions/) |
| `GET` | `/api/rest/workflows/{ws}.json` | [Workflow definitions](/api/config/workflow-definitions/) |
| `GET` | `/api/rest/v1/workspaces` | [Workspace setup (v1)](/api/config/workspace-setup/) |
| `GET` | `/api/rest/v1/workspaces/{id}/items` | [Pagination](/concepts/pagination/) |
| `POST` | `/api/rest/v1/workspaces/{ws}/items` | [Items](/api/v3/items/) |
| `GET` | `/api/rest/v1/workspaces/{ws}/items?includeRelationships=true` | [BOM](/api/v3/bom/) |
| `GET` | `/api/rest/v1/workspaces/{ws}/items/{itemId}/lifecycles/transitions` | [Items](/api/v3/items/) |
| `PUT` | `/api/rest/v1/workspaces/{ws}/items/{itemId}/lifecycles/transitions/{transitionId}` | [Items](/api/v3/items/) |
| `POST` | `/api/rest/v1/workspaces/{ws}/items/search` | [Search](/api/v3/search/) |
| `GET` | `/api/rest/v1/workspaces/{ws}/sections` | [Record Visibility and Section Security](/api/v3/record-visibility-and-section-security/) |
| `GET` | `/api/rest/v1/workspaces/{ws}/sections/{sectionId}` | [Record Visibility and Section Security](/api/v3/record-visibility-and-section-security/) |

## Configuration — `/{context}/v1/…`

Undocumented workspace-configuration API on the APS gateway (for example `api.aps.usa.autodesk.com`). The host and `{context}` (`plm360` or `plm360-ft`) come from the tenant's `ADSK_API_BASE_URL` and `ADSK_FLC_CONTEXT` configuration keys. Tenant in the `adsk-plm-tenant` header.

| Method | Path | Documented in |
|---|---|---|
| `GET` | `/{context}/v1/aggregation-types` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/bom-fields` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/bom-uoms` | [Units of measure (v1)](/api/config/units-of-measure/) |
| `POST` | `/{context}/v1/bom-uoms` | [Units of measure (v1)](/api/config/units-of-measure/) |
| `GET` | `/{context}/v1/bom-uoms/{id}` | [Units of measure (v1)](/api/config/units-of-measure/) |
| `PATCH` | `/{context}/v1/bom-uoms/{id}` | [Units of measure (v1)](/api/config/units-of-measure/) |
| `DELETE` | `/{context}/v1/bom-uoms/{id}` | [Units of measure (v1)](/api/config/units-of-measure/) |
| `GET` | `/{context}/v1/categories` | [Configuration API (v1)](/api/config/configuration-api/) |
| `POST` | `/{context}/v1/categories` | [Workspace setup (v1)](/api/config/workspace-setup/) |
| `PATCH` | `/{context}/v1/categories/{id}` | [Workspace setup (v1)](/api/config/workspace-setup/) |
| `DELETE` | `/{context}/v1/categories/{id}` | [Workspace setup (v1)](/api/config/workspace-setup/) |
| `GET` | `/{context}/v1/category-icons` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/delegations` | [Delegations (v1)](/api/config/delegations/) |
| `POST` | `/{context}/v1/delegations` | [Delegations (v1)](/api/config/delegations/) |
| `GET` | `/{context}/v1/delegations?filter[id]={id}` | [Delegations (v1)](/api/config/delegations/) |
| `GET` | `/{context}/v1/delegations?offset=0&limit=20&sort=startDate` | [Delegations (v1)](/api/config/delegations/) |
| `PATCH` | `/{context}/v1/delegations/{id}` | [Delegations (v1)](/api/config/delegations/) |
| `DELETE` | `/{context}/v1/delegations/{id}` | [Delegations (v1)](/api/config/delegations/) |
| `PATCH` | `/{context}/v1/delegations/41` | [Delegations (v1)](/api/config/delegations/) |
| `GET` | `/{context}/v1/field-data-types` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/field-data-types/{id}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/grid-fields` | [Configuration API (v1)](/api/config/configuration-api/) |
| `POST` | `/{context}/v1/grid-fields` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/grid-fields?filter[workspace.id]={ws}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `POST` | `/{context}/v1/item-fields` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/item-fields?filter[section.id]={sectionId}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/item-fields?filter[workspace.id]={ws}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/linked-fields` | [Configuration API (v1)](/api/config/configuration-api/) |
| `POST` | `/{context}/v1/picklists` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/picklists?offset={n}&limit={n}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/picklists/{systemName}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `PATCH` | `/{context}/v1/picklists/{systemName}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `DELETE` | `/{context}/v1/picklists/{systemName}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/picklists/{systemName}:get-where-used` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/picklists/{systemName}/values` | [Configuration API (v1)](/api/config/configuration-api/) |
| `POST` | `/{context}/v1/picklists/{systemName}/values` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/picklists/{systemName}/values/{id}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `PUT` | `/{context}/v1/picklists/{systemName}/values/{id}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `PATCH` | `/{context}/v1/picklists/{systemName}/values/{id}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `DELETE` | `/{context}/v1/picklists/{systemName}/values/{id}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `POST` | `/{context}/v1/report-filters` | [Report definitions (v1)](/api/config/reports/) |
| `PATCH` | `/{context}/v1/report-filters/{id}` | [Report definitions (v1)](/api/config/reports/) |
| `GET` | `/{context}/v1/reports` | [Configuration API (v1)](/api/config/configuration-api/) |
| `POST` | `/{context}/v1/reports` | [Report definitions (v1)](/api/config/reports/) |
| `GET` | `/{context}/v1/reports/{id}` | [Report definitions (v1)](/api/config/reports/) |
| `PATCH` | `/{context}/v1/reports/{id}` | [Report definitions (v1)](/api/config/reports/) |
| `DELETE` | `/{context}/v1/reports/{id}` | [Report definitions (v1)](/api/config/reports/) |
| `POST` | `/{context}/v1/reports/{id}:clone` | [Report definitions (v1)](/api/config/reports/) |
| `POST` | `/{context}/v1/reports/{id}:run` | [Report definitions (v1)](/api/config/reports/) |
| `POST` | `/{context}/v1/sections` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/sections?filter[workspace.id]={ws}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/sections/{sectionId}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `PATCH` | `/{context}/v1/sections/{sectionId}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `DELETE` | `/{context}/v1/sections/{sectionId}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/sourcing-fields` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/uoms` | [Units of measure (v1)](/api/config/units-of-measure/) |
| `GET` | `/{context}/v1/uoms/{metricName}` | [Units of measure (v1)](/api/config/units-of-measure/) |
| `GET` | `/{context}/v1/users/{userId}/delegable-workspaces` | [Delegations (v1)](/api/config/delegations/) |
| `GET` | `/{context}/v1/users/{userId}/delegable-workspaces?offset=0&limit=max` | [Delegations (v1)](/api/config/delegations/) |
| `GET` | `/{context}/v1/validators` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/workspace-types` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/workspaces` | [Workspace setup (v1)](/api/config/workspace-setup/) |
| `POST` | `/{context}/v1/workspaces` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/workspaces?offset={n}&limit={n}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/workspaces?offset=0&limit=100` | [Recipe: create a missing field](/recipes/create-a-missing-field/) |
| `GET` | `/{context}/v1/workspaces/{ws}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `PATCH` | `/{context}/v1/workspaces/{ws}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `DELETE` | `/{context}/v1/workspaces/{ws}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `POST` | `/{context}/v1/workspaces/{ws}:clone` | [Workspace setup (v1)](/api/config/workspace-setup/) |
| `GET` | `/{context}/v1/workspaces/{ws}:get-pending-configuration-tasks` | [Configuration API (v1)](/api/config/configuration-api/) |
| `GET` | `/{context}/v1/workspaces/{ws}/delegatees?filter[startDate]={iso}&filter[endDate]={iso}` | [Delegations (v1)](/api/config/delegations/) |
| `GET` | `/{context}/v1/workspaces/{ws}/delegatees?offset=0&limit=max&filter[startDate]=2026-11-13T00:00:00Z&filter[endDate]=2026-11-14T00:00:00Z` | [Delegations (v1)](/api/config/delegations/) |
| `GET` | `/{context}/v1/workspaces/{ws}/descriptor-eligible-fields` | [Workspace setup (v1)](/api/config/workspace-setup/) |
| `GET` | `/{context}/v1/workspaces/{ws}/descriptor-fields` | [Workspace setup (v1)](/api/config/workspace-setup/) |
| `PUT` | `/{context}/v1/workspaces/{ws}/descriptor-fields` | [Workspace setup (v1)](/api/config/workspace-setup/) |
| `GET` | `/{context}/v1/workspaces/{ws}/grid-fields/{fieldId}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `PATCH` | `/{context}/v1/workspaces/{ws}/grid-fields/{fieldId}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `DELETE` | `/{context}/v1/workspaces/{ws}/grid-fields/{fieldId}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `POST` | `/{context}/v1/workspaces/{ws}/grid-fields/{fieldId}:clone` | [Workspace setup (v1)](/api/config/workspace-setup/) |
| `GET` | `/{context}/v1/workspaces/{ws}/item-fields/{fieldId}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `PATCH` | `/{context}/v1/workspaces/{ws}/item-fields/{fieldId}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `DELETE` | `/{context}/v1/workspaces/{ws}/item-fields/{fieldId}` | [Configuration API (v1)](/api/config/configuration-api/) |
| `POST` | `/{context}/v1/workspaces/{ws}/item-fields/{fieldId}:clone` | [Workspace setup (v1)](/api/config/workspace-setup/) |
| `GET` | `/{context}/v1/workspaces/{ws}/relationships` | [Configuration API (v1)](/api/config/configuration-api/) |
| `PUT` | `/{context}/v1/workspaces/{ws}/relationships` | [Workspace setup (v1)](/api/config/workspace-setup/) |
| `GET` | `/{context}/v1/workspaces/{ws}/tabs` | [Configuration API (v1)](/api/config/configuration-api/) |
| `PUT` | `/{context}/v1/workspaces/{ws}/tabs` | [Workspace setup (v1)](/api/config/workspace-setup/) |

_277 endpoints across 4 surfaces._
