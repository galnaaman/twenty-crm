# Twenty CRM - Contributing & Development

## Table of Contents
- Local setup
- Backend development (custom objects, feature flags, folder architecture, queue, server commands, Zapier)
- Frontend development (best practices, commands, hotkeys, Storybook, style guide, Figma)
- CLI commands
- Style guide

## Source: https://docs.twenty.com/developers/contribute/capabilities/backend-development/custom-objects

[Skip to main content](https://docs.twenty.com/developers/contribute/capabilities/backend-development/custom-objects#content-area)\n\n[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)\n\n[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)\n\nSearch...\n\nNavigation\n\nCustom Objects\n\nSearch...\n\nCtrl K\n\n##### Overview\n\n- [Developers](https://docs.twenty.com/developers/introduction)\n\n##### Apps\n\n- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)\n- [Architecture](https://docs.twenty.com/developers/extend/apps/building)\n- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)\n- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)\n- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)\n- [Layout](https://docs.twenty.com/developers/extend/apps/layout)\n- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)\n- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)\n- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)\n\n##### API\n\n- [APIs](https://docs.twenty.com/developers/extend/api)\n- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)\n- [OAuth](https://docs.twenty.com/developers/extend/oauth)\n\n##### Self-Host\n\n- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)\n- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)\n- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)\n- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)\n- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)\n\n##### Contribute\n\n- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)\n- [Commands](https://docs.twenty.com/developers/contribute/commands)\n- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)\n\n![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)\n\nEnglish\n\nOn this page\n\n- [High-level schema](https://docs.twenty.com/developers/contribute/capabilities/backend-development/custom-objects#high-level-schema)\n- [How it works](https://docs.twenty.com/developers/contribute/capabilities/backend-development/custom-objects#how-it-works)\n\n> ## Documentation Index\n>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\nObjects are structures that allow you to store data (records, attributes, and values) specific to an organization. Twenty provides both standard and custom objects.Standard objects are in-built objects with a set of attributes available for all users. Examples of standard objects in Twenty include Company and Person. Standard objects have standard fields that are also available for all Twenty users, like Company.displayName.Custom objects are objects that you can create to store information that is unique to your organization. They are not built-in; members of your workspace can create and customize custom objects to hold information that standard objects aren’t suitable for.\n\n## [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/custom-objects\\#high-level-schema)  High-level schema\n\n![High level schema](https://mintcdn.com/twenty/atnwUMW3i9uFeVTX/images/docs/server/custom-object-schema.png?fit=max&auto=format&n=atnwUMW3i9uFeVTX&q=85&s=28186ce159ac3476d7d7a8fa71da77ef)\n\n## [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/custom-objects\\#how-it-works)  How it works\n\nCustom objects come from metadata tables that determine the shape, name, and type of the objects. All this information is present in the metadata schema database, consisting of tables:\n\n- **DataSource**: Details where the data is present.\n- **Object**: Describes the object and links to a DataSource.\n- **Field**: Outlines an Object’s fields and connects to the Object.\n\nTo add a custom object, the workspaceMember will query the /metadata API. This updates the metadata accordingly and computes a GraphQL schema based on the metadata, storing it in a GQL cache for later use.\n\n![Query the /metadata API to add custom objects](https://mintcdn.com/twenty/atnwUMW3i9uFeVTX/images/docs/server/add-custom-objects.jpeg?fit=max&auto=format&n=atnwUMW3i9uFeVTX&q=85&s=39b15781ffc3e4b80db9ce704ca17253)\n\nTo fetch data, the process involves making queries through the /graphql endpoint and passing them through the Query Resolver.\n\n![Query the /graphql endpoint to fetch data](https://mintcdn.com/twenty/atnwUMW3i9uFeVTX/images/docs/server/custom-object-schema.png?fit=max&auto=format&n=atnwUMW3i9uFeVTX&q=85&s=28186ce159ac3476d7d7a8fa71da77ef)\n\nWas this page helpful?\n\nYesNo\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes.\n\n![High level schema](https://mintcdn.com/twenty/atnwUMW3i9uFeVTX/images/docs/server/custom-object-schema.png?w=840&fit=max&auto=format&n=atnwUMW3i9uFeVTX&q=85&s=0cf519d606ab1fc0e119ac955255f4e3)\n\n![Query the /metadata API to add custom objects](https://mintcdn.com/twenty/atnwUMW3i9uFeVTX/images/docs/server/add-custom-objects.jpeg?w=840&fit=max&auto=format&n=atnwUMW3i9uFeVTX&q=85&s=cb972d9f9fee1a2f0f62be29e649da31)\n\n![Query the /graphql endpoint to fetch data](https://mintcdn.com/twenty/atnwUMW3i9uFeVTX/images/docs/server/custom-object-schema.png?w=840&fit=max&auto=format&n=atnwUMW3i9uFeVTX&q=85&s=0cf519d606ab1fc0e119ac955255f4e3)

---

## Source: https://docs.twenty.com/developers/contribute/capabilities/backend-development/feature-flags"}

[Skip to main content](https://docs.twenty.com/developers/contribute/capabilities/backend-development/feature-flags#content-area)\n\n[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)\n\n[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)\n\nSearch...\n\nNavigation\n\nFeature Flags\n\nSearch...\n\nCtrl K\n\n##### Overview\n\n- [Developers](https://docs.twenty.com/developers/introduction)\n\n##### Apps\n\n- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)\n- [Architecture](https://docs.twenty.com/developers/extend/apps/building)\n- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)\n- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)\n- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)\n- [Layout](https://docs.twenty.com/developers/extend/apps/layout)\n- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)\n- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)\n- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)\n\n##### API\n\n- [APIs](https://docs.twenty.com/developers/extend/api)\n- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)\n- [OAuth](https://docs.twenty.com/developers/extend/oauth)\n\n##### Self-Host\n\n- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)\n- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)\n- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)\n- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)\n- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)\n\n##### Contribute\n\n- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)\n- [Commands](https://docs.twenty.com/developers/contribute/commands)\n- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)\n\n![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)\n\nEnglish\n\nOn this page\n\n- [Adding a new feature flag](https://docs.twenty.com/developers/contribute/capabilities/backend-development/feature-flags#adding-a-new-feature-flag)\n- [Configure feature flags for the deployment](https://docs.twenty.com/developers/contribute/capabilities/backend-development/feature-flags#configure-feature-flags-for-the-deployment)\n\n> ## Documentation Index\n>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\nFeature flags are used to hide experimental features. For Twenty, they are set on workspace level and not on a user level.\n\n## [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/feature-flags\\#adding-a-new-feature-flag)  Adding a new feature flag\n\nIn `FeatureFlagKey.ts` add the feature flag:\n\n```\ntype FeatureFlagKey =\n  | \'IS_FEATURENAME_ENABLED\'\n  | ...;\n```\n\nAlso add it to the enum in `feature-flag.entity.ts`:\n\n```\nenum FeatureFlagKeys {\n    IsFeatureNameEnabled = \'IS_FEATURENAME_ENABLED\',\n    ...\n}\n```\n\nTo apply a feature flag on a **backend** feature use:\n\n```\n@Gate({\n  featureFlag: \'IS_FEATURENAME_ENABLED\',\n})\n```\n\nTo apply a feature flag on a **frontend** feature use:\n\n```\nconst isFeatureNameEnabled = useIsFeatureEnabled(\'IS_FEATURENAME_ENABLED\');\n```\n\n## [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/feature-flags\\#configure-feature-flags-for-the-deployment)  Configure feature flags for the deployment\n\nChange the corresponding record in the Table `core.featureFlag`:\n\n| id | key | workspaceId | value |\n| --- | --- | --- | --- |\n| Random | `IS_FEATURENAME_ENABLED` | WorkspaceID | `true` |\n\nWas this page helpful?\n\nYesNo\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes.", "url": "https://docs.twenty.com/developers/contribute/capabilities/backend-development/feature-flags"}))

---

## Source: https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server

[Skip to main content](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Folder Architecture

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

- [Ability](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server#ability)
- [Decorators](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server#decorators)
- [Filters](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server#filters)
- [Guards](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server#guards)
- [Health](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server#health)
- [Metadata](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server#metadata)
- [Workspace](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server#workspace)
- [Workspace Directory Structure](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server#workspace-directory-structure)
- [Workspace Schema builder](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server#workspace-schema-builder)
- [Factories:](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server#factories)
- [GraphQL Types](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server#graphql-types)
- [Interfaces and Object Definitions](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server#interfaces-and-object-definitions)
- [Services](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server#services)
- [Storage](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server#storage)
- [Workspace Resolver Builder](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server#workspace-resolver-builder)
- [Workspace Query Runner](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server#workspace-query-runner)

> ## Documentation Index
>
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>
> Use this file to discover all available pages before exploring further.

The backend directory structure is as follows:

```
server
  └───ability
  └───constants
  └───core
  └───database
  └───decorators
  └───filters
  └───guards
  └───health
  └───integrations
  └───metadata
  └───workspace
  └───utils
```

## [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server\\#ability)  Ability

Defines permissions and includes handlers for each entity.

## [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server\\#decorators)  Decorators

Defines custom decorators in NestJS for added functionality.See [custom decorators](https://docs.nestjs.com/custom-decorators) for more details.

## [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server\\#filters)  Filters

Includes exception filters to handle exceptions that might occur in GraphQL endpoints.

## [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server\\#guards)  Guards

See [guards](https://docs.nestjs.com/guards) for more details.

## [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server\\#health)  Health

Includes a publicly available REST API (healthz) that returns a JSON to confirm whether the database is working as expected.

## [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server\\#metadata)  Metadata

Defines custom objects and makes available a GraphQL API (graphql/metadata).

## [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server\\#workspace)  Workspace

Generates and serves custom GraphQL schema based on the metadata.

### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server\\#workspace-directory-structure)  Workspace Directory Structure

```
workspace

  └───workspace-schema-builder
    └───factories
    └───graphql-types
    └───database
    └───interfaces
    └───object-definitions
    └───services
    └───storage
    └───utils
  └───workspace-resolver-builder
    └───factories
    └───interfaces
  └───workspace-query-builder
    └───factories
    └───interfaces
  └───workspace-query-runner
    └───interfaces
    └───utils
  └───workspace-datasource
  └───workspace-manager
  └───workspace-migration-runner
  └───utils
  └───workspace.module.ts
  └───workspace.factory.spec.ts
  └───workspace.factory.ts
```

The root of the workspace directory includes the `workspace.factory.ts`, a file containing the `createGraphQLSchema` function. This function generates workspace-specific schema by using the metadata to tailor a schema for individual workspaces. By separating the schema and resolver construction, we use the `makeExecutableSchema` function, which combines these discrete elements.This strategy is not just about organization, but also helps with optimization, such as caching generated type definitions to enhance performance and scalability.

### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server\\#workspace-schema-builder)  Workspace Schema builder

Generates the GraphQL schema, and includes:

#### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server\\#factories)  Factories:

Specialised constructors to generate GraphQL-related constructs.

- The type.factory translates field metadata into GraphQL types using `TypeMapperService`.
- The type-definition.factory creates GraphQL input or output objects derived from `objectMetadata`.

#### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server\\#graphql-types)  GraphQL Types

Includes enumerations, inputs, objects, and scalars, and serves as the building blocks for the schema construction.

#### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server\\#interfaces-and-object-definitions)  Interfaces and Object Definitions

Contains the blueprints for GraphQL entities, and includes both predefined and custom types like `MONEY` or `URL`.

#### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server\\#services)  Services

Contains the service responsible for associating FieldMetadataType with its appropriate GraphQL scalar or query modifiers.

#### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server\\#storage)  Storage

Includes the `TypeDefinitionsStorage` class that contains reusable type definitions, preventing duplication of GraphQL types.

### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server\\#workspace-resolver-builder)  Workspace Resolver Builder

Creates resolver functions for querying and mutating the GraphQL schema.Each factory in this directory is responsible for producing a distinct resolver type, such as the `FindManyResolverFactory`, designed for adaptable application across various tables.

### [​](https://twenty.com/developers/contribute/capabilities/backend-development/folder-architecture-server\\#workspace-query-runner)  Workspace Query Runner

Runs the generated queries on the database and parses the result.

Was this page helpful?

YesNo

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/developers/contribute/capabilities/backend-development/queue

[Skip to main content](https://docs.twenty.com/developers/contribute/capabilities/backend-development/queue#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Message Queue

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

- [Steps to create and use a new queue](https://docs.twenty.com/developers/contribute/capabilities/backend-development/queue#steps-to-create-and-use-a-new-queue)
- [Example usage](https://docs.twenty.com/developers/contribute/capabilities/backend-development/queue#example-usage)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n
Queues facilitate async operations to be performed. They can be used for performing background tasks such as sending a welcome email on register.\nEach use case will have its own queue class extended from `MessageQueueServiceBase`.Currently, we only support `bull-mq` [bull-mq](https://bullmq.io/) as the queue driver.\n\n## [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/queue\\#steps-to-create-and-use-a-new-queue)  Steps to create and use a new queue\n\n1. Add a queue name for your new queue under enum `MESSAGE_QUEUES`.\n2. Provide the factory implementation of the queue with the queue name as the dependency token.\n3. Inject the queue that you created in the required module/service with the queue name as the dependency token.\n4. Add worker class with token based injection just like producer.\n\n### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/queue\\#example-usage)  Example usage\n\n```\nclass Resolver {\n  constructor(@Inject(MESSAGE_QUEUES.custom) private queue: MessageQueueService) {}\n\n  async onSomeAction() {\n    //business logic\n    await this.queue.add(someData);\n  }\n}\n\n//async worker\nclass CustomWorker {\n  constructor(@Inject(MESSAGE_QUEUES.custom) private queue: MessageQueueService) {\n    this.initWorker();\n  }\n\n  async initWorker() {\n    await this.queue.work(async ({ id, data }) => {\n      //worker logic\n    });\n  }\n}\n```\n\nWas this page helpful?\n\nYesNo\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands

[Skip to main content](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Backend Commands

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

- [Useful commands](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands#useful-commands)
- [First time setup](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands#first-time-setup)
- [Starting the server](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands#starting-the-server)
- [Lint](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands#lint)
- [Test](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands#test)
- [Resetting the database](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands#resetting-the-database)
- [Migrations](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands#migrations)
- [For objects in Core/Metadata schemas (TypeORM)](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands#for-objects-in-core%2Fmetadata-schemas-typeorm)
- [Tech Stack](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands#tech-stack)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands\\#useful-commands)  Useful commands

These commands should be executed from packages/twenty-server folder.
From any other folder you can run `npx nx {command} twenty-server` (or `npx nx run twenty-server:{command}`).

### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands\\#first-time-setup)  First time setup

```
npx nx database:reset twenty-server # setup the database with dev seeds
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands\\#starting-the-server)  Starting the server

```
npx nx run twenty-server:start
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands\\#lint)  Lint

```
npx nx run twenty-server:lint # pass --fix to fix lint errors
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands\\#test)  Test

```
npx nx run twenty-server:test:unit          # run unit tests
npx nx run twenty-server:test:integration   # run integration tests
```

Note: you can run `npx nx run twenty-server:test:integration:with-db-reset` in case you need to reset the database before running the integration tests.

### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands\\#resetting-the-database)  Resetting the database

If you want to reset and seed the database, you can run the following command:

```
npx nx run twenty-server:database:reset
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands\\#migrations)  Migrations

#### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands\\#for-objects-in-core/metadata-schemas-typeorm)  For objects in Core/Metadata schemas (TypeORM)

```
npx nx run twenty-server:database:migrate:generate
```

## [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/server-commands\\#tech-stack)  Tech Stack

Twenty primarily uses NestJS for the backend.Prisma was the first ORM we used. But in order to allow users to create custom fields and custom objects, a lower-level made more sense as we need to have fine-grained control. The project now uses TypeORM.Here’s what the tech stack now looks like.**Core**

- [NestJS](https://nestjs.com/)
- [TypeORM](https://typeorm.io/)
- [GraphQL Yoga](https://the-guild.dev/graphql/yoga-server)

**Database**

- [Postgres](https://www.postgresql.org/)

**Third-party integrations**

- [Sentry](https://sentry.io/welcome/) for tracking bugs

**Testing**

- [Jest](https://jestjs.io/)

**Tooling**

- [Yarn](https://yarnpkg.com/)
- [Oxlint](https://oxc.rs/docs/guide/usage/linter.html)

**Development**

- [AWS EKS](https://aws.amazon.com/eks/)

Was this page helpful?

YesNo

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier

[Skip to main content](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Zapier App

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

- [About Zapier](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier#about-zapier)
- [Setup](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier#setup)
- [Step 1: Install Zapier packages](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier#step-1-install-zapier-packages)
- [Step 2: Login with the CLI](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier#step-2-login-with-the-cli)
- [Step 3: Set environment variables](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier#step-3-set-environment-variables)
- [Development](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier#development)
- [Test](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier#test)
- [Lint](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier#lint)
- [Watch and compile as you edit code](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier#watch-and-compile-as-you-edit-code)
- [Validate your Zapier app](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier#validate-your-zapier-app)
- [Deploy your Zapier app](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier#deploy-your-zapier-app)
- [List all Zapier CLI commands](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier#list-all-zapier-cli-commands)

> ## Documentation Index
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> Use this file to discover all available pages before exploring further.

Effortlessly sync Twenty with 3000+ apps using [Zapier](https://zapier.com/). Automate tasks, boost productivity, and supercharge your customer relationships!

## [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier\\#about-zapier) About Zapier

Zapier is a tool that allows you to automate workflows by connecting the apps that your team uses every day. The fundamental concept of Zapier is automation workflows, called Zaps, and include triggers and actions.You can learn more about how Zapier works [here](https://zapier.com/how-it-works).

## [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier\\#setup) Setup

### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier\\#step-1-install-zapier-packages) Step 1: Install Zapier packages

```
cd packages/twenty-zapier

yarn
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier\\#step-2-login-with-the-cli) Step 2: Login with the CLI

Use your Zapier credentials to log in using the CLI:

```
zapier login
```

### [​](https://twenty.com/developers/contribute/capabilities/backend-development/zapier\\#step-3-set-environment-variables) Step 3: Set environment variables

From the `packages/twenty-zapier` folder, run:

```
cp .env.example .env
```

Run the application locally, go to [http://localhost:3000/settings/api-webhooks](http://localhost:3000/settings/api-webhooks), and generate an API key.Replace the **YOUR\\_API\\_KEY** value in the `.env` file with the API key you just generated.

## [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier\\#development) Development

Make sure to run `yarn build` before any `zapier` command.

### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier\\#test) Test

```
yarn test
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier\\#lint) Lint

```
yarn format
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier\\#watch-and-compile-as-you-edit-code) Watch and compile as you edit code

```
yarn watch
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier\\#validate-your-zapier-app) Validate your Zapier app

```
yarn validate
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier\\#deploy-your-zapier-app) Deploy your Zapier app

```
yarn deploy
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/backend-development/zapier\\#list-all-zapier-cli-commands) List all Zapier CLI commands

```
zapier
```

Was this page helpful?

YesNo

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes."

---

## Source: https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front

[Skip to main content](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Best Practices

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

- [State management](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#state-management)
- [Use Jotai atoms to store state](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#use-jotai-atoms-to-store-state)
- [Do not use useRef to store state](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#do-not-use-useref-to-store-state)
- [Managing re-renders](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#managing-re-renders)
- [Work at the root level](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#work-at-the-root-level)
- [Always think twice before adding useEffect in your codebase](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#always-think-twice-before-adding-useeffect-in-your-codebase)
- [Use a sibling component to extract useEffect or data fetching logic](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#use-a-sibling-component-to-extract-useeffect-or-data-fetching-logic)
- [Use atom family states and selectors](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#use-atom-family-states-and-selectors)
- [You shouldn’t use React.memo(MyComponent)](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#you-shouldn%E2%80%99t-use-react-memo-mycomponent)
- [Limit useCallback or useMemo usage](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#limit-usecallback-or-usememo-usage)
- [Console.logs](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#console-logs)
- [Naming](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#naming)
- [Variable Naming](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#variable-naming)
- [The issue with generic names](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#the-issue-with-generic-names)
- [Some words to avoid in variable names](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#some-words-to-avoid-in-variable-names)
- [Event handlers](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#event-handlers)
- [Optional Props](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#optional-props)
- [Component as props](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#component-as-props)
- [Prop Drilling: Keep It Minimal](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#prop-drilling-keep-it-minimal)
- [Imports](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#imports)
- [Schema Validation](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#schema-validation)
- [Breaking Changes](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#breaking-changes)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

This document outlines the best practices you should follow when working on the frontend.

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#state-management)  State management

React and Jotai handle state management in the codebase.

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#use-jotai-atoms-to-store-state)  Use Jotai atoms to store state

It’s good practice to create as many atoms as you need to store your state.

It’s better to use extra atoms than trying to be too concise with props drilling.

```
import { createAtomState } from '@/ui/utilities/state/jotai/utils/createAtomState';
import { useAtomState } from '@/ui/utilities/state/jotai/hooks/useAtomState';

export const myAtomState = createAtomState<string>({
  key: 'myAtomState',
  defaultValue: 'default value',
});

export const MyComponent = () => {
  const [myAtom, setMyAtom] = useAtomState(myAtomState);

  return (
    <div>
      <input
        value={myAtom}
        onChange={(e) => setMyAtom(e.target.value)}
      />
    </div>
  );
}
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#do-not-use-useref-to-store-state)  Do not use `useRef` to store state

Avoid using `useRef` to store state.If you want to store state, you should use `useState` or Jotai atoms with `useAtomState`.See [how to manage re-renders](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#managing-re-renders) if you feel like you need `useRef` to prevent some re-renders from happening.

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#managing-re-renders)  Managing re-renders

Re-renders can be hard to manage in React.Here are some rules to follow to avoid unnecessary re-renders.Keep in mind that you can **always** avoid re-renders by understanding their cause.

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#work-at-the-root-level)  Work at the root level

Avoiding re-renders in new features is now made easy by eliminating them at the root level.The `PageChangeEffect` sidecar component contains just one `useEffect` that holds all the logic to execute on a page change.That way you know that there’s just one place that can trigger a re-render.

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#always-think-twice-before-adding-useeffect-in-your-codebase)  Always think twice before adding `useEffect` in your codebase

Re-renders are often caused by unnecessary `useEffect`.You should think whether you need `useEffect`, or if you can move the logic in a event handler function.You’ll find it generally easy to move the logic in a `handleClick` or `handleChange` function.You can also find them in libraries like Apollo: `onCompleted`, `onError`, etc.

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#use-a-sibling-component-to-extract-useeffect-or-data-fetching-logic)  Use a sibling component to extract `useEffect` or data fetching logic

If you feel like you need to add a `useEffect` in your root component, you should consider extracting it in a sidecar component.You can apply the same for data fetching logic, with Apollo hooks.

```
// ❌ Bad, will cause re-renders even if data is not changing,
//    because useEffect needs to be re-evaluated
export const PageComponent = () => {
  const [data, setData] = useAtomState(dataState);
  const [someDependency] = useAtomState(someDependencyState);

  useEffect(() => {
    if(someDependency !== data) {
      setData(someDependency);
    }
  }, [someDependency]);

  return <div>{data}</div>;
};

export const App = () => (
  <PageComponent />
);
```

```
// ✅ Good, will not cause re-renders if data is not changing,
//   because useEffect is re-evaluated in another sibling component
export const PageComponent = () => {
  const [data, setData] = useAtomState(dataState);

  return <div>{data}</div>;
};

export const PageData = () => {
  const [data, setData] = useAtomState(dataState);
  const [someDependency] = useAtomState(someDependencyState);

  useEffect(() => {
    if(someDependency !== data) {
      setData(someDependency);
    }
  }, [someDependency]);

  return <></>;
};

export const App = () => (
  <>
    <PageData />
    <PageComponent />
  </>
);
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#use-atom-family-states-and-selectors)  Use atom family states and selectors

Atom family states and selectors are a great way to avoid re-renders.They are useful when you need to store a list of items.

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#you-shouldn%E2%80%99t-use-react-memo-mycomponent)  You shouldn’t use `React.memo(MyComponent)`

Avoid using `React.memo()` because it does not solve the cause of the re-render, but instead breaks the re-render chain, which can lead to unexpected behavior and make the code very hard to refactor.

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#limit-usecallback-or-usememo-usage)  Limit `useCallback` or `useMemo` usage

They are often not necessary and will make the code harder to read and maintain for a gain of performance that is unnoticeable.

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#console-logs)  Console.logs

`console.log` statements are valuable during development, offering real-time insights into variable values and code flow. But, leaving them in production code can lead to several issues:

1. **Performance**: Excessive logging can affect the runtime performance, especially on client-side applications.
2. **Security**: Logging sensitive data can expose critical information to anyone who inspects the browser’s console.
3. **Cleanliness**: Filling up the console with logs can obscure important warnings or errors that developers or tools need to see.
4. **Professionalism**: End users or clients checking the console and seeing a myriad of log statements might question the code’s quality and polish.

Make sure you remove all `console.logs` before pushing the code to production.

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#naming)  Naming

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#variable-naming)  Variable Naming

Variable names ought to precisely depict the purpose or function of the variable.

#### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#the-issue-with-generic-names)  The issue with generic names

Generic names in programming are not ideal because they lack specificity, leading to ambiguity and reduced code readability. Such names fail to convey the variable or function’s purpose, making it challenging for developers to understand the code’s intent without deeper investigation. This can result in increased debugging time, higher susceptibility to errors, and difficulties in maintenance and collaboration. Meanwhile, descriptive naming makes the code self-explanatory and easier to navigate, enhancing code quality and developer productivity.

```
// ❌ Bad, uses a generic name that doesn't communicate its
//    purpose or content clearly
const [value, setValue] = useState('');
```

```
// ✅ Good, uses a descriptive name
const [email, setEmail] = useState('');
```

#### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#some-words-to-avoid-in-variable-names)  Some words to avoid in variable names

- dummy

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#event-handlers)  Event handlers

Event handler names should start with `handle`, while `on` is a prefix used to name events in components props.

```
// ❌ Bad
const onEmailChange = (val: string) => {
  // ...
};
```

```
// ✅ Good
const handleEmailChange = (val: string) => {
  // ...
};
```

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#optional-props)  Optional Props

Avoid passing the default value for an optional prop.**EXAMPLE**Take the`EmailField` component defined below:

```
type EmailFieldProps = {
  value: string;
  disabled?: boolean;
};

const EmailField = ({ value, disabled = false }: EmailFieldProps) => (
  <TextInput value={value} disabled={disabled} fullWidth />
);
```

**Usage**

```
// ❌ Bad, passing in the same value as the default value adds no value
const Form = () => <EmailField value="username@email.com" disabled={false} />;
```

```
// ✅ Good, assumes the default value
const Form = () => <EmailField value="username@email.com" />;
```

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#component-as-props)  Component as props

Try as much as possible to pass uninstantiated components as props, so children can decide on their own of what props they need to pass.The most common example for that is icon components:

```
const SomeParentComponent = () => <MyComponent Icon={MyIcon} />;

// In MyComponent
const MyComponent = ({ MyIcon }: { MyIcon: IconComponent }) => {
  const theme = useTheme();

  return (
    <div>
      <MyIcon size={theme.icon.size.md}>
    </div>
  )
};
```

For React to understand that the component is a component, you need to use PascalCase, to later instantiate it with `<MyIcon>`

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#prop-drilling-keep-it-minimal)  Prop Drilling: Keep It Minimal

Prop drilling, in the React context, refers to the practice of passing state variables and their setters through many component layers, even if intermediary components don’t use them. While sometimes necessary, excessive prop drilling can lead to:

1. **Decreased Readability**: Tracing where a prop originates or where it’s utilized can become convoluted in a deeply nested component structure.
2. **Maintenance Challenges**: Changes in one component’s prop structure might require adjustments in several components, even if they don’t directly use the prop.
3. **Reduced Component Reusability**: A component receiving a lot of props solely for passing them down becomes less general-purpose and harder to reuse in different contexts.

If you feel that you are using excessive prop drilling, see [state management best practices](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#state-management).

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#imports)  Imports

When importing, opt for the designated aliases rather than specifying complete or relative paths.**The Aliases**

```
{
  alias: {
    "~": path.resolve(__dirname, "src"),
    "@": path.resolve(__dirname, "src/modules"),
    "@testing": path.resolve(__dirname, "src/testing"),
  },
}
```

**Usage**

```
// ❌ Bad, specifies the entire relative path
import {
  CatalogDecorator
} from '../../../../../testing/decorators/CatalogDecorator';
import {
  ComponentDecorator
} from '../../../../../testing/decorators/ComponentDecorator';
```

```
// ✅ Good, utilises the designated aliases
import { CatalogDecorator } from '~/testing/decorators/CatalogDecorator';
import { ComponentDecorator } from 'twenty-ui/testing';
```

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#schema-validation)  Schema Validation

[Zod](https://github.com/colinhacks/zod) is the schema validator for untyped objects:

```
const validationSchema = z
  .object({
    exist: z.boolean(),
    email: z
      .string()
      .email('Email must be a valid email'),
    password: z
      .string()
      .regex(PASSWORD_REGEX, 'Password must contain at least 8 characters'),
  })
  .required();

type Form = z.infer<typeof validationSchema>;
```

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front\\#breaking-changes)  Breaking Changes

Always perform thorough manual testing before proceeding to guarantee that modifications haven’t caused disruptions elsewhere, given that tests have not yet been extensively integrated.

Was this page helpful?

YesNo

Ctrl+I

Assistant

Responses are generated using AI an...(content truncated)

---

## Source: https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands

[Skip to main content](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Frontend Commands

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

- [Useful commands](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands#useful-commands)
- [Starting the app](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands#starting-the-app)
- [Regenerate graphql schema based on API graphql schema](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands#regenerate-graphql-schema-based-on-api-graphql-schema)
- [Lint](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands#lint)
- [Translations](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands#translations)
- [Test](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands#test)
- [Tech Stack](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands#tech-stack)
- [Architecture](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands#architecture)
- [Routing](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands#routing)
- [State Management](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands#state-management)
- [Testing](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands#testing)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands\\#useful-commands)  Useful commands

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands\\#starting-the-app)  Starting the app

```
npx nx start twenty-front
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands\\#regenerate-graphql-schema-based-on-api-graphql-schema)  Regenerate graphql schema based on API graphql schema

```
npx nx run twenty-front:graphql:generate --configuration=metadata
```

OR

```
npx nx run twenty-front:graphql:generate
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands\\#lint)  Lint

```
npx nx run twenty-front:lint # pass --fix to fix lint errors
```

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands\\#translations)  Translations

```
npx nx run twenty-front:lingui:extract
npx nx run twenty-front:lingui:compile
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands\\#test)  Test

```
npx nx run twenty-front:test # run jest tests
npx nx run twenty-front:storybook:serve:dev # run storybook
npx nx run twenty-front:storybook:test # run tests # (needs yarn storybook:serve:dev to be running)
npx nx run twenty-front:storybook:coverage # (needs yarn storybook:serve:dev to be running)
```

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands\\#tech-stack)  Tech Stack

The project has a clean and simple stack, with minimal boilerplate code.**App**

- [React](https://react.dev/)
- [Apollo](https://www.apollographql.com/docs/)
- [GraphQL Codegen](https://the-guild.dev/graphql/codegen)
- [Jotai](https://jotai.org/)
- [TypeScript](https://www.typescriptlang.org/)

**Testing**

- [Jest](https://jestjs.io/)
- [Storybook](https://storybook.js.org/)

**Tooling**

- [Yarn](https://yarnpkg.com/)
- [Craco](https://craco.js.org/docs/)
- [Oxlint](https://oxc.rs/docs/guide/usage/linter.html)

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands\\#architecture)  Architecture

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands\\#routing)  Routing

[React Router](https://reactrouter.com/) handles the routing.To avoid unnecessary [re-renders](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#managing-re-renders) all the routing logic is in a `useEffect` in `PageChangeEffect`.

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands\\#state-management)  State Management

[Jotai](https://jotai.org/) handles state management.See [best practices](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/best-practices-front#state-management) for more information on state management.

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/frontend-commands\\#testing)  Testing

[Jest](https://jestjs.io/) serves as the tool for unit testing while [Storybook](https://storybook.js.org/) is for component testing.Jest is mainly for testing utility functions, and not components themselves.Storybook is for testing the behavior of isolated components, as well as displaying the design system.

Was this page helpful?

YesNo

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys

[Skip to main content](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Hotkeys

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

- [Introduction](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys#introduction)
- [The useScopedHotkeys hook](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys#the-usescopedhotkeys-hook)
- [How to listen for hotkeys in practice?](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys#how-to-listen-for-hotkeys-in-practice)
- [Use cases for hotkeys](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys#use-cases-for-hotkeys)
- [Listening to hotkeys in a page](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys#listening-to-hotkeys-in-a-page)
- [Listening to hotkeys in a modal-type component](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys#listening-to-hotkeys-in-a-modal-type-component)
- [What is a hotkey scope?](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys#what-is-a-hotkey-scope)
- [How is it working internally?](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys#how-is-it-working-internally)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\n## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys\\#introduction)  Introduction

When you need to listen to a hotkey, you would normally use the `onKeyDown` event listener.In `twenty-front` however, you might have conflicts between same hotkeys that are used in different components, mounted at the same time.For example, if you have a page that listens for the Enter key, and a modal that listens for the Enter key, with a Select component inside that modal that listens for the Enter key, you might have a conflict when all are mounted at the same time.\n\n## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys\\#the-usescopedhotkeys-hook)  The `useScopedHotkeys` hook

To handle this problem, we have a custom hook that makes it possible to listen to hotkeys without any conflict.You place it in a component, and it will listen to the hotkeys only when the component is mounted AND when the specified **hotkey scope** is active.\n\n## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys\\#how-to-listen-for-hotkeys-in-practice)  How to listen for hotkeys in practice?

There are two steps involved in setting up hotkey listening :

1. Set the [hotkey scope](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys#what-is-a-hotkey-scope-) that will listen to hotkeys
2. Use the `useScopedHotkeys` hook to listen to hotkeys

Setting up hotkey scopes is required even in simple pages, because other UI elements like left menu or command menu might also listen to hotkeys.\n\n## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys\\#use-cases-for-hotkeys)  Use cases for hotkeys

In general, you’ll have two use cases that require hotkeys :

1. In a page or a component mounted in a page\n2. In a modal-type component that takes the focus due to a user action\n\nThe second use case can happen recursively : a dropdown in a modal for example.\n\n### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys\\#listening-to-hotkeys-in-a-page)  Listening to hotkeys in a page

Example :\n
```\nconst PageListeningEnter = () => {\n  const {\n    setHotkeyScopeAndMemorizePreviousScope,\n    goBackToPreviousHotkeyScope,\n  } = usePreviousHotkeyScope();\n\n  // 1. Set the hotkey scope in a useEffect\n  useEffect(() => {\n    setHotkeyScopeAndMemorizePreviousScope(\n      ExampleHotkeyScopes.ExampleEnterPage,\n    );\n\n    // Revert to the previous hotkey scope when the component is unmounted\n    return () => {\n      goBackToPreviousHotkeyScope();\n    };\n  }, [goBackToPreviousHotkeyScope, setHotkeyScopeAndMemorizePreviousScope]);\n\n  // 2. Use the useScopedHotkeys hook\n  useScopedHotkeys(\n    Key.Enter,\n    () => {\n      // Some logic executed on this page when the user presses Enter\n      // ...\n    },\n    ExampleHotkeyScopes.ExampleEnterPage,\n  );\n\n  return <div>My page that listens for Enter</div>;\n};\n```\n\n### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys\\#listening-to-hotkeys-in-a-modal-type-component)  Listening to hotkeys in a modal-type component

For this example we’ll use a modal component that listens for the Escape key to tell its parent to close it.Here the user interaction is changing the scope.\n\n```\nconst ExamplePageWithModal = () => {\n  const [showModal, setShowModal] = useState(false);\n\n  const {\n    setHotkeyScopeAndMemorizePreviousScope,\n    goBackToPreviousHotkeyScope,\n  } = usePreviousHotkeyScope();\n\n  const handleOpenModalClick = () => {\n    // 1. Set the hotkey scope when user opens the modal\n    setShowModal(true);\n    setHotkeyScopeAndMemorizePreviousScope(\n      ExampleHotkeyScopes.ExampleModal,\n    );\n  };\n\n  const handleModalClose = () => {\n    // 1. Revert to the previous hotkey scope when the modal is closed\n    setShowModal(false);\n    goBackToPreviousHotkeyScope();\n  };\n\n  return <div>\n    <h1>My page with a modal</h1>\n    <button onClick={handleOpenModalClick}>Open modal</button>\n    {showModal && <MyModalComponent onClose={handleModalClose} />}\n  </div>;\n};\n```\n\nThen in the modal component :\n\n```\nconst MyDropdownComponent = ({ onClose }: { onClose: () => void }) => {\n  // 2. Use the useScopedHotkeys hook to listen for Escape.\n  // Note that escape is a common hotkey that could be used by many other components\n  // So it\'s important to use a hotkey scope to avoid conflicts\n  useScopedHotkeys(\n    Key.Escape,\n    () => {\n      onClose()\n    },\n    ExampleHotkeyScopes.ExampleModal,\n  );\n\n  return <div>My modal component</div>;\n};\n```\n\nIt’s important to use this pattern when you’re not sure that just using a useEffect with mount/unmount will be enough to avoid conflicts.Those conflicts can be hard to debug, and it might happen more often than not with useEffects.\n\n## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys\\#what-is-a-hotkey-scope)  What is a hotkey scope?\n\nA hotkey scope is a string that represents a context in which the hotkeys are active. It is generally encoded as an enum.When you change the hotkey scope, the hotkeys that are listening to this scope will be enabled and the hotkeys that are listening to other scopes will be disabled.You can set only one scope at a time.As an example, the hotkey scopes for each page are defined in the `PageHotkeyScope` enum:\n\n```\nexport enum PageHotkeyScope {\n  Settings = \'settings\',\n  CreateWorkspace = \'create-workspace\',\n  SignInUp = \'sign-in-up\',\n  CreateProfile = \'create-profile\',\n  PlanRequired = \'plan-required\',\n  ShowPage = \'show-page\',\n  PersonShowPage = \'person-show-page\',\n  CompanyShowPage = \'company-show-page\',\n  CompaniesPage = \'companies-page\',\n  PeoplePage = \'people-page\',\n  OpportunitiesPage = \'opportunities-page\',\n  ProfilePage = \'profile-page\',\n  WorkspaceMemberPage = \'workspace-member-page\',\n  TaskPage = \'task-page\',\n}\n```\n\nInternally, the currently selected scope is stored in a Jotai atom that is shared across the application :\n\n```\nexport const currentHotkeyScopeState = createState<HotkeyScope>({\n  key: \'currentHotkeyScopeState\',\n  defaultValue: INITIAL_HOTKEYS_SCOPE,\n});\n```\n\nBut this atom should never be handled manually ! We’ll see how to use it in the next section.\n\n## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/hotkeys\\#how-is-it-working-internally)  How is it working internally?\n\nWe made a thin wrapper on top of [react-hotkeys-hook](https://react-hotkeys-hook.vercel.app/docs/intro) that makes it more performant and avoids unnecessary re-renders.We also create a Jotai atom to handle the hotkey scope state and make it available everywhere in the application.\n\nWas this page helpful?\n\nYesNo\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes."

---

## Source: https://docs.twenty.com/developers/contribute/capabilities/frontend-development/storybook

[Skip to main content](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/storybook#content-area)\n\n[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)\n\n[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)\n\nSearch...\n\nNavigation\n\nStorybook\n\nSearch...\n\nCtrl K\n\n##### Overview\n\n- [Developers](https://docs.twenty.com/developers/introduction)\n\n##### Apps\n\n- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)\n- [Architecture](https://docs.twenty.com/developers/extend/apps/building)\n- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)\n- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)\n- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)\n- [Layout](https://docs.twenty.com/developers/extend/apps/layout)\n- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)\n- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)\n- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)\n\n##### API\n\n- [APIs](https://docs.twenty.com/developers/extend/api)\n- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)\n- [OAuth](https://docs.twenty.com/developers/extend/oauth)\n\n##### Self-Host\n\n- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)\n- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)\n- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)\n- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)\n- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)\n\n##### Contribute\n\n- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)\n- [Commands](https://docs.twenty.com/developers/contribute/commands)\n- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)\n\n![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)\n\nEnglish\n\n> ## Documentation Index\n>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\nView our complete component library and documentation in Storybook.[Open Storybook →](https://storybook.twenty.com/)\n\nWas this page helpful?\n\nYesNo\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide

[Skip to main content](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Style Guide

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

- [React](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#react)
- [Use functional components](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#use-functional-components)
- [Props](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#props)
- [Refrain from using React.FC or React.FunctionComponent to define prop types](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#refrain-from-using-react-fc-or-react-functioncomponent-to-define-prop-types)
- [No Single Variable Prop Spreading in JSX Elements](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#no-single-variable-prop-spreading-in-jsx-elements)
- [JavaScript](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#javascript)
- [Use nullish-coalescing operator ??](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#use-nullish-coalescing-operator-)
- [Use optional chaining ?.](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#use-optional-chaining-)
- [TypeScript](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#typescript)
- [Use type instead of interface](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#use-type-instead-of-interface)
- [Use string literals instead of enums](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#use-string-literals-instead-of-enums)
- [GraphQL and internal libraries](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#graphql-and-internal-libraries)
- [Styling](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#styling)
- [Use StyledComponents](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#use-styledcomponents)
- [Theming](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#theming)
- [Units of measurement](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#units-of-measurement)
- [Colors](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#colors)
- [Enforcing No-Type Imports](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#enforcing-no-type-imports)
- [Why No-Type Imports](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#why-no-type-imports)
- [Oxlint Rule](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide#oxlint-rule)

> ## Documentation Index
>
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>
> Use this file to discover all available pages before exploring further.

This document includes the rules to follow when writing code.The goal here is to have a consistent codebase, which is easy to read and easy to maintain.For this, it’s better to be a bit more verbose than to be too concise.Always keep in mind that people read code more often than they write it, especially on an open source project, where anyone can contribute.There are a lot of rules that are not defined here, but that are automatically checked by linters.

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#react)  React

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#use-functional-components)  Use functional components

Always use TSX functional components.Do not use default `import` with `const`, because it’s harder to read and harder to import with code completion.

```
// ❌ Bad, harder to read, harder to import with code completion
const MyComponent = () => {
  return <div>Hello World</div>;
};

export default MyComponent;

// ✅ Good, easy to read, easy to import with code completion
export function MyComponent() {
  return <div>Hello World</div>;
};
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#props)  Props

Create the type of the props and call it `(ComponentName)Props` if there’s no need to export it.Use props destructuring.

```
// ❌ Bad, no type
export const MyComponent = (props) => <div>Hello {props.name}</div>;

// ✅ Good, type
type MyComponentProps = {
  name: string;
};

export const MyComponent = ({ name }: MyComponentProps) => <div>Hello {name}</div>;
```

#### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#refrain-from-using-react-fc-or-react-functioncomponent-to-define-prop-types)  Refrain from using `React.FC` or `React.FunctionComponent` to define prop types

```
/* ❌ - Bad, defines the component type annotations with `FC`
 *    - With `React.FC`, the component implicitly accepts a `children` prop
 *      even if it's not defined in the prop type. This might not always be
 *      desirable, especially if the component doesn't intend to render
 *      children.
 */
const EmailField: React.FC<{
  value: string;
}> = ({ value }) => <TextInput value={value} disabled fullWidth />;
```

```
/* ✅ - Good, a separate type (OwnProps) is explicitly defined for the
 *      component's props
 *    - This method doesn't automatically include the children prop. If
 *      you want to include it, you have to specify it in OwnProps.
 */
type EmailFieldProps = {
  value: string;
};

const EmailField = ({ value }: EmailFieldProps) => (
  <TextInput value={value} disabled fullWidth />
);
```

#### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#no-single-variable-prop-spreading-in-jsx-elements)  No Single Variable Prop Spreading in JSX Elements

Avoid using single variable prop spreading in JSX elements, like `{...props}`. This practice often results in code that is less readable and harder to maintain because it’s unclear which props the component is receiving.

```
/* ❌ - Bad, spreads a single variable prop into the underlying component
 */
const MyComponent = (props: OwnProps) => {
  return <OtherComponent {...props} />;
}
```

```
/* ✅ - Good, Explicitly lists all props
 *    - Enhances readability and maintainability
 */
const MyComponent = ({ prop1, prop2, prop3 }: MyComponentProps) => {
  return <OtherComponent {...{ prop1, prop2, prop3 }} />;
};
```

Rationale:

- At a glance, it’s clearer which props the code passes down, making it easier to understand and maintain.
- It helps to prevent tight coupling between components via their props.
- Linting tools make it easier to identify misspelled or unused props when you list props explicitly.

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#javascript)  JavaScript

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#use-nullish-coalescing-operator-)  Use nullish-coalescing operator `??`

```
// ❌ Bad, can return 'default' even if value is 0 or ''
const value = process.env.MY_VALUE || 'default';

// ✅ Good, will return 'default' only if value is null or undefined
const value = process.env.MY_VALUE ?? 'default';
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#use-optional-chaining-)  Use optional chaining `?.`

```
// ❌ Bad
onClick && onClick();

// ✅ Good
onClick?.();
```

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#typescript)  TypeScript

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#use-type-instead-of-interface)  Use `type` instead of `interface`

Always use `type` instead of `interface`, because they almost always overlap, and `type` is more flexible.

```
// ❌ Bad
interface MyInterface {
  name: string;
}

// ✅ Good
type MyType = {
  name: string;
};
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#use-string-literals-instead-of-enums)  Use string literals instead of enums

[String literals](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#literal-types) are the go-to way to handle enum-like values in TypeScript. They are easier to extend with Pick and Omit, and offer a better developer experience, especially with code completion.You can see why TypeScript recommends avoiding enums [here](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#enums).

```
// ❌ Bad, utilizes an enum
enum Color {
  Red = \"red\",
  Green = \"green\",
  Blue = \"blue\",
}

let color = Color.Red;
```

```
// ✅ Good, utilizes a string literal

let color: \"red\" | \"green\" | \"blue\" = \"red\";
```

#### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#graphql-and-internal-libraries)  GraphQL and internal libraries

You should use enums that GraphQL codegen generates.It’s also better to use an enum when using an internal library, so the internal library doesn’t have to expose a string literal type that is not related to the internal API.Example:

```
const {
  setHotkeyScopeAndMemorizePreviousScope,
  goBackToPreviousHotkeyScope,
} = usePreviousHotkeyScope();

setHotkeyScopeAndMemorizePreviousScope(
  RelationPickerHotkeyScope.RelationPicker,
);
```

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#styling)  Styling

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#use-styledcomponents)  Use StyledComponents

Style the components with [Linaria styled](https://github.com/callstack/linaria).

```
// ❌ Bad
<div className=\"my-class\">Hello World</div>
```

```
// ✅ Good
const StyledTitle = styled.div`
  color: red;
`;
```

Prefix styled components with “Styled” to differentiate them from “real” components.

```
// ❌ Bad
const Title = styled.div`
  color: red;
`;
```

```
// ✅ Good
const StyledTitle = styled.div`
  color: red;
`;
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#theming)  Theming

Utilizing the theme for the majority of component styling is the preferred approach.

#### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#units-of-measurement)  Units of measurement

Avoid using `px` or `rem` values directly within the styled components. The necessary values are generally already defined in the theme, so it’s recommended to make use of the theme for these purposes.

#### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#colors)  Colors

Refrain from introducing new colors; instead, use the existing palette from the theme. Should there be a situation where the palette does not align, please leave a comment so that the team can rectify it.

```
// ❌ Bad, directly specifies style values without utilizing the theme
const StyledButton = styled.button`
  color: #333333;
  font-size: 1rem;
  font-weight: 400;
  margin-left: 4px;
  border-radius: 50px;
`;
```

```
// ✅ Good, utilizes the theme
const StyledButton = styled.button`
  color: ${({ theme }) => theme.font.color.primary};
  font-size: ${({ theme }) => theme.font.size.md};
  font-weight: ${({ theme }) => theme.font.weight.regular};
  margin-left: ${({ theme }) => theme.spacing(1)};
  border-radius:  ${({ theme }) => theme.border.rounded};
`;
```

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#enforcing-no-type-imports)  Enforcing No-Type Imports

Avoid type imports. To enforce this standard, an Oxlint rule checks for and reports any type imports. This helps maintain consistency and readability in the TypeScript code.

```
// ❌ Bad
import { type Meta, type StoryObj } from '@storybook/react';

// ❌ Bad
import type { Meta, StoryObj } from '@storybook/react';

// ✅ Good
import { Meta, StoryObj } from '@storybook/react';
```

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#why-no-type-imports)  Why No-Type Imports

- **Consistency**: By avoiding type imports and using a single approach for both type and value imports, the codebase remains consistent in its module import style.
- **Readability**: No-type imports improve code readability by making it clear when you’re importing values or types. This reduces ambiguity and makes it easier to understand the purpose of imported symbols.
- **Maintainability**: It enhances codebase maintainability because developers can identify and locate type-only imports when reviewing or modifying code.

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide\\#oxlint-rule)  Oxlint Rule

An Oxlint rule, `typescript/consistent-type-imports`, enforces the no-type import standard. This rule will generate errors or warnings for any type import violations.Please note that this rule specifically addresses rare edge cases where unintentional type imports occur. TypeScript itself discourages this practice, as mentioned in the [TypeScript 3.8 release notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-8.html). In most situations, you should not need to use type-only imports.To ensure your code complies with this rule, make sure to run Oxlint as part of your development workflow.

Was this page helpful?

YesNo

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.", "url": "https://docs.twenty.com/developers/contribute/capabilities/frontend-development/style-guide"}))

---

## Source: https://docs.twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma

[Skip to main content](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Work with Figma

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

- [Access](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma#access)
- [Figma structure](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma#figma-structure)
- [Useful Tips](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma#useful-tips)
- [Use the Dev mode](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma#use-the-dev-mode)
- [Use the Prototype](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma#use-the-prototype)
- [Measure distances](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma#measure-distances)
- [Figma extension for VSCode (Recommended)](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma#figma-extension-for-vscode-recommended)
- [Collaboration](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma#collaboration)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

Figma is a collaborative interface design tool that aids in bridging the communication barrier between designers and developers.
This guide explains how you can collaborate with Figma.

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma\\#access)  Access

1. **Access the shared link:** You can access the project’s Figma file [here](https://www.figma.com/file/xt8O9mFeLl46C5InWwoMrN/Twenty).
2. **Sign in:** If you’re not already signed in, Figma will prompt you to do so.
Key features are only available to logged-in users, such as the developer mode and the ability to select a dedicated frame.

You will not be able to collaborate effectively without an account.

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma\\#figma-structure)  Figma structure

On the left sidebar, you can access the different pages of Twenty’s Figma. This is how they’re organized:

- **Components page:** This is the first page. The designer uses it to create and organize the reusable design elements used throughout the design file. For example, buttons, icons, symbols, or any other reusable components. It serves to maintain consistency across the design.
- **Main page:** The second page is the main page, which shows the complete user interface of the project. You can press _**Play**_ to use the full app prototype.
- **Features pages:** The other pages are typically dedicated to features in progress. They contain the design of specific features or modules of the application or website. They are typically still in progress.

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma\\#useful-tips)  Useful Tips

With read-only access, you can’t edit the design, but you can access all features that will be useful to convert the designs into code.

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma\\#use-the-dev-mode)  Use the Dev mode

Figma’s Dev Mode enhances developers’ productivity by providing easy design navigation, effective asset management, efficient communication tools, toolbox integrations, quick code snippets, and key layer information, bridging the gap between design and development. You can learn more about Dev Mode [here](https://www.figma.com/dev-mode/).Switch to the “Developer” mode in the right part of the toolbar to see design specs, copy CSS, and access assets.

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma\\#use-the-prototype)  Use the Prototype

Click on any element on the canvas and press the “Play” button at the top right edge of the interface to access the prototype view. Prototype mode allows you to interact with the design as if it were the final product. It demonstrates the flow between screens and how interface elements like buttons, links, or menus behave when interacted with.

1. **Understanding transitions and animations:** In the Prototype mode, you can view any transitions or animations added by a designer between screens or UI elements, providing clear visual instructions to developers on the intended behavior and style.
2. **Implementation clarification:** A prototype can also help reduce ambiguities. Developers can interact with it to gain a better understanding of the functionality or appearance of particular elements.

For more comprehensive details and guidance on learning the Figma platform, you can visit the official [Figma Documentation](https://help.figma.com/hc/en-us).

### [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma\\#measure-distances)  Measure distances

Select an element, hold `Option` key (Mac) or `Alt` key (Windows), then hover over another element to see the distance between them.

### [​](https://twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma\\#figma-extension-for-vscode-recommended)  Figma extension for VSCode (Recommended)

[Figma for VS Code](https://marketplace.visualstudio.com/items?itemName=figma.figma-vscode-extension)
lets you navigate and inspect design files, collaborate with designers, track changes, and speed up implementation - all without leaving your text editor.
It’s part of our recommended extensions.

## [​](https://docs.twenty.com/developers/contribute/capabilities/frontend-development/work-with-figma\\#collaboration)  Collaboration

1. **Using Comments:** You are welcome to use the comment feature by clicking on the bubble icon in the left part of the toolbar.
2. **Cursor chat:** A nice feature of Figma is the Cursor chat. Just press `;` on Mac and `/` on Windows to send a message if you see someone else using Figma as the same time as you.

Was this page helpful?

YesNo

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.", 

---

## Source: https://docs.twenty.com/developers/contribute/capabilities/local-setup

[Skip to main content](https://docs.twenty.com/developers/contribute/capabilities/local-setup#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Contribute

Local Setup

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

- [Prerequisites](https://docs.twenty.com/developers/contribute/capabilities/local-setup#prerequisites)
- [Step 1: Git Clone](https://docs.twenty.com/developers/contribute/capabilities/local-setup#step-1-git-clone)
- [Step 2: Position yourself at the root](https://docs.twenty.com/developers/contribute/capabilities/local-setup#step-2-position-yourself-at-the-root)
- [Step 3: Set up a PostgreSQL Database](https://docs.twenty.com/developers/contribute/capabilities/local-setup#step-3-set-up-a-postgresql-database)
- [Step 4: Set up a Redis Database (cache)](https://docs.twenty.com/developers/contribute/capabilities/local-setup#step-4-set-up-a-redis-database-cache)
- [Step 5: Set up environment variables](https://docs.twenty.com/developers/contribute/capabilities/local-setup#step-5-set-up-environment-variables)
- [Step 6: Installing dependencies](https://docs.twenty.com/developers/contribute/capabilities/local-setup#step-6-installing-dependencies)
- [Step 7: Running the project](https://docs.twenty.com/developers/contribute/capabilities/local-setup#step-7-running-the-project)
- [Step 8: Use Twenty](https://docs.twenty.com/developers/contribute/capabilities/local-setup#step-8-use-twenty)
- [Troubleshooting](https://docs.twenty.com/developers/contribute/capabilities/local-setup#troubleshooting)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/developers/contribute/capabilities/local-setup\\#prerequisites)  Prerequisites

- Linux and macOS

- Windows (WSL)


Before you can install and use Twenty, make sure you install the following on your computer:

- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Node v24.5.0](https://nodejs.org/en/download)
- [yarn v4](https://yarnpkg.com/getting-started/install)
- [nvm](https://github.com/nvm-sh/nvm/blob/master/README.md)

`npm` won’t work, you should use `yarn` instead. Yarn is now shipped with Node.js, so you don’t need to install it separately.\nYou only have to run `corepack enable` to enable Yarn if you haven’t done it yet.

1. Install WSL
Open PowerShell as Administrator and run:

```
wsl --install
```

You should now see a prompt to restart your computer. If not, restart it manually.Upon restart, a PowerShell window will open and install Ubuntu. This may take up some time.\nYou’ll see a prompt to create a username and password for your Ubuntu installation.

2. Install and configure git

```
sudo apt-get install git

git config --global user.name \"Your Name\"

git config --global user.email \"youremail@domain.com\"
```

3. Install nvm, node.js and yarn

Use `nvm` to install the correct `node` version. The `.nvmrc` ensures all contributors use the same version.

```
sudo apt-get install curl

curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
```

Close and reopen your terminal to use nvm. Then run the following commands.

```

nvm install # installs recommended node version

nvm use # use recommended node version

corepack enable
```

* * *

## [​](https://docs.twenty.com/developers/contribute/capabilities/local-setup\\#step-1-git-clone)  Step 1: Git Clone

In your terminal, run the following command.

- SSH (Recommended)

- HTTPS


If you haven’t already set up SSH keys, you can learn how to do so [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/about-ssh).

```
git clone git@github.com:twentyhq/twenty.git
```

```
git clone https://github.com/twentyhq/twenty.git
```

## [​](https://docs.twenty.com/developers/contribute/capabilities/local-setup\\#step-2-position-yourself-at-the-root)  Step 2: Position yourself at the root

```
cd twenty
```

You should run all commands in the following steps from the root of the project.

## [​](https://docs.twenty.com/developers/contribute/capabilities/local-setup\\#step-3-set-up-a-postgresql-database)  Step 3: Set up a PostgreSQL Database

- Linux

- Mac OS

- Windows (WSL)


**Option 1 (preferred):** To provision your database locally:\nUse the following link to install PostgreSQL on your Linux machine: [PostgreSQL Installation](https://www.postgresql.org/download/linux/)\n
```
  psql postgres -c \"CREATE DATABASE \\\"default\\\";\" -c \"CREATE DATABASE test;\"
```

Note: You might need to add `sudo -u postgres` to the command before `psql` to avoid permission errors.**Option 2:** If you have docker installed:\n
```
  make -C packages/twenty-docker postgres-on-docker
```

**Option 1 (preferred):** To provision your database locally with `brew`:\n
```
  brew install postgresql@16
  export PATH=\"/opt/homebrew/opt/postgresql@16/bin:$PATH\"
  brew services start postgresql@16
  psql postgres -c \"CREATE DATABASE \\\"default\\\";\" -c \"CREATE DATABASE test;\"
```

You can verify if the PostgreSQL server is running by executing:\n
```
  brew services list
```

The installer might not create the `postgres` user by default when installing\nvia Homebrew on macOS. Instead, it creates a PostgreSQL role that matches your macOS\nusername (e.g., “john”).\nTo check and create the `postgres` user if necessary, follow these steps:\n
```
  # Connect to PostgreSQL
  psql postgres
  or\n  psql -U $(whoami) -d postgres
```

Once at the psql prompt (postgres=#), run:\n
```
 # List existing PostgreSQL roles\n \\du
```

You’ll see output similar to:\n
```
 Role name | Attributes  | Member of\n -----------+-------------+-----------\n john      | Superuser   | {}\n```

If you do not see a `postgres` role listed, proceed to the next step.\nCreate the `postgres` role manually:\n
```
 CREATE ROLE postgres WITH SUPERUSER LOGIN;
```

This creates a superuser role named `postgres` with login access.\n
```
Role name | Attributes  | Member of\n-----------+-------------+-----------\npostgres  | Superuser   | {}\njohn      | Superuser   | {}\n```

**Option 2:** If you have docker installed:\n
```
  make -C packages/twenty-docker postgres-on-docker
```

All the following steps are to be run in the WSL terminal (within your virtual machine)**Option 1:** To provision your PostgreSQL locally:\nUse the following link to install PostgreSQL on your Linux virtual machine: [PostgreSQL Installation](https://www.postgresql.org/download/linux/)\n
```
  psql postgres -c \"CREATE DATABASE \\\"default\\\";\" -c \"CREATE DATABASE test;\"
```

Note: You might need to add `sudo -u postgres` to the command before `psql` to avoid permission errors.**Option 2:** If you have docker installed:\nRunning Docker on WSL adds an extra layer of complexity.\nOnly use this option if you are comfortable with the extra steps involved, including turning on [Docker Desktop WSL2](https://docs.docker.com/desktop/wsl).\n
```
  make -C packages/twenty-docker postgres-on-docker
```

You can now access the database at `localhost:5432`.If you used the Docker option above, the default credentials are user `postgres` and password `postgres`. For native PostgreSQL installations, use the credentials and roles configured on your machine.\n
## [​](https://docs.twenty.com/developers/contribute/capabilities/local-setup\\#step-4-set-up-a-redis-database-cache)  Step 4: Set up a Redis Database (cache)\n
Twenty requires a Redis cache to provide the best performance.\n
- Linux

- Mac OS

- Windows (WSL)


**Option 1:** To provision your Redis locally:\nUse the following link to install Redis on your Linux machine: [Redis Installation](https://redis.io/docs/latest/operate/oss_and_stack/install/install-redis/install-redis-on-linux/)**Option 2:** If you have docker installed:\n
```
  make -C packages/twenty-docker redis-on-docker
```

**Option 1 (preferred):** To provision your Redis locally with `brew`:\n
```
brew install redis
```

Start your Redis server:\n
```
brew services start redis
```

**Option 2:** If you have docker installed:\n
```
  make -C packages/twenty-docker redis-on-docker
```

**Option 1:** To provision your Redis locally:\nUse the following link to install Redis on your Linux virtual machine: [Redis Installation](https://redis.io/docs/latest/operate/oss_and_stack/install/install-redis/install-redis-on-linux/)**Option 2:** If you have docker installed:\n
```
  make -C packages/twenty-docker redis-on-docker
```

If you need a client GUI, we recommend [Redis Insight](https://redis.io/insight/) (free version available).\n
## [​](https://docs.twenty.com/developers/contribute/capabilities/local-setup\\#step-5-set-up-environment-variables)  Step 5: Set up environment variables\n
Use environment variables or `.env` files to configure your project. More info [here](https://docs.twenty.com/developers/self-host/capabilities/setup).Copy the `.env.example` files in `/front` and `/server`:\n
```
cp ./packages/twenty-front/.env.example ./packages/twenty-front/.env\ncp ./packages/twenty-server/.env.example ./packages/twenty-server/.env\n```

**Multi-Workspace Mode:** By default, Twenty runs in single-workspace mode where only one workspace can be created. To enable multi-workspace support (useful for testing subdomain-based features), set `IS_MULTIWORKSPACE_ENABLED=true` in your server `.env` file. See [Multi-Workspace Mode](https://docs.twenty.com/developers/self-host/capabilities/setup#multi-workspace-mode) for details.\n
## [​](https://docs.twenty.com/developers/contribute/capabilities/local-setup\\#step-6-installing-dependencies)  Step 6: Installing dependencies\n
To build Twenty server and seed some data into your database, run the following command:\n
```
yarn
```

Note that `npm` or `pnpm` won’t work\n
## [​](https://docs.twenty.com/developers/contribute/capabilities/local-setup\\#step-7-running-the-project)  Step 7: Running the project\n
- Linux

- Mac OS

- Windows (WSL)


Depending on your Linux distribution, Redis server might be started automatically.\nIf not, check the [Redis installation guide](https://redis.io/docs/latest/operate/oss_and_stack/install/install-redis/) for your distro.\n
Redis should already be running. If not, run:\n
```
brew services start redis
```

Depending on your Linux distribution, Redis server might be started automatically.\nIf not, check the [Redis installation guide](https://redis.io/docs/latest/operate/oss_and_stack/install/install-redis/) for your distro.\n
Set up your database with the following command:\n
```
npx nx database:reset twenty-server
```

Start the server, the worker and the frontend services:\n
```
npx nx start twenty-server\nnpx nx worker twenty-server\nnpx nx start twenty-front
```

Alternatively, you can start all services at once:\n
```
npx nx start
```

## [​](https://docs.twenty.com/developers/contribute/capabilities/local-setup\\#step-8-use-twenty)  Step 8: Use Twenty\n
**Frontend**Twenty’s frontend will be running at [http://localhost:3001](http://localhost:3001/).\nYou can log in using the default demo account: `tim@apple.dev` (password: `tim@apple.dev`)**Backend**\n
- Twenty’s server will be up and running at [http://localhost:3000](http://localhost:3000/)\n- The GraphQL API can be accessed at [http://localhost:3000/graphql](http://localhost:3000/graphql)\n- The REST API can be reached at [http://localhost:3000/rest](http://localhost:3000/rest)\n
## [​](https://docs.twenty.com/developers/contribute/capabilities/local-setup\\#troubleshooting)  Troubleshooting\n
If you encounter any problem, check [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting) for solutions.\n
Was this page helpful?\n
YesNo\n
[Troubleshooting\\\\\n\\\\\nPrevious](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting) [Commands\\\\\n\\\\\nNext](https://docs.twenty.com/developers/contribute/commands)\n
Ctrl+I\n
Assistant\n
Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/developers/contribute/commands

[Skip to main content](https://docs.twenty.com/developers/contribute/commands#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Contribute

Commands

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

- [Starting the App](https://docs.twenty.com/developers/contribute/commands#starting-the-app)
- [Database](https://docs.twenty.com/developers/contribute/commands#database)
- [Linting](https://docs.twenty.com/developers/contribute/commands#linting)
- [Type Checking](https://docs.twenty.com/developers/contribute/commands#type-checking)
- [Testing](https://docs.twenty.com/developers/contribute/commands#testing)
- [GraphQL](https://docs.twenty.com/developers/contribute/commands#graphql)
- [Translations](https://docs.twenty.com/developers/contribute/commands#translations)
- [Build](https://docs.twenty.com/developers/contribute/commands#build)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>\n> Use this file to discover all available pages before exploring further.\n
Commands can be run from the repository root using `npx nx`. Use `npx nx run {project}:{command}` for explicit targeting.\n
## [​](https://docs.twenty.com/developers/contribute/commands\\#starting-the-app)  Starting the App\n\n```\nnpx nx start twenty-front          # Frontend dev server (http://localhost:3001)\nnpx nx start twenty-server         # Backend server (http://localhost:3000)\nnpx nx run twenty-server:worker    # Background worker\n```\n
## [​](https://docs.twenty.com/developers/contribute/commands\\#database)  Database\n\n```\nnpx nx database:reset twenty-server                          # Reset and seed database\nnpx nx run twenty-server:database:migrate:prod               # Run migrations\nnpx nx run twenty-server:database:migrate:generate --name <name> --type <fast|slow>  # Generate a migration\n```\n
## [​](https://docs.twenty.com/developers/contribute/commands\\#linting)  Linting\n
```\nnpx nx lint:diff-with-main twenty-front    # Lint changed files (fastest)\nnpx nx lint:diff-with-main twenty-server\nnpx nx lint twenty-front --configuration=fix  # Auto-fix\n```\n
## [​](https://docs.twenty.com/developers/contribute/commands\\#type-checking)  Type Checking\n
```\nnpx nx typecheck twenty-front\nnpx nx typecheck twenty-server\n```\n
## [​](https://docs.twenty.com/developers/contribute/commands\\#testing)  Testing\n
```\n# Frontend\nnpx nx test twenty-front                          # Jest unit tests\nnpx nx storybook:build twenty-front               # Build Storybook\nnpx nx storybook:test twenty-front                # Storybook tests\n\n# Backend\nnpx nx run twenty-server:test:unit                # Unit tests\nnpx nx run twenty-server:test:integration         # Integration tests\nnpx nx run twenty-server:test:integration:with-db-reset  # Integration with DB reset\n\n# Single file (fastest)\nnpx jest path/to/test.test.ts --config=packages/{project}/jest.config.mjs\n```\n
## [​](https://docs.twenty.com/developers/contribute/commands\\#graphql)  GraphQL\n
```\nnpx nx run twenty-front:graphql:generate                        # Regenerate types\nnpx nx run twenty-front:graphql:generate --configuration=metadata  # Metadata schema\n```\n
## [​](https://docs.twenty.com/developers/contribute/commands\\#translations)  Translations\n
```\nnpx nx run twenty-front:lingui:extract   # Extract strings\nnpx nx run twenty-front:lingui:compile   # Compile translations\n```\n
## [​](https://docs.twenty.com/developers/contribute/commands\\#build)  Build\n
```\nnpx nx build twenty-shared   # Must be built first\nnpx nx build twenty-front\nnpx nx build twenty-server\n```\n
Was this page helpful?\n\nYesNo\n\n[Local Setup\\\\\n\\\\\nPrevious](https://docs.twenty.com/developers/contribute/capabilities/local-setup) [Style Guide\\\\\n\\\\\nNext](https://docs.twenty.com/developers/contribute/style-guide)\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/developers/contribute/contribute

[Skip to main content](https://docs.twenty.com/developers/contribute/contribute#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Contribute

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

- [Overview](https://docs.twenty.com/developers/contribute/contribute#overview)
- [Ways to Contribute](https://docs.twenty.com/developers/contribute/contribute#ways-to-contribute)
- [Getting Started](https://docs.twenty.com/developers/contribute/contribute#getting-started)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>\n> Use this file to discover all available pages before exploring further.

![AI](https://mintcdn.com/twenty/JIRRbviz5phT8G2L/images/user-guide/github/github-header.png?fit=max&auto=format&n=JIRRbviz5phT8G2L&q=85&s=7b60b304ddd2fead6c55719cbdd7cd32)

## [​](https://docs.twenty.com/developers/contribute/contribute\\#overview)  Overview

Twenty is open-source and welcomes contributions from the community. Whether you’re fixing bugs, adding features, or improving documentation, your contributions help make Twenty better for everyone.

## [​](https://docs.twenty.com/developers/contribute/contribute\\#ways-to-contribute)  Ways to Contribute

- **Report bugs**: Help identify and document issues
- **Submit features**: Propose and implement new functionality
- **Improve documentation**: Make our docs clearer and more helpful
- **Frontend development**: Work on the React-based UI
- **Backend development**: Contribute to the NestJS server

## [​](https://docs.twenty.com/developers/contribute/contribute\\#getting-started)  Getting Started

[**Bug Reports & Requests** \\\\\n\\\\\nReport issues or request features](https://docs.twenty.com/developers/contribute/capabilities/bug-and-requests)

[**Frontend Development** \\\\\n\\\\\nContribute to the UI](https://docs.twenty.com/developers/contribute/capabilities/frontend-development)

Was this page helpful?

YesNo

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![AI](https://mintcdn.com/twenty/JIRRbviz5phT8G2L/images/user-guide/github/github-header.png?w=840&fit=max&auto=format&n=JIRRbviz5phT8G2L&q=85&s=afe171bb3aabbcca139b41a85c91272e)

---

## Source: https://docs.twenty.com/developers/contribute/style-guide

[Skip to main content](https://docs.twenty.com/developers/contribute/style-guide#content-area)\n\n[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)\n\n[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)\n\nSearch...\n\nNavigation\n\nContribute\n\nStyle Guide\n\nSearch...\n\nCtrl K\n\n##### Overview\n\n- [Developers](https://docs.twenty.com/developers/introduction)\n\n##### Apps\n\n- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)\n- [Architecture](https://docs.twenty.com/developers/extend/apps/building)\n- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)\n- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)\n- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)\n- [Layout](https://docs.twenty.com/developers/extend/apps/layout)\n- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)\n- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)\n- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)\n\n##### API\n\n- [APIs](https://docs.twenty.com/developers/extend/api)\n- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)\n- [OAuth](https://docs.twenty.com/developers/extend/oauth)\n\n##### Self-Host\n\n- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)\n- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)\n- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)\n- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)\n- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)\n\n##### Contribute\n\n- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)\n- [Commands](https://docs.twenty.com/developers/contribute/commands)\n- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)\n\n![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)\n\nEnglish\n\nOn this page\n\n- [React](https://docs.twenty.com/developers/contribute/style-guide#react)\n- [Functional components only](https://docs.twenty.com/developers/contribute/style-guide#functional-components-only)\n- [Props](https://docs.twenty.com/developers/contribute/style-guide#props)\n- [No single-variable prop spreading](https://docs.twenty.com/developers/contribute/style-guide#no-single-variable-prop-spreading)\n- [State Management](https://docs.twenty.com/developers/contribute/style-guide#state-management)\n- [Jotai atoms for global state](https://docs.twenty.com/developers/contribute/style-guide#jotai-atoms-for-global-state)\n- [Avoid unnecessary re-renders](https://docs.twenty.com/developers/contribute/style-guide#avoid-unnecessary-re-renders)\n- [TypeScript](https://docs.twenty.com/developers/contribute/style-guide#typescript)\n- [JavaScript](https://docs.twenty.com/developers/contribute/style-guide#javascript)\n- [Naming](https://docs.twenty.com/developers/contribute/style-guide#naming)\n- [Styling](https://docs.twenty.com/developers/contribute/style-guide#styling)\n- [Imports](https://docs.twenty.com/developers/contribute/style-guide#imports)\n- [Folder Structure](https://docs.twenty.com/developers/contribute/style-guide#folder-structure)\n\n> ## Documentation Index\n>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\n## [​](https://docs.twenty.com/developers/contribute/style-guide\\#react)  React\n\n### [​](https://docs.twenty.com/developers/contribute/style-guide\\#functional-components-only)  Functional components only\n\nAlways use TSX functional components with named exports.\n\n```\n// ❌ Bad\nconst MyComponent = () => {\n  return <div>Hello World</div>;\n};\nexport default MyComponent;\n\n// ✅ Good\nexport function MyComponent() {\n  return <div>Hello World</div>;\n};\n```\n\n### [​](https://docs.twenty.com/developers/contribute/style-guide\\#props)  Props\n\nCreate a type named `{ComponentName}Props`. Use destructuring. Don’t use `React.FC`.\n\n```\ntype MyComponentProps = {\n  name: string;\n};\n\nexport const MyComponent = ({ name }: MyComponentProps) => <div>Hello {name}</div>;\n```\n\n### [​](https://docs.twenty.com/developers/contribute/style-guide\\#no-single-variable-prop-spreading)  No single-variable prop spreading\n\n```\n// ❌ Bad\nconst MyComponent = (props: MyComponentProps) => <Other {...props} />;\n\n// ✅ Good\nconst MyComponent = ({ prop1, prop2 }: MyComponentProps) => <Other {...{ prop1, prop2 }} />;\n```\n\n## [​](https://docs.twenty.com/developers/contribute/style-guide\\#state-management)  State Management\n\n### [​](https://docs.twenty.com/developers/contribute/style-guide\\#jotai-atoms-for-global-state)  Jotai atoms for global state\n\n```\nimport { createAtomState } from \'@/ui/utilities/state/jotai/utils/createAtomState\';\nimport { useAtomState } from \'@/ui/utilities/state/jotai/hooks/useAtomState\';\n\nexport const myAtomState = createAtomState<string>({\n  key: \'myAtomState\',\n  defaultValue: \'default value\',\n});\n```\n\n- Prefer atoms over prop drilling\n- Don’t use `useRef` for state — use `useState` or atoms\n- Use atom families and selectors for lists\n\n### [​](https://docs.twenty.com/developers/contribute/style-guide\\#avoid-unnecessary-re-renders)  Avoid unnecessary re-renders\n\n- Extract `useEffect` and data fetching into sibling sidecar components\n- Prefer event handlers (`handleClick`, `handleChange`) over `useEffect`\n- Don’t use `React.memo()` — fix the root cause instead\n- Limit `useCallback` / `useMemo` usage\n\n```\n// ❌ Bad — useEffect in the same component causes re-renders\nexport const Page = () => {\n  const [data, setData] = useAtomState(dataState);\n  const [dep] = useAtomState(depState);\n  useEffect(() => { setData(dep); }, [dep]);\n  return <div>{data}</div>;\n};\n\n// ✅ Good — extract into sibling\nexport const PageData = () => {\n  const [data, setData] = useAtomState(dataState);\n  const [dep] = useAtomState(depState);\n  useEffect(() => { setData(dep); }, [dep]);\n  return <></>;\n};\nexport const Page = () => {\n  const [data] = useAtomState(dataState);\n  return <div>{data}</div>;\n};\n```\n\n## [​](https://docs.twenty.com/developers/contribute/style-guide\\#typescript)  TypeScript\n\n- **`type` over `interface`** — more flexible, easier to compose\n- **String literals over enums** — except for GraphQL codegen enums and internal library APIs\n- **No `any`** — strict TypeScript enforced\n- **No type imports** — use regular imports (enforced by Oxlint `typescript/consistent-type-imports`)\n- **Use [Zod](https://github.com/colinhacks/zod)** for runtime validation of untyped objects\n\n## [​](https://docs.twenty.com/developers/contribute/style-guide\\#javascript)  JavaScript\n\n```\n// Use nullish-coalescing (??) instead of ||\nconst value = process.env.MY_VALUE ?? \'default\';\n\n// Use optional chaining\nonClick?.();\n```\n\n## [​](https://docs.twenty.com/developers/contribute/style-guide\\#naming)  Naming\n\n- **Variables**: camelCase, descriptive (`email` not `value`, `fieldMetadata` not `fm`)\n- **Constants**: SCREAMING\\_SNAKE\\_CASE\n- **Types/Classes**: PascalCase\n- **Files/directories**: kebab-case (`.component.tsx`, `.service.ts`, `.entity.ts`)\n- **Event handlers**: `handleClick` (not `onClick` for the handler function)\n- **Component props**: prefix with component name (`ButtonProps`)\n- **Styled components**: prefix with `Styled` (`StyledTitle`)\n\n## [​](https://docs.twenty.com/developers/contribute/style-guide\\#styling)  Styling\n\nUse [Linaria](https://github.com/callstack/linaria) styled components. Use theme values — avoid hardcoded `px`, `rem`, or colors.\n\n```\n// ❌ Bad\nconst StyledButton = styled.button`\n  color: #333333;\n  font-size: 1rem;\n  margin-left: 4px;\n`;\n\n// ✅ Good\nconst StyledButton = styled.button`\n  color: ${({ theme }) => theme.font.color.primary};\n  font-size: ${({ theme }) => theme.font.size.md};\n  margin-left: ${({ theme }) => theme.spacing(1)};\n`;\n```\n\n## [​](https://docs.twenty.com/developers/contribute/style-guide\\#imports)  Imports\n\nUse aliases instead of relative paths:\n\n```\n// ❌ Bad\nimport { Foo } from \'../../../../../testing/decorators/Foo\';\n\n// ✅ Good\nimport { Foo } from \'~/testing/decorators/Foo\';\nimport { Bar } from \'@/modules/bar/components/Bar\';\n```\n\n## [​](https://docs.twenty.com/developers/contribute/style-guide\\#folder-structure)  Folder Structure\n\n```\nfront\n└── modules/         # Feature modules\n│   └── module1/\n│       ├── components/\n│       ├── constants/\n│       ├── contexts/\n│       ├── graphql/  (fragments, queries, mutations)\n│       ├── hooks/\n│       ├── states/   (atoms, selectors)\n│       ├── types/\n│       └── utils/\n└── pages/           # Route-level components\n└── ui/              # Reusable UI components (display, input, feedback, ...)\n```\n\n- Modules can import from other modules, but `ui/` should stay dependency-free\n- Use `internal/` subfolders for module-private code\n- Components under 300 lines, services under 500 lines\n\nWas this page helpful?\n\nYesNo\n\n[Commands\\\\\n\\\\\nPrevious](https://docs.twenty.com/developers/contribute/commands)\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes."

---

