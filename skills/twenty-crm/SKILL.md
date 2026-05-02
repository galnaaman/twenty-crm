---
name: twenty-crm
description: "Complete guide for deploying, configuring, and extending Twenty CRM. Use when: setting up a Twenty CRM instance for a client, self-hosting Twenty via Docker Compose or cloud providers, connecting a Twenty instance to OpenClaw via webhooks or API, building custom apps/integrations on top of Twenty, customizing the data model (custom objects/fields), migrating data from another CRM, or configuring workflows and automations in Twenty."
---

# Twenty CRM Skill

Twenty is an open-source CRM built around a flexible, schema-per-tenant data model. Every workspace gets its own REST and GraphQL API generated from its schema, making it highly extensible.

## Workflow Decision Tree

**Deploying for a client?** → Follow [Self-Host Workflow](#self-host-workflow) and read `references/self-host.md`

**Connecting to OpenClaw?** → Follow [OpenClaw Integration Workflow](#openclaw-integration-workflow) and read `references/extend.md`

**Customising data model?** → Read `references/data-model.md`

**Migrating data from another CRM?** → Read `references/data-migration.md`

**Setting up automations?** → Read `references/workflows.md`

**Building a custom app on Twenty?** → Read `references/extend.md` (Apps section)

---

## Self-Host Workflow

Deploy Twenty CRM for a client in this order:

1. **Provision infrastructure** — A server with Docker and Docker Compose installed. Minimum: 2 vCPU, 4 GB RAM.
2. **Get the compose file** — `curl -o docker-compose.yml https://raw.githubusercontent.com/twentyhq/twenty/main/packages/twenty-docker/docker-compose.yml`
3. **Configure environment** — Copy `.env.example` to `.env` and set required variables (see `references/self-host.md` for full variable list):
   - `APP_SECRET` — random 32-char string
   - `SERVER_URL` — public URL of the instance
   - `STORAGE_TYPE` — `local` or `s3`
   - SMTP variables for email
4. **Start the stack** — `docker compose up -d`
5. **Run migrations** — `docker compose exec server yarn database:migrate:prod`
6. **Create workspace** — Navigate to `SERVER_URL`, register the first admin account.
7. **Configure workspace** — Set workspace name, branding, invite members (see `references/settings.md`).

For cloud provider deployments (Railway, Coolify, EasyPanel, Kubernetes), read `references/self-host.md`.

For upgrade procedures, read the Upgrade Guide section in `references/self-host.md`.

---

## OpenClaw Integration Workflow

Connect a Twenty instance to OpenClaw so that CRM events trigger OpenClaw agents or workflows.

### Step 1 — Generate a Twenty API Key
In Twenty: **Settings → API & Webhooks → + Create key**. Copy immediately (shown once). This key goes into OpenClaw's tool configuration.

### Step 2 — Determine Integration Pattern

| Pattern | When to Use | Reference |
|---|---|---|
| **Webhooks → OpenClaw** | Twenty events (record created/updated/deleted) trigger OpenClaw | `references/extend.md` → Webhooks section |
| **OpenClaw → Twenty REST/GraphQL** | OpenClaw agent reads/writes CRM data | `references/extend.md` → APIs section |
| **Twenty Workflows → HTTP action** | Twenty automation calls OpenClaw endpoint | `references/workflows.md` → Workflow Actions |

### Step 3 — Configure Webhooks (Twenty → OpenClaw)
1. In Twenty: **Settings → API & Webhooks → + Add webhook**
2. Set the endpoint URL to your OpenClaw gateway's inbound webhook URL.
3. Select the object types and event types (create, update, delete) to subscribe to.
4. Twenty will POST a JSON payload to OpenClaw on each event.
5. In OpenClaw, configure a webhook trigger tool or channel plugin to receive and route the payload.

Read `references/extend.md` for the exact webhook payload schema.

### Step 4 — Configure OpenClaw to Call Twenty API
Use the Twenty REST or GraphQL API from OpenClaw tools/agents:

```
Base URL (Cloud):      https://api.twenty.com/
Base URL (Self-Hosted): https://{your-domain}/
Auth header:           Authorization: Bearer YOUR_API_KEY
Core API:              /rest/ or /graphql/
Metadata API:          /rest/metadata/ or /metadata/
```

For OpenClaw tool configuration, store the API key as a secret (never hardcode). Read `references/openclaw-integration.md` for a complete example tool configuration.

---

## Key Concepts

| Concept | Description |
|---|---|
| **Objects** | Standard (People, Companies, Opportunities) or custom. Each gets auto-generated API endpoints. |
| **Fields** | Typed properties on objects. Supports text, number, date, relation, select, etc. |
| **Relations** | One-to-many or many-to-many links between objects. |
| **Views** | Table, Kanban, or Calendar display of records with filters and sorting. |
| **Workflows** | Event-driven automations with triggers, conditions, and actions. |
| **Metadata API** | Programmatically create/modify objects and fields. |
| **Apps** | Packaged extensions that add logic functions, front components, and AI agents. |

---

## Reference Files

Read these files as needed — do not load all at once:

| File | When to Read |
|---|---|
| `references/getting-started.md` | Core concepts, quickstart, key features, glossary |
| `references/self-host.md` | Docker Compose, setup variables, cloud providers, upgrades, troubleshooting |
| `references/extend.md` | REST/GraphQL APIs, Webhooks, OAuth, building apps (logic, front components, agents) |
| `references/workflows.md` | Triggers, actions, branches, iterators, CRM automation recipes |
| `references/data-model.md` | Custom objects, fields, relation fields, many-to-many |
| `references/data-migration.md` | CSV import/export, API import, migrating from other CRMs |
| `references/settings.md` | Workspace, profile, domains, members, SSO |
| `references/views-pipelines.md` | Table/Kanban/Calendar views, filters, sorting, pipelines |
| `references/calendar-emails.md` | Mailbox connection, calendar sync, email tracking |
| `references/dashboards.md` | Dashboard creation, widgets, chart settings |
| `references/ai.md` | AI chatbot, AI agents, permissions |
| `references/permissions.md` | Roles, access control, SSO configuration |
| `references/billing.md` | Pricing plans, credits |
| `references/contribute.md` | Local dev setup, backend/frontend development, commands |
| `references/user-getting-started.md` | What is Twenty, create/configure workspace (user perspective) |
| `references/layout.md` | Navigation and record pages |
| `references/developers-intro.md` | Developer introduction and overview |
| `references/openclaw-integration.md` | Detailed OpenClaw ↔ Twenty integration patterns and examples |

---

## Best Practices

- **API keys**: Always scope API keys to the minimum required role. Store in OpenClaw secrets, never in code.
- **Webhooks**: Prefer webhooks over polling for real-time CRM event handling in OpenClaw.
- **Custom objects**: Create custom objects via the UI first, then use the Metadata API for programmatic management.
- **Self-hosting upgrades**: Always back up the database before running `docker compose pull && docker compose up -d`.
- **GraphQL vs REST**: Use GraphQL for traversing relations in a single query; use REST for simple CRUD.
