# Product Request — High-Level Feature Design

> **Status**: Draft  
> **Related**: [`product_request-1.md`](product_request-1.md) · [`product_request-2.md`](product_request-2.md) · [`product_request-3.md`](product_request-3.md) · [`product_request-4.md`](product_request-4.md) · [`product_request-5.md`](product_request-5.md)

---

## Overview

A **Product Request** is a workflow entity for updating or creating a product. Instead of mutating products directly, users create a *request* that collects and approves data type values before the system imports the changes into the actual product.

Product requests progress through a status lifecycle: `open` → `importing` → `done` (or `cancelled`). Only the `open` → `importing` transition is implemented in this feature; `importing` → `done` is deferred.

---

## Architecture

```
┌─────────────────────────────────────────────┐
│                  UI Layer                    │
│  OpenRequestsPage  ProductRequestDetailPage │
│  ProductPage (buttons) ProductDetailPage    │
└──────────────┬──────────────────────────────┘
               │ HTTP (REST + Request Bundling)
┌──────────────▼──────────────────────────────┐
│              API Layer                       │
│  /api/product-requests  (new route file)    │
│  /api/products/:pn/request-update (revised) │
│  /api/products/:pn/copy           (revised) │
└──────────────┬──────────────────────────────┘
               │
┌──────────────▼──────────────────────────────┐
│             Repo Layer                       │
│  ProductRequestRepo (new)                   │
│  ProductRepo (existing, minor additions)    │
└──────────────┬──────────────────────────────┘
               │ Drizzle ORM
┌──────────────▼──────────────────────────────┐
│           PostgreSQL                         │
│  product_requests, product_requests_values  │
│  product_number_state (locking sentinel)    │
└─────────────────────────────────────────────┘
```

---

## Core Design Decisions

### 1. Permission Precedence

For product-request data types, permissions follow this precedence:

| Aspect | Precedence |
|--------|-----------|
| Role assignments | [`ProductTypesDataTypePermission`](../src/schema/ProductType.ts:67) > [`DataTypePermission`](../src/schema/DataType.ts:138) |
| `showByDefault` | [`ProductTypesDataTypePermission.showByDefault`](../src/schema/ProductType.ts:76) > [`DataTypePermission.showByDefault`](../src/schema/DataType.ts:147) |
| `mandatory` | [`ProductTypesDataTypes.mandatory`](../src/schema/ProductType.ts:43) > [`DataTypeSchema.mandatory`](../src/schema/DataType.ts:121) |
| `requestorCanEdit` | [`ProductTypesDataTypes.requestorCanEdit`](../src/schema/ProductType.ts:44) > [`DataTypeSchema.requestorCanEdit`](../src/schema/DataType.ts:122) |
| `config` | [`ProductTypesDataTypes.config`](../src/schema/ProductType.ts:45) > [`DataTypeSchema.config`](../src/schema/DataType.ts:123) |
| `owner` (BusinessDomain) | [`ProductTypesDataTypes.owner`](../src/schema/ProductType.ts:46) > [`DataTypeSchema.owner`](../src/schema/DataType.ts:124) |
| `isHeader` | [`ProductTypesDataTypes.isHeader`](../src/schema/ProductType.ts:49) > [`DataTypeSchema.isHeader`](../src/schema/DataType.ts:31) > `false` |

Each field individually falls back to the DataTypeSchema-level value when the ProductTypesDataTypes value is `null`/`undefined`.

`isHeader` is resolved by `resolveIsHeader(dataTypeFlag, assignmentOverride)` in [`src/services/ProductRequestActions.ts`](../src/services/ProductRequestActions.ts): the assignment override (`true` = force on, `false` = force off, `null` = inherit) wins over the data type master flag, which defaults to `false`. It is display-only metadata: it does not affect creation, mandatory evaluation, approval, or value persistence. When set on a data type (or its assignment), the resolved value is surfaced as summary context in the Open Requests overview table, the Products overview table, the product-request detail header block, and the notification digest's awaiting table. Visibility is gated on the data type being enabled and the viewer holding at least one role on it; `showByDefault` is intentionally ignored for header attributes.

### 2. Data Type Visibility on Product Request Detail

A data type is **visible** to a user on a product request detail page when ALL of:
1. The data type is **enabled** (not disabled)
2. The user has at least one role (`viewer`, `writer`, `approver`) assigned — checked via `ProductTypesDataTypePermission` first, falling back to `DataTypePermission`
3. AND either:
   - `showByDefault` is `true` on the user's permission entry, OR
   - The "Show hidden" toggle is enabled on the UI

### 3. Edit Permissions on Product Request Detail

A data type value is **editable** by a user when:
- The data type is **enabled** (not disabled), AND
- `editableOnUpdate` is `true` on the `ProductTypesDataTypes` assignment (or if the request is NOT an update request, this field is not checked), AND
- Either:
  - The user has `DataTypeGroupRoles.Writer` assigned, OR
  - `requestorCanEdit` is `true` AND the user is the `createdBy` of the product request AND the user holds **at least one role** (`viewer`, `writer`, or `approver`) on the data type

For "Request update" product requests: if `editableOnUpdate` is `false`, the data type is read-only (not editable) and automatically approved. It is visible only if the user has view permission.

"Provide value" additionally requires no **effective value** — the stored value is empty **and** no usable default exists (`defaultValue` is not null/`"null"`) — and that the value is not yet approved (`approvedBy` IS NULL). These decisions are computed server-side by `canEditProductRequestValue` / `canProvideProductRequestValue` in [`src/services/ProductRequestActions.ts`](../src/services/ProductRequestActions.ts); the UI only renders the returned flags.

### 4. Approval Permissions

A data type value can be **approved** by a user when:
- The data type is **enabled** (not disabled)
- The user has `DataTypeGroupRoles.Approver` assigned
- AND `ProductRequestsValues.approvedBy` IS NULL (not yet approved)
- "Calculated" data types are always considered approved (no approval action needed)
- AND every configured previous-approval prerequisite is already approved on the request; a calculated prerequisite counts as approved
- AND (when the data type is mandatory for the user) a value or default value is present — `ProductRequestsValues.value` is not empty, or `ProductRequestsValues.defaultValue` is not null/`"null"`
- AND the data type's `validate` script accepts its current effective value (when a runnable script and value exist). This gate is enforced server-side at approval time, not encoded in `canApproveProductRequestValue`: a failing value can still render an enabled Approve button and is rejected on click.

This is computed server-side by `canApproveProductRequestValue` in [`src/services/ProductRequestActions.ts`](../src/services/ProductRequestActions.ts).

### 5. Tri-State Boolean

Boolean data types with `permitEmpty: true` support three states:
- `true` → checked
- `false` → unchecked
- `null` → indeterminate

Stored as JSON `true`, `false`, or `null` in the `value` column.

### 6. Product Number Generation

When no `productNumber` is provided, generate one using pattern `5xxxxxx-01`:
- `xxxxxx` = six-digit zero-padded incrementing counter
- Counter stored/maintained via [`ProductNumberState`](../src/schema/ProductRequest.ts:9) sentinel table
- Lock via `SELECT ... FOR UPDATE` on the single row to prevent race conditions
- The lock is held within a database transaction

### 7. Status Auto-Progression

After any approval action (single approve or approve-all), the backend checks: are ALL non-calculated data types approved? If yes, transition status from `open` → `importing`. Calculated data types are always considered approved.

### 8. Cancellation

User with `role=cancel` in [`ProductTypesPermission`](../src/schema/ProductType.ts:26) can cancel. On cancel:
- Set status to `cancelled`
- Clean up consumable values (free any consumable value reservations)
- No further cleanup

### 9. "Enabled", "Self" and "Used" Filtering in Dropdowns

- **Product dropdowns**: Hide the product being updated (`productToUpdate`) to prevent self-referencing. For new requests, no filtering needed.
- **Consumable dropdowns**: Hide consumable values where `is_used` is `true` (and the value is not already assigned to this request).
- Hide all products / consumable values / lookup values that are disabled.

### 10. Default Value Calculation

- **On creation** (all request types): Calculate defaults using `defaultProvider` for data types with mode `OnCreate`, `OnChangeNoValue`, or `OnChange`
- **On value change** (via API): Recalculate for data types with mode `OnChangeNoValue` (only if value is null and not approved) or `OnChange` (unless approved)
- **"Copy from" requests**: Initialize values from the source product; only calculate defaults where no value was copied
- **Calculated data types**: Use `script` function (not `defaultProvider`). For update requests with `editableOnUpdate: false`, use the existing value from the product being updated.
- Calculated data type scripts execute on creation and on every value change (mode `OnChange`)

### 11. Cross-Field Validation

`validate` scripts are executed server-side at four points (see [`scripting_engine.md`](scripting_engine.md) §5.6):

- **Edited value**: before persisting; a failure rejects the save and nothing changes.
- **Full-request pass**: after recalculating defaults and on-change calculated values, every other eligible data type's script runs against the request's current values. A failure clears that data type's approval (when set) and cascades to its dependants; the save still succeeds, and the failures are returned in the update response (`validationFailures`).
- **Creation/copy**: after the value rows are inserted. Creation still succeeds; an auto-approved failing value has its approval cleared.
- **Approval**: the approved data type's own script is re-run. Single approval is rejected with the script message; approve-all silently skips failing data types (they are not reported as concurrent modifications).

A cleared approval is **not** restored automatically when the failing condition later passes; the value must be approved explicitly again.

---

## Sub-Design Documents

| Document | Scope |
|----------|-------|
| [`product_request-1.md`](product_request-1.md) | Schema migrations, `ProductRequestRepo` |
| [`product_request-2.md`](product_request-2.md) | API routes (CRUD, approve, cancel) |
| [`product_request-3.md`](product_request-3.md) | Open Requests page UI |
| [`product_request-4.md`](product_request-4.md) | Product Request Detail page UI |
| [`product_request-5.md`](product_request-5.md) | Integration points & status auto-progression |

---

## Files to Create / Modify

### New Files
| File | Purpose |
|------|---------|
| `src/repo/ProductRequestRepo.ts` | Repository for product request CRUD + value management |
| `src/api/ProductRequestAPI.ts` | API routes for product requests |
| `src/ui/api/ProductRequests.ts` | Client-side API functions |
| `../src/ui/pages/pmdm/OpenProductRequestsPage.tsx` | Open requests list page |
| `../src/ui/pages/pmdm/ProductRequestDetailPage.tsx` | Product request detail page |

### Modified Files
| File | Change |
|------|--------|
| `src/schema/ProductRequestSchema.ts` | Add PubSub message constants, types |
| `src/types/ProductRequestSchema.ts` | Add enriched types for API responses |
| `src/api/ProductAPI.ts` | Implement `request-update` and `copy` endpoints |
| `src/ui/api/Products.ts` | Update `requestProductUpdate` / `copyProduct` to call new endpoints |
| `../src/ui/pages/pmdm/ProductPage.tsx` | Wire up "Request Update" and "Create Copy" buttons |
| `../src/ui/pages/pmdm/ProductDetailPage.tsx` | Wire up "Request update" and "Create copy" buttons |
| `src/ui/PageRegistry.ts` | Register new pages |
| `src/ui/auth/app_functional_permissions.ts` | Add new FP entries if needed |

### Migration Files
| File | Purpose |
|------|---------|
| `src/migrations/[timestamp]_product_request_tweaks.sql` | Any schema fixes needed (e.g., column renames) |
