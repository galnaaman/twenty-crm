# Twenty CRM - Data Model

## Table of Contents
- Standard objects (People, Companies, Opportunities, etc.)
- Custom objects (creation, management)
- Fields (types, management)
- Relation fields (one-to-many, many-to-many)
- Customizing the data model

## Source: https://docs.twenty.com/user-guide/data-model/capabilities/fields

[Skip to main content](https://docs.twenty.com/user-guide/data-model/capabilities/fields#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Reference

Fields

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference



  - [Objects](https://docs.twenty.com/user-guide/data-model/capabilities/objects)
  - [Fields](https://docs.twenty.com/user-guide/data-model/capabilities/fields)
  - [Relation Fields](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields)
- How-Tos


##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference

- How-Tos


##### Calendar & Emails

- [Calendar & Emails](https://docs.twenty.com/user-guide/calendar-emails/overview)
- Reference

- How-Tos


##### Workflows

- [Workflows](https://docs.twenty.com/user-guide/workflows/overview)
- Reference

- How-Tos


##### AI

- [AI](https://docs.twenty.com/user-guide/ai/overview)
- Reference

- How-Tos


##### Layout

- [Layout](https://docs.twenty.com/user-guide/layout/overview)
- Reference

- How-Tos


##### Dashboards

- [Dashboards](https://docs.twenty.com/user-guide/dashboards/overview)
- Reference

- How-Tos


##### Permissions & Access

- [Permissions & Access](https://docs.twenty.com/user-guide/permissions-access/overview)
- Reference

- How-Tos


##### Billing

- [Billing](https://docs.twenty.com/user-guide/billing/overview)
- Reference

- How-Tos


##### Settings

- [Settings](https://docs.twenty.com/user-guide/settings/overview)
- Reference

- How-Tos


![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

On this page

- [About Fields](https://docs.twenty.com/user-guide/data-model/capabilities/fields#about-fields)
- [Standard Fields](https://docs.twenty.com/user-guide/data-model/capabilities/fields#standard-fields)
- [Custom Fields](https://docs.twenty.com/user-guide/data-model/capabilities/fields#custom-fields)
- [Field Types](https://docs.twenty.com/user-guide/data-model/capabilities/fields#field-types)
- [Create a Custom Field](https://docs.twenty.com/user-guide/data-model/capabilities/fields#create-a-custom-field)
- [Deactivate a Field](https://docs.twenty.com/user-guide/data-model/capabilities/fields#deactivate-a-field)
- [Make Fields Unique](https://docs.twenty.com/user-guide/data-model/capabilities/fields#make-fields-unique)
- [Field Configuration Best Practices](https://docs.twenty.com/user-guide/data-model/capabilities/fields#field-configuration-best-practices)
- [Naming Conventions and Limitations](https://docs.twenty.com/user-guide/data-model/capabilities/fields#naming-conventions-and-limitations)
- [Currency and Phone Fields](https://docs.twenty.com/user-guide/data-model/capabilities/fields#currency-and-phone-fields)
- [Select Fields](https://docs.twenty.com/user-guide/data-model/capabilities/fields#select-fields)
- [Record Text Fields](https://docs.twenty.com/user-guide/data-model/capabilities/fields#record-text-fields)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/data-model/capabilities/fields\\#about-fields)  About Fields

Fields are like columns in a spreadsheet. They store different types of data like text, numbers, or dates. Fields can be standard (built-in) or custom (the ones you create).

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/fields\\#standard-fields)  Standard Fields

Standard fields come built-in with Twenty to handle common business needs.For example, `First Name` and `Last Name` are standard fields in the `People` object. They store text data for individual names.You cannot delete standard fields, but you can deactivate them if you don’t need them.You can also customize the options of the standard `SELECT` type fields, for example the options for the `Stage` on Opportunities.![](https://mintcdn.com/twenty/JIRRbviz5phT8G2L/images/user-guide/fields/standard-fields.png?fit=max&auto=format&n=JIRRbviz5phT8G2L&q=85&s=5741af255052b4b1ee935bff2064bf90)

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/fields\\#custom-fields)  Custom Fields

Custom fields can be added to any object. You can store text, numbers, dates, dropdown selections, and more. Use custom fields to track information that’s specific to your business.For instance, a custom field for SpaceX could be `Rocket Active Status`, indicating if a rocket is operational.![](https://mintcdn.com/twenty/JIRRbviz5phT8G2L/images/user-guide/fields/custom-fields.png?fit=max&auto=format&n=JIRRbviz5phT8G2L&q=85&s=517a43935d9f9ff14ab32927b206ea41)

## [​](https://docs.twenty.com/user-guide/data-model/capabilities/fields\\#field-types)  Field Types

Twenty supports various field types:

| Type | Description | Example |
| --- | --- | --- |
| Address | Structured address with street, city, state, country, postal code | Office Address |
| Array | List of text values | Tags |
| Boolean | True/false checkbox | Is Active |
| Currency | Monetary value with currency code | Deal Amount (USD) |
| Date | Date values | Close Date |
| Date & Time | Date with time | Meeting Time |
| Domain | Website domain (used for Companies) | acme.com |
| Email | Email addresses (with primary + additional) | Contact Email |
| JSON | Structured JSON data | Custom metadata |
| Links | URLs with labels (primary + secondary) | Website, LinkedIn |
| Long Text | Multi-line text | Description, Notes |
| Multi-Select | Multiple choices from a predefined list | Tags, Categories |
| Number | Numeric values (integers or decimals) | Quantity, Score |
| Phone | Phone numbers with country code | Work Phone |
| Rating | Star rating (1-5) | Priority, Score |
| Relation | Links to records in other objects | Company → People |
| Select | Single choice from a predefined list | Stage, Status |
| Text | Single line of text | Name, Title |

## [​](https://docs.twenty.com/user-guide/data-model/capabilities/fields\\#create-a-custom-field)  Create a Custom Field

To add a custom field to any object, follow these steps:

1. Go to `Settings` in the left sidebar.
2. Go to `Data Model`, then select the object you wish to customize.
3. Proceed by clicking on `Add Field`.
4. Choose a field name and type that suits your requirements. Consider adding a field description for better understanding.

Your newly created field is now available within the application’s fields. To display it on a specific view, click on the options menu, then select `Fields`.

create-custom-field from Thomas Colas des Francs on Vimeo

![video thumbnail](https://i.vimeocdn.com/video/1822600693-3bfed4faa801641485a4e78901aba12134361f31d7af65790ed2b624b8c77cc0-d?mw=80&q=85)

Playing in picture-in-Picture

Pause

Settings

SpeedNormal

Picture-in-Picture

**Quick way:** Click the **+** button at the top right of any object table, then select `Customize fields`. This takes you directly to the Data Model settings.![](https://mintcdn.com/twenty/JIRRbviz5phT8G2L/images/user-guide/fields/quick-new-field.png?fit=max&auto=format&n=JIRRbviz5phT8G2L&q=85&s=e15093ad2a3e746c0dbe688135bc1790)

## [​](https://docs.twenty.com/user-guide/data-model/capabilities/fields\\#deactivate-a-field)  Deactivate a Field

You can deactivate a field to hide it from the app without losing your data. Think of it as hiding the field rather than deleting it.Here’s how you can do it:

1. Find the field you want to deactivate in your object settings.
2. Click the three dots `⋮` next to the field to open the menu.
3. Select `Deactivate` from the dropdown.

![](https://mintcdn.com/twenty/JIRRbviz5phT8G2L/images/user-guide/fields/deactivate-field.png?fit=max&auto=format&n=JIRRbviz5phT8G2L&q=85&s=c846ffa5fc15a19acbbde969fe920a55)What happens when you deactivate a field?

1. **In the app:** The field disappears and you can’t add new values to it.
2. **Existing relationships:** If it’s a relation field, existing connections stay but you can’t create new ones.
3. **API access:** You can still access the field and its data through the API.

You can reactivate Standard and Custom Fields or have the option to permanently delete them.

## [​](https://docs.twenty.com/user-guide/data-model/capabilities/fields\\#make-fields-unique)  Make Fields Unique

Make a field unique to ensure distinct records cannot have the same value. For example, email addresses are unique for each person.If you get an error when setting uniqueness, check for duplicate values in your data (including deleted records).

## [​](https://twenty.com/user-guide/data-model/capabilities/fields\\#field-configuration-best-practices)  Field Configuration Best Practices

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/fields\\#naming-conventions-and-limitations)  Naming Conventions and Limitations

- **Singular and plural named must be distinct**: Our GraphQL API needs distinct names for mutations
- **Protected field names**: some names are reserved for system usage (e.g., `Type`, `Application`)

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/fields\\#currency-and-phone-fields)  Currency and Phone Fields

- **Default currency**: can be configured via the data model
- **Default country codes**: can be configured for phone fields via the data model

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/fields\\#select-fields)  Select Fields

- **A default option can be selected** for each Select field

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/fields\\#record-text-fields)  Record Text Fields

- **Each object has one main display field**: This field appears in the leftmost column and represents the record when linked to other objects. It must be a text field. For example, People uses `Name` as the main field, so when you link a person to a company, you’ll see their name in the company’s view.

Was this page helpful?

YesNo

[Objects\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-model/capabilities/objects) [Relation Fields\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![](https://mintcdn.com/twenty/JIRRbviz5phT8G2L/images/user-guide/fields/standard-fields.png?w=840&fit=max&auto=format&n=JIRRbviz5phT8G2L&q=85&s=bae88a2255ac92c168de33546baeaa17)

![](https://mintcdn.com/twenty/JIRRbviz5phT8G2L/images/user-guide/fields/custom-fields.png?w=840&fit=max&auto=format&n=JIRRbviz5phT8G2L&q=85&s=ef68b850ed00108c8efbd5e8cf9757cf)

![](https://mintcdn.com/twenty/JIRRbviz5phT8G2L/images/user-guide/fields/quick-new-field.png?w=840&fit=max&auto=format&n=JIRRbviz5phT8G2L&q=85&s=8a3ad53bf9a414d12f419e30377e1fa8)

![](https://mintcdn.com/twenty/JIRRbviz5phT8G2L/images/user-guide/fields/deactivate-field.png?w=840&fit=max&auto=format&n=JIRRbviz5phT8G2L&q=85&s=17acf731795b62d8eaf03ce1cd940c60)

---

## Source: https://docs.twenty.com/user-guide/data-model/capabilities/objects

[Skip to main content](https://docs.twenty.com/user-guide/data-model/capabilities/objects#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Reference

Objects

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference



  - [Objects](https://docs.twenty.com/user-guide/data-model/capabilities/objects)
  - [Fields](https://docs.twenty.com/user-guide/data-model/capabilities/fields)
  - [Relation Fields](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields)
- How-Tos


##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference

- How-Tos


##### Calendar & Emails

- [Calendar & Emails](https://docs.twenty.com/user-guide/calendar-emails/overview)
- Reference

- How-Tos


##### Workflows

- [Workflows](https://docs.twenty.com/user-guide/workflows/overview)
- Reference

- How-Tos


##### AI

- [AI](https://docs.twenty.com/user-guide/ai/overview)
- Reference

- How-Tos


##### Layout

- [Layout](https://docs.twenty.com/user-guide/layout/overview)
- Reference

- How-Tos


##### Dashboards

- [Dashboards](https://docs.twenty.com/user-guide/dashboards/overview)
- Reference

- How-Tos


##### Permissions & Access

- [Permissions & Access](https://docs.twenty.com/user-guide/permissions-access/overview)
- Reference

- How-Tos


##### Billing

- [Billing](https://docs.twenty.com/user-guide/billing/overview)
- Reference

- How-Tos


##### Settings

- [Settings](https://docs.twenty.com/user-guide/settings/overview)
- Reference

- How-Tos


![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

On this page

- [Standard Objects](https://docs.twenty.com/user-guide/data-model/capabilities/objects#standard-objects)
- [People](https://docs.twenty.com/user-guide/data-model/capabilities/objects#people)
- [Company](https://docs.twenty.com/user-guide/data-model/capabilities/objects#company)
- [Opportunities](https://docs.twenty.com/user-guide/data-model/capabilities/objects#opportunities)
- [Notes](https://docs.twenty.com/user-guide/data-model/capabilities/objects#notes)
- [Tasks](https://docs.twenty.com/user-guide/data-model/capabilities/objects#tasks)
- [Custom Objects](https://docs.twenty.com/user-guide/data-model/capabilities/objects#custom-objects)
- [Creating a New Custom Object](https://docs.twenty.com/user-guide/data-model/capabilities/objects#creating-a-new-custom-object)
- [Managing Objects](https://docs.twenty.com/user-guide/data-model/capabilities/objects#managing-objects)
- [Deactivating Objects](https://docs.twenty.com/user-guide/data-model/capabilities/objects#deactivating-objects)
- [Reactivating Objects](https://docs.twenty.com/user-guide/data-model/capabilities/objects#reactivating-objects)
- [Best Practices](https://docs.twenty.com/user-guide/data-model/capabilities/objects#best-practices)
- [When to Create Custom Objects](https://docs.twenty.com/user-guide/data-model/capabilities/objects#when-to-create-custom-objects)
- [When to Use Fields Instead](https://docs.twenty.com/user-guide/data-model/capabilities/objects#when-to-use-fields-instead)
- [Object Naming](https://docs.twenty.com/user-guide/data-model/capabilities/objects#object-naming)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>\n> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/data-model/capabilities/objects\\#standard-objects)  Standard Objects

Standard objects are predefined entities in your workspace to help you get started. They’re part of a shared data model accessible to all users of Twenty. You can use them as-is, customize them or deactivate them![](https://mintcdn.com/twenty/GMeQVDsw5ST_LXpE/images/user-guide/objects/standard-objects.png?fit=max&auto=format&n=GMeQVDsw5ST_LXpE&q=85&s=65ed435ef2ce8b4fa3e55e3d6b7226aa)

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/objects\\#people)  People

The `People` object stores your contacts. It includes contact details and interaction history, so you can see all your customer interactions in one place.

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/objects\\#company)  Company

The `Companies` object stores your business accounts. It includes details like industry, size and location. Companies connect to both `People` and `Opportunities` objects.

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/objects\\#opportunities)  Opportunities

The `Opportunities` object stores deal-related data. It tracks the progression of potential sales, from prospecting to closure, recording stages, deal sizes, associated account, and expected close date. You can view your sales pipeline in a kanban layout.

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/objects\\#notes)  Notes

The `Notes` object stores free-form notes that can be attached to People, Companies, Opportunities, and other records. Use notes to capture meeting summaries, important details, or any contextual information.

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/objects\\#tasks)  Tasks

The `Tasks` object stores to-dos and action items. Tasks can be linked to People, Companies, Opportunities, and other records. Track due dates, assignees, and completion status to stay on top of your follow-ups.

## [​](https://docs.twenty.com/user-guide/data-model/capabilities/objects\\#custom-objects)  Custom Objects

Custom objects let you store information that’s unique to your organization and that standard objects can’t handle. For example, if you’re SpaceX, you may want to create a custom object for Rockets and Launches![](https://mintcdn.com/twenty/GMeQVDsw5ST_LXpE/images/user-guide/objects/custom-objects.png?fit=max&auto=format&n=GMeQVDsw5ST_LXpE&q=85&s=65c258b33453dcfb3374da7a6f6dfbfb)

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/objects\\#creating-a-new-custom-object)  Creating a New Custom Object

To create a new custom object:

1. Go to Settings in the sidebar on the left.
2. Under Workspace, go to Data model. Here you’ll be able to see an overview of all your existing Standard and Custom objects (both active and disabled).

Go to data model from Thomas Colas des Francs on Vimeo

![video thumbnail](https://i.vimeocdn.com/video/1820425868-18db91ded647c7650e11d8d6444f55552c798039d0e3e71699b26492d1dbb50d-d?mw=80&q=85)

Playing in picture-in-Picture

Pause

Settings

SpeedNormal

Picture-in-Picture

3. Click on `+ New object` at the top. Enter the name (both singular and plural), choose an icon, and add a description for your custom object and hit Save (at the top right). Using Listing as an example of custom object, the singular would be “listing” and the plural would be “listings” along with a description like “Listings that hosts created to showcase their property.”
4. Your custom object is now created and will appear in your sidebar. You can start adding records to it right away.

## [​](https://docs.twenty.com/user-guide/data-model/capabilities/objects\\#managing-objects)  Managing Objects

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/objects\\#deactivating-objects)  Deactivating Objects

If you don’t need a standard or custom object:

1. Go to Settings → Data Model
2. Find the object you want to deactivate
3. Click the toggle to deactivate it
4. The object will be hidden from your workspace but data is preserved

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/objects\\#reactivating-objects)  Reactivating Objects

To bring back a deactivated object:

1. Go to Settings → Data Model
2. Look for deactivated objects (they’ll be grayed out)
3. Click the toggle to reactivate it
4. The object and all its data will be restored

## [​](https://docs.twenty.com/user-guide/data-model/capabilities/objects\\#best-practices)  Best Practices

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/objects\\#when-to-create-custom-objects)  When to Create Custom Objects

- **Unique business entities**: Things specific to your industry or process
- **Complex relationships**: When you need to track connections between multiple entities
- **Scalable data**: When you might have many instances of something

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/objects\\#when-to-use-fields-instead)  When to Use Fields Instead

- **Simple attributes**: Properties that describe existing objects
- **Categories or labels**: Ways to classify existing records
- **Single values**: Information that doesn’t need its own lifecycle

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/objects\\#object-naming)  Object Naming

- **Use clear, descriptive names**: Make it obvious what the object represents
- **Follow conventions**: Use singular for the object name, plural for the collection
- **Consider your team**: Choose names everyone will understand

Was this page helpful?

YesNo

[Data Model\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-model/overview) [Fields\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-model/capabilities/fields)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![](https://mintcdn.com/twenty/GMeQVDsw5ST_LXpE/images/user-guide/objects/standard-objects.png?w=840&fit=max&auto=format&n=GMeQVDsw5ST_LXpE&q=85&s=48bfdaf39d7de87ab8192939fdb6e2e3)

![](https://mintcdn.com/twenty/GMeQVDsw5ST_LXpE/images/user-guide/objects/custom-objects.png?w=840&fit=max&auto=format&n=GMeQVDsw5ST_LXpE&q=85&s=1307f778833a2657af1cbecd3b8cfcbb)

---

## Source: https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields

[Skip to main content](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Reference

Relation Fields

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference



  - [Objects](https://docs.twenty.com/user-guide/data-model/capabilities/objects)
  - [Fields](https://docs.twenty.com/user-guide/data-model/capabilities/fields)
  - [Relation Fields](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields)
- How-Tos


##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference

- How-Tos


##### Calendar & Emails

- [Calendar & Emails](https://docs.twenty.com/user-guide/calendar-emails/overview)
- Reference

- How-Tos


##### Workflows

- [Workflows](https://docs.twenty.com/user-guide/workflows/overview)
- Reference

- How-Tos


##### AI

- [AI](https://docs.twenty.com/user-guide/ai/overview)
- Reference

- How-Tos


##### Layout

- [Layout](https://docs.twenty.com/user-guide/layout/overview)
- Reference

- How-Tos


##### Dashboards

- [Dashboards](https://docs.twenty.com/user-guide/dashboards/overview)
- Reference

- How-Tos


##### Permissions & Access

- [Permissions & Access](https://docs.twenty.com/user-guide/permissions-access/overview)
- Reference

- How-Tos


##### Billing

- [Billing](https://docs.twenty.com/user-guide/billing/overview)
- Reference

- How-Tos


##### Settings

- [Settings](https://docs.twenty.com/user-guide/settings/overview)
- Reference

- How-Tos


![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

On this page

- [Types of Relations](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields#types-of-relations)
- [One-to-Many](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields#one-to-many)
- [Many-to-One](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields#many-to-one)
- [Relations to Multiple Object Types](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields#relations-to-multiple-object-types)
- [Many-to-Many](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields#many-to-many)
- [Creating a Relation Field](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields#creating-a-relation-field)
- [Standard Relations](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields#standard-relations)
- [Best Practices](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields#best-practices)
- [Planning Relations](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields#planning-relations)
- [Naming Relations](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields#naming-relations)
- [Performance](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields#performance)
- [Limitations](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields#limitations)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>\n> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields\\#types-of-relations)  Types of Relations

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields\\#one-to-many)  One-to-Many

One record in Object A can be linked to many records in Object B.**Example:** One Company can have many People (employees).

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields\\#many-to-one)  Many-to-One

Many records in Object A can be linked to one record in Object B.**Example:** Many People can belong to one Company.

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields\\#relations-to-multiple-object-types)  Relations to Multiple Object Types

Some objects can link to multiple object types on one side of the relation.**Example:** A Note can be attached to one Person AND one Company AND one Opportunity simultaneously. The Note is on the “many” side, connecting to multiple “one” sides.![](https://mintcdn.com/twenty/AQ1W4XyQKmjRfm_f/images/user-guide/fields/many-to-one-morph.png?fit=max&auto=format&n=AQ1W4XyQKmjRfm_f&q=85&s=b64f7b0288740f0588f2be4638aaa372)Similarly, a Project (on the “one” side) could receive links from multiple People, multiple Companies, and multiple Notes.![](https://mintcdn.com/twenty/AQ1W4XyQKmjRfm_f/images/user-guide/fields/one-to-many-morph.png?fit=max&auto=format&n=AQ1W4XyQKmjRfm_f&q=85&s=e6e17b379834f678c675ed37956a2f6e)

**Import/Export limitation**: Relations pointing to multiple object types are not yet supported for CSV import/export. This is on our roadmap.

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields\\#many-to-many)  Many-to-Many

Many records in Object A can be linked to many records in Object B.**Example:** Many People can be linked to many Projects, and vice versa.Many-to-many relations use a **junction object** pattern: an intermediate object that connects both sides. With the junction relation feature, Twenty displays the final linked records directly, hiding the intermediate object from the UI.![](https://mintlify.s3.us-west-1.amazonaws.com/twenty/images/user-guide/fields/junction-relation-diagram.png)

**Lab Feature**: Junction relations must be enabled at **Settings → Updates → Lab** before use.

See [How to Create Many-to-Many Relations](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations) for a complete step-by-step guide.

## [​](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields\\#creating-a-relation-field)  Creating a Relation Field

1. Go to **Settings → Data Model**
2. Select the object where you want to add the relation
3. Click **\\+ Add Field**
4. Select **Relation** as the field type
5. Choose the target object(s) to relate to
6. Configure the relation settings:
   - **Field name on source object**: The name of the relation field on the object you’re editing
   - **Field name on destination object**: The name of the relation field that will appear on the target object
   - Relation type (one-to-many, many-to-one)
7. Click **Save**

## [​](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields\\#standard-relations)  Standard Relations

Twenty comes with pre-built relations between standard objects:

| From Object | To Object | Relation Type |
| --- | --- | --- |
| People | Companies | Many-to-One |
| Opportunities | Companies | Many-to-One |
| Opportunities | People | Many-to-One |

## [​](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields\\#best-practices)  Best Practices

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields\\#planning-relations)  Planning Relations

- **Map your data model**: Plan relations before creating them
- **Consider direction**: Think about which object “owns” the relationship
- **Avoid circular dependencies**: Keep your data model clean

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields\\#naming-relations)  Naming Relations

- **Use clear names**: Make it obvious what the relation represents
- **Be consistent**: Use similar naming patterns across relations
- **Consider both sides**: Name both sides of the relation appropriately

### [​](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields\\#performance)  Performance

- **Don’t over-relate**: Too many relations can slow down your workspace

## [​](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields\\#limitations)  Limitations

- **Deleting relations** removes the link but not the related records
- **Circular relations** should be avoided for data integrity

Was this page helpful?

YesNo

[Fields\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-model/capabilities/fields) [Create Custom Objects\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-objects)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![](https://mintcdn.com/twenty/AQ1W4XyQKmjRfm_f/images/user-guide/fields/many-to-one-morph.png?w=840&fit=max&auto=format&n=AQ1W4XyQKmjRfm_f&q=85&s=8ed00edcb70343ce291b15bd4d7448e2)

![](https://mintcdn.com/twenty/AQ1W4XyQKmjRfm_f/images/user-guide/fields/one-to-many-morph.png?w=840&fit=max&auto=format&n=AQ1W4XyQKmjRfm_f&q=85&s=a914de9e19540f63b88edd1a1e614c85)

![](https://mintlify.s3.us-west-1.amazonaws.com/twenty/images/user-guide/fields/junction-relation-diagram.png)

---

## Source: https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields

[Skip to main content](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

How-Tos

Create Custom Fields

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

- How-Tos



  - [Create Custom Objects](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-objects)
  - [Create Custom Fields](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields)
  - [Create Relation Fields](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields)
  - [Create Many-to-Many Relations](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations)
  - [Customize Your Data Model](https://docs.twenty.com/user-guide/data-model/how-tos/customize-your-data-model)
  - [Data Model FAQ](https://docs.twenty.com/user-guide/data-model/how-tos/data-model-faq)

##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference

- How-Tos


##### Calendar & Emails

- [Calendar & Emails](https://docs.twenty.com/user-guide/calendar-emails/overview)
- Reference

- How-Tos


##### Workflows

- [Workflows](https://docs.twenty.com/user-guide/workflows/overview)
- Reference

- How-Tos


##### AI

- [AI](https://docs.twenty.com/user-guide/ai/overview)
- Reference

- How-Tos


##### Layout

- [Layout](https://docs.twenty.com/user-guide/layout/overview)
- Reference

- How-Tos


##### Dashboards

- [Dashboards](https://docs.twenty.com/user-guide/dashboards/overview)
- Reference

- How-Tos


##### Permissions & Access

- [Permissions & Access](https://docs.twenty.com/user-guide/permissions-access/overview)
- Reference

- How-Tos


##### Billing

- [Billing](https://docs.twenty.com/user-guide/billing/overview)
- Reference

- How-Tos


##### Settings

- [Settings](https://docs.twenty.com/user-guide/settings/overview)
- Reference

- How-Tos


![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

On this page

- [Steps](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields#steps)
- [Show the Field in Views](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields#show-the-field-in-views)
- [Configuration Options](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields#configuration-options)
- [For Select / Multi-Select](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields#for-select-%2F-multi-select)
- [For Currency Fields](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields#for-currency-fields)
- [For Phone Fields](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields#for-phone-fields)
- [Making a Field Unique](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields#making-a-field-unique)
- [Setting Default Values](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields#setting-default-values)
- [Deactivating a Field](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields#deactivating-a-field)
- [Related](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields#related)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

Custom fields let you capture information specific to your business. Add them to any object—standard or custom.

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields\\#steps)  Steps

1. Go to **Settings → Data Model**
2. Select the object you want to add a field to
3. Click **\\+ Add Field**
4. Choose a **field type** (see [Fields](https://docs.twenty.com/user-guide/data-model/capabilities/fields) for all types)
5. Enter the **field name** and optional description
6. Configure field-specific settings (see below)
7. Click **Save**

**Quick method:** Click the **+** at the end of column headers in any table view → **Customize fields**.

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields\\#show-the-field-in-views)  Show the Field in Views

New fields aren’t automatically visible. To display:

1. Open the object’s table view
2. Click **Options → Fields**
3. Click the **eye icon** next to your field to show it
4. Drag to reorder

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields\\#configuration-options)  Configuration Options

### [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields\\#for-select-/-multi-select)  For Select / Multi-Select

1. Click **\\+ Add option** to create choices
2. Set a **default option** if desired
3. Drag to reorder options

**Use API names for imports.** Enable **Advanced mode** in Settings to see API names. See [Field Mapping](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping).

### [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields\\#for-currency-fields)  For Currency Fields

Set the **default currency** (USD, EUR, etc.) for new records.

### [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields\\#for-phone-fields)  For Phone Fields

Set the **default country code** to pre-fill for new phone numbers.

### [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields\\#making-a-field-unique)  Making a Field Unique

Toggle **Unique** to prevent duplicate values across records.

If duplicates exist (including in deleted records), you’ll get an error. Clean up duplicates first.

### [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields\\#setting-default-values)  Setting Default Values

For Select fields, you can choose which option is pre-selected for new records. For Checkbox fields, set whether it’s checked or unchecked by default.

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields\\#deactivating-a-field)  Deactivating a Field

1. Go to **Settings → Data Model**
2. Find the field
3. Click **⋮ → Deactivate**

Data is preserved. You can reactivate or permanently delete later.

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields\\#related)  Related

- [Fields](https://docs.twenty.com/user-guide/data-model/capabilities/fields) — all field types explained
- [Data Model FAQ](https://docs.twenty.com/user-guide/data-model/how-tos/data-model-faq) — common questions

Was this page helpful?

YesNo

[Create Custom Objects\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-objects) [Create Relation Fields\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations

[Skip to main content](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

How-Tos

Create Many-to-Many Relations

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

- How-Tos



  - [Create Custom Objects](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-objects)
  - [Create Custom Fields](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields)
  - [Create Relation Fields](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields)
  - [Create Many-to-Many Relations](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations)
  - [Customize Your Data Model](https://docs.twenty.com/user-guide/data-model/how-tos/customize-your-data-model)
  - [Data Model FAQ](https://docs.twenty.com/user-guide/data-model/how-tos/data-model-faq)

##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference

- How-Tos


##### Calendar & Emails

- [Calendar & Emails](https://docs.twenty.com/user-guide/calendar-emails/overview)
- Reference

- How-Tos


##### Workflows

- [Workflows](https://docs.twenty.com/user-guide/workflows/overview)
- Reference

- How-Tos


##### AI

- [AI](https://docs.twenty.com/user-guide/ai/overview)
- Reference

- How-Tos


##### Layout

- [Layout](https://docs.twenty.com/user-guide/layout/overview)
- Reference

- How-Tos


##### Dashboards

- [Dashboards](https://docs.twenty.com/user-guide/dashboards/overview)
- Reference

- How-Tos


##### Permissions & Access

- [Permissions & Access](https://docs.twenty.com/user-guide/permissions-access/overview)
- Reference

- How-Tos


##### Billing

- [Billing](https://docs.twenty.com/user-guide/billing/overview)
- Reference

- How-Tos


##### Settings

- [Settings](https://docs.twenty.com/user-guide/settings/overview)
- Reference

- How-Tos


![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

On this page

- [When to Use Many-to-Many](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#when-to-use-many-to-many)
- [How It Works](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#how-it-works)
- [Prerequisites](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#prerequisites)
- [Step 1: Create the Junction Object](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#step-1-create-the-junction-object)
- [Step 2: Create Relations Between Objects and the Junction](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#step-2-create-relations-between-objects-and-the-junction)
- [First Relation (Object A → Junction)](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#first-relation-object-a-%E2%86%92-junction)
- [Second Relation (Object B → Junction)](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#second-relation-object-b-%E2%86%92-junction)
- [Step 3: Configure the Junction Relation Display](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#step-3-configure-the-junction-relation-display)
- [Result](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#result)
- [Example: People ↔ Projects](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#example-people--projects)
- [Create the Junction Object](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#create-the-junction-object)
- [Add Relations](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#add-relations)
- [Configure Junction Display](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#configure-junction-display)
- [Use It](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#use-it)
- [Adding Extra Data to Connections](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#adding-extra-data-to-connections)
- [Limitations](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#limitations)
- [Related](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations#related)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

Many-to-many relations let you connect multiple records on both sides. For example: many People can work on many Projects, and each Project can have many People.

**Lab Feature**: Junction relations are currently in the Lab. Enable them at **Settings → Updates → Lab** before following this guide.

This feature also requires **Advanced mode** to be enabled (toggle at the bottom right of Settings).

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations\\#when-to-use-many-to-many)  When to Use Many-to-Many

Use many-to-many when both sides of a relationship can have multiple connections:

| Relationship | Example |
| --- | --- |
| People ↔ Projects | A person works on multiple projects; a project has multiple team members |
| Companies ↔ Tags | A company can have multiple tags; a tag can apply to multiple companies |
| Products ↔ Orders | A product can be in multiple orders; an order contains multiple products |

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations\\#how-it-works)  How It Works

Twenty uses a **junction object** pattern for many-to-many relations. A junction object sits between two objects and holds the connections:

```
People ←→ Project Assignments ←→ Projects
```

The **Project Assignments** object (junction) has:

- A relation to People (many-to-one)
- A relation to Projects (many-to-one)

When you enable the junction relation toggle, Twenty displays linked records directly instead of showing the intermediate junction records.

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations\\#prerequisites)  Prerequisites

1. **Enable Junction Relations in Lab**: Go to **Settings → Updates → Lab** and enable **Junction Relations**
2. **Enable Advanced mode**: Toggle on **Advanced mode** at the bottom right of the Settings sidebar
3. Plan your data model:
   - Which two objects are you connecting?
   - What should the junction object be called?

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations\\#step-1-create-the-junction-object)  Step 1: Create the Junction Object

First, create the intermediate object that will hold the connections.

1. Go to **Settings → Data Model**
2. Click **\\+ New object**
3. Name it descriptively (e.g., “Project Assignment”, “Team Member”, “Product Order”)
4. Toggle “Skip creating a Name field” on

![New pivot object](https://mintcdn.com/twenty/GU5XQ-HzuEqBuBcI/images/user-guide/fields/new-pivot-object.png?fit=max&auto=format&n=GU5XQ-HzuEqBuBcI&q=85&s=1ba6cea5c035e5d3f6d2523d01dfd0af)

5. Click **Save**

**Naming convention**: Use a name that describes the relationship, like “Project Assignment” or “Team Membership”. This makes the data model easier to understand.

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations\\#step-2-create-relations-between-objects-and-the-junction)  Step 2: Create Relations Between Objects and the Junction

Add relation fields from each of your two objects to the junction object.

### [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations\\#first-relation-object-a-%E2%86%92-junction)  First Relation (Object A → Junction)

1. Select your first object in **Settings → Data Model**
2. Click **\\+ Add Relation**
3. Select the junction object (e.g., “Project Assignments”)
4. Set the relation type to **One-To-Many** (one person can link to many assignments)
5. Name the fields:
   - Field on People: e.g., “Project Assignments”
   - Field on junction: e.g., “Person”
6. Click **Save**

### [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations\\#second-relation-object-b-%E2%86%92-junction)  Second Relation (Object B → Junction)

1. Select your second object in **Settings → Data Model**
2. Click **\\+ Add Relation**
3. Select the junction object (e.g., “Project Assignments”)
4. Set the relation type to **One-To-Many** (one project can link to many assignments)
5. Enable **“This is a relation to a Junction Object”**

![](https://mintcdn.com/twenty/GU5XQ-HzuEqBuBcI/images/user-guide/fields/junction-relation-toggle.png?fit=max&auto=format&n=GU5XQ-HzuEqBuBcI&q=85&s=4881a71f610aeb67fb8002e87d738695)

6. Name the fields:
   - Field on junction: e.g., “Project”
   - Field on Projects: e.g., “Team Members”
7. Click **Save**

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations\\#step-3-configure-the-junction-relation-display)  Step 3: Configure the Junction Relation Display

Now configure the source objects to display linked records directly, skipping the intermediate junction object.

1. Go to **Settings → Data Model**
2. Select the first object (e.g., “People”)
3. Find the relation field pointing to the junction object (e.g., “Project Assignments”)
4. Click to edit the field
5. Enable **“This is a relation to a Junction Object”**
6. Select the **Target relation** (e.g., “Project” — the field on the junction that points to the other side)
7. Click **Save**

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations\\#result)  Result

After configuration:

- On a **Person** record, the “Project Assignments” field displays **Projects** directly (not assignment records)
- On a **Project** record, the “Team Members” field displays **People** directly

The junction object still exists and stores the connections, but the UI presents a cleaner many-to-many view.

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations\\#example-people--projects)  Example: People ↔ Projects

Here’s a complete walkthrough:

### [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations\\#create-the-junction-object)  Create the Junction Object

- Name: **Project Assignment**
- Description: “Links people to projects they work on”

### [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations\\#add-relations)  Add Relations

1. **People → Project Assignment**   - Type: One-to-Many
   - Field on People: “Project Assignments”
   - Field on Assignment: “Person”
2. **Projects → Project Assignment**   - Type: One-to-Many
   - Field on Projects: “Team Members”
   - Field on Assignment: “Project”

### [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations\\#configure-junction-display)  Configure Junction Display

1. On **People** object:   - Edit “Project Assignments” field
   - Enable junction toggle
   - Target: “Project”
2. On **Projects** object:   - Edit “Team Members” field
   - Enable junction toggle
   - Target: “Person”

### [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations\\#use-it)  Use It

- Open a Person record → See their Projects directly
- Open a Project record → See team members directly
- Create new connections from either side

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations\\#adding-extra-data-to-connections)  Adding Extra Data to Connections

Since the junction object is a real object, you can add custom fields to store information about the relationship:

- **Role**: “Developer”, “Designer”, “Manager”
- **Start Date**: When they joined the project
- **Hours Allocated**: Weekly hours on this project

To access this data, navigate to the junction object directly or query it via the API.

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations\\#limitations)  Limitations

- **CSV Import/Export**: Importing many-to-many relations directly is not supported. Import records to the junction object instead.
- **Filters**: Filtering by many-to-many relations may have limited options.

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations\\#related)  Related

- [Relation Fields](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields) — relation types explained
- [Create Custom Objects](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-objects) — how to create objects
- [Create Relation Fields](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields) — basic relation setup

Was this page helpful?

YesNo

[Create Relation Fields\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields) [Customize Your Data Model\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-model/how-tos/customize-your-data-model)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![New pivot object](https://mintcdn.com/twenty/GU5XQ-HzuEqBuBcI/images/user-guide/fields/new-pivot-object.png?w=840&fit=max&auto=format&n=GU5XQ-HzuEqBuBcI&q=85&s=288de251f3b37a352205eb133d7fb191)

![](https://mintcdn.com/twenty/GU5XQ-HzuEqBuBcI/images/user-guide/fields/junction-relation-toggle.png?w=840&fit=max&auto=format&n=GU5XQ-HzuEqBuBcI&q=85&s=43c49dde78e8b60cd82ab28ff5225a6a)

---

## Source: https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields

[Skip to main content](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

How-Tos

Create Relation Fields

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

- How-Tos



  - [Create Custom Objects](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-objects)
  - [Create Custom Fields](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields)
  - [Create Relation Fields](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields)
  - [Create Many-to-Many Relations](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations)
  - [Customize Your Data Model](https://docs.twenty.com/user-guide/data-model/how-tos/customize-your-data-model)
  - [Data Model FAQ](https://docs.twenty.com/user-guide/data-model/how-tos/data-model-faq)

##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference

- How-Tos


##### Calendar & Emails

- [Calendar & Emails](https://docs.twenty.com/user-guide/calendar-emails/overview)
- Reference

- How-Tos


##### Workflows

- [Workflows](https://docs.twenty.com/user-guide/workflows/overview)
- Reference

- How-Tos


##### AI

- [AI](https://docs.twenty.com/user-guide/ai/overview)
- Reference

- How-Tos


##### Layout

- [Layout](https://docs.twenty.com/user-guide/layout/overview)
- Reference

- How-Tos


##### Dashboards

- [Dashboards](https://docs.twenty.com/user-guide/dashboards/overview)
- Reference

- How-Tos


##### Permissions & Access

- [Permissions & Access](https://docs.twenty.com/user-guide/permissions-access/overview)
- Reference

- How-Tos


##### Billing

- [Billing](https://docs.twenty.com/user-guide/billing/overview)
- Reference

- How-Tos


##### Settings

- [Settings](https://docs.twenty.com/user-guide/settings/overview)
- Reference

- How-Tos


![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

On this page

- [Before You Start](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields#before-you-start)
- [Steps](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields#steps)
- [Example: People → Companies](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields#example-people-%E2%86%92-companies)
- [Deleting a Relation](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields#deleting-a-relation)
- [Related](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields#related)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\nRelation fields connect records from different objects—for example, linking People to Companies.\n\n**Relation names cannot be changed after creation** (they affect the API). Plan your names carefully.\n\n## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields\\#before-you-start)  Before You Start\n\nDecide:\n\n- Which objects are you connecting? (e.g., People → Companies)\n- Which is the “one” side? (e.g., Company)\n- Which is the “many” side? (e.g., People — many people work at one company)\n- What should the field be named on each side?\n\nSee [Relation Fields](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields) for relation types explained.\n\n## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields\\#steps)  Steps\n\n1. Go to **Settings → Data Model**\n2. Select the object where you want the relation (typically the “many” side)\n3. Click **\\+ Add Field**\n4. Select **Relation** as the field type\n5. Choose the **target object**\n6. Select **One-to-Many** or **Many-to-One**\n7. Enter field names for **both sides** of the relation\n8. Click **Save**\n\n## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields\\#example-people-%E2%86%92-companies)  Example: People → Companies\n\n- Go to **Settings → Data Model → People**\n- Add a Relation field\n- Target: **Companies**\n- Type: **Many-to-One**\n- Field on People: **Company**\n- Field on Companies: **Employees**\n\nNow each Person can be linked to a Company, and each Company shows its People.\n\n## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields\\#deleting-a-relation)  Deleting a Relation\n\n1. Go to **Settings → Data Model**\n2. Find the relation field\n3. Click **⋮ → Deactivate**\n\nLinks are preserved but hidden. Reactivate to restore.\n\n**Deleting a relation doesn’t delete records.** Only the link between them is removed.\n\n## [​](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields\\#related)  Related\n\n- [Relation Fields](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields) — types and limitations\n- [How to Import Relations](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv) — bulk import linked records\n\nWas this page helpful?\n\nYesNo\n\n[Create Custom Fields\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields) [Create Many-to-Many Relations\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations)\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/data-model/how-tos/customize-your-data-model

[Skip to main content](https://docs.twenty.com/user-guide/data-model/how-tos/customize-your-data-model#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

How-Tos

Customize Your Data Model

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

- How-Tos



  - [Create Custom Objects](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-objects)
  - [Create Custom Fields](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields)
  - [Create Relation Fields](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields)
  - [Create Many-to-Many Relations](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations)
  - [Customize Your Data Model](https://docs.twenty.com/user-guide/data-model/how-tos/customize-your-data-model)
  - [Data Model FAQ](https://docs.twenty.com/user-guide/data-model/how-tos/data-model-faq)

##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference

- How-Tos


##### Calendar & Emails

- [Calendar & Emails](https://docs.twenty.com/user-guide/calendar-emails/overview)
- Reference

- How-Tos


##### Workflows

- [Workflows](https://docs.twenty.com/user-guide/workflows/overview)
- Reference

- How-Tos


##### AI

- [AI](https://docs.twenty.com/user-guide/ai/overview)
- Reference

- How-Tos


##### Layout

- [Layout](https://docs.twenty.com/user-guide/layout/overview)
- Reference

- How-Tos


##### Dashboards

- [Dashboards](https://docs.twenty.com/user-guide/dashboards/overview)
- Reference

- How-Tos


##### Permissions & Access

- [Permissions & Access](https://docs.twenty.com/user-guide/permissions-access/overview)
- Reference

- How-Tos


##### Billing

- [Billing](https://docs.twenty.com/user-guide/billing/overview)
- Reference

- How-Tos


##### Settings

- [Settings](https://docs.twenty.com/user-guide/settings/overview)
- Reference

- How-Tos


![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

On this page

- [Quick Links](https://docs.twenty.com/user-guide/data-model/how-tos/customize-your-data-model#quick-links)
- [Learn More](https://docs.twenty.com/user-guide/data-model/how-tos/customize-your-data-model#learn-more)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>\n> Use this file to discover all available pages before exploring further.

Twenty’s data model is fully customizable. Create objects, fields, and relations to match your business.

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/customize-your-data-model\\#quick-links)  Quick Links

| I want to… | Guide |
| --- | --- |
| Create a new object | [How to Create Custom Objects](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-objects) |
| Add fields to an object | [How to Create Custom Fields](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields) |
| Connect objects together | [How to Create Relation Fields](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields) |

## [​](https://docs.twenty.com/user-guide/data-model/how-tos/customize-your-data-model\\#learn-more)  Learn More

- [Understanding Your Data Model](https://docs.twenty.com/user-guide/data-model/overview) — key concepts and planning tips
- [Objects](https://docs.twenty.com/user-guide/data-model/capabilities/objects) — standard vs custom objects
- [Fields](https://docs.twenty.com/user-guide/data-model/capabilities/fields) — all field types
- [Relation Fields](https://docs.twenty.com/user-guide/data-model/capabilities/relation-fields) — connecting objects
- [Data Model FAQ](https://docs.twenty.com/user-guide/data-model/how-tos/data-model-faq) — common questions

Was this page helpful?

YesNo

[Create Many-to-Many Relations\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-model/how-tos/create-many-to-many-relations) [Data Model FAQ\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-model/how-tos/data-model-faq)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/data-model/overview

[Skip to main content](https://docs.twenty.com/user-guide/data-model/overview#content-area)\n\n[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)\n\n[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)\n\nSearch...\n\nNavigation\n\nData Model\n\nData Model\n\nSearch...\n\nCtrl K\n\n##### Overview\n\n- [User Guide](https://docs.twenty.com/user-guide/introduction)\n\n##### Data Model\n\n- [Data Model](https://twenty.com/user-guide/data-model/overview)\n- Reference\n\n- How-Tos\n\n\n##### Data Migration\n\n- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)\n- Reference\n\n- How-Tos\n\n\n##### Calendar & Emails\n\n- [Calendar & Emails](https://docs.twenty.com/user-guide/calendar-emails/overview)\n- Reference\n\n- How-Tos\n\n\n##### Workflows\n\n- [Workflows](https://docs.twenty.com/user-guide/workflows/overview)\n- Reference\n\n- How-Tos\n\n\n##### AI\n\n- [AI](https://docs.twenty.com/user-guide/ai/overview)\n- Reference\n\n- How-Tos\n\n\n##### Layout\n\n- [Layout](https://docs.twenty.com/user-guide/layout/overview)\n- Reference\n\n- How-Tos\n\n\n##### Dashboards\n\n- [Dashboards](https://docs.twenty.com/user-guide/dashboards/overview)\n- Reference\n\n- How-Tos\n\n\n##### Permissions & Access\n\n- [Permissions & Access](https://docs.twenty.com/user-guide/permissions-access/overview)\n- Reference\n\n- How-Tos\n\n\n##### Billing\n\n- [Billing](https://docs.twenty.com/user-guide/billing/overview)\n- Reference\n\n- How-Tos\n\n\n##### Settings\n\n- [Settings](https://docs.twenty.com/user-guide/settings/overview)\n- Reference\n\n- How-Tos\n\n\n![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)\n\nEnglish\n\nOn this page\n\n- [What is a Data Model?](https://docs.twenty.com/user-guide/data-model/overview#what-is-a-data-model)\n- [Key Concepts](https://docs.twenty.com/user-guide/data-model/overview#key-concepts)\n- [Objects](https://docs.twenty.com/user-guide/data-model/overview#objects)\n- [Fields](https://docs.twenty.com/user-guide/data-model/overview#fields)\n- [Records](https://docs.twenty.com/user-guide/data-model/overview#records)\n- [Why Customize Your Data Model?](https://docs.twenty.com/user-guide/data-model/overview#why-customize-your-data-model)\n- [Tips to Design Your Data Model](https://docs.twenty.com/user-guide/data-model/overview#tips-to-design-your-data-model)\n- [1\\. Start with Your Core Objects](https://docs.twenty.com/user-guide/data-model/overview#1-start-with-your-core-objects)\n- [2\\. Use Fields for Variations, Not New Objects](https://docs.twenty.com/user-guide/data-model/overview#2-use-fields-for-variations-not-new-objects)\n- [3\\. Create an Object When It Stands on Its Own](https://docs.twenty.com/user-guide/data-model/overview#3-create-an-object-when-it-stands-on-its-own)\n- [4\\. Create an Object When Records Are Open-Ended](https://docs.twenty.com/user-guide/data-model/overview#4-create-an-object-when-records-are-open-ended)\n- [5\\. Keep It Simple First](https://docs.twenty.com/user-guide/data-model/overview#5-keep-it-simple-first)\n- [Special Note on People, Companies, and Opportunities](https://docs.twenty.com/user-guide/data-model/overview#special-note-on-people-companies-and-opportunities)\n- [Questions to Guide Your Choice](https://docs.twenty.com/user-guide/data-model/overview#questions-to-guide-your-choice)\n- [Accessing Your Data Model](https://docs.twenty.com/user-guide/data-model/overview#accessing-your-data-model)\n- [Next Steps](https://docs.twenty.com/user-guide/data-model/overview#next-steps)\n- [Need Help?](https://docs.twenty.com/user-guide/data-model/overview#need-help)\n\n> ## Documentation Index\n>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\n## [​](https://docs.twenty.com/user-guide/data-model/overview\\#what-is-a-data-model)  What is a Data Model?\n\nA data model is the structure that defines how information is organized in your CRM. Think of it as the **blueprint** of your customer data — you design it once, then fill it with your actual data.\n\n## [​](https://docs.twenty.com/user-guide/data-model/overview\\#key-concepts)  Key Concepts\n\n### [​](https://docs.twenty.com/user-guide/data-model/overview\\#objects)  Objects\n\n**Objects** are the main categories of data in your CRM. Each object represents a type of thing you want to track.Twenty comes with standard objects:\n\n- **People** — individuals (contacts, leads, partners)\n- **Companies** — organizations\n- **Opportunities** — deals or sales\n- **Notes** — attached notes on records\n- **Tasks** — to-dos linked to records\n\nYou can also create **custom objects** for anything specific to your business (e.g., Projects, Subscriptions, Events).\n\n### [​](https://docs.twenty.com/user-guide/data-model/overview\\#fields)  Fields\n\n**Fields** are the properties or attributes that describe each object. They store the actual information.For example, the **People** object has fields like:\n\n- Name\n- Email\n- Phone\n- Job Title\n- Company (a relation to the Companies object)\n\nFields have different **types**: text, number, date, select, multi-select, relation, and more. You can add custom fields to any object.\n\n### [​](https://twenty.com/user-guide/data-model/overview\\#records)  Records\n\n**Records** are the individual entries within an object — the actual data you create and manage.For example:\n\n- “John Smith” is a **record** in the People object\n- “Acme Corp” is a **record** in the Companies object\n\n**An analogy:**\n\n| Data Model Concept | Real-World Analogy |\n| --- | ---\n| **Objects** | Sections in a book (the categories) |\n| **Fields** | Columns in a spreadsheet (the properties) |\n| **Records** | Rows in a spreadsheet (the actual entries) |\n\nYou design the data model (objects + fields) once, then create many records within that structure.\n\n## [​](https://docs.twenty.com/user-guide/data-model/overview\\#why-customize-your-data-model)  Why Customize Your Data Model?\n\nEvery business works differently. Customizing your data model means you can shape Twenty around **your** processes instead of forcing yours into a rigid system.Twenty offers full flexibility:\n\n- Create as many custom objects as you need\n- Add unlimited custom fields\n- The price doesn’t change based on customization\n\n## [​](https://docs.twenty.com/user-guide/data-model/overview\\#tips-to-design-your-data-model)  Tips to Design Your Data Model\n\n### [​](https://docs.twenty.com/user-guide/data-model/overview\\#1-start-with-your-core-objects)  1\\. Start with Your Core Objects\n\nIdentify the main concepts you work with. Twenty already provides:\n\n- **People** — your contacts\n- **Companies** — your accounts\n- **Opportunities** — your deals\n\nThink about what else you might need:\n\n- Stripe would need a `Subscriptions` object\n- Airbnb would need a `Trips` object\n- An accelerator would need a `Batches` object\n\n### [​](https://twenty.com/user-guide/data-model/overview\\#2-use-fields-for-variations-not-new-objects)  2\\. Use Fields for Variations, Not New Objects\n\nIf something is just a characteristic of an existing object, make it a **field**.**Use fields for:**\n\n- Categories and labels (e.g., `Industry` for Companies)\n- Status values (e.g., `Stage` for Opportunities)\n- Attributes and properties\n\n### [​](https://twenty.com/user-guide/data-model/overview\\#3-create-an-object-when-it-stands-on-its-own)  3\\. Create an Object When It Stands on Its Own\n\nIf the concept has its own lifecycle, properties, or relationships, it deserves an object.**Create an object for:**\n\n- **Projects** — have deadlines, owners, and tasks\n- **Subscriptions** — connect companies, products, and invoices\n- **Events** — involve attendees and follow-up actions\n\nThese go beyond a single field because they carry their own data and relationships.\n\n### [​](https://docs.twenty.com/user-guide/data-model/overview\\#4-create-an-object-when-records-are-open-ended)  4\\. Create an Object When Records Are Open-Ended\n\nIf something can be linked multiple times and you don’t know how many, use an object.**Bad approach:**\nCreating fields like `Product 1`, `Product 2`, `Product 3`…**Good approach:**\nCreate a `Products` object and relate it to records. This supports one, two, or a hundred products without changing your model.\n\n### [​](https://twenty.com/user-guide/data-model/overview\\#5-keep-it-simple-first)  5\\. Keep It Simple First\n\nStart with fields. Move to new objects only when you feel the limits:\n\n- Too many fields on one object\n- Repeated records that should be separate\n- Relationships that don’t fit neatly\n\n## [​](https://docs.twenty.com/user-guide/data-model/overview\\#special-note-on-people-companies-and-opportunities)  Special Note on People, Companies, and Opportunities\n\n**Email and calendar sync only works with People, Companies, and Opportunities.**These are the only objects where you can access synchronized emails and meetings from your mailbox/calendar. We recommend using them as much as possible.\n\n**Best practices:**\n\n- If you need categories of People, use fields (not new objects)\n- Example: Use a `Person Type` field with values “Prospect” and “Partner” instead of creating separate objects\n- Create different **views** to filter: one showing partners, another showing prospects\n\n**It’s okay to have fields that don’t apply to every record.** For example, a `Referral Link` field on People that only applies when `Person Type = Partner`. Hide this field from views where it’s not relevant.\n\n## [​](https://docs.twenty.com/user-guide/data-model/overview\\#questions-to-guide-your-choice)  Questions to Guide Your Choice\n\nAsk yourself:\n\nIs this just a property of something I already have, or does it need its own properties?\n\nWill I ever need to track multiple of these per record, without knowing how many?\n\nDoes this concept connect to several different objects, not just one?\n\nWill it have its own lifecycle (stages, start/end dates)?\n\nIf the answer is “yes” to one or more, it’s probably time for a new object.\n\n## [​](https://docs.twenty.com/user-guide/data-model/overview\\#accessing-your-data-model)  Accessing Your Data Model\n\n1. Go to **Settings** in the left sidebar\n2. Click **Data Model**\n3. View all your objects (standard and custom)\n4. Click any object to see and edit its fields\n\n**Don’t see Data Model in Settings?**Access to the data model is usually restricted to administrators. Contact your workspace admin if you need access.\n\n## [​](https://docs.twenty.com/user-guide/data-model/overview\\#next-steps)  Next Steps\n\nOnce you’ve planned your data model:\n\n- [How to Create Custom Objects](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-objects)\n- [How to Create Custom Fields](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields)\n- [How to Create Relation Fields](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields)\n\n## [​](https://docs.twenty.com/user-guide/data-model/overview\\#need-help)  Need Help?\n\nOur team can help you design and create the data model you need. Discover our [Implementation Services](https://docs.twenty.com/user-guide/getting-started/capabilities/implementation-services).\n\nWas this page helpful?\n\nYesNo\n\n[User Guide\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/introduction) [Objects\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-model/capabilities/objects)\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes.", 

---

