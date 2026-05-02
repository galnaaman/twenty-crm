# Twenty CRM ↔ OpenClaw Integration Reference

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Authentication](#authentication)
3. [Receiving Twenty Events in OpenClaw (Webhooks)](#receiving-twenty-events-in-openclaw)
4. [OpenClaw Calling Twenty API](#openclaw-calling-twenty-api)
5. [Example: Sync New Contact to OpenClaw Agent](#example-sync-new-contact)
6. [Example: Write Opportunity from OpenClaw to Twenty](#example-write-opportunity)
7. [Webhook Payload Schema](#webhook-payload-schema)
8. [API Quick Reference](#api-quick-reference)

---

## Architecture Overview

```
Twenty CRM  ──webhook──►  OpenClaw Gateway  ──►  Agent / Tool
OpenClaw Agent  ──API call──►  Twenty REST/GraphQL
```

The two primary integration directions are:
- **Twenty → OpenClaw**: Record changes in Twenty trigger OpenClaw agents via webhooks.
- **OpenClaw → Twenty**: OpenClaw agents read/write CRM data using the Twenty API.

---

## Authentication

Twenty uses Bearer token authentication for all API calls.

```
Authorization: Bearer <API_KEY>
```

**Create an API key in Twenty:**
1. Go to **Settings → API & Webhooks → + Create key**
2. Assign a role (Admin, Member, or custom) to scope permissions
3. Copy the key immediately — it is shown only once

**In OpenClaw**, store the key as a secret:
```yaml
# In OpenClaw config or agent tool definition
secrets:
  TWENTY_API_KEY: "your-key-here"
```

---

## Receiving Twenty Events in OpenClaw

### Configure a Webhook in Twenty

1. Navigate to **Settings → API & Webhooks → Webhooks tab**
2. Click **+ Add webhook**
3. Set **Endpoint URL** to your OpenClaw inbound URL, e.g.:
   `https://your-openclaw-gateway.com/webhook/twenty`
4. Select **Object** (e.g., Person, Company, Opportunity, or a custom object)
5. Select **Events**: `create`, `update`, `delete`
6. Click **Save**

Twenty will immediately start sending POST requests to that URL on matching events.

### OpenClaw Side

Configure an OpenClaw webhook channel or tool to receive the POST. The payload will be JSON with the structure described in [Webhook Payload Schema](#webhook-payload-schema).

Example OpenClaw tool snippet (pseudo-config):
```yaml
tools:
  - name: twenty_webhook_receiver
    type: webhook
    path: /webhook/twenty
    handler: handle_twenty_event
```

---

## OpenClaw Calling Twenty API

### Base URLs

| Environment | Base URL |
|---|---|
| Twenty Cloud | `https://api.twenty.com/` |
| Self-Hosted | `https://{your-domain}/` |

### Core API Endpoints

```
REST:     {BASE_URL}/rest/{objectNamePlural}
GraphQL:  {BASE_URL}/graphql
```

### Metadata API Endpoints (schema management)

```
REST:     {BASE_URL}/rest/metadata/objects
          {BASE_URL}/rest/metadata/fields
GraphQL:  {BASE_URL}/metadata
```

### Example: List all People (REST)

```bash
curl -X GET "https://api.twenty.com/rest/people" \
  -H "Authorization: Bearer $TWENTY_API_KEY" \
  -H "Content-Type: application/json"
```

### Example: Create a Person (REST)

```bash
curl -X POST "https://api.twenty.com/rest/people" \
  -H "Authorization: Bearer $TWENTY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": { "firstName": "Jane", "lastName": "Doe" },
    "emails": { "primaryEmail": "jane@example.com" }
  }'
```

### Example: Query with GraphQL

```graphql
query {
  people(filter: { emails: { primaryEmail: { like: "%@example.com" } } }) {
    edges {
      node {
        id
        name { firstName lastName }
        emails { primaryEmail }
        company { name }
      }
    }
  }
}
```

### Example: Upsert via GraphQL (batch)

```graphql
mutation {
  upsertPeople(
    data: [
      { name: { firstName: "Alice", lastName: "Smith" }, emails: { primaryEmail: "alice@example.com" } }
    ]
    uniqueOn: ["emails.primaryEmail"]
  ) {
    id
    name { firstName lastName }
  }
}
```

---

## Example: Sync New Contact to OpenClaw Agent

**Scenario**: When a new Person is created in Twenty, an OpenClaw agent enriches the contact and updates the record.

1. **Twenty webhook** fires on `Person.create` → POST to OpenClaw
2. **OpenClaw agent** receives the payload, extracts `person.id` and `person.emails.primaryEmail`
3. Agent calls an enrichment tool (e.g., Clearbit, Hunter.io)
4. Agent calls Twenty REST API to update the Person with enriched data:

```bash
curl -X PATCH "https://api.twenty.com/rest/people/{person_id}" \
  -H "Authorization: Bearer $TWENTY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "jobTitle": "VP Engineering", "linkedinLink": { "primaryLinkUrl": "https://linkedin.com/in/..." } }'
```

---

## Example: Write Opportunity from OpenClaw to Twenty

**Scenario**: OpenClaw agent qualifies a lead and creates an Opportunity in Twenty.

```bash
curl -X POST "https://api.twenty.com/rest/opportunities" \
  -H "Authorization: Bearer $TWENTY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Acme Corp Deal",
    "amount": { "amountMicros": 5000000000, "currencyCode": "USD" },
    "stage": "MEETING",
    "closeDate": "2026-06-30",
    "pointOfContactId": "<person_id>",
    "companyId": "<company_id>"
  }'
```

---

## Webhook Payload Schema

Twenty sends a POST request with the following JSON structure:

```json
{
  "targetObjectNameSingular": "person",
  "action": "created",
  "record": {
    "id": "uuid",
    "name": { "firstName": "Jane", "lastName": "Doe" },
    "emails": { "primaryEmail": "jane@example.com" },
    "createdAt": "2026-05-01T12:00:00.000Z",
    "updatedAt": "2026-05-01T12:00:00.000Z"
  },
  "updatedFields": ["name", "emails"]
}
```

Key fields:
- `targetObjectNameSingular` — the object type (person, company, opportunity, or custom object name)
- `action` — `created`, `updated`, or `deleted`
- `record` — the full record object at the time of the event
- `updatedFields` — array of field names that changed (for `updated` events)

---

## API Quick Reference

| Operation | Method | Endpoint |
|---|---|---|
| List records | GET | `/rest/{objectNamePlural}` |
| Get record | GET | `/rest/{objectNamePlural}/{id}` |
| Create record | POST | `/rest/{objectNamePlural}` |
| Update record | PATCH | `/rest/{objectNamePlural}/{id}` |
| Delete record | DELETE | `/rest/{objectNamePlural}/{id}` |
| List objects (schema) | GET | `/rest/metadata/objects` |
| Create object (schema) | POST | `/rest/metadata/objects` |
| List fields (schema) | GET | `/rest/metadata/fields` |
| GraphQL (all operations) | POST | `/graphql` |
| GraphQL Metadata | POST | `/metadata` |

**Filtering (REST)**: Use query params: `?filter=name.firstName[like]:Jane`
**Pagination**: `?first=20&after=<cursor>`
**Sorting**: `?orderBy=createdAt[DescNullsLast]`
