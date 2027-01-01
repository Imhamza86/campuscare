# CampusCare — API Contract

- **Status:** Proposed contract, not an implemented API.
- **Transport:** HTTPS JSON API is the baseline assumption.
- **Versioning:** Use an explicit version prefix (for example `/api/v1`) once the framework is selected.

## 1. Contract principles

- The server is authoritative for identity, permissions, validation, and report state.
- Use consistent resource names and predictable response envelopes.
- Return only fields the caller is allowed to see.
- Never expose internal notes in reporter-facing responses.
- Use pagination for collections and stable sorting.
- Use idempotency for retryable creation operations.
- Use optimistic concurrency for conflicting updates.

## 2. Proposed resources

| Resource | Purpose |
| --- | --- |
| `/auth/*` | Authentication/session operations (provider-dependent) |
| `/me` | Current user and active campus memberships |
| `/campuses` | Campuses visible to the caller |
| `/locations` | Allowed report locations |
| `/categories` | Active report categories |
| `/reports` | Create and list reports |
| `/reports/{reportId}` | Read a permitted report |
| `/reports/{reportId}/updates` | Reporter-visible updates |
| `/reports/{reportId}/attachments` | Secure evidence upload metadata |
| `/reports/{reportId}/triage` | Triage/classification action |
| `/reports/{reportId}/assignments` | Assign or reassign work |
| `/reports/{reportId}/status` | Validated state transition |
| `/reports/{reportId}/history` | Visible status and activity history |
| `/staff/queue` | Staff queue with authorised filters |
| `/admin/*` | Campus-scoped configuration and administration |

Exact HTTP methods and payloads should be finalised alongside implementation and generated API types.

## 3. Example: create a report

Request:

```http
POST /api/v1/reports
Idempotency-Key: <client-generated-unique-key>
Content-Type: application/json
```

```json
{
  "campusId": "campus-id",
  "locationId": "location-id",
  "categoryId": "category-id",
  "title": "Water leak near laboratory",
  "description": "Water is collecting near the entrance. The floor is slippery."
}
```

Response (illustrative):

```json
{
  "data": {
    "id": "report-id",
    "reference": "CC-2027-000123",
    "status": "SUBMITTED",
    "createdAt": "2027-01-01T10:00:00Z"
  }
}
```

The server derives reporter identity from the authenticated session. It must not trust a client-supplied `reporterId`.

## 4. Example: change status

```http
POST /api/v1/reports/{reportId}/status
```

```json
{
  "toStatus": "RESOLVED",
  "reason": "Leak repaired and area dried.",
  "expectedVersion": 7
}
```

The server checks role, campus scope, current state, required fields, and expected version. A stale version returns a conflict rather than silently overwriting another operator's work.

## 5. Pagination and filtering

Collections should support bounded pagination, stable ordering, and documented filters. Example query:

```http
GET /api/v1/reports?status=IN_PROGRESS&priority=HIGH&limit=25&cursor=<opaque>
```

Do not accept arbitrary SQL fragments, unbounded page sizes, or unvalidated sort fields.

## 6. Error model

Use a stable error shape:

```json
{
  "error": {
    "code": "REPORT_TRANSITION_NOT_ALLOWED",
    "message": "This report cannot move to the requested status.",
    "requestId": "request-id",
    "details": []
  }
}
```

Recommended semantics:
- `400` malformed request
- `401` missing or invalid authentication
- `403` authenticated but not authorised
- `404` resource absent or intentionally concealed by policy
- `409` state conflict, duplicate idempotency mismatch, or stale version
- `413` upload too large
- `415` unsupported media type
- `422` valid syntax but failed business validation
- `429` rate limit exceeded
- `500` unexpected server failure (generic client message; detailed internal logs only)

## 7. Security requirements

- Validate every request on the server.
- Authorise every resource by campus and role, not only by route visibility.
- Use secure, same-site session cookies or a reviewed token strategy.
- Apply CSRF protection where cookie-based authentication requires it.
- Rate-limit authentication, report submission, and upload endpoints.
- Validate file content and size; store evidence privately.
- Avoid returning stack traces, secrets, internal notes, or unnecessary personal fields.
- Log a request ID for correlation without logging credentials or sensitive payloads.

## 8. Contract lifecycle

The implemented API should be described by an OpenAPI document, validated in CI, and used to generate or verify client types where practical. Breaking changes require an explicit versioning/migration plan. This document remains proposed until the actual endpoints and schemas are implemented and tested.
