# Twenty CRM - Extending & APIs

## Table of Contents
- REST and GraphQL APIs (schema-per-tenant, base URLs, auth, batch ops, rate limits)
- Webhooks (setup, payload, filtering)
- OAuth configuration
- Building Apps (getting started, architecture, data model, logic functions, front components, layout, skills/agents, CLI, publishing)

## Source: https://docs.twenty.com/developers/extend/api

[Skip to main content](https://docs.twenty.com/developers/extend/api#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

API

APIs

Search...

Ctrl K

##### Overview

- [Developers](https://docs.twenty.com/developers/introduction)

##### Apps

- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)
- [Architecture](https://docs.twenty.com/developers/extend/apps/building)
- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)
- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)
- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)
- [Layout](https://docs.twenty.com/developers/extend/apps/layout)
- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)
- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)
- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)

##### API

- [APIs](https://docs.twenty.com/developers/extend/api)
- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)
- [OAuth](https://docs.twenty.com/developers/extend/oauth)

##### Self-Host

- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)
- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)
- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)
- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)
- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)

##### Contribute

- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)
- [Commands](https://docs.twenty.com/developers/contribute/commands)
- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

On this page

- [Schema-per-tenant APIs](https://docs.twenty.com/developers/extend/api#schema-per-tenant-apis)
- [Two APIs](https://docs.twenty.com/developers/extend/api#two-apis)
- [Base URLs](https://docs.twenty.com/developers/extend/api#base-urls)
- [Authentication](https://docs.twenty.com/developers/extend/api#authentication)
- [Batch operations](https://docs.twenty.com/developers/extend/api#batch-operations)
- [Rate limits](https://docs.twenty.com/developers/extend/api#rate-limits)

> ## Documentation Index
>
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/developers/extend/api\\#schema-per-tenant-apis)  Schema-per-tenant APIs

There is no static API reference for Twenty. Each workspace has its own schema — when you add a custom object (say `Invoice`), it immediately gets REST and GraphQL endpoints identical to built-in objects like `Company` or `Person`. The API is generated from the schema, so endpoints use your object and field names directly — no opaque IDs.Your workspace-specific API documentation is available under **Settings → API & Webhooks** after creating an API key. It includes an interactive playground where you can execute real calls against your data.

## [​](https://docs.twenty.com/developers/extend/api\\#two-apis)  Two APIs

**Core API** — `/rest/` and `/graphql/`CRUD on records: People, Companies, Opportunities, your custom objects. Query, filter, traverse relations.**Metadata API** — `/rest/metadata/` and `/metadata/`Schema management: create/modify/delete objects, fields, and relations. This is how you programmatically change your data model.Both are available as REST and GraphQL. GraphQL adds batch upserts and the ability to traverse relations in a single query. Same underlying data either way.

## [​](https://docs.twenty.com/developers/extend/api\\#base-urls)  Base URLs

| Environment | Base URL |
| --- | --- |
| Cloud | `https://api.twenty.com/` |
| Self-Hosted | `https://{your-domain}/` |

## [​](https://docs.twenty.com/developers/extend/api\\#authentication)  Authentication

```
Authorization: Bearer YOUR_API_KEY
```

Create an API key in **Settings → API & Webhooks → + Create key**. Copy it immediately — it’s shown once. Keys can be scoped to a specific role under **Settings → Roles → Assignment tab** to limit what they can access.

generate-api-key from Thomas Colas des Francs on Vimeo

For OAuth-based access (external apps acting on behalf of users), see [OAuth](https://docs.twenty.com/developers/extend/oauth).

## [​](https://docs.twenty.com/developers/extend/api\\#batch-operations)  Batch operations

Both REST and GraphQL support batching up to 60 records per request — create, update, or delete. GraphQL also supports batch upsert (create-or-update in one call) using plural names like `CreateCompanies`.

## [​](https://docs.twenty.com/developers/extend/api\\#rate-limits)  Rate limits

| Limit | Value |
| --- | --- |
| Requests | 100 per minute |
| Batch size | 60 records per call |

Was this page helpful?

YesNo

[Publishing\\\\\n\\\\\nPrevious](https://docs.twenty.com/developers/extend/apps/publishing) [Webhooks\\\\\n\\\\\nNext](https://docs.twenty.com/developers/extend/webhooks)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/developers/extend/apps/building

[Skip to main content](https://docs.twenty.com/developers/extend/apps/building#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Apps

Architecture

Search...

Ctrl K

##### Overview

- [Developers](https://docs.twenty.com/developers/introduction)

##### Apps

- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)
- [Architecture](https://docs.twenty.com/developers/extend/apps/building)
- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)
- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)
- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)
- [Layout](https://docs.twenty.com/developers/extend/apps/layout)
- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)
- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)
- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)

##### API

- [APIs](https://docs.twenty.com/developers/extend/api)
- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)
- [OAuth](https://docs.twenty.com/developers/extend/oauth)

##### Self-Host

- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)
- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)
- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)
- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)
- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)

##### Contribute

- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)
- [Commands](https://docs.twenty.com/developers/contribute/commands)
- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

On this page

- [How apps work](https://docs.twenty.com/developers/extend/apps/building#how-apps-work)
- [Entity types](https://docs.twenty.com/developers/extend/apps/building#entity-types)
- [Sandboxing](https://docs.twenty.com/developers/extend/apps/building#sandboxing)
- [App lifecycle](https://docs.twenty.com/developers/extend/apps/building#app-lifecycle)
- [Next steps](https://docs.twenty.com/developers/extend/apps/building#next-steps)

> ## Documentation Index
>
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>
> Use this file to discover all available pages before exploring further.

Twenty apps are TypeScript packages that extend your workspace with custom objects, logic, UI components, and AI capabilities. They run on the Twenty platform with full sandboxing and permission controls.

## [​](https://docs.twenty.com/developers/extend/apps/building\\#how-apps-work)  How apps work

An app is a collection of **entities** declared using `defineEntity()` functions from the `twenty-sdk` package. The SDK detects these declarations via AST analysis at build time and produces a **manifest** — a complete description of what your app adds to a workspace.

```
your-app/
├── src/
│   ├── application-config.ts    ← defineApplication (required, one per app)
│   ├── roles/                   ← defineRole
│   ├── objects/                 ← defineObject
│   ├── fields/                  ← defineField
│   ├── logic-functions/         ← defineLogicFunction
│   ├── front-components/        ← defineFrontComponent
│   ├── skills/                  ← defineSkill
│   ├── agents/                  ← defineAgent
│   ├── views/                   ← defineView
│   ├── navigation-menu-items/   ← defineNavigationMenuItem
│   └── page-layouts/            ← definePageLayout
├── public/                      ← Static assets (images, icons)
└── package.json
```

**File organization is up to you.** Entity detection is AST-based — the SDK finds `export default defineEntity(...)` calls regardless of where the file lives. The folder structure above is a convention, not a requirement.

## [​](https://docs.twenty.com/developers/extend/apps/building\\#entity-types)  Entity types

| Entity | Purpose | Docs |
| --- | --- | --- |
| **Application** | App identity, permissions, variables | [Data Model](https://docs.twenty.com/developers/extend/apps/data-model) |
| **Role** | Permission sets for objects and fields | [Data Model](https://docs.twenty.com/developers/extend/apps/data-model) |
| **Object** | Custom data tables with fields | [Data Model](https://docs.twenty.com/developers/extend/apps/data-model) |
| **Field** | Extend existing objects, define relations | [Data Model](https://docs.twenty.com/developers/extend/apps/data-model) |
| **Logic Function** | Server-side TypeScript with triggers | [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions) |
| **Front Component** | Sandboxed React UI in Twenty’s page | [Front Components](https://docs.twenty.com/developers/extend/apps/front-components) |
| **Skill** | Reusable AI agent instructions | [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents) |
| **Agent** | AI assistants with custom prompts | [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents) |
| **View** | Pre-configured record list views | [Layout](https://docs.twenty.com/developers/extend/apps/layout) |
| **Navigation Menu Item** | Custom sidebar entries | [Layout](https://docs.twenty.com/developers/extend/apps/layout) |
| **Page Layout** | Custom record page tabs and widgets | [Layout](https://docs.twenty.com/developers/extend/apps/layout) |

## [​](https://docs.twenty.com/developers/extend/apps/building\\#sandboxing)  Sandboxing

- **Logic functions** run in isolated Node.js processes on the server. They only access data through the typed API client, scoped to the app’s role permissions.
- **Front components** run in Web Workers using Remote DOM — sandboxed from the main page but rendering native DOM elements (not iframes). They communicate with Twenty via a message-passing host API.
- **Permissions** are enforced at the API level. The runtime token (`TWENTY_APP_ACCESS_TOKEN`) is derived from the role defined in `defineApplication()`).

## [​](https://docs.twenty.com/developers/extend/apps/building\\#app-lifecycle)  App lifecycle

```
┌─────────────────────────────────────────────────────────┐
│ Development                                             │
│   npx create-twenty-app → yarn twenty dev (live sync)   │
├─────────────────────────────────────────────────────────┤
│ Build & Deploy                                          │
│   yarn twenty build → yarn twenty deploy                │
├─────────────────────────────────────────────────────────┤
│ Install flow                                            │
│   upload → [pre-install] → metadata migration →         │
│   generate SDK → [post-install]                         │
├─────────────────────────────────────────────────────────┤
│ Publish                                                 │
│   npm publish → appears in Twenty marketplace           │
└─────────────────────────────────────────────────────────┘
```

- **`yarn twenty dev`** — watches your source files and live-syncs changes to a connected Twenty server. The typed API client is regenerated automatically when the schema changes.
- **`yarn twenty build`** — compiles TypeScript, bundles logic functions and front components with esbuild, and produces a manifest.
- **Pre/post-install hooks** — optional logic functions that run during installation. See [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions) for details.

## [​](https://docs.twenty.com/developers/extend/apps/building\\#next-steps)  Next steps

[**Data Model** \\\\\n\\\\\nDefine objects, fields, roles, and relations.](https://docs.twenty.com/developers/extend/apps/data-model)

[**Logic Functions** \\\\\n\\\\\nServer-side functions with HTTP, cron, and event triggers.](https://docs.twenty.com/developers/extend/apps/logic-functions)

[**Front Components** \\\\\n\\\\\nSandboxed React components inside Twenty’s UI.](https://docs.twenty.com/developers/extend/apps/front-components)

[**Layout** \\\\\n\\\\\nViews, navigation items, and record page layouts.](https://docs.twenty.com/developers/extend/apps/layout)

[**Skills & Agents** \\\\\n\\\\\nAI skills and agents with custom prompts.](https://docs.twenty.com/developers/extend/apps/skills-and-agents)

[**CLI & Testing** \\\\\n\\\\\nCLI commands, testing, assets, remotes, and CI.](https://docs.twenty.com/developers/extend/apps/cli-and-testing)

[**Publishing** \\\\\n\\\\\nDeploy to a server or publish to the marketplace.](https://docs.twenty.com/developers/extend/apps/publishing)

Was this page helpful?

YesNo

[Getting Started\\\\\n\\\\\nPrevious](https://docs.twenty.com/developers/extend/apps/getting-started) [Data Model\\\\\n\\\\\nNext](https://docs.twenty.com/developers/extend/apps/data-model)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/developers/extend/apps/cli-and-testing

[Skip to main content](https://docs.twenty.com/developers/extend/apps/cli-and-testing#content-area)\n\n[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)\n\n[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)\n\nSearch...\n\nNavigation\n\nApps\n\nCLI & Testing\n\nSearch...\n\nCtrl K\n\n##### Overview\n\n- [Developers](https://docs.twenty.com/developers/introduction)\n\n##### Apps\n\n- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)\n- [Architecture](https://docs.twenty.com/developers/extend/apps/building)\n- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)\n- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)\n- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)\n- [Layout](https://docs.twenty.com/developers/extend/apps/layout)\n- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)\n- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)\n- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)\n\n##### API\n\n- [APIs](https://docs.twenty.com/developers/extend/api)\n- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)\n- [OAuth](https://docs.twenty.com/developers/extend/oauth)\n\n##### Self-Host\n\n- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)\n- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)\n- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)\n- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)\n- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)\n\n##### Contribute\n\n- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)\n- [Commands](https://docs.twenty.com/developers/contribute/commands)\n- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)\n\n![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)\n\nEnglish\n\nOn this page\n\n- [Public assets (public/ folder)](https://docs.twenty.com/developers/extend/apps/cli-and-testing#public-assets-public%2F-folder)\n- [Accessing public assets with getPublicAssetUrl](https://docs.twenty.com/developers/extend/apps/cli-and-testing#accessing-public-assets-with-getpublicasseturl)\n- [Using npm packages](https://docs.twenty.com/developers/extend/apps/cli-and-testing#using-npm-packages)\n- [Installing a package](https://docs.twenty.com/developers/extend/apps/cli-and-testing#installing-a-package)\n- [How bundling works](https://docs.twenty.com/developers/extend/apps/cli-and-testing#how-bundling-works)\n- [Testing your app](https://docs.twenty.com/developers/extend/apps/cli-and-testing#testing-your-app)\n- [Setup](https://docs.twenty.com/developers/extend/apps/cli-and-testing#setup)\n- [Programmatic SDK APIs](https://docs.twenty.com/developers/extend/apps/cli-and-testing#programmatic-sdk-apis)\n- [Writing an integration test](https://docs.twenty.com/developers/extend/apps/cli-and-testing#writing-an-integration-test)\n- [Running tests](https://docs.twenty.com/developers/extend/apps/cli-and-testing#running-tests)\n- [Type checking](https://docs.twenty.com/developers/extend/apps/cli-and-testing#type-checking)\n- [CLI reference](https://docs.twenty.com/developers/extend/apps/cli-and-testing#cli-reference)\n- [Executing functions (yarn twenty exec)](https://docs.twenty.com/developers/extend/apps/cli-and-testing#executing-functions-yarn-twenty-exec)\n- [Viewing function logs (yarn twenty logs)](https://docs.twenty.com/developers/extend/apps/cli-and-testing#viewing-function-logs-yarn-twenty-logs)\n- [Uninstalling an app (yarn twenty uninstall)](https://docs.twenty.com/developers/extend/apps/cli-and-testing#uninstalling-an-app-yarn-twenty-uninstall)\n- [Managing remotes](https://docs.twenty.com/developers/extend/apps/cli-and-testing#managing-remotes)\n- [CI with GitHub Actions](https://docs.twenty.com/developers/extend/apps/cli-and-testing#ci-with-github-actions)\n\n> ## Documentation Index\n>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\n## [​](https://docs.twenty.com/developers/extend/apps/cli-and-testing\\#public-assets-public/-folder)  Public assets (`public/` folder)\n\nThe `public/` folder at the root of your app holds static files — images, icons, fonts, or any other assets your app needs at runtime. These files are automatically included in builds, synced during dev mode, and uploaded to the server.Files placed in `public/` are:\n\n- **Publicly accessible** — once synced to the server, assets are served at a public URL. No authentication is needed to access them.\n- **Available in front components** — use asset URLs to display images, icons, or any media inside your React components.\n- **Available in logic functions** — reference asset URLs in emails, API responses, or any server-side logic.\n- **Used for marketplace metadata** — the `logoUrl` and `screenshots` fields in `defineApplication()` reference files from this folder (e.g., `public/logo.png`). These are displayed in the marketplace when your app is published.\n- **Auto-synced in dev mode** — when you add, update, or delete a file in `public/`, it is synced to the server automatically. No restart needed.\n- **Included in builds** — `yarn twenty build` bundles all public assets into the distribution output.\n\n### [​](https://docs.twenty.com/developers/extend/apps/cli-and-testing\\#accessing-public-assets-with-getpublicasseturl)  Accessing public assets with `getPublicAssetUrl`\n\nUse the `getPublicAssetUrl` helper from `twenty-sdk` to get the full URL of a file in your `public/` directory. It works in both **logic functions** and **front components**.**In a logic function:**\n\nsrc/logic-functions/send-invoice.ts\n\n```\nimport { defineLogicFunction, getPublicAssetUrl } from 'twenty-sdk/define';\n\nconst handler = async (): Promise<any> => {\n  const logoUrl = getPublicAssetUrl('logo.png');\n  const invoiceUrl = getPublicAssetUrl('templates/invoice.png');\n\n  // Fetch the file content (no auth required — public endpoint)\n  const response = await fetch(invoiceUrl);\n  const buffer = await response.arrayBuffer();\n\n  return { logoUrl, size: buffer.byteLength };\n};\n\nexport default defineLogicFunction({\n  universalIdentifier: 'a1b2c3d4-...',\n  name: 'send-invoice',\n  description: 'Sends an invoice with the app logo',\n  timeoutSeconds: 10,\n  handler,\n});\n```\n\n**In a front component:**\n\nsrc/front-components/company-card.tsx\n\n```\nimport { defineFrontComponent, getPublicAssetUrl } from 'twenty-sdk/define';\n\nexport default defineFrontComponent(() => {\n  const logoUrl = getPublicAssetUrl('logo.png');\n\n  return <img src={logoUrl} alt=\"App logo\" />;\n});\n```\n\nThe `path` argument is relative to your app’s `public/` folder. Both `getPublicAssetUrl('logo.png')` and `getPublicAssetUrl('public/logo.png')` resolve to the same URL — the `public/` prefix is stripped automatically if present.\n\n## [​](https://docs.twenty.com/developers/extend/apps/cli-and-testing\\#using-npm-packages)  Using npm packages\n\nYou can install and use any npm package in your app. Both logic functions and front components are bundled with [esbuild](https://esbuild.github.io/), which inlines all dependencies into the output — no `node_modules` are needed at runtime.\n\n### [​](https://docs.twenty.com/developers/extend/apps/cli-and-testing\\#installing-a-package)  Installing a package\n\n```\nyarn add axios\n```\n\nThen import it in your code:\n\nsrc/logic-functions/fetch-data.ts\n\n```\nimport { defineLogicFunction } from 'twenty-sdk/define';\nimport axios from 'axios';\n\nconst handler = async (): Promise<any> => {\n  const { data } = await axios.get('https://api.example.com/data');\n\n  return { data };\n};\n\nexport default defineLogicFunction({\n  universalIdentifier: '...',\n  name: 'fetch-data',\n  description: 'Fetches data from an external API',\n  timeoutSeconds: 10,\n  handler,\n});\n```\n\nThe same works for front components:\n\nsrc/front-components/chart.tsx\n\n```\nimport { defineFrontComponent } from 'twenty-sdk/define';\nimport { format }nfrom 'date-fns';\n\nconst DateWidget = () => {\n  return <p>Today is {format(new Date(), 'MMMM do, yyyy')}</p>;\n};\n\nexport default defineFrontComponent({\n  universalIdentifier: '...',\n  name: 'date-widget',\n  component: DateWidget,\n});\n```\n\n### [​](https://docs.twenty.com/developers/extend/apps/cli-and-testing\\#how-bundling-works)  How bundling works\n\nThe build step uses esbuild to produce a single self-contained file per logic function and per front component. All imported packages are inlined into the bundle.**Logic functions** run in a Node.js environment. Node built-in modules (`fs`, `path`, `crypto`, `http`, etc.) are available and do not need to be installed.**Front components** run in a Web Worker. Node built-in modules are **not** available — only browser APIs and npm packages that work in a browser environment.Both environments have `twenty-client-sdk/core` and `twenty-client-sdk/metadata` available as pre-provided modules — these are not bundled but resolved at runtime by the server.\n\n## [​](https://docs.twenty.com/developers/extend/apps/cli-and-testing\\#testing-your-app)  Testing your app\n\nThe SDK provides programmatic APIs that let you build, deploy, install, and uninstall your app from test code. Combined with [Vitest](https://vitest.dev/) and the typed API clients, you can write integration tests that verify your app works end-to-end against a real Twenty server.\n\n### [​](https://docs.twenty.com/developers/extend/apps/cli-and-testing\\#setup)  Setup\n\nThe scaffolded app already includes Vitest. If you set it up manually, install the dependencies:\n\n```\nyarn add -D vitest vite-tsconfig-paths\n```\n\nCreate a `vitest.config.ts` at the root of your app:\n\nvitest.config.ts\n\n```\nimport tsconfigPaths from 'vite-tsconfig-paths';\nimport { defineConfig } from 'vitest/config';\n\nexport default defineConfig({\n  plugins: [\\\n    tsconfigPaths({\\\n      projects: ['tsconfig.spec.json'],\\\n      ignoreConfigErrors: true,\\\n    }),\\\n  ],\n  test: {\n    testTimeout: 120_000,\n    hookTimeout: 120_000,\n    include: ['src/**/*.integration-test.ts'],\n    setupFiles: ['src/__tests__/setup-test.ts'],\n    env: {\n      TWENTY_API_URL: 'http://localhost:2020',\n      TWENTY_API_KEY: 'your-api-key',\n    },\n  },\n});\n```\n\nCreate a setup file that verifies the server is reachable before tests run:\n\nsrc/\\_\\_tests\\_\\_/setup-test.ts\n\n```\nimport * as fs from 'fs';\nimport * as os from 'os';\nimport * as path from 'path';\nimport { beforeAll } from 'vitest';\n\nconst TWENTY_API_URL = process.env.TWENTY_API_URL ?? 'http://localhost:2020';\nconst TEST_CONFIG_DIR = path.join(os.tmpdir(), '.twenty-sdk-test');\n\nbeforeAll(async () => {\n  // Verify the server is running\n  const response = await fetch(`${TWENTY_API_URL}/healthz`);\n\n  if (!response.ok) {\n    throw new Error(\n      `Twenty server is not reachable at ${TWENTY_API_URL}. ` +\n        'Start the server before running integration tests.',\n    );\n  }\n\n  // Write a temporary config for the SDK\n  fs.mkdirSync(TEST_CONFIG_DIR, { recursive: true });\n\n  fs.writeFileSync(\n    path.join(TEST_CONFIG_DIR, 'config.json'),\n    JSON.stringify({\n      remotes: {\n        local: {\n          apiUrl: process.env.TWENTY_API_URL,\n          apiKey: process.env.TWENTY_API_KEY,\n        },\n      },\n      defaultRemote: 'local',\n    }, null, 2),\n  );\n});\n```\n\n### [​](https://docs.twenty.com/developers/extend/apps/cli-and-testing\\#programmatic-sdk-apis)  Programmatic SDK APIs\n\nThe `twenty-sdk/cli` subpath exports functions you can call directly from test code:\n\n| Function | Description |\n| --- | --- |\n| `appBuild` | Build the app and optionally pack a tarball |\n| `appDeploy` | Upload a tarball to the server |\n| `appInstall` | Install the app on the active workspace |\n| `appUninstall` | Uninstall the app from the active workspace |\n\nEach function returns a result object with `success: boolean` and either `data` or `error`.\n\n### [​](https://docs.twenty.com/developers/extend/apps/cli-and-testing\\#writing-an-integration-test)  Writing an integration test\n\nHere is a full example that builds, deploys, and installs the app, then verifies it appears in the workspace:\n\nsrc/\\_\\_tests\\_\\_/app-install.integration-test.ts\n\n```\nimport { APPLICATION_UNIVERSAL_IDENTIFIER } from 'src/application-config';\nimport { appBuild, appDeploy, appInstall, appUninstall } from 'twenty-sdk/cli';\nimport { MetadataApiClient } from 'twenty-client-sdk/metadata';\nimport { afterAll, beforeAll, describe, expect, it } from 'vitest';\n\nconst APP_PATH = process.cwd();\n\ndescribe('App installation', () => {\n  beforeAll(async () => {\n    const buildResult = await appBuild({\n      appPath: APP_PATH,\n      tarball: true,\n      onProgress: (message: string) => console.log(`[build] ${message}`),\n    });\n\n    if (!buildResult.success) {\n      throw new Error(`Build failed: ${buildResult.error?.message}`);\n    }\n\n    const deployResult = await appDeploy({\n      tarballPath: buildResult.data.tarballPath!,\n      onProgress: (message: string) => console.log(`[deploy] ${message}`),\n    });\n\n    if (!deployResult.success) {\n      throw new Error(`Deploy failed: ${deployResult.error?.message}`);\n    }\n\n    const installResult = await appInstall({ appPath: APP_PATH });\n\n    if (!installResult.success) {\n      throw new Error(`Install failed: ${installResult.error?.message}`);\n    }\n  });\n\n  afterAll(async () => {\n    await appUninstall({ appPath: APP_PATH });\n  });\n\n  it('should find the installed app in the workspace', async () => {\n    const metadataClient = new MetadataApiClient();\n\n    const result = await metadataClient.query({\n      findManyApplications: {\n        id: true,\n        name: true,\n        universalIdentifier: true,\n      },\n    });\n\n    const installedApp = result.findManyApplications.find(\n      (app: { universalIdentifier: string }) =>\n        app.universalIdentifier === APPLICATION_UNIVERSAL_IDENTIFIER,\n    );\n\n    expect(installedApp).toBeDefined();\n  });\n});\n```\n\n### [​](https://docs.twenty.com/developers/extend/apps/cli-and-testing\\#running-tests)  Running tests\n\nMake sure your local Twenty server is running, then:\n\n```\nyarn test\n```\n\nOr in watch mode during development:\n\n```\nyarn test:watch\n```\n\n### [​](https://docs.twenty.com/developers/extend/apps/cli-and-testing\\#type-checking)  Type checking\n\nYou can also run type checking on your app without running tests:\n\n```\nyarn twenty typecheck\n```\n\nThis runs `tsc --noEmit` and reports any type errors.\n\n## [​](https://docs.twenty.com/developers/extend/apps/cli-and-testing\\#cli-reference)  CLI reference\n\nBeyond `dev`, `build`, `add`, and `typecheck`, the CLI provides commands for executing functions, viewing logs, and managing app installations.\n\n### [​](https://docs.twenty.com/developers/extend/apps/cli-and-testing\\#executing-functions-yarn-twenty-exec)  Executing functions (`yarn twenty exec`)\n\nRun a logic function manually without triggering it via HTTP, cron, or database event:\n\n```\n# Execute by function name\nyarn twenty exec -n create-new-post-card\n\n# Execute by universalIdentifier\nyarn twenty exec -u e56d363b-0bdc-4d8a-a393-6f0d1c75bdcf\n\n# Pass a JSON payload\nyarn twenty exec -n create-new-post-card -p '{\"name\": \"Hello\"}'\n\n# Execute the post-install function\nyarn twenty exec --postInstall\n```\n\n### [​](https://docs.twenty.com/developers/extend/apps/cli-and-testing\\#viewing-function-logs-yarn-twenty-logs)  Viewing function logs (`yarn twenty logs`)\n\nStream execution logs for your app’s logic functions:\n\n```\n# Stream all function logs\nyarn twenty logs\n\n# Filter by function name\nyarn twenty logs -n create-new-post-card\n\n# Filter by universalIdentifier\nyarn twenty logs -u e56d363b-0bdc-4d8a-a393-6f0d1c75bdcf\n```\n\nThis is different from `yarn twenty server logs`, which shows the Docker container logs. `yarn twenty logs` shows your app’s function execution logs from the Twenty server.\n\n### [​](https://docs.twenty.com/developers/extend/apps/cli-and-testing\\#uninstalling-an-app-yarn-twenty-uninstall)  Uninstalling an app (`yarn twenty uninstall`)\n\nRemove your app from the active workspace:\n\n```\nyarn twenty uninstall\n\n# Skip the confirmation prompt\nyarn twenty uninstall --yes\n```\n\n## [​](https://docs.twenty.com/developers/extend/apps/cli-and-testing\\#managing-remotes)  Managing remotes\n\nA **remote** is a Twenty server that your app connects to. During setup, the scaffolder creates one for you automatically. You can add more remotes or switch between them at any time.\n\n```\n# Add a new remote (opens a browser for OAuth login)\nyarn twenty remote add\n\n# Connect to a local Twenty server (auto-detects port 2020 or 3000)\nyarn twenty remote add --local\n\n# Add a remote non-interactively (useful for CI)\nyarn twenty remote add --api-url https://your-twenty-server.com --api-key $TWENTY_API_KEY --as my-remote\n\n# List all configured remotes\nyarn twenty remote list\n\n# Switch the active remote\nyarn twenty remote switch <name>\n```\n\nYour credentials are stored in `~/.twenty/config.json`.\n\n## [​](https://twenty.com/developers/extend/apps/cli-and-testing\\#ci-with-github-actions)  CI with GitHub Actions\n\nThe scaffolder generates a ready-to-use GitHub Actions workflow at `.github/workflows/ci.yml`. It runs your integration tests automatically on every push to `main` and on pull requests.The workflow:\n\n1. Checks out your code\n2. Spins up a temporary Twenty server using the `twentyhq/twenty/.github/actions/spawn-twenty-docker-image` action\n3. Installs dependencies with `yarn install --immutable`\n4. Runs `yarn test` with `TWENTY_API_URL` and `TWENTY_API_KEY` injected from the action outputs\n\n.github/workflows/ci.yml\n\n```\nname: CI\n\non:\n  push:\n    branches:\n      - main\n  pull_request: {}\n\nenv:\n  TWENTY_VERSION: latest\n\njobs:\n  test:\n    runs-on: ubuntu-latest\n    steps:\n      - name: Checkout\n        uses: actions/checkout@v4\n\n      - name: Spawn Twenty instance\n        id: twenty\n        uses: twentyhq/twenty/.github/actions/spawn-twenty-docker-image@main\n        with:\n          twenty-version: ${{ env.TWENTY_VERSION }}\n          github-token: ${{ secrets.GITHUB_TOKEN }}\n\n      - name: Enable Corepack\n        run: corepack enable\n\n      - name: Setup Node.js\n        uses: actions/setup-node@v4\n        with:\n          node-version-file: '.nvmrc'\n          cache: 'yarn'\n\n      - name: Install dependencies\n        run: yarn install --immutable\n\n      - name: Run integration tests\n        run: yarn test\n        env:\n          TWENTY_API_URL...

---

## Source: https://docs.twenty.com/developers/extend/apps/data-model

[Skip to main content](https://docs.twenty.com/developers/extend/apps/data-model#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Apps

Data Model

Search...

Ctrl K

##### Overview

- [Developers](https://docs.twenty.com/developers/introduction)

##### Apps

- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)
- [Architecture](https://docs.twenty.com/developers/extend/apps/building)
- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)
- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)
- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)
- [Layout](https://docs.twenty.com/developers/extend/apps/layout)
- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)
- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)
- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)

##### API

- [APIs](https://docs.twenty.com/developers/extend/api)
- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)
- [OAuth](https://docs.twenty.com/developers/extend/oauth)

##### Self-Host

- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)
- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)
- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)
- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)
- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)

##### Contribute

- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)
- [Commands](https://docs.twenty.com/developers/contribute/commands)
- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

On this page

- [Scaffolding entities with yarn twenty add](https://docs.twenty.com/developers/extend/apps/data-model#scaffolding-entities-with-yarn-twenty-add)
- [Available entity types](https://docs.twenty.com/developers/extend/apps/data-model#available-entity-types)
- [What the scaffolder generates](https://docs.twenty.com/developers/extend/apps/data-model#what-the-scaffolder-generates)
- [Custom output path](https://docs.twenty.com/developers/extend/apps/data-model#custom-output-path)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

The `twenty-sdk` package provides `defineEntity` functions to declare your app’s data model. You must use `export default defineEntity({...})` for the SDK to detect your entities. These functions validate your configuration at build time and provide IDE autocompletion and type safety.

**File organization is up to you.**
Entity detection is AST-based — the SDK finds `export default defineEntity(...)` calls regardless of where the file lives. Grouping files by type (e.g., `logic-functions/`, `roles/`) is just a convention, not a requirement.

defineRole

Configure role permissions and object access

Roles encapsulate permissions on your workspace’s objects and actions.

restricted-company-role.ts

```
import {
  defineRole,
  PermissionFlag,
  STANDARD_OBJECT_UNIVERSAL_IDENTIFIERS,
} from 'twenty-sdk/define';

export default defineRole({
  universalIdentifier: '2c80f640-2083-4803-bb49-003e38279de6',
  label: 'My new role',
  description: 'A role that can be used in your workspace',
  canReadAllObjectRecords: false,
  canUpdateAllObjectRecords: false,
  canSoftDeleteAllObjectRecords: false,
  canDestroyAllObjectRecords: false,
  canUpdateAllSettings: false,
  canBeAssignedToAgents: false,
  canBeAssignedToUsers: false,
  canBeAssignedToApiKeys: false,
  objectPermissions: [
    {
      objectUniversalIdentifier:
        STANDARD_OBJECT_UNIVERSAL_IDENTIFIERS.company.universalIdentifier,
      canReadObjectRecords: true,
      canUpdateObjectRecords: true,
      canSoftDeleteObjectRecords: false,
      canDestroyObjectRecords: false,
    },
  ],
  fieldPermissions: [
    {
      objectUniversalIdentifier:
        STANDARD_OBJECT_UNIVERSAL_IDENTIFIERS.company.universalIdentifier,
      fieldUniversalIdentifier:
        STANDARD_OBJECT_UNIVERSAL_IDENTIFIERS.company.fields.name.universalIdentifier,
      canReadFieldValue: false,
      canUpdateFieldValue: false,
    },
  ],
  permissionFlags: [PermissionFlag.APPLICATIONS],
});
```

defineApplication

Configure application metadata (required, one per app)

Every app must have exactly one `defineApplication` call that describes:

- **Identity**: identifiers, display name, and description.
- **Permissions**: which role its functions and front components use.
- **(Optional) Variables**: key–value pairs exposed to your functions as environment variables.
- **(Optional) Pre-install / post-install functions**: logic functions that run before or after installation.

src/application-config.ts

```
import { defineApplication } from 'twenty-sdk/define';
import { DEFAULT_ROLE_UNIVERSAL_IDENTIFIER } from 'src/roles/default-role';

export default defineApplication({
  universalIdentifier: '39783023-bcac-41e3-b0d2-ff1944d8465d',
  displayName: 'My Twenty App',
  description: 'My first Twenty app',
  applicationVariables: {
    DEFAULT_RECIPIENT_NAME: {
      universalIdentifier: '19e94e59-d4fe-4251-8981-b96d0a9f74de',
      description: 'Default recipient name for postcards',
      value: 'Jane Doe',
      isSecret: false,
    },
  },
  defaultRoleUniversalIdentifier: DEFAULT_ROLE_UNIVERSAL_IDENTIFIER,
});
```

Notes:

- `universalIdentifier` fields are deterministic IDs you own. Generate them once and keep them stable across syncs.
- `applicationVariables` become environment variables for your functions and front components (e.g., `DEFAULT_RECIPIENT_NAME` is available as `process.env.DEFAULT_RECIPIENT_NAME`).
- `defaultRoleUniversalIdentifier` must reference a role defined with `defineRole()` (see above).
- Pre-install and post-install functions are detected automatically during the manifest build — you do not need to reference them in `defineApplication()`.

#### [​](https://docs.twenty.com/developers/extend/apps/data-model#marketplace-metadata)  Marketplace metadata

If you plan to [publish your app](https://docs.twenty.com/developers/extend/apps/publishing), these optional fields control how it appears in the marketplace:

| Field | Description |
| --- | --- |
| `author` | Author or company name |
| `category` | App category for marketplace filtering |
| `logoUrl` | Path to your app logo (e.g., `public/logo.png`) |
| `screenshots` | Array of screenshot paths (e.g., `public/screenshot-1.png`) |
| `aboutDescription` | Longer markdown description for the “About” tab. If omitted, the marketplace uses the package’s `README.md` from npm |
| `websiteUrl` | Link to your website |
| `termsUrl` | Link to terms of service |
| `emailSupport` | Support email address |
| `issueReportUrl` | Link to issue tracker |

#### [​](https://docs.twenty.com/developers/extend/apps/data-model#roles-and-permissions)  Roles and permissions

The `defaultRoleUniversalIdentifier` in `application-config.ts` designates the default role used by your app’s logic functions and front components. See `defineRole` above for details.

- The runtime token injected as `TWENTY_APP_ACCESS_TOKEN` is derived from this role.
- The typed client is restricted to the permissions granted to that role.
- Follow least-privilege: create a dedicated role with only the permissions your functions need.

##### Default function role

When you scaffold a new app, the CLI creates a default role file:

src/roles/default-role.ts

```
import { defineRole, PermissionFlag } from 'twenty-sdk/define';

export const DEFAULT_ROLE_UNIVERSAL_IDENTIFIER =
  'b648f87b-1d26-4961-b974-0908fd991061';

export default defineRole({
  universalIdentifier: DEFAULT_ROLE_UNIVERSAL_IDENTIFIER,
  label: 'Default function role',
  description: 'Default role for function Twenty client',
  canReadAllObjectRecords: true,
  canUpdateAllObjectRecords: false,
  canSoftDeleteAllObjectRecords: false,
  canDestroyAllObjectRecords: false,
  canUpdateAllSettings: false,
  canBeAssignedToAgents: false,
  canBeAssignedToUsers: false,
  canBeAssignedToApiKeys: false,
  objectPermissions: [],
  fieldPermissions: [],
  permissionFlags: [],
});
```

This role’s `universalIdentifier` is referenced in `application-config.ts` as `defaultRoleUniversalIdentifier`:

- **\*.role.ts** defines what the role can do.
- **application-config.ts** points to that role so your functions inherit its permissions.

Notes:

- Start from the scaffolded role, then progressively restrict it following least-privilege.
- Replace `objectPermissions` and `fieldPermissions` with the objects and fields your functions actually need.
- `permissionFlags` control access to platform-level capabilities. Keep them minimal.
- See a working example: [`hello-world/src/roles/function-role.ts`](https://github.com/twentyhq/twenty/blob/main/packages/twenty-apps/hello-world/src/roles/function-role.ts).

defineObject

Define custom objects with fields

Custom objects describe both schema and behavior for records in your workspace. Use `defineObject()` to define objects with built-in validation:

postCard.object.ts

```
import { defineObject, FieldType } from 'twenty-sdk/define';

enum PostCardStatus {
  DRAFT = 'DRAFT',
  SENT = 'SENT',
  DELIVERED = 'DELIVERED',
  RETURNED = 'RETURNED',
}

export default defineObject({
  universalIdentifier: '54b589ca-eeed-4950-a176-358418b85c05',
  nameSingular: 'postCard',
  namePlural: 'postCards',
  labelSingular: 'Post Card',
  labelPlural: 'Post Cards',
  description: 'A post card object',
  icon: 'IconMail',
  fields: [
    {
      universalIdentifier: '58a0a314-d7ea-4865-9850-7fb84e72f30b',
      name: 'content',
      type: FieldType.TEXT,
      label: 'Content',
      description: "Postcard's content",
      icon: 'IconAbc',
    },
    {
      universalIdentifier: 'c6aa31f3-da76-4ac6-889f-475e226009ac',
      name: 'recipientName',
      type: FieldType.FULL_NAME,
      label: 'Recipient name',
      icon: 'IconUser',
    },
    {
      universalIdentifier: '95045777-a0ad-49ec-98f9-22f9fc0c8266',
      name: 'recipientAddress',
      type: FieldType.ADDRESS,
      label: 'Recipient address',
      icon: 'IconHome',
    },
    {
      universalIdentifier: '87b675b8-dd8c-4448-b4ca-20e5a2234a1e',
      name: 'status',
      type: FieldType.SELECT,
      label: 'Status',
      icon: 'IconSend',
      defaultValue: `'${PostCardStatus.DRAFT}'`,
      options: [
        { value: PostCardStatus.DRAFT, label: 'Draft', position: 0, color: 'gray' },
        { value: PostCardStatus.SENT, label: 'Sent', position: 1, color: 'orange' },
        { value: PostCardStatus.DELIVERED, label: 'Delivered', position: 2, color: 'green' },
        { value: PostCardStatus.RETURNED, label: 'Returned', position: 3, color: 'orange' },
      ],
    },
    {
      universalIdentifier: 'e06abe72-5b44-4e7f-93be-afc185a3c433',
      name: 'deliveredAt',
      type: FieldType.DATE_TIME,
      label: 'Delivered at',
      icon: 'IconCheck',
      isNullable: true,
      defaultValue: null,
    },
  ],
});
```

Key points:

- Use `defineObject()` for built-in validation and better IDE support.
- The `universalIdentifier` must be unique and stable across deployments.
- Each field requires a `name`, `type`, `label`, and its own stable `universalIdentifier`.
- The `fields` array is optional — you can define objects without custom fields.
- You can scaffold new objects using `yarn twenty add`, which guides you through naming, fields, and relationships.

**Base fields are created automatically.** When you define a custom object, Twenty automatically adds standard fields
such as `id`, `name`, `createdAt`, `updatedAt`, `createdBy`, `updatedBy` and `deletedAt`.
You don’t need to define these in your `fields` array — only add your custom fields.
You can override default fields by defining a field with the same name in your `fields` array,
but this is not recommended.

defineField — Standard fields

Extend existing objects with additional fields

Use `defineField()` to add fields to objects you don’t own — such as standard Twenty objects (Person, Company, etc.) or objects from other apps. Unlike inline fields in `defineObject()`, standalone fields require an `objectUniversalIdentifier` to specify which object they extend:

src/fields/company-loyalty-tier.field.ts

```
import { defineField, FieldType } from 'twenty-sdk/define';

export default defineField({
  universalIdentifier: 'f2a1b3c4-d5e6-7890-abcd-ef1234567890',
  objectUniversalIdentifier: '701aecb9-eb1c-4d84-9d94-b954b231b64b', // Company object
  name: 'loyaltyTier',
  type: FieldType.SELECT,
  label: 'Loyalty Tier',
  icon: 'IconStar',
  options: [
    { value: 'BRONZE', label: 'Bronze', position: 0, color: 'orange' },
    { value: 'SILVER', label: 'Silver', position: 1, color: 'gray' },
    { value: 'GOLD', label: 'Gold', position: 2, color: 'yellow' },
  ],
});
```

Key points:

- `objectUniversalIdentifier` identifies the target object. For standard objects, use `STANDARD_OBJECT_UNIVERSAL_IDENTIFIERS` exported from `twenty-sdk`.
- When defining fields inline in `defineObject()`, you do **not** need `objectUniversalIdentifier` — it’s inherited from the parent object.
- `defineField()` is the only way to add fields to objects you didn’t create with `defineObject()`.

defineField — Relation fields

Connect objects together with bidirectional relations

Relations connect objects together. In Twenty, relations are always **bidirectional** — you define both sides, and each side references the other.There are two relation types:

| Relation type | Description | Has foreign key? |
| --- | --- | --- |
| `MANY_TO_ONE` | Many records of this object point to one record of the target | Yes (`joinColumnName`) |
| `ONE_TO_MANY` | One record of this object has many records of the target | No (inverse side) |

#### [​](https://docs.twenty.com/developers/extend/apps/data-model#how-relations-work)  How relations work

Every relation requires **two fields** that reference each other:

1. The **MANY\_TO\_ONE** side — lives on the object that holds the foreign key
2. The **ONE\_TO\_MANY** side — lives on the object that owns the collection

Both fields use `FieldType.RELATION` and cross-reference each other via `relationTargetFieldMetadataUniversalIdentifier`.

#### [​](https://docs.twenty.com/developers/extend/apps/data-model#example-post-card-has-many-recipients)  Example: Post Card has many Recipients

Suppose a `PostCard` can be sent to many `PostCardRecipient` records. Each recipient belongs to exactly one post card.**Step 1: Define the ONE\_TO\_MANY side on PostCard** (the “one” side):

src/fields/post-card-recipients-on-post-card.field.ts

```
import { defineField, FieldType, RelationType } from 'twenty-sdk/define';
import { POST_CARD_UNIVERSAL_IDENTIFIER } from '../objects/post-card.object';
import { POST_CARD_RECIPIENT_UNIVERSAL_IDENTIFIER } from '../objects/post-card-recipient.object';

// Export so the other side can reference it
export const POST_CARD_RECIPIENTS_FIELD_ID = 'a1111111-1111-1111-1111-111111111111';
// Import from the other side
import { POST_CARD_FIELD_ID } from './post-card-on-post-card-recipient.field';

export default defineField({
  universalIdentifier: POST_CARD_RECIPIENTS_FIELD_ID,
  objectUniversalIdentifier: POST_CARD_UNIVERSAL_IDENTIFIER,
  type: FieldType.RELATION,
  name: 'postCardRecipients',
  label: 'Post Card Recipients',
  icon: 'IconUsers',
  relationTargetObjectMetadataUniversalIdentifier: POST_CARD_RECIPIENT_UNIVERSAL_IDENTIFIER,
  relationTargetFieldMetadataUniversalIdentifier: POST_CARD_FIELD_ID,
  universalSettings: {
    relationType: RelationType.ONE_TO_MANY,
  },
});
```

**Step 2: Define the MANY\_TO\_ONE side on PostCardRecipient** (the “many” side — holds the foreign key):

src/fields/post-card-on-post-card-recipient.field.ts

```
import { defineField, FieldType, RelationType, OnDeleteAction } from 'twenty-sdk/define';
import { POST_CARD_UNIVERSAL_IDENTIFIER } from '../objects/post-card.object';
import { POST_CARD_RECIPIENT_UNIVERSAL_IDENTIFIER } from '../objects/post-card-recipient.object';

// Export so the other side can reference it
export const POST_CARD_FIELD_ID = 'b2222222-2222-2222-2222-222222222222';
// Import from the other side
import { POST_CARD_RECIPIENTS_FIELD_ID } from './post-card-recipients-on-post-card.field';

export default defineField({
  universalIdentifier: POST_CARD_FIELD_ID,
  objectUniversalIdentifier: POST_CARD_RECIPIENT_UNIVERSAL_IDENTIFIER,
  type: FieldType.RELATION,
  name: 'postCard',
  label: 'Post Card',
  icon: 'IconMail',
  relationTargetObjectMetadataUniversalIdentifier: POST_CARD_UNIVERSAL_IDENTIFIER,
  relationTargetFieldMetadataUniversalIdentifier: POST_CARD_RECIPIENTS_FIELD_ID,
  universalSettings: {
    relationType: RelationType.MANY_TO_ONE,
    onDelete: OnDeleteAction.CASCADE,
    joinColumnName: 'postCardId',
  },
});
```

**Circular imports:** Both relation fields reference each other’s `universalIdentifier`. To avoid circular import issues, export your field IDs as named constants from each file, and import them in the other file. The build system resolves these at compile time.

#### [​](https://docs.twenty.com/developers/extend/apps/data-model#relating-to-standard-objects)  Relating to standard objects

To create a relation with a built-in Twenty object (Person, Company, etc.), use `STANDARD_OBJECT_UNIVERSAL_IDENTIFIERS`:

src/fields/person-on-self-hosting-user.field.ts

```
import {
  defineField,
  FieldType,
  RelationType,
  OnDeleteAction,
  STANDARD_OBJECT_UNIVERSAL_IDENTIFIERS,
} from 'twenty-sdk/define';
import { SELF_HOSTING_USER_UNIVERSAL_IDENTIFIER } from '../objects/self-hosting-user.object';

export const PERSON_FIELD_ID = 'c3333333-3333-3333-3333-333333333333';
export const SELF_HOSTING_USER_REVERSE_FIELD_ID = 'd4444444-4444-4444-4444-444444444444';

export default defineField({
  universalIdentifier: PERSON_FIELD_ID,
  objectUniversalIdentifier: SELF_HOSTING_USER_UNIVERSAL_IDENTIFIER,
  type: FieldType.RELATION,
  name: 'person',
  label: 'Person... (content truncated)

---

## Source: https://docs.twenty.com/developers/extend/apps/front-components

[Skip to main content](https://docs.twenty.com/developers/extend/apps/front-components#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Apps

Front Components

Search...

Ctrl K

##### Overview

- [Developers](https://docs.twenty.com/developers/introduction)

##### Apps

- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)
- [Architecture](https://docs.twenty.com/developers/extend/apps/building)
- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)
- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)
- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)
- [Layout](https://docs.twenty.com/developers/extend/apps/layout)
- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)
- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)
- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)

##### API

- [APIs](https://docs.twenty.com/developers/extend/api)
- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)
- [OAuth](https://docs.twenty.com/developers/extend/oauth)

##### Self-Host

- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)
- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)
- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)
- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)
- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)

##### Contribute

- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)
- [Commands](https://docs.twenty.com/developers/contribute/commands)
- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

On this page

- [Where front components can be used](https://docs.twenty.com/developers/extend/apps/front-components#where-front-components-can-be-used)
- [Basic example](https://docs.twenty.com/developers/extend/apps/front-components#basic-example)
- [Configuration fields](https://docs.twenty.com/developers/extend/apps/front-components#configuration-fields)
- [Placing a front component on a page](https://docs.twenty.com/developers/extend/apps/front-components#placing-a-front-component-on-a-page)
- [Headless vs non-headless](https://docs.twenty.com/developers/extend/apps/front-components#headless-vs-non-headless)
- [SDK Command components](https://docs.twenty.com/developers/extend/apps/front-components#sdk-command-components)
- [Accessing runtime context](https://docs.twenty.com/developers/extend/apps/front-components#accessing-runtime-context)
- [Host communication API](https://docs.twenty.com/developers/extend/apps/front-components#host-communication-api)
- [Command options](https://docs.twenty.com/developers/extend/apps/front-components#command-options)
- [Conditional availability expressions](https://docs.twenty.com/developers/extend/apps/front-components#conditional-availability-expressions)
- [Public assets](https://docs.twenty.com/developers/extend/apps/front-components#public-assets)
- [Styling](https://docs.twenty.com/developers/extend/apps/front-components#styling)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

Front components are React components that render directly inside Twenty’s UI. They run in an **isolated Web Worker** using Remote DOM — your code is sandboxed but renders natively in the page, not in an iframe.

## [​](https://docs.twenty.com/developers/extend/apps/front-components\\#where-front-components-can-be-used)  Where front components can be used

Front components can render in two locations within Twenty:

- **Side panel** — Non-headless front components open in the right-hand side panel. This is the default behavior when a front component is triggered from the command menu.
- **Widgets (dashboards and record pages)** — Front components can be embedded as widgets inside page layouts. When configuring a dashboard or a record page layout, users can add a front component widget.

## [​](https://docs.twenty.com/developers/extend/apps/front-components\\#basic-example)  Basic example

The quickest way to see a front component in action is to register it as a **command**. Adding a `command` field with `isPinned: true` makes it appear as a quick-action button in the top-right corner of the page — no page layout needed:

src/front-components/hello-world.tsx

```
import { defineFrontComponent } from 'twenty-sdk/define';

const HelloWorld = () => {
  return (
    <div style={{ padding: '20px', fontFamily: 'sans-serif' }}>
      <h1>Hello from my app!</h1>
      <p>This component renders inside Twenty.</p>
    </div>
  );
};

export default defineFrontComponent({
  universalIdentifier: '74c526eb-cb68-4cf7-b05c-0dd8c288d948',
  name: 'hello-world',
  description: 'A simple front component',
  component: HelloWorld,
  command: {
    universalIdentifier: 'd4e5f6a7-b8c9-0123-defa-456789012345',
    shortLabel: 'Hello',
    label: 'Hello World',
    icon: 'IconBolt',
    isPinned: true,
    availabilityType: 'GLOBAL',
  },
});
```

After syncing with `yarn twenty dev` (or running a one-shot `yarn twenty dev --once`), the quick action appears in the top-right corner of the page:

![Quick action button in the top-right corner](https://mintcdn.com/twenty/q7TCG2vqA_qoAvgz/images/docs/developers/extends/apps/quick-action.png?fit=max&auto=format&n=q7TCG2vqA_qoAvgz&q=85&s=d2d8368806f808ff6f239f32537d224b)

Click it to render the component inline.

## [​](https://docs.twenty.com/developers/extend/apps/front-components\\#configuration-fields)  Configuration fields

| Field | Required | Description |
| --- | --- | --- |
| `universalIdentifier` | Yes | Stable unique ID for this component |
| `component` | Yes | A React component function |
| `name` | No | Display name |
| `description` | No | Description of what the component does |
| `isHeadless` | No | Set to `true` if the component has no visible UI (see below) |
| `command` | No | Register the component as a command (see [command options](https://docs.twenty.com/developers/extend/apps/front-components#command-options) below) |

## [​](https://docs.twenty.com/developers/extend/apps/front-components\\#placing-a-front-component-on-a-page)  Placing a front component on a page

Beyond commands, you can embed a front component directly into a record page by adding it as a widget in a **page layout**. See the [definePageLayout](https://docs.twenty.com/developers/extend/apps/skills-and-agents#definepagelayout) section for details.

## [​](https://docs.twenty.com/developers/extend/apps/front-components\\#headless-vs-non-headless)  Headless vs non-headless

Front components come in two rendering modes controlled by the `isHeadless` option:**Non-headless (default)** — The component renders a visible UI. When triggered from the command menu it opens in the side panel. This is the default behavior when `isHeadless` is `false` or omitted.**Headless (`isHeadless: true`)** — The component mounts invisibly in the background. It does not open the side panel. Headless components are designed for actions that execute logic and then unmount themselves — for example, running an async task, navigating to a page, or showing a confirmation modal. They pair naturally with the SDK Command components described below.

src/front-components/sync-tracker.tsx

```
import { defineFrontComponent } from 'twenty-sdk/define';
import { useRecordId, enqueueSnackbar } from 'twenty-sdk/front-component';
import { useEffect } from 'react';

const SyncTracker = () => {
  const recordId = useRecordId();

  useEffect(() => {
    enqueueSnackbar({ message: `Tracking record ${recordId}`, variant: 'info' });
  }, [recordId]);

  return null;
};

export default defineFrontComponent({
  universalIdentifier: '...',
  name: 'sync-tracker',
  description: 'Tracks record views silently',
  isHeadless: true,
  component: SyncTracker,
});
```

Because the component returns `null`, Twenty skips rendering a container for it — no empty space appears in the layout. The component still has access to all hooks and the host communication API.

## [​](https://docs.twenty.com/developers/extend/apps/front-components\\#sdk-command-components)  SDK Command components

The `twenty-sdk` package provides four Command helper components designed for headless front components. Each component executes an action on mount, handles errors by showing a snackbar notification, and automatically unmounts the front component when done.Import them from `twenty-sdk/command`:

- **`Command`** — Runs an async callback via the `execute` prop.
- **`CommandLink`** — Navigates to an app path. Props: `to`, `params`, `queryParams`, `options`.
- **`CommandModal`** — Opens a confirmation modal. If the user confirms, executes the `execute` callback. Props: `title`, `subtitle`, `execute`, `confirmButtonText`, `confirmButtonAccent`.
- **`CommandOpenSidePanelPage`** — Opens a specific side panel page. Props: `page`, `pageTitle`, `pageIcon`.

Here is a full example of a headless front component using `Command` to run an action from the command menu:

src/front-components/run-action.tsx

```
import { defineFrontComponent } from 'twenty-sdk/define';
import { Command } from 'twenty-sdk/command';
import { CoreApiClient } from 'twenty-sdk/clients';

const RunAction = () => {
  const execute = async () => {
    const client = new CoreApiClient();

    await client.mutation({
      createTask: {
        __args: { data: { title: 'Created by my app' } },
        id: true,
      },
    });
  };

  return <Command execute={execute} />;
};

export default defineFrontComponent({
  universalIdentifier: 'e5f6a7b8-c9d0-1234-efab-345678901234',
  name: 'run-action',
  description: 'Creates a task from the command menu',
  component: RunAction,
  isHeadless: true,
  command: {
    universalIdentifier: 'f6a7b8c9-d0e1-2345-fabc-456789012345',
    label: 'Run my action',
    icon: 'IconPlayerPlay',
  },
});
```

And an example using `CommandModal` to ask for confirmation before executing:

src/front-components/delete-draft.tsx

```
import { defineFrontComponent } from 'twenty-sdk/define';
import { CommandModal } from 'twenty-sdk/command';

const DeleteDraft = () => {
  const execute = async () => {
    // perform the deletion
  };

  return (
    <CommandModal
      title="Delete draft?"
      subtitle="This action cannot be undone."
      execute={execute}
      confirmButtonText="Delete"
      confirmButtonAccent="danger"
    />
  );
};

export default defineFrontComponent({
  universalIdentifier: 'a7b8c9d0-e1f2-3456-abcd-567890123456',
  name: 'delete-draft',
  description: 'Deletes a draft with confirmation',
  component: DeleteDraft,
  isHeadless: true,
  command: {
    universalIdentifier: 'b8c9d0e1-f2a3-4567-bcde-678901234567',
    label: 'Delete draft',
    icon: 'IconTrash',
  },
});
```

## [​](https://docs.twenty.com/developers/extend/apps/front-components\\#accessing-runtime-context)  Accessing runtime context

Inside your component, use SDK hooks to access the current user, record, and component instance:

src/front-components/record-info.tsx

```
import { defineFrontComponent } from 'twenty-sdk/define';
import {
  useUserId,
  useRecordId,
  useFrontComponentId,
} from 'twenty-sdk/front-component';

const RecordInfo = () => {
  const userId = useUserId();
  const recordId = useRecordId();
  const componentId = useFrontComponentId();

  return (
    <div>
      <p>User: {userId}</p>
      <p>Record: {recordId ?? 'No record context'}</p>
      <p>Component: {componentId}</p>
    </div>
  );
};

export default defineFrontComponent({
  universalIdentifier: 'b2c3d4e5-f6a7-8901-bcde-f23456789012',
  name: 'record-info',
  component: RecordInfo,
});
```

Available hooks:

| Hook | Returns | Description |
| --- | --- | --- |
| `useUserId()` | `string` or `null` | The current user’s ID |
| `useRecordId()` | `string` or `null` | The current record’s ID (when placed on a record page) |
| `useFrontComponentId()` | `string` | This component instance’s ID |
| `useFrontComponentExecutionContext(selector)` | varies | Access the full execution context with a selector function |

## [​](https://docs.twenty.com/developers/extend/apps/front-components\\#host-communication-api)  Host communication API

Front components can trigger navigation, modals, and notifications using functions from `twenty-sdk`:

| Function | Description |
| --- | --- |
| `navigate(to, params?, queryParams?, options?)` | Navigate to a page in the app |
| `openSidePanelPage(params)` | Open a side panel |
| `closeSidePanel()` | Close the side panel |
| `openCommandConfirmationModal(params)` | Show a confirmation dialog |
| `enqueueSnackbar(params)` | Show a toast notification |
| `unmountFrontComponent()` | Unmount the component |
| `updateProgress(progress)` | Update a progress indicator |

Here is an example that uses the host API to show a snackbar and close the side panel after an action completes:

src/front-components/archive-record.tsx

```
import { defineFrontComponent } from 'twenty-sdk/define';
import { useRecordId } from 'twenty-sdk/front-component';
import { enqueueSnackbar, closeSidePanel } from 'twenty-sdk/front-component';
import { CoreApiClient } from 'twenty-sdk/clients';

const ArchiveRecord = () => {
  const recordId = useRecordId();

  const handleArchive = async () => {
    const client = new CoreApiClient();

    await client.mutation({
      updateTask: {
        __args: { id: recordId, data: { status: 'ARCHIVED' } },
        id: true,
      },
    });

    await enqueueSnackbar({
      message: 'Record archived',
      variant: 'success',
    });

    await closeSidePanel();
  };

  return (
    <div style={{ padding: '20px' }}>
      <p>Archive this record?</p>
      <button onClick={handleArchive}>Archive</button>
    </div>
  );
};

export default defineFrontComponent({
  universalIdentifier: 'c9d0e1f2-a3b4-5678-cdef-789012345678',
  name: 'archive-record',
  description: 'Archives the current record',
  component: ArchiveRecord,
});
```

## [​](https://docs.twenty.com/developers/extend/apps/front-components\\#command-options)  Command options

Adding a `command` field to `defineFrontComponent` registers the component in the command menu (Cmd+K). If `isPinned` is `true`, it also appears as a quick-action button in the top-right corner of the page.

| Field | Required | Description |
| --- | --- | --- |
| `universalIdentifier` | Yes | Stable unique ID for the command |
| `label` | Yes | Full label shown in the command menu (Cmd+K) |
| `shortLabel` | No | Shorter label displayed on the pinned quick-action button |
| `icon` | No | Icon name displayed next to the label (e.g. `\'IconBolt\'`, `\'IconSend\'`) |
| `isPinned` | No | When `true`, shows the command as a quick-action button in the top-right corner of the page |
| `availabilityType` | No | Controls where the command appears: `\'GLOBAL\'` (always available), `\'RECORD_SELECTION\'` (only when records are selected), or `\'FALLBACK\'` (shown when no other commands match) |
| `availabilityObjectUniversalIdentifier` | No | Restrict the command to pages of a specific object type (e.g. only on Company records) |
| `conditionalAvailabilityExpression` | No | A boolean expression to dynamically control whether the command is visible (see below) |

## [​](https://docs.twenty.com/developers/extend/apps/front-components\\#conditional-availability-expressions)  Conditional availability expressions

The `conditionalAvailabilityExpression` field lets you control when a command is visible based on the current page context. Import typed variables and operators from `twenty-sdk` to build expressions:

```
import { defineFrontComponent } from 'twenty-sdk/define';
import {
  pageType,
  numberOfSelectedRecords,
  objectPermissions,
  everyEquals,
  isDefined,
} from 'twenty-sdk/front-component';

export default defineFrontComponent({
  universalIdentifier: '...',
  name: 'bulk-action',
  component: BulkAction,
  command: {
    universalIdentifier: '...',
    label: 'Bulk Update',
    availabilityType: 'RECORD_SELECTION',
    conditionalAvailabilityExpression: everyEquals(
      objectPermissions,
      'canUpdateObjectRecords',
      true,
    ),
  },
});
```

**Context variables** — these represent the current state of the page:

| Variable | Type | Description |
| --- | --- | --- |
| `pageType` | `string` | Current page type (e.g. `\'RecordIndexPage\'`, `\'RecordShowPage\'`) |
| `isInSidePanel` | `boolean` | Whether the component is rendered in a side panel |
| `numberOfSelectedRecords` | `number` | Number of currently selected records |
| `isSelectAll` | `boolean` | Whether “select all” is active |
| `selectedRecords` | `array` | The selected record objects |
| `favoriteRecordIds` | `array` | IDs of favorited records |
| `objectPermissions` | `object` | Permissions for the current object type |
| `targetObjectReadPermissions` | `object` | Read permissions for the target object |
| `targetObjectWritePermissions` | `object` | Write permissions for the target object |
| `featureFlags` | `object` | Active feature flags |
| `objectMetadataItem` | `object` | Metadata of the current object type |
| `hasAnySoftDeleteFilterOnView` | `boolean` | Whether the current view has a soft-delete filter |

**Operators** — combine variables into boolean expressions:

| Operator | Description |
| --- | --- |
| `isDefined(value)` | `true` if the value is not null/undefined |
| `isNonEmptyString(value)` | `true` if the value is a non-empty string |
| `includes(array, value)` | `true` if the array contains the value |
| `includesEvery(array, prop, value)` | `true` if every item’s property includes the value |
| `every(array, prop)` | `true` if the property is truthy on every item |
| `everyDefined(array, prop)` | `true` if the property is defined on every item |
| `everyEquals(array, prop, value)` | `true` if the property equals the value on every item |
| `some(array, prop)` | `true` if the property is truthy on at least one item |
| `someDefined(array, prop)` | `true` if the property is defined on at least one item |
| `someEquals(array, prop, value)` | `true` if the property equals the value on at least one item |
| `someNonEmptyString(array...(content truncated)

---

## Source: https://docs.twenty.com/developers/extend/apps/getting-started

[Skip to main content](https://docs.twenty.com/developers/extend/apps/getting-started#content-area)\n\n[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)\n\n[Getting Started](https://twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)\n\nSearch...\n\nNavigation\n\nApps\n\nGetting Started\n\nSearch...\n\nCtrl K\n\n##### Overview\n\n- [Developers](https://docs.twenty.com/developers/introduction)\n\n##### Apps\n\n- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)\n- [Architecture](https://docs.twenty.com/developers/extend/apps/building)\n- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)\n- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)\n- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)\n- [Layout](https://docs.twenty.com/developers/extend/apps/layout)\n- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)\n- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)\n- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)\n\n##### API\n\n- [APIs](https://docs.twenty.com/developers/extend/api)\n- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)\n- [OAuth](https://docs.twenty.com/developers/extend/oauth)\n\n##### Self-Host\n\n- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)\n- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)\n- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)\n- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)\n- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)\n\n##### Contribute\n\n- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)\n- [Commands](https://docs.twenty.com/developers/contribute/commands)\n- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)\n\n![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)\n\nEnglish\n\nOn this page\n\n- [What are apps?](https://docs.twenty.com/developers/extend/apps/getting-started#what-are-apps)\n- [Prerequisites](https://docs.twenty.com/developers/extend/apps/getting-started#prerequisites)\n- [Create your first app](https://docs.twenty.com/developers/extend/apps/getting-started#create-your-first-app)\n- [Scaffold your app](https://docs.twenty.com/developers/extend/apps/getting-started#scaffold-your-app)\n- [Set up a local Twenty instance](https://docs.twenty.com/developers/extend/apps/getting-started#set-up-a-local-twenty-instance)\n- [Sign in to your workspace](https://docs.twenty.com/developers/extend/apps/getting-started#sign-in-to-your-workspace)\n- [Authorize the app](https://docs.twenty.com/developers/extend/apps/getting-started#authorize-the-app)\n- [Start developing](https://docs.twenty.com/developers/extend/apps/getting-started#start-developing)\n- [One-shot sync with yarn twenty dev --once](https://docs.twenty.com/developers/extend/apps/getting-started#one-shot-sync-with-yarn-twenty-dev-once)\n- [See your app in Twenty](https://docs.twenty.com/developers/extend/apps/getting-started#see-your-app-in-twenty)\n- [What you can build](https://docs.twenty.com/developers/extend/apps/getting-started#what-you-can-build)\n- [Project structure](https://docs.twenty.com/developers/extend/apps/getting-started#project-structure)\n- [Starting from an example](https://docs.twenty.com/developers/extend/apps/getting-started#starting-from-an-example)\n- [Key files](https://docs.twenty.com/developers/extend/apps/getting-started#key-files)\n- [Local development server](https://docs.twenty.com/developers/extend/apps/getting-started#local-development-server)\n- [Upgrading the server image](https://docs.twenty.com/developers/extend/apps/getting-started#upgrading-the-server-image)\n- [Running a test instance](https://docs.twenty.com/developers/extend/apps/getting-started#running-a-test-instance)\n- [Manual setup (without the scaffolder)](https://docs.twenty.com/developers/extend/apps/getting-started#manual-setup-without-the-scaffolder)\n- [Troubleshooting](https://docs.twenty.com/developers/extend/apps/getting-started#troubleshooting)\n\n> ## Documentation Index\n>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\n## [​](https://docs.twenty.com/developers/extend/apps/getting-started\\#what-are-apps)  What are apps?\n\nApps let you extend Twenty with custom objects, fields, logic functions, front components, AI skills, and more — all managed as code. Instead of configuring everything through the UI, you define your data model and logic in TypeScript and deploy it to one or more workspaces.\n\n## [​](https://docs.twenty.com/developers/extend/apps/getting-started\\#prerequisites)  Prerequisites\n\nBefore you begin, make sure the following is installed on your machine:\n\n- **Node.js 24+** — [Download here](https://nodejs.org/)\n- **Yarn 4** — Comes with Node.js via Corepack. Enable it by running `corepack enable`\n- **Docker** — [Download here](https://www.docker.com/products/docker-desktop/). Required to run a local Twenty instance. Not needed if you already have a Twenty server running.\n\n## [​](https://docs.twenty.com/developers/extend/apps/getting-started\\#create-your-first-app)  Create your first app\n\n### [​](https://docs.twenty.com/developers/extend/apps/getting-started\\#scaffold-your-app)  Scaffold your app\n\nOpen a terminal and run:\n\n```\nnpx create-twenty-app@latest my-twenty-app\n```\n\nYou will be prompted to enter a name and a description for your app. Press **Enter** to accept the defaults.This creates a new folder called `my-twenty-app` with everything you need.\n\n### [​](https://docs.twenty.com/developers/extend/apps/getting-started\\#set-up-a-local-twenty-instance)  Set up a local Twenty instance\n\nThe scaffolder will ask:\n\n> **Would you like to set up a local Twenty instance?**\n\n- **Type `yes`** (recommended) — This pulls the `twenty-app-dev` Docker image and starts a local Twenty server on port `2020`. Make sure Docker is running before you continue.\n- **Type `no`** — Choose this if you already have a Twenty server running locally.\n\n![Should start local instance?](https://mintcdn.com/twenty/q7TCG2vqA_qoAvgz/images/docs/developers/extends/apps/start-instance.png?fit=max&auto=format&n=q7TCG2vqA_qoAvgz&q=85&s=245a3e923a030d5cef16736fa16d225c)\n\n### [​](https://docs.twenty.com/developers/extend/apps/getting-started\\#sign-in-to-your-workspace)  Sign in to your workspace\n\nNext, a browser window will open with the Twenty login page. Sign in with the pre-seeded demo account:\n\n- **Email:**`tim@apple.dev`\n- **Password:**`tim@apple.dev`\n\n![Twenty login screen](https://mintcdn.com/twenty/q7TCG2vqA_qoAvgz/images/docs/developers/extends/apps/login.png?fit=max&auto=format&n=q7TCG2vqA_qoAvgz&q=85&s=a0d3e98abf5567d1c3b340f8628dd5d9)\n\n### [​](https://docs.twenty.com/developers/extend/apps/getting-started\\#authorize-the-app)  Authorize the app\n\nAfter you sign in, you will see an authorization screen. This lets your app interact with your workspace.Click **Authorize** to continue.\n\n![Twenty CLI authorization screen](https://mintcdn.com/twenty/q7TCG2vqA_qoAvgz/images/docs/developers/extends/apps/authorize.png?fit=max&auto=format&n=q7TCG2vqA_qoAvgz&q=85&s=093fb4273fe417875669c419aa1892f6)\n\nOnce authorized, your terminal will confirm that everything is set up.\n\n![App scaffolded successfully](https://mintcdn.com/twenty/q7TCG2vqA_qoAvgz/images/docs/developers/extends/apps/scaffolded.png?fit=max&auto=format&n=q7TCG2vqA_qoAvgz&q=85&s=e16b9263c0632f1b9c0e97de197815dd)\n\n### [​](https://docs.twenty.com/developers/extend/apps/getting-started\\#start-developing)  Start developing\n\nGo into your new app folder and start the development server:\n\n```\ncd my-twenty-app\nyarn twenty dev\n```\n\nThis watches your source files, rebuilds on every change, and syncs your app to the local Twenty server automatically. You should see a live status panel in your terminal.For more detailed output (build logs, sync requests, error traces), use the `--verbose` flag:\n\n```\nyarn twenty dev --verbose\n```\n\nDev mode is only available on Twenty instances running in development (`NODE_ENV=development`). Production instances reject dev sync requests. Use `yarn twenty deploy` to deploy to production servers — see [Publishing Apps](https://docs.twenty.com/developers/extend/apps/publishing) for details.\n\n![Dev mode terminal output](https://mintcdn.com/twenty/9xnC1ZSwZRaJYzPF/images/docs/developers/extends/apps/dev.png?fit=max&auto=format&n=9xnC1ZSwZRaJYzPF&q=85&s=cdd5b92700689e13988cc00af41cb462)\n\n#### [​](https://docs.twenty.com/developers/extend/apps/getting-started\\#one-shot-sync-with-yarn-twenty-dev-once)  One-shot sync with `yarn twenty dev --once`\n\nIf you do not want a watcher running in the background (for example in a CI pipeline, a git hook, or a scripted workflow), pass the `--once` flag. It runs the same pipeline as `yarn twenty dev` — build manifest, bundle files, upload, sync, regenerate the typed API client — but **exits as soon as the sync completes**:\n\n```\nyarn twenty dev --once\n```\n\n| Command | Behavior | When to use |\n| --- | --- | --- |\n| `yarn twenty dev` | Watches your source files and re-syncs on every change. Keeps running until you stop it. | Interactive local development — you want the live status panel and instant feedback loop. |\n| `yarn twenty dev --once` | Performs a single build + sync, then exits with code `0` on success or `1` on failure. | Scripts, CI, pre-commit hooks, AI agents, and any non-interactive workflow. |\n\nBoth modes require a Twenty server running in development mode and an authenticated remote — the same prerequisites apply.\n\n### [​](https://docs.twenty.com/developers/extend/apps/getting-started\\#see-your-app-in-twenty)  See your app in Twenty\n\nOpen [http://localhost:2020/settings/applications#developer](http://localhost:2020/settings/applications#developer) in your browser. Navigate to **Settings > Apps** and select the **Developer** tab. You should see your app listed under **Your Apps**:\n\n![Your Apps list showing My twenty app](https://mintcdn.com/twenty/9xnC1ZSwZRaJYzPF/images/docs/developers/extends/apps/app-in-ui-1.png?fit=max&auto=format&n=9xnC1ZSwZRaJYzPF&q=85&s=13b46336a6126fe56ee2f4e28ad9549e)\n\nClick on **My twenty app** to open its **application registration**. A registration is a server-level record that describes your app — its name, unique identifier, OAuth credentials, and source (local, npm, or tarball). It lives on the server, not inside any specific workspace. When you install an app into a workspace, Twenty creates a workspace-scoped **application** that points back to this registration. One registration can be installed across multiple workspaces on the same server.\n\n![Application registration details](https://mintcdn.com/twenty/9xnC1ZSwZRaJYzPF/images/docs/developers/extends/apps/app-in-ui-2.png?fit=max&auto=format&n=9xnC1ZSwZRaJYzPF&q=85&s=dff8941c6a9656c346b154cd0bc1fd14)\n\nClick **View installed app** to see the installed app. The **About** tab shows the current version and management options:\n\n![Installed app](https://mintcdn.com/twenty/9xnC1ZSwZRaJYzPF/images/docs/developers/extends/apps/app-in-ui-3.png?fit=max&auto=format&n=9xnC1ZSwZRaJYzPF&q=85&s=78f30e7a8cc97fbd1fd21e0e87ebfd2b)\n\nYou are all set! Edit any file in `src/` and the changes will be picked up automatically.\n\n* * *\n\n## [​](https://docs.twenty.com/developers/extend/apps/getting-started\\#what-you-can-build)  What you can build\n\nApps are composed of **entities** — each defined as a TypeScript file with a single `export default`:\n\n| Entity | What it does |\n| --- | --- |\n| **Objects & Fields** | Define custom data models (like Post Card, Invoice) with typed fields |\n| **Logic functions** | Server-side TypeScript functions triggered by HTTP routes, cron schedules, or database events |\n| **Front components** | React components that render inside Twenty’s UI (side panel, widgets, command menu) |\n| **Skills & Agents** | AI capabilities — reusable instructions and autonomous assistants |\n| **Views & Navigation** | Pre-configured list views and sidebar menu items for your objects |\n| **Page layouts** | Custom record detail pages with tabs and widgets |\n\nHead over to [Building Apps](https://docs.twenty.com/developers/extend/apps/building) for a detailed guide on each entity type.\n\n* * *\n\n## [​](https://docs.twenty.com/developers/extend/apps/getting-started\\#project-structure)  Project structure\n\nThe scaffolder generates the following file structure:\n\n```\nmy-twenty-app/\n  package.json\n  yarn.lock\n  .gitignore\n  .nvmrc\n  .yarnrc.yml\n  .oxlintrc.json\n  tsconfig.json\n  tsconfig.spec.json                          # TypeScript config for tests\n  vitest.config.ts                            # Vitest test runner configuration\n  LLMS.md\n  README.md\n  .github/\n    └── workflows/\n        └── ci.yml                            # GitHub Actions CI workflow\n  public/                                     # Public assets (images, fonts, etc.)\n  src/\n  ├── application-config.ts                   # Required — main application configuration\n  ├── default-role.ts                         # Default role for logic functions\n  ├── constants/\n  │   └── universal-identifiers.ts            # Auto-generated UUIDs and app metadata\n  └── __tests__/\n      ├── setup-test.ts                       # Test setup (server health check, config)\n      └── app-install.integration-test.ts     # Integration test\n```\n\n### [​](https://docs.twenty.com/developers/extend/apps/getting-started\\#starting-from-an-example)  Starting from an example\n\nTo start from a more complete example with custom objects, fields, logic functions, front components, and more, use the `--example` flag:\n\n```\nnpx create-twenty-app@latest my-twenty-app --example postcard\n```\n\nExamples are sourced from the [twenty-apps/examples](https://github.com/twentyhq/twenty/tree/main/packages/twenty-apps/examples) directory on GitHub. You can also scaffold individual entities into an existing project with `yarn twenty add` (see [Building Apps](https://docs.twenty.com/developers/extend/apps/building#scaffolding-entities-with-yarn-twenty-add)).\n\n### [​](https://twenty.com/developers/extend/apps/getting-started\\#key-files)  Key files\n\n| File / Folder | Purpose |\n| --- | --- |\n| `package.json` | Declares your app name, version, and dependencies. Includes a `twenty` script so you can run `yarn twenty help` to see all commands. |\n| `src/application-config.ts` | **Required.** The main configuration file for your app. |\n| `src/default-role.ts` | Default role that controls what your logic functions can access. |\n| `src/constants/universal-identifiers.ts` | Auto-generated UUIDs and app metadata (display name, description). |\n| `src/__tests__/` | Integration tests (setup + example test). |\n| `public/` | Static assets (images, fonts) served with your app. |\n\n## [​](https://docs.twenty.com/developers/extend/apps/getting-started\\#local-development-server)  Local development server\n\nThe scaffolder already started a local Twenty server for you. To manage it later, use `yarn twenty server`:\n\n| Command | Description |\n| --- | --- |\n| `yarn twenty server start` | Start the local server (pulls image if needed) |\n| `yarn twenty server start --port 3030` | Start on a custom port |\n| `yarn twenty server start --test` | Start a separate test instance on port 2021 |\n| `yarn twenty server stop` | Stop the server (preserves data) |\n| `yarn twenty server status` | Show server status, URL, version, and credentials |\n| `yarn twenty server logs` | Stream server logs |\n| `yarn twenty server logs --lines 100` | Show the last 100 log lines |\n| `yarn twenty server reset` | Delete all data and start fresh |\n| `yarn twenty server upgrade` | Pull the latest `twenty-app-dev` image and recreate the container |\n| `yarn twenty server upgrade 2.2.0` | Upgrade to a specific version |\n\nData is persisted across restarts in two Docker volumes (`twenty-app-dev-data` for PostgreSQL, `twenty-app-dev-storage` for files). Use `reset` to wipe everything and start fresh.\n\n### [​](https://docs.twenty.com/developers/extend/apps/getting-started\\#upgrading-the-server-image)  Upgrading the server image\n\nUse `yarn twenty server upgrade` to check for a newer `twenty-app-dev` Docker image and update the container. The command pulls the image, compares it against the one the container was created from, and only recreates the container if the image actually changed. Your data volumes are preserved — only the container is replaced.\n\n```\n# Upgrade to the latest version (skips recreation if already up to date)\nyarn twenty server upgrade\n\n# Upgrade to a specific version\nyarn twenty server upgrade 2.2.0\n```\n\nIf a newer image is available and the container was running, the upgrade command automatically starts a new container with the updated image. Run `yarn twenty server start` afterward to wait for it to become healthy. If the image hasn’t changed, the container is left untouched.You can verify the running version with `yarn twenty server status`, which displays the `APP_VERSION` from the container.\n\n### [​](https://docs.twenty.com/developers/extend/apps/getting-started\\#running-a-test-instance)  Running a test instance\n\nPass `--test` to any `server` command to manage a second, fully isolated instance — useful for running integration tests or experimenting without touching your main dev data.\n\n| Command | Description |\n| --- | --- |\n| `yarn twenty server start --test` | Start the test instance (defaults to port 2021) |\n| `yarn twenty server stop --test` | Stop the test instance |\n| `yarn twenty server status --test` | Show test instance status, URL, version, and credentials |\n| `yarn twenty server logs --test` | Stream test instance logs |\n| `yarn twenty server reset --test` | Wipe test data and start fresh |\n| `yarn twenty server upgrade --test` | Upgrade the test instance image |\n\nThe test instance runs in its own Docker container (`twenty-app-dev-test`) with dedicated volumes (`twenty-app-dev-test-data`, `twenty-app-dev-test-storage`) and config, so it can run in parallel with your main instance without conflicts. Combine `--test` with `--port` to override the default 2021.\n\nThe server requires **Docker** to be running. If you see a “Docker not running” error, make sure Docker Desktop (or the Docker daemon) is started.\n\n## [​](https://docs.twenty.com/developers/extend/apps/getting-started\\#manual-setup-without-the-scaffolder)  Manual setup (without the scaffolder)\n\nIf you prefer to set things up yourself instead of using `create-twenty-app`, you can do it in two steps.**1\\. Add `twenty-sdk` and `twenty-client-sdk` as dependencies:**\...(content truncated)

---

## Source: https://docs.twenty.com/developers/extend/apps/layout

[Skip to main content](https://docs.twenty.com/developers/extend/apps/layout#content-area)\n\n[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)\n\n[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)\n\nSearch...\n\nNavigation\n\nApps\n\nLayout\n\nSearch...\n\nCtrl K\n\n##### Overview\n\n- [Developers](https://docs.twenty.com/developers/introduction)\n\n##### Apps\n\n- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)\n- [Architecture](https://docs.twenty.com/developers/extend/apps/building)\n- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)\n- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)\n- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)\n- [Layout](https://docs.twenty.com/developers/extend/apps/layout)\n- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)\n- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)\n- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)\n\n##### API\n\n- [APIs](https://docs.twenty.com/developers/extend/api)\n- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)\n- [OAuth](https://docs.twenty.com/developers/extend/oauth)\n\n##### Self-Host\n\n- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)\n- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)\n- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)\n- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)\n- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)\n\n##### Contribute\n\n- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)\n- [Commands](https://docs.twenty.com/developers/contribute/commands)\n- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)\n\n![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)\n\nEnglish\n\nOn this page\n\n- [Layout concepts](https://docs.twenty.com/developers/extend/apps/layout#layout-concepts)\n\n> ## Documentation Index\n>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\nLayout entities control how your app surfaces inside Twenty’s UI — what lives in the sidebar, which saved views ship with the app, and how a record detail page is arranged.\n\n## [​](https://docs.twenty.com/developers/extend/apps/layout\\#layout-concepts)  Layout concepts\n\n| Concept | What it controls | Entity |\n| --- | --- | --- |\n| **View** | A saved list configuration for an object — visible fields, order, filters, groups | `defineView` |\n| **Navigation Menu Item** | An entry in the left sidebar that links to a view or an external URL | `defineNavigationMenuItem` |\n| **Page Layout** | The tabs and widgets that make up a record’s detail page | `definePageLayout` |\n| **Page Layout Tab** | A standalone tab attached to an existing page layout (standard or your own app’s) | `definePageLayoutTab` |\n\nViews, navigation items, and page layouts reference each other by `universalIdentifier`:\n\n- A **navigation menu item** of type `VIEW` points at a `defineView` identifier, so the sidebar link opens that saved view.\n- A **page layout** of type `RECORD_PAGE` targets an object and can embed [front components](https://docs.twenty.com/developers/extend/apps/front-components) inside its tabs as widgets.\n\ndefineView\n\nDefine saved views for objects\n\nViews are saved configurations for how records of an object are displayed — including which fields are visible, their order, and any filters or groups applied. Use `defineView()` to ship pre-configured views with your app:\n\nsrc/views/example-view.ts\n\n```\nimport { defineView, ViewKey } from \'twenty-sdk/define\';\nimport { EXAMPLE_OBJECT_UNIVERSAL_IDENTIFIER } from \'../objects/example-object\';\nimport { NAME_FIELD_UNIVERSAL_IDENTIFIER } from \'../objects/example-object\';\n\nexport default defineView({\n  universalIdentifier: \'a1b2c3d4-e5f6-7890-abcd-ef1234567890\',\n  name: \'All example items\',\n  objectUniversalIdentifier: EXAMPLE_OBJECT_UNIVERSAL_IDENTIFIER,\n  icon: \'IconList\',\n  key: ViewKey.INDEX,\n  position: 0,\n  fields: [\\\n    {\\\n      universalIdentifier: \'f926bdb7-6af7-4683-9a09-adbca56c29f0\',\\\n      fieldMetadataUniversalIdentifier: NAME_FIELD_UNIVERSAL_IDENTIFIER,\\\n      position: 0,\\\n      isVisible: true,\\\n      size: 200,\\\n    },\\\n  ],\n});\n```\n\nKey points:\n\n- `objectUniversalIdentifier` specifies which object this view applies to.\n- `key` determines the view type (e.g., `ViewKey.INDEX` for the main list view).\n- `fields` controls which columns appear and their order. Each field references a `fieldMetadataUniversalIdentifier`.\n- You can also define `filters`, `filterGroups`, `groups`, and `fieldGroups` for more advanced configurations.\n- `position` controls the ordering when multiple views exist for the same object.\n\ndefineNavigationMenuItem\n\nDefine sidebar navigation links\n\nNavigation menu items add custom entries to the workspace sidebar. Use `defineNavigationMenuItem()` to link to views, external URLs, or objects:\n\nsrc/navigation-menu-items/example-navigation-menu-item.ts\n\n```\nimport { defineNavigationMenuItem, NavigationMenuItemType } from \'twenty-sdk/define\';\nimport { EXAMPLE_VIEW_UNIVERSAL_IDENTIFIER } from \'../views/example-view\';\n\nexport default defineNavigationMenuItem({\n  universalIdentifier: \'9327db91-afa1-41b6-bd9d-2b51a26efb4c\',\n  name: \'example-navigation-menu-item\',\n  icon: \'IconList\',\n  color: \'blue\',\n  position: 0,\n  type: NavigationMenuItemType.VIEW,\n  viewUniversalIdentifier: EXAMPLE_VIEW_UNIVERSAL_IDENTIFIER,\n});\n```\n\nKey points:\n\n- `type` determines what the menu item links to: `NavigationMenuItemType.VIEW` for a saved view, or `NavigationMenuItemType.LINK` for an external URL.\n- For view links, set `viewUniversalIdentifier`. For external links, set `link`.\n- `position` controls the ordering in the sidebar.\n- `icon` and `color` (optional) customize the appearance.\n\ndefinePageLayout\n\nDefine custom page layouts for record views\n\nPage layouts let you customize how a record detail page looks — which tabs appear, what widgets are inside each tab, and how they are arranged. Use `definePageLayout()` to ship custom layouts with your app:\n\nsrc/page-layouts/example-record-page-layout.ts\n\n```\nimport { definePageLayout, PageLayoutTabLayoutMode } from \'twenty-sdk/define\';\nimport { EXAMPLE_OBJECT_UNIVERSAL_IDENTIFIER } from \'../objects/example-object\';\nimport { HELLO_WORLD_FRONT_COMPONENT_UNIVERSAL_IDENTIFIER } from \'../front-components/hello-world\';\n\nexport default definePageLayout({\n  universalIdentifier: \'203aeb94-6701-46d6-9af1-be2bbcc9e134\',\n  name: \'Example Record Page\',\n  type: \'RECORD_PAGE\',\n  objectUniversalIdentifier: EXAMPLE_OBJECT_UNIVERSAL_IDENTIFIER,\n  tabs: [\\\n    {\\\n      universalIdentifier: \'6ed26b60-a51d-4ad7-86dd-1c04c7f3cac5\',\\\n      title: \'Hello World\',\\\n      position: 50,\\\n      icon: \'IconWorld\',\\\n      layoutMode: PageLayoutTabLayoutMode.CANVAS,\\\n      widgets: [\\\n        {\\\n          universalIdentifier: \'aa4234e0-2e5f-4c02-a96a-573449e2351d\',\\\n          title: \'Hello World\',\\\n          type: \'FRONT_COMPONENT\',\\\n          configuration: {\\\n            configurationType: \'FRONT_COMPONENT\',\\\n            frontComponentUniversalIdentifier:\\\n              HELLO_WORLD_FRONT_COMPONENT_UNIVERSAL_IDENTIFIER,\\\n          },\\\n        },\\\n      ],\\\n    },\\\n  ],\n});\n```\n\nKey points:\n\n- `type` is typically \'RECORD_PAGE\' to customize the detail view of a specific object.\n- `objectUniversalIdentifier` specifies which object this layout applies to.\n- Each `tab` defines a section of the page with a `title`, `position`, and `layoutMode` (`CANVAS` for free-form layout).\n- Each `widget` inside a tab can render a front component, a relation list, or other built-in widget types.\n- `position` on tabs controls their order. Use higher values (e.g., 50) to place custom tabs after built-in ones.\n\ndefinePageLayoutTab\n\nAdd a tab to an existing page layout\n\n`definePageLayoutTab` lets your app attach a single tab — with optional widgets — to an **existing** page layout. The most common use case is adding a custom tab (for example, an analytics or AI summary tab) to one of Twenty’s built-in record pages, or to a page layout your own app already ships.The targeted page layout must be either a **standard** Twenty page layout or one defined by **your own app**; cross-app references to page layouts owned by another installed app are not supported today.\n\nsrc/page-layouts/example-extra-tab.ts\n\n```\nimport {\n  definePageLayoutTab,\n  PageLayoutTabLayoutMode,\n} from \'twenty-sdk/define\';\nimport { HELLO_WORLD_FRONT_COMPONENT_UNIVERSAL_IDENTIFIER } from \'../front-components/hello-world\';\n\nconst COMPANY_RECORD_PAGE_LAYOUT_UNIVERSAL_IDENTIFIER =\n  \'20202020-ab01-4001-8001-c0aba11c0100\';\n\nexport default definePageLayoutTab({\n  universalIdentifier: \'b1b2b3b4-b5b6-4000-8000-000000000001\',\n  pageLayoutUniversalIdentifier:\n    COMPANY_RECORD_PAGE_LAYOUT_UNIVERSAL_IDENTIFIER,\n  title: \'Hello World\',\n  position: 1000,\n  icon: \'IconWorld\',\n  layoutMode: PageLayoutTabLayoutMode.CANVAS,\n  widgets: [\\\n    {\\\n      universalIdentifier: \'b1b2b3b4-b5b6-4000-8000-000000000002\',\\\n      title: \'Hello World\',\\\n      type: \'FRONT_COMPONENT\',\\\n      configuration: {\\\n        configurationType: \'FRONT_COMPONENT\',\\\n        frontComponentUniversalIdentifier:\\\n          HELLO_WORLD_FRONT_COMPONENT_UNIVERSAL_IDENTIFIER,\\\n      },\\\n    },\\\n  ],\n});\n```\n\nKey points:\n\n- `pageLayoutUniversalIdentifier` is **required** when using `definePageLayoutTab` and must point to a page layout that already exists at install time (standard or your app’s). When the parent page layout is missing, installation fails with a clear validation error.\n- `widgets` are scoped to this tab only — they reference front components, views, etc. exactly like widgets defined inline in `definePageLayout`.\n- `position` controls ordering against existing tabs on the targeted layout. Pick a value that places your tab where you want it relative to built-in tabs.\n- Use this instead of `definePageLayout` when you only want to **add** to an existing layout. Use `definePageLayout` when you own the entire layout (typically a `RECORD_PAGE` for an object you ship in your app, or a `STANDALONE_PAGE`).\n\nWas this page helpful?\n\nYesNo\n\n[Front Components\\\\\n\\\\\nPrevious](https://docs.twenty.com/developers/extend/apps/front-components) [Skills & Agents\\\\\n\\\\\nNext](https://docs.twenty.com/developers/extend/apps/skills-and-agents)\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/developers/extend/apps/logic-functions

[Skip to main content](https://docs.twenty.com/developers/extend/apps/logic-functions#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Apps

Logic Functions

Search...

Ctrl K

##### Overview

- [Developers](https://docs.twenty.com/developers/introduction)

##### Apps

- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)
- [Architecture](https://docs.twenty.com/developers/extend/apps/building)
- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)
- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)
- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)
- [Layout](https://docs.twenty.com/developers/extend/apps/layout)
- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)
- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)
- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)

##### API

- [APIs](https://docs.twenty.com/developers/extend/api)
- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)
- [OAuth](https://docs.twenty.com/developers/extend/oauth)

##### Self-Host

- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)
- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)
- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)
- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)
- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)

##### Contribute

- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)
- [Commands](https://docs.twenty.com/developers/contribute/commands)
- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

On this page

- [Typed API clients (twenty-client-sdk)](https://docs.twenty.com/developers/extend/apps/logic-functions#typed-api-clients-twenty-client-sdk)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>\n> Use this file to discover all available pages before exploring further.

Logic functions are server-side TypeScript functions that run on the Twenty platform. They can be triggered by HTTP requests, cron schedules, or database events — and can also be exposed as tools for AI agents.

defineLogicFunction

Define logic functions and their triggers

Each function file uses `defineLogicFunction()` to export a configuration with a handler and optional triggers.

src/logic-functions/createPostCard.logic-function.ts

```
import { defineLogicFunction } from 'twenty-sdk/define';
import type { DatabaseEventPayload, ObjectRecordCreateEvent, CronPayload, RoutePayload } from 'twenty-sdk/define';
import { CoreApiClient, type Person } from 'twenty-client-sdk/core';

const handler = async (params: RoutePayload) => {
  const client = new CoreApiClient();
  const name = 'name' in params.queryStringParameters
    ? params.queryStringParameters.name ?? process.env.DEFAULT_RECIPIENT_NAME ?? 'Hello world'
    : 'Hello world';

  const result = await client.mutation({
    createPostCard: {
      __args: { data: { name } },
      id: true,
      name: true,
    },
  });
  return result;
};

export default defineLogicFunction({
  universalIdentifier: 'e56d363b-0bdc-4d8a-a393-6f0d1c75bdcf',
  name: 'create-new-post-card',
  timeoutSeconds: 2,
  handler,
  httpRouteTriggerSettings: {
    path: '/post-card/create',
    httpMethod: 'GET',
    isAuthRequired: true,
  },
  /*databaseEventTriggerSettings: {
    eventName: 'people.created',
  },*/
  /*cronTriggerSettings: {
    pattern: '0 0 1 1 *',
  },*/
});
```

Available trigger types:

- **httpRoute**: Exposes your function on an HTTP path and method **under the `/s/` endpoint**:

> e.g. `path: '/post-card/create'` is callable at `https://your-twenty-server.com/s/post-card/create`

- **cron**: Runs your function on a schedule using a CRON expression.
- **databaseEvent**: Runs on workspace object lifecycle events. When the event operation is `updated`, specific fields to listen to can be specified in the `updatedFields` array. If left undefined or empty, any update will trigger the function.

> e.g. `person.updated`, `*.created`, `company.*`

You can also manually execute a function using the CLI:

```
yarn twenty exec -n create-new-post-card -p '{\"key\": \"value\"}'
```

```
yarn twenty exec -y e56d363b-0bdc-4d8a-a393-6f0d1c75bdcf
```

You can watch logs with:

```
yarn twenty logs
```

#### [​](https://docs.twenty.com/developers/extend/apps/logic-functions\\#route-trigger-payload)  Route trigger payload

When a route trigger invokes your logic function, it receives a `RoutePayload` object that follows the
[AWS HTTP API v2 format](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html).
Import the `RoutePayload` type from `twenty-sdk`:

```
import { defineLogicFunction, type RoutePayload } from 'twenty-sdk/define';

const handler = async (event: RoutePayload) => {
  const { headers, queryStringParameters, pathParameters, body } = event;
  const { method, path } = event.requestContext.http;

  return { message: 'Success' };
};
```

The `RoutePayload` type has the following structure:

| Property | Type | Description | Example |
| --- | --- | --- | --- |
| `headers` | `Record<string, string | undefined>` | HTTP headers (only those listed in `forwardedRequestHeaders`) | see section below |
| `queryStringParameters` | `Record<string, string | undefined>` | Query string parameters (multiple values joined with commas) | `/users?ids=1&ids=2&ids=3&name=Alice` -\\> `{ ids: '1,2,3', name: 'Alice' }` |
| `pathParameters` | `Record<string, string | undefined>` | Path parameters extracted from the route pattern | `/users/:id`, `/users/123` -\\> `{ id: '123' }` |
| `body` | `object | null` | Parsed request body (JSON) | `{ id: 1 }` -\\> `{ id: 1 }` |
| `rawBody` | `string | undefined` | Original UTF-8 request body, before JSON parsing. Useful for verifying HMAC-style webhook signatures (e.g. GitHub’s `X-Hub-Signature-256`, Stripe). `undefined` when the runtime did not preserve it. |  |
| `isBase64Encoded` | `boolean` | Whether the body is base64 encoded |  |
| `requestContext.http.method` | `string` | HTTP method (GET, POST, PUT, PATCH, DELETE) |  |
| `requestContext.http.path` | `string` | Raw request path |  |

#### [​](https://docs.twenty.com/developers/extend/apps/logic-functions\\#forwardedrequestheaders)  forwardedRequestHeaders

By default, HTTP headers from incoming requests are **not** passed to your logic function for security reasons.
To access specific headers, list them in the `forwardedRequestHeaders` array:

```
export default defineLogicFunction({
  universalIdentifier: 'e56d363b-0bdc-4d8a-a393-6f0d1c75bdcf',
  name: 'webhook-handler',
  handler,
  httpRouteTriggerSettings: {
    path: '/webhook',
    httpMethod: 'POST',
    isAuthRequired: false,
    forwardedRequestHeaders: ['x-webhook-signature', 'content-type'],
  },
});
```

In your handler, access the forwarded headers like this:

```
const handler = async (event: RoutePayload) => {
  const signature = event.headers['x-webhook-signature'];
  const contentType = event.headers['content-type'];

  // Validate webhook signature...
  return { received: true };
};
```

Header names are normalized to lowercase. Access them using lowercase keys (e.g., `event.headers['content-type']`).

#### [​](https://docs.twenty.com/developers/extend/apps/logic-functions\\#exposing-a-function-as-a-tool)  Exposing a function as a tool

Logic functions can be exposed as **tools** for AI agents and workflows. When marked as a tool, a function becomes discoverable by Twenty’s AI features and can be used in workflow automations.To mark a logic function as a tool, set `isTool: true`:

src/logic-functions/enrich-company.logic-function.ts

```
import { defineLogicFunction } from 'twenty-sdk/define';
import { CoreApiClient } from 'twenty-client-sdk/core';

const handler = async (params: { companyName: string; domain?: string }) => {
  const client = new CoreApiClient();

  const result = await client.mutation({
    createTask: {
      __args: {
        data: {
          title: `Enrich data for ${params.companyName}`,
          body: `Domain: ${params.domain ?? 'unknown'}`, 
        },
      },
      id: true,
    },
  });

  return { taskId: result.createTask.id };
};

export default defineLogicFunction({
  universalIdentifier: 'f47ac10b-58cc-4372-a567-0e02b2c3d479',
  name: 'enrich-company',
  description: 'Enrich a company record with external data',
  timeoutSeconds: 10,
  handler,
  isTool: true,
});
```

Key points:

- You can combine `isTool` with triggers — a function can be both a tool (callable by AI agents) and triggered by events at the same time.
- **`toolInputSchema`** (optional): A JSON Schema object describing the parameters your function accepts. The schema is computed automatically from source code static analysis, but you can set it explicitly:

```
export default defineLogicFunction({
  ...,
  toolInputSchema: {
    type: 'object',
    properties: {
      companyName: {
        type: 'string',
        description: 'The name of the company to enrich',
      },
      domain: {
        type: 'string',
        description: 'The company website domain (optional)',
      },
    },
    required: ['companyName'],
  },
});
```

**Write a good `description`.** AI agents rely on the function’s `description` field to decide when to use the tool. Be specific about what the tool does and when it should be called.

definePostInstallLogicFunction

Define a post-install logic function (one per app)

A post-install function is a logic function that runs automatically once your app has finished installing on a workspace. The server executes it **after** the app’s metadata has been synchronized and the SDK client has been generated, so the workspace is fully ready to use and the new schema is in place. Typical use cases include seeding default data, creating initial records, configuring workspace settings, or provisioning resources on third-party services.

src/logic-functions/post-install.ts

```
import { definePostInstallLogicFunction, type InstallPayload } from 'twenty-sdk/define';

const handler = async (payload: InstallPayload): Promise<void> => {
  console.log('Post install logic function executed successfully!', payload.previousVersion);
};

export default definePostInstallLogicFunction({
  universalIdentifier: 'f7a2b9c1-3d4e-5678-abcd-ef9876543210',
  name: 'post-install',
  description: 'Runs after installation to set up the application.',
  timeoutSeconds: 300,
  shouldRunOnVersionUpgrade: false,
  shouldRunSynchronously: false,
  handler,
});
```

You can also manually execute the post-install function at any time using the CLI:

```
yarn twenty exec --postInstall
```

Key points:

- Post-install functions use `definePostInstallLogicFunction()` — a specialized variant that omits trigger settings (`cronTriggerSettings`, `databaseEventTriggerSettings`, `httpRouteTriggerSettings`, `isTool`).
- The handler receives an `InstallPayload` with `{ previousVersion?: string; newVersion: string }` — `newVersion` is the version being installed, and `previousVersion` is the version that was previously installed (or `undefined` on a fresh install). Use these values to distinguish fresh installs from upgrades and to run version-specific migration logic.
- **When the hook runs**: on fresh installs only, by default. Pass `shouldRunOnVersionUpgrade: true` if you also want it to run when the app is upgraded from a previous version. When omitted, the flag defaults to `false` and upgrades skip the hook.
- **Execution model — async by default, sync opt-in**: the `shouldRunSynchronously` flag controls _how_ post-install is executed.

  - `shouldRunSynchronously: false` _(default)_ — the hook is **enqueued on the message queue** with `retryLimit: 3` and runs asynchronously in a worker. The install response returns as soon as the job is enqueued, so a slow or failing handler does not block the caller. The worker will retry up to three times. **Use this for long-running jobs** — seeding large datasets, calling slow third-party APIs, provisioning external resources, anything that might exceed a reasonable HTTP response window.
  - `shouldRunSynchronously: true` — the hook is executed **inline during the install flow** (same executor as pre-install). The install request blocks until the handler finishes, and if it throws, the install caller receives a `POST_INSTALL_ERROR`. No automatic retries. **Use this for fast, must-complete-before-response work** — for example, emitting a validation error to the user, or quick setup that the client will rely on immediately after the install call returns. Keep in mind the metadata migration has already been applied by the time post-install runs, so a sync-mode failure does **not** roll back the schema changes — it only surfaces the error.
- Make sure your handler is idempotent. In async mode the queue may retry up to three times; in either mode the hook may run again on upgrades when `shouldRunOnVersionUpgrade: true`.
- The environment variables `APPLICATION_ID`, `APP_ACCESS_TOKEN`, and `API_URL` are available inside the handler (same as any other logic function), so you can call the Twenty API with an application access token scoped to your app.
- Only one post-install function is allowed per application. The manifest build will error if more than one is detected.
- The function’s `universalIdentifier`, `shouldRunOnVersionUpgrade`, and `shouldRunSynchronously` are automatically attached to the application manifest under the `postInstallLogicFunction` field during the build — you do not need to reference them in `defineApplication()`.
- The default timeout is set to 300 seconds (5 minutes) to allow for longer setup tasks like data seeding.
- **Not executed in dev mode**: when an app is registered locally (via `yarn twenty dev`), the server skips the install flow entirely and syncs files directly through the CLI watcher — so post-install never runs in dev mode, regardless of `shouldRunSynchronously`. Use `yarn twenty exec --postInstall` to trigger it manually against a running workspace.

definePreInstallLogicFunction

Define a pre-install logic function (one per app)

A pre-install function is a logic function that runs automatically during installation, **before the workspace metadata migration is applied**. It shares the same payload shape as post-install (`InstallPayload`), but it is positioned earlier in the install flow so it can prepare state that the upcoming migration depends on — typical uses include backing up data, validating compatibility with the new schema, or archiving records that are about to be restructured or dropped.

src/logic-functions/pre-install.ts

```
import { definePreInstallLogicFunction, type InstallPayload } from 'twenty-sdk/define';

const handler = async (payload: InstallPayload): Promise<void> => {
  console.log('Pre install logic function executed successfully!', payload.previousVersion);
};

export default definePreInstallLogicFunction({
  universalIdentifier: 'a1b2c3d4-5678-90ab-cdef-1234567890ab',
  name: 'pre-install',
  description: 'Runs before installation to prepare the application.',
  timeoutSeconds: 300,
  shouldRunOnVersionUpgrade: true,
  handler,
});
```

You can also manually execute the pre-install function at any time using the CLI:

```
yarn twenty exec --preInstall
```

Key points:

- Pre-install functions use `definePreInstallLogicFunction()` — same specialized config as post-install, just attached to a different lifecycle slot.
- Both pre- and post-install handlers receive the same `InstallPayload` type: `{ previousVersion?: string; newVersion: string }`. Import it once and reuse it for both hooks.
- **When the hook runs**: positioned just before the workspace metadata migration (`synchronizeFromManifest`). Before executing, the server runs a purely additive “pared-down sync” that registers the **new** version’s pre-install function in the workspace metadata — nothing else is touched — and then executes it. Because this sync is additive-only, the previous version’s objects, fields, and data are still intact when your handler runs: you can safely read and back up pre-migration state.
- **Execution model**: pre-install is executed **synchronously** and **blocks the install**. If the handler throws, the install is aborted before any schema changes are applied — the workspace stays on the previous version in a consistent state. This is intentional: pre-install is your last chance to refuse a risky upgrade.
- As with post-install, only one pre-install function is allowed per application. It is attached to the application manifest under `preInstallLogicFunction` automatically during the build.
- **Not executed in dev mode**: same as post-install — the install flow is skipped entirely for locally-registered apps, so pre-install never runs under `yarn twenty dev`. Use `yarn twenty exec --preInstall` to trigger it manually.

Pre-install vs post-install: when to use which

Choosing the right install hook

Both hooks are part of the same install flow and receive the same `InstallPayload`. The difference is **when** they run relative to the workspace metadata migration, and that changes what data they can safely touch.

```
┌─────────────────────────────────────────────────────────────┐
│ install flow                                                │
│                                                             │
│   upload package → [pre-install] → metadata migration →     │
│   generate SDK → [post-install]                             │
│                                                             │
│                  old schema visible    new schema visible   │
└─────────────────────────────────────────────────────────────┘
```

Pre-install is always **synchronous** (it blocks the install and can abort it). Post-install is **asynchronous by default** — enqueued on a worker with automatic retries — but can opt into synchronous execution with `shouldRunSynchronously: true`. See the `definePostInstallLogicFunction` accordion above for when to use each mode.**Use `post-install` for anything that needs the new schema to exist.** This is the common case:\n\n- Seeding default data (creating initial records, default views, demo content) against newly-added objec...(content truncated)

---

## Source: https://docs.twenty.com/developers/extend/apps/publishing

[Skip to main content](https://docs.twenty.com/developers/extend/apps/publishing#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Apps

Publishing

Search...

Ctrl K

##### Overview

- [Developers](https://docs.twenty.com/developers/introduction)

##### Apps

- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)
- [Architecture](https://docs.twenty.com/developers/extend/apps/building)
- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)
- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)
- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)
- [Layout](https://docs.twenty.com/developers/extend/apps/layout)
- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)
- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)
- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)

##### API

- [APIs](https://docs.twenty.com/developers/extend/api)
- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)
- [OAuth](https://docs.twenty.com/developers/extend/oauth)

##### Self-Host

- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)
- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)
- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)
- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)
- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)

##### Contribute

- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)
- [Commands](https://docs.twenty.com/developers/contribute/commands)
- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

On this page

- [Overview](https://docs.twenty.com/developers/extend/apps/publishing#overview)
- [Building your app](https://docs.twenty.com/developers/extend/apps/publishing#building-your-app)
- [Deploying to a server (tarball)](https://docs.twenty.com/developers/extend/apps/publishing#deploying-to-a-server-tarball)
- [Prerequisites](https://docs.twenty.com/developers/extend/apps/publishing#prerequisites)
- [Deploying](https://docs.twenty.com/developers/extend/apps/publishing#deploying)
- [Sharing a deployed app](https://docs.twenty.com/developers/extend/apps/publishing#sharing-a-deployed-app)
- [Version management](https://docs.twenty.com/developers/extend/apps/publishing#version-management)
- [Automated CI/CD (scaffolded workflows)](https://docs.twenty.com/developers/extend/apps/publishing#automated-ci%2Fcd-scaffolded-workflows)
- [CI — ci.yml](https://docs.twenty.com/developers/extend/apps/publishing#ci-%E2%80%94-ci-yml)
- [CD — cd.yml](https://docs.twenty.com/developers/extend/apps/publishing#cd-%E2%80%94-cd-yml)
- [Pinning the reusable actions](https://docs.twenty.com/developers/extend/apps/publishing#pinning-the-reusable-actions)
- [Publishing to npm](https://docs.twenty.com/developers/extend/apps/publishing#publishing-to-npm)
- [Requirements](https://docs.twenty.com/developers/extend/apps/publishing#requirements)
- [Marketplace metadata](https://docs.twenty.com/developers/extend/apps/publishing#marketplace-metadata)
- [Publish](https://docs.twenty.com/developers/extend/apps/publishing#publish)
- [How marketplace discovery works](https://docs.twenty.com/developers/extend/apps/publishing#how-marketplace-discovery-works)
- [CI publishing](https://docs.twenty.com/developers/extend/apps/publishing#ci-publishing)
- [Installing apps](https://docs.twenty.com/developers/extend/apps/publishing#installing-apps)

> ## Documentation Index
>
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/developers/extend/apps/publishing\\#overview)  Overview

Once your app is [built and tested locally](https://docs.twenty.com/developers/extend/apps/building), you have two paths for distributing it:

- **Deploy a tarball** — upload your app directly to a specific Twenty server for internal or private use.
- **Publish to npm** — list your app in the Twenty marketplace for any workspace to discover and install.

Both paths start from the same **build** step.

## [​](https://docs.twenty.com/developers/extend/apps/publishing\\#building-your-app)  Building your app

Run the build command to compile your app and generate a distribution-ready `manifest.json`:

```
yarn twenty build
```

This compiles TypeScript sources, transpiles logic functions and front components, and writes everything to `.twenty/output/`. Add `--tarball` to also produce a `.tgz` package for manual distribution or the deploy command.

## [​](https://docs.twenty.com/developers/extend/apps/publishing\\#deploying-to-a-server-tarball)  Deploying to a server (tarball)

For apps you don’t want publicly available — proprietary tools, enterprise-only integrations, or experimental builds — you can deploy a tarball directly to a Twenty server.

### [​](https://docs.twenty.com/developers/extend/apps/publishing\\#prerequisites)  Prerequisites

Before deploying, you need a configured remote pointing to the target server. Remotes store the server URL and authentication credentials locally in `~/.twenty/config.json`.Add a remote:

```
yarn twenty remote add --api-url https://your-twenty-server.com --as production
```

### [​](https://docs.twenty.com/developers/extend/apps/publishing\\#deploying)  Deploying

Build and upload your app to the server in one step:

```
yarn twenty deploy
# To deploy to a specific remote:
# yarn twenty deploy --remote production
```

### [​](https://docs.twenty.com/developers/extend/apps/publishing\\#sharing-a-deployed-app)  Sharing a deployed app

Sharing private (tarball) apps across workspaces is an **Enterprise** feature. The **Distribution** tab will show an upgrade prompt instead of the share controls until your workspace has a valid Enterprise key. See [Settings > Admin Panel > Enterprise](https://docs.twenty.com/settings/admin-panel#enterprise) to activate it.

Tarball apps are not listed in the public marketplace, so other workspaces on the same server won’t discover them by browsing. Once your workspace is on the Enterprise plan, you can share a deployed app like this:

1. Go to **Settings > Applications > Registrations** and open your app
2. In the **Distribution** tab, click **Copy share link**
3. Share this link with users on other workspaces — it takes them directly to the app’s install page

The share link uses the server’s base URL (without any workspace subdomain) so it works for any workspace on the server.

### [​](https://docs.twenty.com/developers/extend/apps/publishing\\#version-management)  Version management

When updating an already deployed tarball app, the server requires the `version` in `package.json` to be **strictly higher** (per [semver](https://semver.org/) ordering) than the currently deployed version. Re-deploying the same version, or pushing a lower one, is rejected before the tarball is stored — you’ll see a `VERSION_ALREADY_EXISTS` error from the CLI.To release an update:

1. Bump the `version` field in your `package.json` (e.g. `1.2.3` → `1.2.4`, `1.3.0`, or `2.0.0`)
2. Run `yarn twenty deploy` (or `yarn twenty deploy --remote production`)
3. Workspaces that have the app installed will see the upgrade available in their settings

Pre-release tags work as expected: bumping `1.0.0-rc.1` → `1.0.0-rc.2` is allowed, and a final release like `1.0.0` is correctly recognized as higher than `1.0.0-rc.5`. The version in `package.json` must itself be a valid semver string.

## [​](https://docs.twenty.com/developers/extend/apps/publishing\\#automated-ci/cd-scaffolded-workflows)  Automated CI/CD (scaffolded workflows)

Apps generated with `create-twenty-app` ship with two GitHub Actions workflows out of the box, under `.github/workflows/`. They are ready to run as soon as you push the repo to GitHub — no extra setup is needed for CI, and CD only requires a single secret.

### [​](https://docs.twenty.com/developers/extend/apps/publishing\\#ci-%E2%80%94-ci-yml)  CI — `ci.yml`

Runs integration tests on every push to `main` and every pull request.**What it does:**

1. Checks out your app’s source.
2. Spawns an isolated Twenty test instance using the `twentyhq/twenty/.github/actions/spawn-twenty-app-dev-test@main` composite action (the CI equivalent of `yarn twenty server start --test`).
3. Enables Corepack, sets up Node.js from your `.nvmrc`, and installs dependencies with `yarn install --immutable`.
4. Runs `yarn test`, passing `TWENTY_API_URL` and `TWENTY_API_KEY` from the spawned instance so your tests can talk to a real server.

**Config knobs:**

- `TWENTY_VERSION` (env, defaults to `latest`) — pin the Twenty server version used in CI by editing this in `ci.yml`.
- Concurrency is grouped by `github.ref` and cancels in-progress runs on new pushes.

No secrets are required — the test instance is ephemeral and lives only for the duration of the job.

### [​](https://docs.twenty.com/developers/extend/apps/publishing\\#cd-%E2%80%94-cd-yml)  CD — `cd.yml`

Deploys your app to a configured Twenty server on every push to `main`, and optionally from a pull request when the `deploy` label is applied.**What it does:**

1. Checks out the PR head (for labeled PRs) or the pushed commit.
2. Runs `twentyhq/twenty/.github/actions/deploy-twenty-app@main` — the CI equivalent of `yarn twenty deploy`.
3. Runs `twentyhq/twenty/.github/actions/install-twenty-app@main` so the newly deployed version is installed into the target workspace.

**Required configuration:**

| Setting | Where | Purpose |
| --- | --- | --- |
| `TWENTY_DEPLOY_URL` | `env` in `cd.yml` (defaults to `http://localhost:3000`) | The Twenty server to deploy to. Change this to your real server URL before first use. |
| `TWENTY_DEPLOY_API_KEY` | GitHub repo **Settings → Secrets and variables → Actions** | API key with deploy permission on the target server. |

The default `TWENTY_DEPLOY_URL` of `http://localhost:3000` is a placeholder — it will not reach anything from a GitHub-hosted runner. Update it to your server’s public URL (or use a self-hosted runner with network access) before enabling CD.

**Triggering a preview deploy from a PR:**Add the `deploy` label to a pull request. The `if:` guard in `cd.yml` will run the job for that PR using the PR’s head commit, letting you validate a change on the target server before merging.

### [​](https://docs.twenty.com/developers/extend/apps/publishing\\#pinning-the-reusable-actions)  Pinning the reusable actions

Both workflows reference reusable actions at `@main`, so action updates in the `twentyhq/twenty` repo are picked up automatically. If you want deterministic builds, replace `@main` with a commit SHA or release tag on each `uses:` line.

## [​](https://docs.twenty.com/developers/extend/apps/publishing\\#publishing-to-npm)  Publishing to npm

Publishing to npm makes your app discoverable in the Twenty marketplace. Any Twenty workspace can browse, install, and upgrade marketplace apps directly from the UI.

### [​](https://docs.twenty.com/developers/extend/apps/publishing\\#requirements)  Requirements

- An [npm](https://www.npmjs.com/) account
- The `twenty-app` keyword in your `package.json``keywords` array (add it manually — it is not included by default in the `create-twenty-app` template)

```
{
  \"name\": \"twenty-app-postcard-sender\",
  \"version\": \"1.0.0\",
  \"keywords\": [\"twenty-app\"]
}
```

### [​](https://docs.twenty.com/developers/extend/apps/publishing\\#marketplace-metadata)  Marketplace metadata

The `defineApplication()` config supports optional fields that control how your app appears in the marketplace. Use `logoUrl` and `screenshots` to reference images from the `public/` folder:

src/application-config.ts

```
export default defineApplication({
  universalIdentifier: '...',
  displayName: 'My App',
  description: 'A great app',
  defaultRoleUniversalIdentifier: DEFAULT_ROLE_UNIVERSAL_IDENTIFIER,
  logoUrl: 'public/logo.png',
  screenshots: [\\\
    'public/screenshot-1.png',\\\n    'public/screenshot-2.png',
  ],
});
```

See the [defineApplication accordion](https://docs.twenty.com/developers/extend/apps/building#defineentity-functions) in the Building Apps page for the full list of marketplace fields (`author`, `category`, `aboutDescription`, `websiteUrl`, `termsUrl`, etc.).

### [​](https://docs.twenty.com/developers/extend/apps/publishing\\#publish)  Publish

```
yarn twenty publish
```

To publish under a specific dist-tag (e.g., `beta` or `next`):

```
yarn twenty publish --tag beta
```

### [​](https://docs.twenty.com/developers/extend/apps/publishing\\#how-marketplace-discovery-works)  How marketplace discovery works

The Twenty server syncs its marketplace catalog from the npm registry **every hour**.You can trigger the sync immediately instead of waiting:

```
yarn twenty catalog-sync
# To target a specific remote:
# yarn twenty catalog-sync --remote production
```

The metadata shown in the marketplace comes from your `defineApplication()` config — fields like `displayName`, `description`, `author`, `category`, `logoUrl`, `screenshots`, `aboutDescription`, `websiteUrl`, and `termsUrl`.

If your app does not define an `aboutDescription` in `defineApplication()`, the marketplace will automatically use your package’s `README.md` from npm as the about page content. This means you can maintain a single README for both npm and the Twenty marketplace. If you want a different description in the marketplace, explicitly set `aboutDescription`.

### [​](https://docs.twenty.com/developers/extend/apps/publishing\\#ci-publishing)  CI publishing

Use this GitHub Actions workflow to publish automatically on every release (uses [OIDC](https://docs.npmjs.com/trusted-publishers)):

```
name: Publish
on:
  release:
    types: [published]

permissions:
  contents: read
  id-token: write

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: \"24\"
          registry-url: https://registry.npmjs.org
      - run: yarn install --immutable
      - run: npx twenty build
      - run: npm publish --provenance --access public
        working-directory: .twenty/output
```

For other CI systems (GitLab CI, CircleCI, etc.), the same three commands apply: `yarn install`, `yarn twenty build`, then `npm publish` from `.twenty/output`.

**npm provenance** is optional but recommended. Publishing with `--provenance` adds a trust badge to your npm listing, letting users verify the package was built from a specific commit in a public CI pipeline. See the [npm provenance docs](https://docs.npmjs.com/generating-provenance-statements) for setup instructions.

## [​](https://docs.twenty.com/developers/extend/apps/publishing\\#installing-apps)  Installing apps

Once an app is published (npm) or deployed (tarball), workspaces can install it through the UI.Go to the **Settings > Applications** page in Twenty, where both marketplace and tarball-deployed apps can be browsed and installed.You can also install apps from the command line:

```
yarn twenty install
```

The server enforces semver versioning on install, mirroring the rules on deploy:

- Installing the same version that is already installed in your workspace is rejected with an `APP_ALREADY_INSTALLED` error.
- Installing a lower version than the one currently installed is rejected with a `CANNOT_DOWNGRADE_APPLICATION` error.

To install a newer version, deploy or publish it first, then re-run `yarn twenty install`.

Was this page helpful?

YesNo

[CLI & Testing\\\\\n\\\\\nPrevious](https://docs.twenty.com/developers/extend/apps/cli-and-testing) [APIs\\\\\n\\\\\nNext](https://docs.twenty.com/developers/extend/api)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/developers/extend/apps/skills-and-agents

[Skip to main content](https://docs.twenty.com/developers/extend/apps/skills-and-agents#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Apps

Skills & Agents

Search...

Ctrl K

##### Overview

- [Developers](https://docs.twenty.com/developers/introduction)

##### Apps

- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)
- [Architecture](https://docs.twenty.com/developers/extend/apps/building)
- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)
- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)
- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)
- [Layout](https://docs.twenty.com/developers/extend/apps/layout)
- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)
- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)
- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)

##### API

- [APIs](https://docs.twenty.com/developers/extend/api)
- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)
- [OAuth](https://docs.twenty.com/developers/extend/oauth)

##### Self-Host

- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)
- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)
- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)
- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)
- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)

##### Contribute

- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)
- [Commands](https://twenty.com/developers/contribute/commands)
- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

> ## Documentation Index
>
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>
> Use this file to discover all available pages before exploring further.

Skills and agents are currently in alpha. The feature works but is still evolving.

Apps can define AI capabilities that live inside the workspace — reusable skill instructions and agents with custom system prompts.

defineSkill

Define AI agent skills

Skills define reusable instructions and capabilities that AI agents can use within your workspace. Use `defineSkill()` to define skills with built-in validation:

src/skills/example-skill.ts

```
import { defineSkill } from 'twenty-sdk/define';

export default defineSkill({
  universalIdentifier: 'a1b2c3d4-e5f6-7890-abcd-ef1234567890',
  name: 'sales-outreach',
  label: 'Sales Outreach',
  description: 'Guides the AI agent through a structured sales outreach process',
  icon: 'IconBrain',
  content: `You are a sales outreach assistant. When reaching out to a prospect:\n1. Research the company and recent news\n2. Identify the prospect\'s role and likely pain points\n3. Draft a personalized message referencing specific details\n4. Keep the tone professional but conversational`,
});
```

Key points:

- `name` is a unique identifier string for the skill (kebab-case recommended).
- `label` is the human-readable display name shown in the UI.
- `content` contains the skill instructions — this is the text the AI agent uses.
- `icon` (optional) sets the icon displayed in the UI.
- `description` (optional) provides additional context about the skill’s purpose.

defineAgent

Define AI agents with custom prompts

Agents are AI assistants that live inside your workspace. Use `defineAgent()` to create agents with a custom system prompt:

src/agents/example-agent.ts

```
import { defineAgent } from 'twenty-sdk/define';

export default defineAgent({
  universalIdentifier: 'b3c4d5e6-f7a8-9012-bcde-f34567890123',
  name: 'sales-assistant',
  label: 'Sales Assistant',
  description: 'Helps the sales team draft outreach emails and research prospects',
  icon: 'IconRobot',
  prompt: 'You are a helpful sales assistant. Help users with their questions and tasks.',
});
```

Key points:

- `name` is the unique identifier string for the agent (kebab-case recommended).
- `label` is the display name shown in the UI.
- `prompt` is the system prompt that defines the agent’s behavior.
- `description` (optional) provides context about what the agent does.
- `icon` (optional) sets the icon displayed in the UI.
- `modelId` (optional) overrides the default AI model used by the agent.

Was this page helpful?

YesNo

[Layout\\\\\n\\\\\nPrevious](https://docs.twenty.com/developers/extend/apps/layout) [CLI & Testing\\\\\n\\\\\nNext](https://docs.twenty.com/developers/extend/apps/cli-and-testing)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/developers/extend/extend

[Skip to main content](https://docs.twenty.com/developers/extend/extend#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Extend

Search...

Ctrl K

##### Overview

- [Developers](https://docs.twenty.com/developers/introduction)

##### Apps

- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)
- [Architecture](https://docs.twenty.com/developers/extend/apps/building)
- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)
- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)
- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)
- [Layout](https://docs.twenty.com/developers/extend/apps/layout)
- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)
- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)
- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)

##### API

- [APIs](https://docs.twenty.com/developers/extend/api)
- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)
- [OAuth](https://docs.twenty.com/developers/extend/oauth)

##### Self-Host

- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)
- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)
- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)
- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)
- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)

##### Contribute

- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)
- [Commands](https://docs.twenty.com/developers/contribute/commands)
- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

On this page

- [Overview](https://docs.twenty.com/developers/extend/extend#overview)
- [What You Can Do](https://docs.twenty.com/developers/extend/extend#what-you-can-do)
- [Getting Started](https://docs.twenty.com/developers/extend/extend#getting-started)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>\n> Use this file to discover all available pages before exploring further.

![AI](https://mintcdn.com/twenty/GMeQVDsw5ST_LXpE/images/user-guide/integrations/plug.png?fit=max&auto=format&n=GMeQVDVDsw5ST_LXpE&q=85&s=28611bcd081b7a86a838fb15cd866a44)

## [​](https://docs.twenty.com/developers/extend/extend\\#overview)  Overview

Twenty is designed to be extensible. Use our APIs, webhooks, and app framework to integrate with your existing tools and build custom functionality.

## [​](https://docs.twenty.com/developers/extend/extend\\#what-you-can-do)  What You Can Do

- **APIs**: Query and modify your CRM data programmatically using REST or GraphQL
- **Webhooks**: Receive real-time notifications when events occur in Twenty
- **Apps**: Build custom applications that extend Twenty’s capabilities

## [​](https://docs.twenty.com/developers/extend/extend\\#getting-started)  Getting Started

[**APIs** \\\\\n\\\\\nConnect to Twenty programmatically](https://docs.twenty.com/developers/extend/api)

[**Webhooks** \\\\\n\\\\\nGet notified of events in real-time](https://docs.twenty.com/developers/extend/webhooks)

[**Apps** \\\\\n\\\\\nBuild customizations as code](https://docs.twenty.com/developers/extend/apps/getting-started)

Was this page helpful?

YesNo

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![AI](https://mintcdn.com/twenty/GMeQVDsw5ST_LXpE/images/user-guide/integrations/plug.png?w=840&fit=max&auto=format&n=GMeQVDsw5ST_LXpE&q=85&s=6e59d639d7952bd4a2726c3db763dbaf)

---

## Source: https://docs.twenty.com/developers/extend/oauth

[Skip to main content](https://docs.twenty.com/developers/extend/oauth#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

API

OAuth

Search...

Ctrl K

##### Overview

- [Developers](https://docs.twenty.com/developers/introduction)

##### Apps

- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)
- [Architecture](https://docs.twenty.com/developers/extend/apps/building)
- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)
- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)
- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)
- [Layout](https://docs.twenty.com/developers/extend/apps/layout)
- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)
- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)
- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)

##### API

- [APIs](https://docs.twenty.com/developers/extend/api)
- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)
- [OAuth](https://docs.twenty.com/developers/extend/oauth)

##### Self-Host

- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)
- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)
- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)
- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)
- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)

##### Contribute

- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)
- [Commands](https://docs.twenty.com/developers/contribute/commands)
- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

On this page

- [When to Use OAuth](https://docs.twenty.com/developers/extend/oauth#when-to-use-oauth)
- [Register a Client](https://docs.twenty.com/developers/extend/oauth#register-a-client)
- [Scopes](https://docs.twenty.com/developers/extend/oauth#scopes)
- [Authorization Code Flow](https://docs.twenty.com/developers/extend/oauth#authorization-code-flow)
- [1\. Redirect the user to authorize](https://docs.twenty.com/developers/extend/oauth#1-redirect-the-user-to-authorize)
- [2\. Handle the callback](https://docs.twenty.com/developers/extend/oauth#2-handle-the-callback)
- [3\. Exchange the code for tokens](https://docs.twenty.com/developers/extend/oauth#3-exchange-the-code-for-tokens)
- [4\. Use the access token](https://docs.twenty.com/developers/extend/oauth#4-use-the-access-token)
- [5\. Refresh when expired](https://docs.twenty.com/developers/extend/oauth#5-refresh-when-expired)
- [Client Credentials Flow](https://docs.twenty.com/developers/extend/oauth#client-credentials-flow)
- [Server Discovery](https://docs.twenty.com/developers/extend/oauth#server-discovery)
- [API Endpoints Summary](https://docs.twenty.com/developers/extend/oauth#api-endpoints-summary)
- [OAuth vs API Keys](https://docs.twenty.com/developers/extend/oauth#oauth-vs-api-keys)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

Twenty implements OAuth 2.0 with authorization code + PKCE for user-facing apps and client credentials for server-to-server access. Clients are registered dynamically via [RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591) — no manual setup in a dashboard.

## [​](https://docs.twenty.com/developers/extend/oauth\\#when-to-use-oauth)  When to Use OAuth

| Scenario | Auth Method |
| --- | --- |
| Internal scripts, automation | [API Key](https://docs.twenty.com/developers/extend/api#authentication) |
| External app acting on behalf of a user | **OAuth — Authorization Code** |
| Server-to-server, no user context | **OAuth — Client Credentials** |
| Twenty App with UI extensions | [Apps](https://docs.twenty.com/developers/extend/apps/getting-started) (OAuth is handled automatically) |

## [​](https://docs.twenty.com/developers/extend/oauth\\#register-a-client)  Register a Client

Twenty supports **dynamic client registration** per [RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591). No manual setup needed — register programmatically:

```
POST /oauth/register
Content-Type: application/json

{
  \"client_name\": \"My Integration\",
  \"redirect_uris\": [\"https://myapp.com/callback\"],
  \"grant_types\": [\"authorization_code\"],
  \"token_endpoint_auth_method\": \"client_secret_post\"
}
```

**Response:**

```
{
  \"client_id\": \"abc123\",
  \"client_secret\": \"secret456\",
  \"client_name\": \"My Integration\",
  \"redirect_uris\": [\"https://myapp.com/callback\"]
}
```

Store the `client_secret` securely — it cannot be retrieved later.

## [​](https://docs.twenty.com/developers/extend/oauth\\#scopes)  Scopes

| Scope | Access |
| --- | --- |
| `api` | Full read/write access to the Core and Metadata APIs |
| `profile` | Read the authenticated user’s profile information |

Request scopes as a space-separated string: `scope=api profile`

## [​](https://docs.twenty.com/developers/extend/oauth\\#authorization-code-flow)  Authorization Code Flow

Use this flow when your app acts on behalf of a Twenty user.

### [​](https://docs.twenty.com/developers/extend/oauth\\#1-redirect-the-user-to-authorize)  1\. Redirect the user to authorize

```
GET /oauth/authorize?
  client_id=YOUR_CLIENT_ID&
  response_type=code&
  redirect_uri=https://myapp.com/callback&
  scope=api&
  state=random_state_value&
  code_challenge=CHALLENGE&
  code_challenge_method=S256
```

| Parameter | Required | Description |
| --- | --- | --- |
| `client_id` | Yes | Your registered client ID |
| `response_type` | Yes | Must be `code` |
| `redirect_uri` | Yes | Must match a registered redirect URI |
| `scope` | No | Space-separated scopes (defaults to `api`) |
| `state` | Recommended | Random string to prevent CSRF attacks |
| `code_challenge` | Recommended | PKCE challenge (SHA-256 hash of verifier, base64url-encoded) |
| `code_challenge_method` | Recommended | Must be `S256` when using PKCE |

The user sees a consent screen and approves or denies access.

### [​](https://docs.twenty.com/developers/extend/oauth\\#2-handle-the-callback)  2\. Handle the callback

After authorization, Twenty redirects back to your `redirect_uri`:

```
https://myapp.com/callback?code=AUTH_CODE&state=random_state_value
```

Verify that `state` matches what you sent.

### [​](https://docs.twenty.com/developers/extend/oauth\\#3-exchange-the-code-for-tokens)  3\. Exchange the code for tokens

```
POST /oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&
code=AUTH_CODE&
redirect_uri=https://myapp.com/callback&
client_id=YOUR_CLIENT_ID&
client_secret=YOUR_CLIENT_SECRET&
code_verifier=YOUR_PKCE_VERIFIER
```

**Response:**

```
{
  \"access_token\": \"eyJhbG...\",
  \"token_type\": \"Bearer\",
  \"expires_in\": 3600,
  \"refresh_token\": \"dGhpcyBpcyBh...\"
}
```

### [​](https://docs.twenty.com/developers/extend/oauth\\#4-use-the-access-token)  4\. Use the access token

```
GET /rest/companies
Authorization: Bearer ACCESS_TOKEN
```

### [​](https://docs.twenty.com/developers/extend/oauth\\#5-refresh-when-expired)  5\. Refresh when expired

```
POST /oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&
refresh_token=YOUR_REFRESH_TOKEN&
client_id=YOUR_CLIENT_ID&
client_secret=YOUR_CLIENT_SECRET
```

## [​](https://docs.twenty.com/developers/extend/oauth\\#client-credentials-flow)  Client Credentials Flow

For server-to-server integrations with no user interaction:

```
POST /oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&
client_id=YOUR_CLIENT_ID&
client_secret=YOUR_CLIENT_SECRET&
scope=api
```

The returned token has workspace-level access, not tied to any specific user.

## [​](https://docs.twenty.com/developers/extend/oauth\\#server-discovery)  Server Discovery

Twenty publishes its OAuth configuration at a standard discovery endpoint:

```
GET /.well-known/oauth-authorization-server
```

This returns all endpoints, supported grant types, scopes, and capabilities — useful for building generic OAuth clients.

## [​](https://docs.twenty.com/developers/extend/oauth\\#api-endpoints-summary)  API Endpoints Summary

| Endpoint | Purpose |
| --- | --- |
| `/.well-known/oauth-authorization-server` | Server metadata discovery |
| `/oauth/register` | Dynamic client registration |
| `/oauth/authorize` | User authorization |
| `/oauth/token` | Token exchange and refresh |

| Environment | Base URL |
| --- | --- |
| **Cloud** | `https://api.twenty.com` |
| **Self-Hosted** | `https://{your-domain}` |

## [​](https://docs.twenty.com/developers/extend/oauth\\#oauth-vs-api-keys)  OAuth vs API Keys

|  | API Keys | OAuth |
| --- | --- | --- |
| **Setup** | Generate in Settings | Register a client, implement flow |
| **User context** | None (workspace-level) | Specific user’s permissions |
| **Best for** | Scripts, internal tools | External apps, multi-user integrations |
| **Token rotation** | Manual | Automatic via refresh tokens |
| **Scoped access** | Full API access | Granular via scopes |

Was this page helpful?

YesNo

[Webhooks\\\\\n\\\\\nPrevious](https://docs.twenty.com/developers/extend/webhooks) [Docker Compose\\\\\n\\\\\nNext](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/developers/extend/webhooks

[Skip to main content](https://docs.twenty.com/developers/extend/webhooks#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

API

Webhooks

Search...

Ctrl K

##### Overview

- [Developers](https://docs.twenty.com/developers/introduction)

##### Apps

- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)
- [Architecture](https://docs.twenty.com/developers/extend/apps/building)
- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)
- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)
- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)
- [Layout](https://docs.twenty.com/developers/extend/apps/layout)
- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)
- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)
- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)

##### API

- [APIs](https://docs.twenty.com/developers/extend/api)
- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)
- [OAuth](https://docs.twenty.com/developers/extend/oauth)

##### Self-Host

- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)
- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)
- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)
- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)
- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)

##### Contribute

- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)
- [Commands](https://docs.twenty.com/developers/contribute/commands)
- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

On this page

- [Create a Webhook](https://docs.twenty.com/developers/extend/webhooks#create-a-webhook)
- [Manage Webhooks](https://docs.twenty.com/developers/extend/webhooks#manage-webhooks)
- [Events](https://docs.twenty.com/developers/extend/webhooks#events)
- [Payload Format](https://docs.twenty.com/developers/extend/webhooks#payload-format)
- [Webhook Validation](https://docs.twenty.com/developers/extend/webhooks#webhook-validation)
- [Headers](https://docs.twenty.com/developers/extend/webhooks#headers)
- [Validation Steps](https://docs.twenty.com/developers/extend/webhooks#validation-steps)
- [Example (Node.js)](https://docs.twenty.com/developers/extend/webhooks#example-node-js)
- [Webhooks vs Workflows](https://docs.twenty.com/developers/extend/webhooks#webhooks-vs-workflows)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>\n> Use this file to discover all available pages before exploring further.

Twenty sends an HTTP POST to your URL whenever a record is created, updated, or deleted. All object types are covered, including custom objects.

## [​](https://docs.twenty.com/developers/extend/webhooks\\#create-a-webhook)  Create a Webhook

1. Go to **Settings → APIs & Webhooks → Webhooks**
2. Click **\\+ Create webhook**
3. Enter your webhook URL (must be publicly accessible)
4. Click **Save**

The webhook activates immediately and starts sending notifications.

create-webhook from Thomas Colas des Francs on Vimeo

![video thumbnail](https://i.vimeocdn.com/video/1824370552-f07110e754e7d47e90ab3bccdd9c0c8c76332bc7e7ceda806648473c6d394744-d?mw=80&q=85)

Playing in picture-in-picture

Pause

Settings

SpeedNormal

Picture-in-Picture

### [​](https://docs.twenty.com/developers/extend/webhooks\\#manage-webhooks)  Manage Webhooks

**Edit**: Click the webhook → Update URL → **Save****Delete**: Click the webhook → **Delete** → Confirm

## [​](https://docs.twenty.com/developers/extend/webhooks\\#events)  Events

Twenty sends webhooks for these event types:

| Event | Example |
| --- | --- |
| **Record Created** | `person.created`, `company.created`, `note.created` |
| **Record Updated** | `person.updated`, `company.updated`, `opportunity.updated` |
| **Record Deleted** | `person.deleted`, `company.deleted` |

All event types are sent to your webhook URL. Event filtering may be added in future releases.

## [​](https://docs.twenty.com/developers/extend/webhooks\\#payload-format)  Payload Format

Each webhook sends an HTTP POST with a JSON body:

```
{
  \"event\": \"person.created\",
  \"data\": {
    \"id\": \"abc12345\",
    \"firstName\": \"Alice\",
    \"lastName\": \"Doe\",
    \"email\": \"alice@example.com\",
    \"createdAt\": \"2025-02-10T15:30:45Z\",
    \"createdBy\": \"user_123\"
  },
  \"timestamp\": \"2025-02-10T15:30:50Z\"
}
```

| Field | Description |
| --- | --- |
| `event` | What happened (e.g., `person.created`) |
| `data` | The full record that was created/updated/deleted |
| `timestamp` | When the event occurred (UTC) |

Respond with a **2xx HTTP status** (200-299) to acknowledge receipt. Non-2xx responses are logged as delivery failures.

## [​](https://docs.twenty.com/developers/extend/webhooks\\#webhook-validation)  Webhook Validation

Twenty signs each webhook request for security. Validate signatures to ensure requests are authentic.

### [​](https://docs.twenty.com/developers/extend/webhooks\\#headers)  Headers

| Header | Description |
| --- | --- |
| `X-Twenty-Webhook-Signature` | HMAC SHA256 signature |
| `X-Twenty-Webhook-Timestamp` | Request timestamp |

### [​](https://docs.twenty.com/developers/extend/webhooks\\#validation-steps)  Validation Steps

1. Get the timestamp from `X-Twenty-Webhook-Timestamp`
2. Create the string: `{timestamp}:{JSON payload}`
3. Compute HMAC SHA256 using your webhook secret
4. Compare with `X-Twenty-Webhook-Signature`

### [​](https://docs.twenty.com/developers/extend/webhooks\\#example-node-js)  Example (Node.js)

```
const crypto = require(\"crypto\");

const timestamp = req.headers[\"x-twenty-webhook-timestamp\"];
const payload = JSON.stringify(req.body);
const secret = \"your-webhook-secret\";

const stringToSign = `${timestamp}:${payload}`;
const expectedSignature = crypto
  .createHmac(\"sha256\", secret)
  .update(stringToSign)
  .digest(\"hex\");

const receivedSignature = req.headers[\"x-twenty-webhook-signature\"];
const isValid = crypto.timingSafeEqual(
  Buffer.from(expectedSignature, \"hex\"),
  Buffer.from(receivedSignature, \"hex\")
);
```

## [​](https://docs.twenty.com/developers/extend/webhooks\\#webhooks-vs-workflows)  Webhooks vs Workflows

| Method | Direction | Use Case |
| --- | --- | --- |
| **Webhooks** | OUT | Automatically notify external systems of any record change |
| **Workflow + HTTP Request** | OUT | Send data out with custom logic (filters, transformations) |
| **Workflow Webhook Trigger** | IN | Receive data into Twenty from external systems |

For receiving external data, see [Set Up a Webhook Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger).

Was this page helpful?

YesNo

[APIs\\\\\n\\\\\nPrevious](https://docs.twenty.com/developers/extend/api) [OAuth\\\\\n\\\\\nNext](https://docs.twenty.com/developers/extend/oauth)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

