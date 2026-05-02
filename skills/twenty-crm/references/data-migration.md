# Twenty CRM - Data Migration

## Table of Contents
- CSV file formats and preparation
- Field mapping
- Importing companies via CSV
- Importing contacts via CSV
- Importing relations between objects
- Updating existing records via import
- Error handling and fixing import errors
- Uniqueness constraints
- Exporting data
- Importing via API
- Migrating from other CRMs
- Migrating from self-hosted to cloud

## Source: https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling

[Skip to main content](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Reference

Error Handling & Validation

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

- How-Tos


##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference



  - [Supported File Formats](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats)
  - [Field Mapping](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping)
  - [Uniqueness Constraints](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints)
  - [Import Relations Between Objects](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations)
  - [Error Handling & Validation](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling)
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

- [Pre-Import Validation](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling#pre-import-validation)
- [How It Works](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling#how-it-works)
- [Error Display](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling#error-display)
- [Common Error Types](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling#common-error-types)
- [Duplicate Values](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling#duplicate-values)
- [Invalid Format](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling#invalid-format)
- [Missing Required Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling#missing-required-fields)
- [Relation Not Found](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling#relation-not-found)
- [Tips for Fewer Errors](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling#tips-for-fewer-errors)

> ## Documentation Index
>
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling\\#pre-import-validation)  Pre-Import Validation

After uploading your file and mapping fields, Twenty validates your data **before** importing. This allows you to catch and fix errors without affecting your existing data.

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling\\#how-it-works)  How It Works

1. **Upload** your CSV file
2. **Map** your columns to Twenty fields
3. **Review** the potential errors highlighted in yellow
4. **Fix errors** directly in the UI
5. **Confirm** the import

editing-errors-before-import from Thomas Colas des Francs on Vimeo

![video thumbnail](https://i.vimeocdn.com/video/2094175332-71c475513c2b235aff02c335a63f9dbf6e3a35aeb8121d047a3c9e195c807de1-d?mw=80&q=85)

Playing in picture-in-picture

Pause

Settings

SpeedNormal

Picture-in-Picture

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling\\#error-display)  Error Display

Rows with issues are highlighted in **yellow**. You can:

- **Edit the cell directly** to fix the error
- **Remove the row** to skip it entirely

This inline editing saves time—no need to go back to your spreadsheet, fix errors, and re-upload.

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling\\#common-error-types)  Common Error Types

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling\\#duplicate-values)  Duplicate Values

**Cause**: A unique field (email, domain) already exists in Twenty or appears twice in your file.**Fix**:

- Edit the duplicate value in the import UI
- Remove one of the duplicate rows

See [Uniqueness Constraints](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints) for more details on how uniqueness is enforced.

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling\\#invalid-format)  Invalid Format

**Cause**: Data doesn’t match the expected format (e.g., invalid email, wrong date format).**Fix**: Edit the cell to use the correct format.See [Field Mapping](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping) for the expected format of each field type.

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling\\#missing-required-fields)  Missing Required Fields

**Cause**: A required field is empty.**Fix**: Enter a value in the required field or remove the row.

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling\\#relation-not-found)  Relation Not Found

**Cause**: The referenced record doesn’t exist (e.g., a Company domain that wasn’t imported).**Fix**:

- Import the parent records first
- Or correct the reference value

See [Import Relations](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations) for the correct import order and how to link records.

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling\\#tips-for-fewer-errors)  Tips for Fewer Errors

1. **Download the template** to see expected format prior to importing your file
2. **Clean your data** in the spreadsheet first
3. **Import files in correct order** to import relations (Companies → People → Opportunities)
4. **Test with small batches** before full import
5. **Check for duplicates** before uploading
6. **Limit the size of your file to 10,000 records** per file

Was this page helpful?

YesNo

[Import Relations Between Objects\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations) [Prepare Your CSV Files\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping

[Skip to main content](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Reference

Field Mapping

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

- How-Tos


##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference



  - [Supported File Formats](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats)
  - [Field Mapping](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping)
  - [Uniqueness Constraints](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints)
  - [Import Relations Between Objects](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations)
  - [Error Handling & Validation](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling)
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

- [How Field Mapping Works](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#how-field-mapping-works)
- [Automatic Mapping](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#automatic-mapping)
- [Manual Mapping Options](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#manual-mapping-options)
- [Field Type Compatibility](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#field-type-compatibility)
- [Data Format Requirements](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#data-format-requirements)
- [Address Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#address-fields)
- [Array Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#array-fields)
- [Boolean Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#boolean-fields)
- [Currency Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#currency-fields)
- [Date Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#date-fields)
- [Domain Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#domain-fields)
- [Email Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#email-fields)
- [Id Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#id-fields)
- [JSON Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#json-fields)
- [Links Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#links-fields)
- [Multi-Select Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#multi-select-fields)
- [Number Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#number-fields)
- [Phone Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#phone-fields)
- [Rating Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#rating-fields)
- [Relation Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#relation-fields)
- [Select Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#select-fields)
- [Text Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#text-fields)
- [Finding API Names](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#finding-api-names)
- [How to Find API Names](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#how-to-find-api-names)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#how-field-mapping-works)  How Field Mapping Works

When you upload a file, Twenty analyzes your columns and attempts to match them to existing fields.

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#automatic-mapping)  Automatic Mapping

Twenty tries to match columns based on:

- Column header names (exact or similar matches)
- Data type detection (dates, numbers, emails)
- Common field patterns

**Quick tip:** Export a few rows from the object you want to import. The exported file will have the exact column names Twenty expects, making automatic mapping seamless during import.

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#manual-mapping-options)  Manual Mapping Options

For each column, you can:

- **Map to a field**: Select the matching Twenty field from a dropdown
- **Do not map**: Skip the column entirely (data won’t be imported)

**Fields must exist before import.** The import creates records, not fields. Create custom fields under **Settings → Data Model** before importing.

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#field-type-compatibility)  Field Type Compatibility

All field types available in the Data Model are supported for import.You can also import `id` values to either assign a specific ID to new records or update existing ones.![](https://mintcdn.com/twenty/AQ1W4XyQKmjRfm_f/images/user-guide/fields/all-field-types.png?fit=max&auto=format&n=AQ1W4XyQKmjRfm_f&q=85&s=4428671d76ac1f52f6c4f98131040a6a)

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#data-format-requirements)  Data Format Requirements

**Some fields have special syntax.** We recommend downloading the sample file before preparing your import to see the expected syntax for each field type.

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#address-fields)  Address Fields

Address is a nested field with multiple columns. Some can be left empty.

- **Address / Address 1**: Street address line 1
- **Address / Address 2**: Street address line 2
- **Address / City**: City name
- **Address / State**: State or province
- **Address / Country**: Country name
- **Address / Post Code**: Postal/ZIP code

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#array-fields)  Array Fields

Use the following format:

```
[\"value1\",\"value2\"]
```

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#boolean-fields)  Boolean Fields

Use `TRUE` or `FALSE` (uppercase) - not `true` or `false`

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#currency-fields)  Currency Fields

Currency is a nested field with two columns that **both must be filled**:

- **Amount / Amount**: The numeric value (e.g., `1234.56`)
- **Amount / Currency**: The currency code (e.g., `USD`, `EUR`)

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#date-fields)  Date Fields

Supported formats:

- `YYYY-MM-DD` (recommended)
- `MM/DD/YYYY`
- `DD/MM/YYYY`
- ISO 8601 format

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#domain-fields)  Domain Fields

- It is recommended to use the format `https://domain.com` to avoid creating duplicates, as this is the format used for Companies created by the mailbox and calendar synchronizations
- A `Domain Label` and `Domain URL` can be filled: best practice is to fill `domain.com` in the label and `https://domain.com` in the url
- Domains must be unique within the Companies object
- **Domains must be unique within the file to import**

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#email-fields)  Email Fields

- Must be valid email format
- Emails must be unique within the People object
- **Emails must be unique within the file to import**
- For additional emails: use **Emails / Primary Email** for the main email, and **Emails / Additional Emails** with this format:

```
[\"jane@twenty.com\",\"jane.doe@twenty.com\"]
```

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#id-fields)  Id Fields

Specifying an `id` during import is optional. Twenty auto-generates one if not provided.Use cases for mapping an `id` column:

- **Set a specific ID**: Choose the UUID for newly created records
- **Update existing records**: Match against existing records to update them instead of creating duplicates. In that case, it is recommended to not map the other unique fields: mapping only one unique field ensures a smoother import.

If you provide an `id`, it must be in UUID format (e.g., `c776ee49-f608-4a77-8cc8-6fe96ae1e43f`).

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#json-fields)  JSON Fields

Use valid JSON format:

```
{\"key\":\"value\",\"key2\":\"value2\"}
```

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#links-fields)  Links Fields

Similar to Domain fields:

- Fill both the label and URL columns: **Links / Link URL** and **Links / Link Label**
- Use full URL format: `https://example.com`
- For secondary links, use **Links / Secondary Links** column with this format:

```
[{\"url\":\"https://twenty.com\",\"label\":\"Twenty\"}]
```

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#multi-select-fields)  Multi-Select Fields

Use the **API names** (not the display labels) in the following format:

```
[\"VALUE1\",\"VALUE2\"]
```

See [here](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#finding-api-names-for-select-fields) where to find the API names.

New select options will not be created automatically by the import. They must be added under **Settings → Data Model** before importing.

**Import overwrites, it does not add.**If a record already has `VALUE2` and `VALUE3` selected, and you import `[\"VALUE1\"]`, the record will only have `VALUE1` after import. The previous selections are replaced, not merged.

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#number-fields)  Number Fields

- Numbers only
- Decimals use period: `1234.56`
- No thousands separators

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#phone-fields)  Phone Fields

Phone is a nested field with multiple columns that **must be filled**

- **Phones / Primary Phone Number**: The phone number (e.g., `4159095555`)
- **Phones / Primary Phone Country Code**: Country code (e.g., `US`)
- **Phones / Primary Phone Calling Code**: Dialing code (e.g., `+1`)

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#rating-fields)  Rating Fields

Use the API name format: `RATING_1`, `RATING_2`, `RATING_3`, `RATING_4`, `RATING_5`

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#relation-fields)  Relation Fields

Please see our dedicated article: [Import Relations Between Objects](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations)

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#select-fields)  Select Fields

Use the **API name** of the option (not the display label):

```
VALUE1
```

See [here](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping#finding-api-names-for-select-fields) where to find the API names.

New select options will not be created automatically by the import. They must be added under **Settings → Data Model** before importing.

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#text-fields)  Text Fields

- No special formatting required
- Leading/trailing spaces are trimmed

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#finding-api-names)  Finding API Names

For Select, Multi-Select, and Array fields with predefined options, you must use the **API names**, not the display labels.

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping\\#how-to-find-api-names)  How to Find API Names

1. Go to **Settings → Data Model**
2. Select the object and field
3. Enable **Advanced mode** (toggle at the bottom right of the settings page)
4. View the API name for each option

display-API-names from Thomas Colas des Francs on Vimeo

![video thumbnail](https://i.vimeocdn.com/video/2093680848-d4bb5349ef48f97d57fff8c74f8d3d1ec1c912c377a7257ec790551475437faf-d?mw=80&q=85)

Playing in picture-in-picture

Pause

Settings

SpeedNormal

Picture-in-Picture

Was this page helpful?

YesNo

[Supported File Formats\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats) [Uniqueness Constraints\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![](https://mintcdn.com/twenty/AQ1W4XyQKmjRfm_f/images/user-guide/fields/all-field-types.png?w=840&fit=max&auto=format&n=AQ1W4XyQKmjRfm_f&q=85&s=1557e44a665d581625c6146db53cf16a)

---

## Source: https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats

[Skip to main content](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Reference

Supported File Formats

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

- How-Tos


##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference



  - [Supported File Formats](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats)
  - [Field Mapping](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping)
  - [Uniqueness Constraints](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints)
  - [Import Relations Between Objects](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations)
  - [Error Handling & Validation](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling)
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

- [Supported Formats](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats#supported-formats)
- [File Requirements](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats#file-requirements)
- [CSV Best Practices](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats#csv-best-practices)
- [Excel Best Practices](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats#excel-best-practices)
- [Large Datasets](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats#large-datasets)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>\n> Use this file to discover all available pages before exploring further.\n
## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats\\#supported-formats)  Supported Formats

Twenty supports three file formats for import:

| Format | Extension | Notes |
| --- | --- | --- |
| **CSV** | .csv | Recommended, most compatible |
| **Excel** | .xlsx | Modern Excel format |
| **Excel (Legacy)** | .xls | Older Excel format |

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats\\#file-requirements)  File Requirements

| Requirement | Value |
| --- | --- |
| **Encoding** | UTF-8 recommended |
| **Record limit** | 10,000 records per file |
| **Structure** | First row must contain column headers |
| **Content** | One object type per file |

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats\\#csv-best-practices)  CSV Best Practices

- **Delimiter**: Use comma (`,`) or semicolon (`;`)
- **Text qualifier**: Use double quotes (`\"`) for text containing commas
- **Line endings**: Windows (CRLF) or Unix (LF) both supported
- **Empty values**: Leave cells empty, don’t use “NULL” or “N/A”

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats\\#excel-best-practices)  Excel Best Practices

When exporting from Excel:

- Remove formulas (export values only)
- Delete empty rows at the end
- Ensure no merged cells
- Use the first sheet only

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats\\#large-datasets)  Large Datasets

For datasets larger than 10,000 records:

- Split into multiple files
- Or use the [API import](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api) for unlimited records

For very large migrations (100,000+ records), the API is significantly faster and more reliable than CSV imports.

Was this page helpful?

YesNo

[Data Migration\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-migration/overview) [Field Mapping\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations

[Skip to main content](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Reference

Import Relations Between Objects

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

- How-Tos


##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference



  - [Supported File Formats](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats)
  - [Field Mapping](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping)
  - [Uniqueness Constraints](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints)
  - [Import Relations Between Objects](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations)
  - [Error Handling & Validation](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling)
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

- [Overview](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations#overview)
- [How Relations Work in Twenty](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations#how-relations-work-in-twenty)
- [One to Many / Many to One](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations#one-to-many-%2F-many-to-one)
- [Relations That Can Point to Multiple Object Types](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations#relations-that-can-point-to-multiple-object-types)
- [What’s Not Supported Today](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations#what%E2%80%99s-not-supported-today)
- [Linking Records During Import](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations#linking-records-during-import)
- [Step 1: Identify the “One” and “Many” Sides](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations#step-1-identify-the-%E2%80%9Cone%E2%80%9D-and-%E2%80%9Cmany%E2%80%9D-sides)
- [Step 2: Ensure the “One” Side Records Exist](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations#step-2-ensure-the-%E2%80%9Cone%E2%80%9D-side-records-exist)
- [Step 3: Prepare Your CSV File](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations#step-3-prepare-your-csv-file)
- [Step 4: Ensure the Relation Field Exists](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations#step-4-ensure-the-relation-field-exists)
- [Step 5: Upload and Map the Relation](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations#step-5-upload-and-map-the-relation)
- [Available Unique Fields for Relations](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations#available-unique-fields-for-relations)
- [Import Order Rule](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations#import-order-rule)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations\\#overview)  Overview

Twenty supports importing relationships between objects during CSV import. This allows you to link records (e.g., attach People to Companies) as part of your data migration.

**Currently supported for import**: One-to-many relations pointing to a single object type on each side (e.g., People → Companies). Relations pointing to multiple object types are not yet supported in import/export.

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations\\#how-relations-work-in-twenty)  How Relations Work in Twenty

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations\\#one-to-many-/-many-to-one)  One to Many / Many to One

Twenty supports standard relations where one record links to many others:

- **One Company → Many People**: A company can have multiple employees, but each person belongs to one company
- **One Company → Many Opportunities**: A company can have multiple deals, but each opportunity belongs to one company

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations\\#relations-that-can-point-to-multiple-object-types)  Relations That Can Point to Multiple Object Types

Some relations can connect to different types of objects. This works in two ways:**Pattern 1: Many records linking to one record each from different object types**Several Notes, Tasks, or Activities can each be attached to multiple object types at once:

- **Notes** can be linked to one Person, one Company, and one Opportunity simultaneously
- **Tasks** can be linked to one Person, one Company, and one Opportunity simultaneously

Here, the Notes/Tasks are on the “many” side. Each links to one record per object type.![](https://mintcdn.com/twenty/AQ1W4XyQKmjRfm_f/images/user-guide/fields/many-to-one-morph.png?fit=max&auto=format&n=AQ1W4XyQKmjRfm_f&q=85&s=b64f7b0288740f0588f2be4638aaa372)**Pattern 2: One record receiving links from many records of different object types**A Project can receive links from multiple records across different object types:

- **A Project** can have many People linked to it, many Companies linked to it, and many Notes attached to it

Here, the Project is on the “one” side. Multiple records from different objects can all link to the same Project.![](https://mintcdn.com/twenty/AQ1W4XyQKmjRfm_f/images/user-guide/fields/one-to-many-morph.png?fit=max&auto=format&n=AQ1W4XyQKmjRfm_f&q=85&s=e6e17b379834f678c675ed37956a2f6e)

**Import/Export limitation**: Relations that point to multiple object types (like Notes → People/Companies/Opportunities) are **not yet supported** in CSV import or export.

- **Import**: Only one-to-many relations pointing to a single object type on each side can be imported
- **Export**: Columns for relations pointing to multiple object types are currently left empty

This is on our roadmap.

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations\\#what%E2%80%99s-not-supported-today)  What’s Not Supported Today

**Many to Many relations** are not yet available. For example, you cannot currently create a relation where:

- Many People are linked to many Projects

Many to Many relations are planned for H1 2026.

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations\\#linking-records-during-import)  Linking Records During Import

**Reminder**: Only one-to-many relations pointing to a single object type can be imported (e.g., People → Companies). Relations pointing to multiple object types (e.g., Notes → People/Companies/Opportunities) are not yet supported.

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations\\#step-1-identify-the-%E2%80%9Cone%E2%80%9D-and-%E2%80%9Cmany%E2%80%9D-sides)  Step 1: Identify the “One” and “Many” Sides

First, determine which object is on the “one” side and which is on the “many” side of the relationship.**Example**:

- **Company** is the “one” side (one company has many employees)
- **People** is the “many” side (each person belongs to one company)

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations\\#step-2-ensure-the-%E2%80%9Cone%E2%80%9D-side-records-exist)  Step 2: Ensure the “One” Side Records Exist

Before importing the “many” side, the “one” side records must already exist in Twenty.

- Import or create the “one” side records first (e.g., Companies)
- Validate their unique identifier. This can be:
  - The `id` (Twenty’s UUID)
  - A field set as unique (e.g., `domain` for Companies, or an external ID from your previous system)

The import will fail if a reference is made to a record that does not exist.

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations\\#step-3-prepare-your-csv-file)  Step 3: Prepare Your CSV File

Add a column in your “many” side CSV file that references the “one” side record.**Example**: For a People CSV file linking to Companies:

```
firstName,lastName,email,companyDomain
John,Smith,john@acme.com,https://acme.com
Jane,Doe,jane@widgets.co,https://widgets.co
```

**Important**:

- The value must **exactly match** the unique field on the Company record
- For domains, use the **Domain URL** (e.g., `https://acme.com`), not the Domain Label
- Map only **one** unique identifier per relation: this leads to a smoother import

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations\\#step-4-ensure-the-relation-field-exists)  Step 4: Ensure the Relation Field Exists

Before uploading your file, make sure the relation field exists between your objects.If it doesn’t exist:

1. Go to **Settings → Data Model**
2. Select your object (e.g., People)
3. Create a relation field pointing to the target object (e.g., Company)

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations\\#step-5-upload-and-map-the-relation)  Step 5: Upload and Map the Relation

1. Upload your CSV file via the import UI
2. In the field mapping step, find your relation column (e.g., `companyDomain`)
3. Map it to the relation field (e.g., Company)
4. Twenty will automatically link each record to the matching parent

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations\\#available-unique-fields-for-relations)  Available Unique Fields for Relations

| Object | Unique Fields Available |
| --- | --- |
| **Companies** | `id`, `domain`, any custom unique field |
| **People** | `id`, `email`, any custom unique field |
| **Workspace Members** | `id`, `email` (not name) |
| **Other standard and custom objects** | `id`, any field marked as unique |

**Linking to Workspace Members**: When the relation points to Workspace Members (your team logging into Twenty), reference them by their **email address**, not their name.

We recommend using `domain` for Companies and `email` for People, as these are human-readable and easy to maintain in spreadsheets.

**Reminder**: Soft-deleted records (visible under Command Menu → See deleted records) count toward uniqueness criteria. If you import a record with the same unique value as a deleted record, the deleted record will be restored. See [Uniqueness Constraints](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints) for more details.

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations\\#import-order-rule)  Import Order Rule

**Always import the “one” side first!**

1. **Companies** first (no dependencies)
2. **People** second (linked to Companies)
3. **Opportunities** third (linked to Companies/People)
4. **Custom objects** following their dependencies

The parent record must exist before you can reference it.

Was this page helpful?

YesNo

[Uniqueness Constraints\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints) [Error Handling & Validation\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![](https://mintcdn.com/twenty/AQ1W4XyQKmjRfm_f/images/user-guide/fields/many-to-one-morph.png?w=840&fit=max&auto=format&n=AQ1W4XyQKmjRfm_f&q=85&s=8ed00edcb70343ce291b15bd4d7448e2)

![](https://mintcdn.com/twenty/AQ1W4XyQKmjRfm_f/images/user-guide/fields/one-to-many-morph.png?w=840&fit=max&auto=format&n=AQ1W4XyQKmjRfm_f&q=85&s=a914de9e19540f63b88edd1a1e614c85)

---

## Source: https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints

[Skip to main content](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Reference

Uniqueness Constraints

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

- How-Tos


##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference



  - [Supported File Formats](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats)
  - [Field Mapping](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping)
  - [Uniqueness Constraints](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints)
  - [Import Relations Between Objects](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations)
  - [Error Handling & Validation](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling)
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

- [Overview](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints#overview)
- [Default Unique Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints#default-unique-fields)
- [Custom Unique Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints#custom-unique-fields)
- [Use Cases for Custom Unique Fields](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints#use-cases-for-custom-unique-fields)
- [Import Behavior](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints#import-behavior)
- [Creating New Records](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints#creating-new-records)
- [Updating Existing Records](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints#updating-existing-records)
- [Soft-Deleted Records](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints#soft-deleted-records)
- [Duplicate Detection During Import](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints#duplicate-detection-during-import)
- [Best Practices](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints#best-practices)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints\\#overview)  Overview

Twenty enforces uniqueness on certain fields to prevent duplicate records and ensure data integrity. Understanding these constraints is essential for successful imports.

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints\\#default-unique-fields)  Default Unique Fields

| Object | Unique Fields |
| --- | --- |
| **People** | `id`, `email` |
| **Companies** | `id`, `domain` |
| **Custom objects** | `id` only (by default) |

The `id` field is Twenty’s internal identifier, auto-generated for each record. It uses UUID format (e.g., `c776ee49-f608-4a77-8cc8-6fe96ae1e43f`).

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints\\#custom-unique-fields)  Custom Unique Fields

You can define additional unique fields under **Settings → Data Model**:

1. Go to **Settings → Data Model**
2. Select the object
3. Click on a field
4. Enable **Unique** in field settings

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints\\#use-cases-for-custom-unique-fields)  Use Cases for Custom Unique Fields

- **External IDs**: Store IDs from other systems (Salesforce ID, HubSpot ID)
- **Business identifiers**: Employee numbers, customer codes
- **Alternative contact info**: LinkedIn profile, phone number

The field name `id` is reserved for Twenty’s internal ID. Use a different name like `externalId` or `legacyId` for external identifiers.

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints\\#import-behavior)  Import Behavior

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints\\#creating-new-records)  Creating New Records

If a unique field value doesn’t exist, a new record is created.

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints\\#updating-existing-records)  Updating Existing Records

If a unique field value matches an existing record, that record is **updated** with the new data.

To **update existing records**, it is recommended to **only match one unique field**.

### [​](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints\\#soft-deleted-records)  Soft-Deleted Records

**Deleted records count toward uniqueness.**Soft-deleted records (visible under Command Menu → See deleted records) are included in uniqueness checks. If you import a record with the same unique value as a deleted record, the deleted record will be **restored** with the new data.

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints\\#duplicate-detection-during-import)  Duplicate Detection During Import

During the validation phase:

- Duplicates within your file are highlighted in yellow
- You can edit or remove duplicate rows from the UI before starting the import

delete-duplicates-during-import from Thomas Colas des Francs on Vimeo

![video thumbnail](https://i.vimeocdn.com/video/2094135274-a8f786738f4849ec7dee83cc11637f6d4961f5b136152a4257ff7e42a6c31310-d?mw=80&q=85)

Playing in picture-in-picture

Pause

Settings

SpeedNormal

Picture-in-Picture

## [​](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints\\#best-practices)  Best Practices

1. **Remove duplicates** from your file before importing
2. **Check for existing records** in Twenty before importing
3. **Use external IDs** when migrating from other systems
4. **Include unique fields** if you want to update existing records

Was this page helpful?

YesNo

[Field Mapping\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping) [Import Relations Between Objects\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data

[Skip to main content](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#content-area)\n\n[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)\n\n[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)\n\nSearch...\n\nNavigation\n\nHow-Tos\n\nExport Your Data\n\nSearch...\n\nCtrl K\n\n##### Overview\n\n- [User Guide](https://docs.twenty.com/user-guide/introduction)\n\n##### Data Model\n\n- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)\n- Reference\n\n- How-Tos\n\n\n##### Data Migration\n\n- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)\n- Reference\n\n- How-Tos\n\n\n\n  - [Prepare Your CSV Files](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files)\n  - [Import Companies via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv)\n  - [Import Contacts via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv)\n  - [Import Relations Between Objects via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv)\n  - [Update Existing Records via Import](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import)\n  - [Fix Import Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors)\n  - [Export Your Data](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data)\n  - [Import Data via API](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api)\n  - [Migrating from Other CRMs](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms)\n  - [Migrating from Self-Hosted to Cloud](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud)\n\n##### Calendar & Emails\n\n- [Calendar & Emails](https://docs.twenty.com/user-guide/calendar-emails/overview)\n- Reference\n\n- How-Tos\n\n\n##### Workflows\n\n- [Workflows](https://docs.twenty.com/user-guide/workflows/overview)\n- Reference\n\n- How-Tos\n\n\n##### AI\n\n- [AI](https://docs.twenty.com/user-guide/ai/overview)\n- Reference\n\n- How-Tos\n\n\n##### Layout\n\n- [Layout](https://docs.twenty.com/user-guide/layout/overview)\n- Reference\n\n- How-Tos\n\n\n##### Dashboards\n\n- [Dashboards](https://docs.twenty.com/user-guide/dashboards/overview)\n- Reference\n\n- How-Tos\n\n\n##### Permissions & Access\n\n- [Permissions & Access](https://docs.twenty.com/user-guide/permissions-access/overview)\n- Reference\n\n- How-Tos\n\n\n##### Billing\n\n- [Billing](https://docs.twenty.com/user-guide/billing/overview)\n- Reference\n\n- How-Tos\n\n\n##### Settings\n\n- [Settings](https://docs.twenty.com/user-guide/settings/overview)\n- Reference\n\n- How-Tos\n\n\n![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)\n\nEnglish\n\nOn this page\n\n- [Overview](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#overview)\n- [What You Need to Know](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#what-you-need-to-know)\n- [Export Limits](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#export-limits)\n- [Permissions](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#permissions)\n- [Step 1: Navigate to the Object](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#step-1-navigate-to-the-object)\n- [Step 2: Configure Your View](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#step-2-configure-your-view)\n- [Add/Remove Columns](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#add%2Fremove-columns)\n- [Filter Records (Optional)](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#filter-records-optional)\n- [Sort Records (Optional)](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#sort-records-optional)\n- [Step 3: Export the Data](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#step-3-export-the-data)\n- [What Gets Exported](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#what-gets-exported)\n- [Relation Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#relation-fields)\n- [Exporting for Specific Purposes](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#exporting-for-specific-purposes)\n- [For Backups](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#for-backups)\n- [For External Reporting](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#for-external-reporting)\n- [For Bulk Updates](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#for-bulk-updates)\n- [For Migration](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#for-migration)\n- [Handling Large Datasets (20,000+ Records)](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#handling-large-datasets-20000%2B-records)\n- [Option 1: Export in Batches](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#option-1-export-in-batches)\n- [Option 2: Use the API](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#option-2-use-the-api)\n- [Tips and Best Practices](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#tips-and-best-practices)\n- [Create Export Views](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#create-export-views)\n- [Secure Your Exports](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#secure-your-exports)\n- [Check Before Exporting](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#check-before-exporting)\n- [FAQ](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#faq)\n- [Next Steps](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data#next-steps)\n\n> ## Documentation Index\n>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#overview)  Overview\n\nExport your workspace data to CSV for backups, reporting, or migration.**Use cases:**\n\n- **Regular backups** — keep copies of your data\n- **External reporting** — analyze data in Excel, Google Sheets, or BI tools\n- **Migration** — move data to another system\n- **Bulk updates** — export, edit, and re-import to update records\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#what-you-need-to-know)  What You Need to Know\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#export-limits)  Export Limits\n\n- **Maximum 20,000 records** per export\n- Only **visible columns** are exported\n- Only **filtered records** are exported (based on your current view)\n\nFor larger exports (20,000+ records), use filters to export in batches or use the [API](https://docs.twenty.com/developers/extend/api).\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#permissions)  Permissions\n\nYou need the **“Export CSV”** permission to export data. Contact your workspace admin if you don’t have this option.\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#step-1-navigate-to-the-object)  Step 1: Navigate to the Object\n\nGo to the object you want to export:\n\n- **People** — for contacts\n- **Companies** — for organizations\n- **Opportunities** — for deals\n- **Custom objects** — any object you’ve created\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#step-2-configure-your-view)  Step 2: Configure Your View\n\n**Important:** The export includes only what’s visible in your current view.\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#add/remove-columns)  Add/Remove Columns\n\n1. Click **Options → Fields** (or the **+** at the end of columns)\n2. Check the fields you want to export\n3. Uncheck fields you don’t need\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#filter-records-optional)  Filter Records (Optional)\n\nIf you only need a subset of data:\n\n1. Click **Filter**\n2. Add filter conditions (e.g., “Created date > January 1, 2024”)\n3. Only matching records will be exported\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#sort-records-optional)  Sort Records (Optional)\n\n1. Click a column header to sort\n2. The export will follow your sort order\n\n**Create a dedicated export view.** Save a view specifically configured for exports so you don’t need to reconfigure each time.\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#step-3-export-the-data)  Step 3: Export the Data\n\n1. Click the **⋮** icon on the top right of the table\n2. Select **Export view**\n3. Choose where to save the CSV file\n4. Wait for the download to complete\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#what-gets-exported)  What Gets Exported\n\n| Included | Not Included |\n| --- | --- |\n| All visible columns | Hidden columns |\n| Records matching current filters | Filtered-out records |\n| Custom field values | Fields not in the view |\n| Record IDs | File attachments |\n| Relation IDs | Images |\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#relation-fields)  Relation Fields\n\nRelation IDs are only exported on the **“many” side** of a relationship:\n\n- **People export** includes a `companyId` column (People → Company relation)\n- **Companies export** does NOT include `peopleIds` (Companies is the “one” side)\n\nThis means you can use the People export to re-import and maintain the Company link, but you’ll need to re-import People after Companies to recreate the relationships.\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#exporting-for-specific-purposes)  Exporting for Specific Purposes\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#for-backups)  For Backups\n\n1. Create a view with **all fields** visible\n2. Remove all filters to include all records\n3. Export each object type separately\n4. Store exports in a secure location\n5. Set a recurring reminder (weekly/monthly)\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#for-external-reporting)  For External Reporting\n\n1. Include only the fields you need for analysis\n2. Apply filters to focus on relevant data\n3. Consider sorting by the field you’ll analyze\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#for-bulk-updates)  For Bulk Updates\n\n1. Export the records you want to update\n2. Include the unique identifier (`email`, `domain`, or `id`)\n3. Edit the exported file\n4. Re-import to update records\nSee: [How to Update Existing Records](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import)\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#for-migration)  For Migration\n\nIf you’re exporting to migrate to another system:\n\n1. **Export each object separately** — People, Companies, Opportunities, etc.\n2. **Include ID fields** — these help maintain relationships\n3. **Document field mappings** — note how Twenty fields map to your target system\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#handling-large-datasets-20000+-records)  Handling Large Datasets (20,000+ Records)\n\nThe export limit is 20,000 records. For larger datasets:\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#option-1-export-in-batches)  Option 1: Export in Batches\n\n1. Add a filter (e.g., “Created date” ranges)\n2. Export the first batch\n3. Change the filter\n4. Export the next batch\n5. Combine files in your spreadsheet\n\n**Example filters for batching:**\n\n- By date range (January, February, March…)\n- By owner (Team member A, Team member B…)\n- By status (Active, Inactive…)\n\n### [​](https://twenty.com/user-guide/data-migration/how-tos/export-your-data\\#option-2-use-the-api)  Option 2: Use the API\n\nThe API has no record limit:\n\n1. Get your API key from **Settings → Developers**\n2. Use the GraphQL API to query records\n3. Process results in your application\n\nSee: [API Documentation](https://docs.twenty.com/developers/extend/api)\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#tips-and-best-practices)  Tips and Best Practices\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#create-export-views)  Create Export Views\n\nSave views configured specifically for exports:\n\n1. Configure columns and filters\n2. Click **View options** → **Save as new view**\n3. Name it “Export - \\[Purpose\\]“\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#secure-your-exports)  Secure Your Exports\n\nExported files may contain sensitive data:\n\n- Store in secure locations\n- Delete old exports when no longer needed\n- Be careful sharing export files\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#check-before-exporting)  Check Before Exporting\n\nCorrect columns are visible\n\nFilters are set correctly (or removed for full export)\n\nYou have Export permission\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#faq)  FAQ\n\nWhy are some columns missing from my export?\n\nOnly visible columns are exported. Add the columns you need via **Options → Fields** before exporting.\n\nWhy doesn\'t my export have all records?\n\nCheck your filters. The export only includes records matching your current view filters. Remove filters to export all records.\n\nCan I export more than 20,000 records?\n\nNot in a single export. Use filters to export in batches, or use the API for larger datasets.\n\nWhat format is the export file?\n\nCSV (Comma Separated Values). Opens in Excel, Google Sheets, or any spreadsheet application.\n\nAre relation IDs included?\n\nYes, but only on the “many” side of relationships. For example, a People export includes `companyId`, but a Companies export does not include people IDs.\n\nCan I automate exports?\n\nNot directly through the UI. Use the API to build automated export workflows.\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data\\#next-steps)  Next Steps\n\n- [How to Update Existing Records](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import) — edit and re-import your export\n- [How to Import Data via API](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api) — for large datasets\n- [API Documentation](https://docs.twenty.com/developers/extend/api) — build custom export workflows\n\nWas this page helpful?\n\nYesNo\n\n[Fix Import Errors\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors) [Import Data via API\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api)\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors

[Skip to main content](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#content-area)\n\n[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)\n\n[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)\n\nSearch...\n\nNavigation\n\nHow-Tos\n\nFix Import Errors\n\nSearch...\n\nCtrl K\n\n##### Overview\n\n- [User Guide](https://docs.twenty.com/user-guide/introduction)\n\n##### Data Model\n\n- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)\n- Reference\n\n- How-Tos\n\n\n##### Data Migration\n\n- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)\n- Reference\n\n- How-Tos\n\n\n\n  - [Prepare Your CSV Files](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files)\n  - [Import Companies via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv)\n  - [Import Contacts via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv)\n  - [Import Relations Between Objects via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv)\n  - [Update Existing Records via Import](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import)\n  - [Fix Import Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors)\n  - [Export Your Data](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data)\n  - [Import Data via API](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api)\n  - [Migrating from Other CRMs](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms)\n  - [Migrating from Self-Hosted to Cloud](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud)\n\n##### Calendar & Emails\n\n- [Calendar & Emails](https://docs.twenty.com/user-guide/calendar-emails/overview)\n- Reference\n\n- How-Tos\n\n\n##### Workflows\n\n- [Workflows](https://docs.twenty.com/user-guide/workflows/overview)\n- Reference\n\n- How-Tos\n\n\n##### AI\n\n- [AI](https://docs.twenty.com/user-guide/ai/overview)\n- Reference\n\n- How-Tos\n\n\n##### Layout\n\n- [Layout](https://docs.twenty.com/user-guide/layout/overview)\n- Reference\n\n- How-Tos\n\n\n##### Dashboards\n\n- [Dashboards](https://docs.twenty.com/user-guide/dashboards/overview)\n- Reference\n\n- How-Tos\n\n\n##### Permissions & Access\n\n- [Permissions & Access](https://docs.twenty.com/user-guide/permissions-access/overview)\n- Reference\n\n- How-Tos\n\n\n##### Billing\n\n- [Billing](https://docs.twenty.com/user-guide/billing/overview)\n- Reference\n\n- How-Tos\n\n\n##### Settings\n\n- [Settings](https://docs.twenty.com/user-guide/settings/overview)\n- Reference\n\n- How-Tos\n\n\n![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)\n\nEnglish\n\nOn this page\n\n- [Overview](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#overview)\n- [How Import Validation Works](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#how-import-validation-works)\n- [Step-by-Step Troubleshooting](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#step-by-step-troubleshooting)\n- [Step 1: Identify the Error Type](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#step-1-identify-the-error-type)\n- [Step 2: Fix the Error](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#step-2-fix-the-error)\n- [Error: Duplicate Value](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#error-duplicate-value)\n- [What You’ll See](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#what-you%E2%80%99ll-see)\n- [What It Means](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#what-it-means)\n- [How to Fix](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#how-to-fix)\n- [How to Prevent This Error](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#how-to-prevent-this-error)\n- [Error: Invalid Format](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#error-invalid-format)\n- [What You’ll See](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#what-you%E2%80%99ll-see-2)\n- [What It Means](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#what-it-means-2)\n- [How to Fix — By Field Type](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#how-to-fix-%E2%80%94-by-field-type)\n- [Email](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#email)\n- [Domain](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#domain)\n- [Date](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#date)\n- [Phone](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#phone)\n- [Boolean](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#boolean)\n- [Select / Multi-Select](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#select-%2F-multi-select)\n- [Currency](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#currency)\n- [Number](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#number)\n- [Error: Required Field Missing](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#error-required-field-missing)\n- [What You’ll See](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#what-you%E2%80%99ll-see-3)\n- [What It Means](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#what-it-means-3)\n- [How to Fix](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#how-to-fix-2)\n- [How to Prevent This Error](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#how-to-prevent-this-error-2)\n- [Error: Relation Not Found](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#error-relation-not-found)\n- [What You’ll See](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#what-you%E2%80%99ll-see-4)\n- [What It Means](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#what-it-means-4)\n- [How to Fix](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#how-to-fix-3)\n- [How to Prevent This Error](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#how-to-prevent-this-error-3)\n- [Error: File Too Large](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#error-file-too-large)\n- [What You’ll See](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#what-you%E2%80%99ll-see-5)\n- [What It Means](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#what-it-means-5)\n- [How to Fix](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#how-to-fix-4)\n- [Error: Field Not Recognized](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#error-field-not-recognized)\n- [What It Means](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#what-it-means-6)\n- [How to Fix](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#how-to-fix-5)\n- [Error: User Relation Empty](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#error-user-relation-empty)\n- [What It Means](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#what-it-means-7)\n- [Common Causes](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#common-causes)\n- [How to Fix](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#how-to-fix-6)\n- [Pre-Import Checklist](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#pre-import-checklist)\n- [File Requirements](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#file-requirements)\n- [Data Quality](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#data-quality)\n- [Field Formats](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#field-formats)\n- [Relations](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#relations)\n- [Data Model](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#data-model)\n- [Still Having Issues?](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors#still-having-issues)\n\n> ## Documentation Index\n>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#overview)  Overview\n\nImport not working? This guide helps you identify and fix common import errors step by step.\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#how-import-validation-works)  How Import Validation Works\n\nAfter uploading your file and mapping columns, Twenty validates your data:\n\n1. **Validation runs** — Twenty checks each row for errors\n2. **Errors are highlighted** — problematic rows appear in **yellow**\n3. **You can fix in-place** — edit cells directly in the import UI\n4. **Or remove rows** — skip problematic records entirely\n\n**Fix errors in the UI.** You don’t need to go back to your spreadsheet. Edit cells directly during import to save time.\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#step-by-step-troubleshooting)  Step-by-Step Troubleshooting\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#step-1-identify-the-error-type)  Step 1: Identify the Error Type\n\nClick on a highlighted row to see the specific error message. Common error types:\n\n| Error Message | What It Means |\n| --- | --- |\n| Duplicate values highlighted in yellow | Value already exists in Twenty or appears twice in your file |\n| `{field} is not a valid {type}` (hover on yellow cell) | Data doesn’t match expected format |\n| Required field highlighted | A required field is empty |\n| `Can\'t connect to {object}. No unique record found...` (import fails) | Referenced record doesn’t exist |\n| `Too many records. Up to 10000 allowed` (upload blocked) | File has more than 10,000 records |\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#step-2-fix-the-error)  Step 2: Fix the Error\n\nFollow the specific instructions below for each error type.\n\n* * *\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#error-duplicate-value)  Error: Duplicate Value\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#what-you%E2%80%99ll-see)  What You’ll See\n\nRows with duplicate values are **highlighted in yellow** in the import UI before the import starts.\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#what-it-means)  What It Means\n\nA unique field (email, domain) either:\n\n- Already exists in Twenty\n- Appears twice in your file\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#how-to-fix)  How to Fix\n\n**Option 1: Edit the duplicate value**\n\n1. Click the cell with the error\n2. Change to a unique value\n3. Continue with import\n\n**Option 2: Remove the duplicate row**\n\n1. Click the X next to the row\n2. The row will be skipped during import\n\n**Option 3: Let Twenty update the existing record**\n\n1. Ensure your file includes a unique identifier (`email`, `domain`, or `id`)\n2. Map the unique identifier field\n3. Twenty will update the existing record instead of creating a duplicate\n\n**You can update unique fields too.**\n\n- If you keep the `id` but change the `email` → the email will be updated\n- If you keep the `email` but change the `id` → the id will be updated\n\nAs long as one unique identifier matches, Twenty updates the record.\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#how-to-prevent-this-error)  How to Prevent This Error\n\nBefore importing:\n\n1. Sort your spreadsheet by the unique field\n2. Remove duplicate rows\n3. Check if records already exist in Twenty\n\n**Soft-deleted records count toward uniqueness.**Check Command Menu → See deleted records. Records there still enforce uniqueness. Permanently delete them or restore and update.\n\nFor more details: [Uniqueness Constraints](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints)\n\n* * *\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#error-invalid-format)  Error: Invalid Format\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#what-you%E2%80%99ll-see-2)  What You’ll See\n\nThe cell value is highlighted in yellow. Hover over it to see the error message:\n\n```\n{field name} is not a valid {field type}\n```\n\n### [​](https://twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#what-it-means-2)  What It Means\n\nThe data doesn’t match the expected format for that field type.\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#how-to-fix-%E2%80%94-by-field-type)  How to Fix — By Field Type\n\n#### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#email)  Email\n\n**Problem:** Invalid email format\n**Solution:** Use format `name@domain.com`\n\n```\n❌ john.smith@\n❌ john smith@acme.com\n✓ john.smith@acme.com\n```\n\n#### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#domain)  Domain\n\n**Problem:** Inconsistent format may cause duplicates\n**Solution:** Use `https://domain.com` format (recommended)\n\n```\n⚠️ acme.com         (valid, but not recommended)\n⚠️ www.acme.com     (valid, but not recommended)\n✅ https://acme.com  (recommended)\n```\n\nAll formats are valid, but `https://domain.com` is recommended because it matches the format used by email/calendar sync. Using other formats may create duplicate companies.\n\n#### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#date)  Date\n\n**Problem:** Unrecognized date format\n**Solution:** Use `YYYY-MM-DD` format consistently throughout file\n\n```\n✓ 2024-03-15        (YYYY-MM-DD)\n❌ 03/15/2024        (MM/DD/YYYY)\n❌ 15/03/2024        (DD/MM/YYYY)\n```\n\n#### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#phone)  Phone\n\n**Problem:** Missing required columns\n**Solution:** Include all phone columns\n\n| Column | Example |\n| --- | --- |\n| **Phones / Primary Phone Number** | `4159095555` |\n| **Phones / Primary Phone Country Code** | `US` |\n| **Phones / Primary Phone Calling Code** | `+1` |\n\n#### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#boolean)  Boolean\n\n**Problem:** Wrong boolean value\n**Solution:** Use uppercase `TRUE` or `FALSE`\n\n```\n❌ true\n❌ yes\n❌ 1\n✓ TRUE\n✓ FALSE\n```\n\n#### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#select-/-multi-select)  Select / Multi-Select\n\n**Problem:** Value doesn’t match existing options\n**Solution:** Use **API names**, not display labelsHow to find API names:\n\n1. Go to **Settings → Data Model**\n2. Select the object and field\n3. Enable **Advanced mode** (toggle at bottom right)\n4. Use the API name (e.g., `OPTION_1`, not “Option 1”)\n\n```\n❌ High Priority\n✓ HIGH_PRIORITY\n```\n\n#### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#currency)  Currency\n\n**Problem:** Missing amount or currency code\n**Solution:** Fill both columns\n\n| Column | Example |\n| --- | --- |\n| **Amount / Amount** | `1234.56` |\n| **Amount / Currency** | `USD` |\n\n#### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#number)  Number\n\n**Problem:** Non-numeric characters\n**Solution:** Numbers only, period for decimals\n\n```\n❌ $1,234.56\n❌ 1,234.56\n✓ 1234.56\n```\n\nFor complete format reference: [Field Mapping](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping)\n\n* * *\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#error-required-field-missing)  Error: Required Field Missing\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#what-you%E2%80%99ll-see-3)  What You’ll See\n\nThe row is highlighted in yellow with the required field cell marked.\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#what-it-means-3)  What It Means\n\nA required field is empty for this row.\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#how-to-fix-2)  How to Fix\n\n**Option 1: Enter a value**\n\n1. Click the empty cell\n2. Enter a value\n3. Continue with import\n\n**Option 2: Remove the row**\n\n1. If you don’t have the data, click X to skip the row\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#how-to-prevent-this-error-2)  How to Prevent This Error\n\nBefore importing, identify required fields:\n\n1. Go to **Settings → Data Model**\n2. Select your object\n3. Check which fields are marked as required\n\n* * *\n\n## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#error-relation-not-found)  Error: Relation Not Found\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#what-you%E2%80%99ll-see-4)  What You’ll See\n\nThis error appears **after the import starts** — the import fails with a message like:\n\n```\nCan\'t connect to company. No unique record found with condition: id = 7776ee49-f608-4a77-8cc8-6fe96ae1e43f\n```\n\nThis means there is no Company in Twenty with that specific identifier.\n\nUnlike other errors, this one is not caught during the data review step. The import will start and then fail when it encounters the missing relation.\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#what-it-means-4)  What It Means\n\nYou’re trying to link to a record that doesn’t exist in Twenty.\n\n### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors\\#how-to-fix-3)  How to Fix\n\n**Option 1: Import parent records first**\n\n1. Cancel the current import\n2. Import the parent records (e.g., Companies)\n3. Then import the child records (e.g., People)\n\n**Option 2: Fix the reference value**\n\n1. Check the reference value in your file\n2. Ensure it exactly matches an existing record\n3. Verify format: domains should be `https://domai...(content truncated)

---

## Source: https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv

[Skip to main content](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

How-Tos

Import Companies via CSV

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

- How-Tos


##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference

- How-Tos



  - [Prepare Your CSV Files](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files)
  - [Import Companies via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv)
  - [Import Contacts via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv)
  - [Import Relations Between Objects via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv)
  - [Update Existing Records via Import](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import)
  - [Fix Import Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors)
  - [Export Your Data](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data)
  - [Import Data via API](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api)
  - [Migrating from Other CRMs](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms)
  - [Migrating from Self-Hosted to Cloud](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud)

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

- [Overview](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#overview)
- [Before You Start](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#before-you-start)
- [Prerequisites Checklist](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#prerequisites-checklist)
- [Step 1: Prepare Your Company Data](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#step-1-prepare-your-company-data)
- [Required and Recommended Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#required-and-recommended-fields)
- [Domain Format](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#domain-format)
- [Address Format](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#address-format)
- [Sample CSV Structure](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#sample-csv-structure)
- [Step 2: Access the Import Feature](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#step-2-access-the-import-feature)
- [Step 3: Upload Your File](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#step-3-upload-your-file)
- [Step 4: Map Your Columns](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#step-4-map-your-columns)
- [Important Mapping Rules](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#important-mapping-rules)
- [Step 5: Map Select Field Values](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#step-5-map-select-field-values)
- [Step 6: Review and Fix Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#step-6-review-and-fix-errors)
- [Common Company Import Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#common-company-import-errors)
- [Step 7: Complete the Import](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#step-7-complete-the-import)
- [After Importing Companies](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#after-importing-companies)
- [Updating Existing Companies](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#updating-existing-companies)
- [FAQ](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#faq)
- [Troubleshooting](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv#troubleshooting)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#overview)  Overview

This guide walks you through importing your companies into Twenty. **Companies should be imported first** because People and Opportunities link to Companies.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#before-you-start)  Before You Start

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#prerequisites-checklist)  Prerequisites Checklist

Your file is CSV, XLSX, or XLS format

File has fewer than 10,000 records

No duplicate domains in your file

All custom fields exist in **Settings → Data Model**

Need to import more than 10,000 companies? Split into multiple files or use the [API import](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api).

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#step-1-prepare-your-company-data)  Step 1: Prepare Your Company Data

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#required-and-recommended-fields)  Required and Recommended Fields

| Field | Required? | Format | Notes |
| --- | --- | --- | --- |
| **Name** | Recommended | Text | Company display name |
| **Domain** | Recommended | `https://domain.com` | Unique identifier |
| **Address** | Optional | Multiple columns | See below |
| **Employees** | Optional | Number | Employee count |
| **Custom fields** | Optional | Varies | Must exist in Data Model |

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#domain-format)  Domain Format

**Use the format `https://domain.com` for domains.**This matches the format used when Companies are auto-created from email/calendar sync, preventing duplicates later.

**Domain columns:**

- **Domain / Domain Label**: `acme.com`
- **Domain / Domain URL**: `https://acme.com`

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#address-format)  Address Format

Address is a nested field with multiple columns:

```
Address / Address 1,Address / City,Address / State,Address / Country,Address / Post Code
123 Main Street,San Francisco,CA,USA,94105
```

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#sample-csv-structure)  Sample CSV Structure

```
name,Domain / Domain URL,Domain / Domain Label,Address / City,Address / Country,employees
Acme Corp,https://acme.com,acme.com,San Francisco,USA,250
Widget Co,https://widgets.co,widgets.co,New York,USA,50
```

**Pro tip:** Click **Download sample file** during import to see the exact column names Twenty expects.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#step-2-access-the-import-feature)  Step 2: Access the Import Feature

**Option 1: From the Companies View**

1. Navigate to **Companies** in the left sidebar
2. Click the **⋮** icon on the top right
3. Select **Import records**

**Option 2: Using Command Menu**

1. Press `Cmd + K` (Mac) or `Ctrl + K` (Windows)
2. Type “import”
3. Select **Import records**
4. Choose **Companies**

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#step-3-upload-your-file)  Step 3: Upload Your File

1. Click **Select file**
2. Choose your CSV, XLSX, or XLS file
3. Wait for Twenty to analyze your file

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#step-4-map-your-columns)  Step 4: Map Your Columns

Twenty automatically tries to match your columns to fields. Review and adjust:

1. **Check automatic mappings** — verify they’re correct
2. **Fix incorrect mappings** — click the dropdown to select the right field
3. **Skip columns** — select **Do not map** for columns you don’t want to import

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#important-mapping-rules)  Important Mapping Rules

- **Domain**: Map to **Domain / Domain URL** (not Domain Label)
- **Address**: Map each part to its specific column (City, State, etc.)
- **Select fields**: Values must match existing options (or you’ll map them in the next step)

![](https://mintcdn.com/twenty/GMeQVDsw5ST_LXpE/images/user-guide/import-export-data/match-columns.png?fit=max&auto=format&n=GMeQVDsw5ST_LXpE&q=85&s=95787f381b59464c5dc9141ea30ba8da)

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#step-5-map-select-field-values)  Step 5: Map Select Field Values

If you have Select or Multi-Select fields:

1. Twenty shows your values alongside existing options
2. Match each value in your file to a Twenty option
3. Or create new options if needed

Select options use **API names**, not display labels. Check **Settings → Data Model** → Enable **Advanced mode** to see API names.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#step-6-review-and-fix-errors)  Step 6: Review and Fix Errors

Before completing the import, Twenty validates your data:

1. Click **Next Steps**
2. Rows with errors are highlighted in **yellow**
3. **Fix errors directly** — click a cell and edit the value
4. **Remove problematic rows** — click the X to skip that row

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#common-company-import-errors)  Common Company Import Errors

| Error | Cause | Solution |
| --- | --- | --- |
| **Duplicate domain** | Domain already exists in Twenty | Remove from file or update existing record |
| **Invalid domain format** | Wrong format | Use `https://domain.com` |
| **Missing required field** | Required field is empty | Fill in the value or remove the row |

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#step-7-complete-the-import)  Step 7: Complete the Import

1. Review the import summary
2. Click **Confirm** to import
3. Wait for the import to complete
4. Verify by checking a few records

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#after-importing-companies)  After Importing Companies

Now you can import records that link to Companies:

1. **[Import People](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv)** — link them to Companies using the domain
2. **Import Opportunities** — link them to Companies
3. **Verify the import** — spot-check a few records to ensure data is correct

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#updating-existing-companies)  Updating Existing Companies

To update companies instead of creating new ones:

1. Include the `domain` or `id` column in your file
2. Twenty matches records by this unique identifier
3. Existing companies are updated; new ones are created

See [How to Update Existing Records](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import) for details.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#faq)  FAQ

Why can\'t two Companies have the same domain?

Domain is a unique identifier in Twenty. This prevents duplicate companies and ensures email sync correctly links emails to the right company.

What if I have companies without a domain?

You can leave the domain empty. However, we recommend adding domains when possible for better data quality and automatic email linking.

Can I import companies without any People linked?

Yes! You can import companies first, then import People later and link them using the company domain.

What happens if I import a domain that already exists?

If you include a unique identifier (domain or id) that matches an existing company, Twenty updates that company instead of creating a duplicate.

How do I fix \'duplicate domain\' errors?

Either remove the duplicate from your file, or include the company’s `id` to update the existing record instead.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv\\#troubleshooting)  Troubleshooting

Having issues? Check:

- [How to Fix Import Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors)
- [Field Mapping Reference](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping)
- [Uniqueness Constraints](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints)

Was this page helpful?

YesNo

[Prepare Your CSV Files\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files) [Import Contacts via CSV\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![](https://mintcdn.com/twenty/GMeQVDsw5ST_LXpE/images/user-guide/import-export-data/match-columns.png?w=840&fit=max&auto=format&n=GMeQVDsw5ST_LXpE&q=85&s=5e84dc909d1eddecccf5b653e72b94dc)

---

## Source: https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv

[Skip to main content](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

How-Tos

Import Contacts via CSV

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

- How-Tos


##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference

- How-Tos



  - [Prepare Your CSV Files](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files)
  - [Import Companies via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv)
  - [Import Contacts via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv)
  - [Import Relations Between Objects via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv)
  - [Update Existing Records via Import](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import)
  - [Fix Import Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors)
  - [Export Your Data](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data)
  - [Import Data via API](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api)
  - [Migrating from Other CRMs](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms)
  - [Migrating from Self-Hosted to Cloud](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud)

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

- [Overview](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#overview)
- [Before You Start](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#before-you-start)
- [Prerequisites Checklist](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#prerequisites-checklist)
- [Step 1: Prepare Your Contact Data](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#step-1-prepare-your-contact-data)
- [Required and Recommended Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#required-and-recommended-fields)
- [Email Format](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#email-format)
- [Phone Format](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#phone-format)
- [Linking to Companies](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#linking-to-companies)
- [Sample CSV Structure](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#sample-csv-structure)
- [Step 2: Access the Import Feature](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#step-2-access-the-import-feature)
- [Step 3: Upload Your File](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#step-3-upload-your-file)
- [Step 4: Map Your Columns](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#step-4-map-your-columns)
- [Important Mapping Rules](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#important-mapping-rules)
- [Mapping the Company Relation](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#mapping-the-company-relation)
- [Step 5: Map Select Field Values](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#step-5-map-select-field-values)
- [Step 6: Review and Fix Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#step-6-review-and-fix-errors)
- [Common Contact Import Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#common-contact-import-errors)
- [Step 7: Complete the Import](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#step-7-complete-the-import)
- [After Importing Contacts](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#after-importing-contacts)
- [Updating Existing Contacts](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#updating-existing-contacts)
- [FAQ](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#faq)
- [Troubleshooting](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv#troubleshooting)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>\n> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#overview)  Overview

This guide walks you through importing your contacts (People) into Twenty. **Import Companies first** if you want to link People to Companies.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#before-you-start)  Before You Start

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#prerequisites-checklist)  Prerequisites Checklist

Your file is CSV, XLSX, or XLS format

File has fewer than 10,000 records

No duplicate email addresses in your file

**Companies imported first** (if linking People to Companies)

All custom fields exist in **Settings → Data Model**

**Import Companies Before People**If you want to link People to Companies, import Companies first. The Company must exist before you can reference it.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#step-1-prepare-your-contact-data)  Step 1: Prepare Your Contact Data

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#required-and-recommended-fields)  Required and Recommended Fields

| Field | Required? | Format | Notes |
| --- | --- | --- | --- |
| **Email** | Recommended | `name@domain.com` | Must be unique |
| **First Name** | Recommended | Text |  |
| **Last Name** | Recommended | Text |  |
| **Company** | Optional | Domain or ID | Links to existing Company |
| **Phone** | Optional | Multiple columns | See below |
| **Job Title** | Optional | Text |  |
| **Custom fields** | Optional | Varies | Must exist in Data Model |

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#email-format)  Email Format

- Must be valid email format: `name@domain.com`
- **Must be unique** — no duplicates in your file or in Twenty
- For additional emails, use the **Emails / Additional Emails** column:

```
[\"jane@twenty.com\",\"jane.doe@twenty.com\"]
```

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#phone-format)  Phone Format

Phone is a **nested field** requiring multiple columns:

| Column | Example |
| --- | --- |
| **Phones / Primary Phone Number** | `4159095555` |
| **Phones / Primary Phone Country Code** | `US` |
| **Phones / Primary Phone Calling Code** | `+1` |

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#linking-to-companies)  Linking to Companies

Add a column with the Company’s unique identifier:

| Column Name | Format | Example |
| --- | --- | --- |
| `companyDomain` | URL format | `https://acme.com` |
| `companyId` | UUID | `c776ee49-f608-4a77-8cc8-6fe96ae1e43f` |

**Use Domain URL format** (`https://acme.com`), not the label. This matches how Companies are stored in Twenty.

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#sample-csv-structure)  Sample CSV Structure

```
firstName,lastName,email,jobTitle,companyDomain,Phones / Primary Phone Number,Phones / Primary Phone Country Code
John,Smith,john@acme.com,CEO,https://acme.com,4159095555,US
Jane,Doe,jane@widgets.co,CTO,https://widgets.co,2125551234,US
```

**Pro tip:** Click **Download sample file** during import or export a few existing People to see the exact column names Twenty expects.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#step-2-access-the-import-feature)  Step 2: Access the Import Feature

**Option 1: From the People View**

1. Navigate to **People** in the left sidebar
2. Click the **⋮** icon on the top right
3. Select **Import records**

**Option 2: Using Command Menu**

1. Press `Cmd + K` (Mac) or `Ctrl + K` (Windows)
2. Type “import”
3. Select **Import records**
4. Choose **People**

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#step-3-upload-your-file)  Step 3: Upload Your File

1. Click **Select file**
2. Choose your CSV, XLSX, or XLS file
3. Wait for Twenty to analyze your file

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#step-4-map-your-columns)  Step 4: Map Your Columns

Twenty automatically tries to match your columns to fields. Review and adjust:

1. **Check automatic mappings** — verify they’re correct
2. **Fix incorrect mappings** — click the dropdown to select the right field
3. **Skip columns** — select **Do not map** for columns you don’t want to import

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#important-mapping-rules)  Important Mapping Rules

| Column Type | Map To | Notes |
| --- | --- | --- |
| Company reference | **Company** relation field | Use domain OR id, not both |
| Email | **Email** | Primary email address |
| Additional emails | **Emails / Additional Emails** | Array format |
| Phone | Separate columns | Number, Country Code, Calling Code |

![](https://mintcdn.com/twenty/GMeQVDsw5ST_LXpE/images/user-guide/import-export-data/match-columns.png?fit=max&auto=format&n=GMeQVDsw5ST_LXpE&q=85&s=95787f381b59464c5dc9141ea30ba8da)

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#mapping-the-company-relation)  Mapping the Company Relation

When mapping the company column:

1. Find your company reference column (e.g., `companyDomain`)
2. Map it to the **Company** relation field
3. Twenty will link each Person to the matching Company

**Map only ONE unique identifier for relations.**Don’t map both `companyId` AND `companyDomain`. Choose one—preferably domain since it’s human-readable.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#step-5-map-select-field-values)  Step 5: Map Select Field Values

If you have Select or Multi-Select fields (like Lead Source):

1. Twenty shows your values alongside existing options
2. Match each value in your file to a Twenty option
3. Or create new options if needed

Select options use **API names**, not display labels. Check **Settings → Data Model** → Enable **Advanced mode** to see API names.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#step-6-review-and-fix-errors)  Step 6: Review and Fix Errors

Before completing the import, Twenty validates your data:

1. Click **Next Steps**
2. Rows with errors are highlighted in **yellow**
3. **Fix errors directly** — click a cell and edit the value
4. **Remove problematic rows** — click the X to skip that row

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#common-contact-import-errors)  Common Contact Import Errors

| Error | Cause | Solution |
| --- | --- | --- |
| **Duplicate email** | Email already exists in Twenty or file | Remove duplicate or update existing record |
| **Invalid email format** | Email format incorrect | Fix to `name@domain.com` |
| **Relation not found** | Company doesn’t exist | Import Companies first or fix the reference |
| **Missing required field** | Required field is empty | Fill in the value or remove the row |

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#step-7-complete-the-import)  Step 7: Complete the Import

1. Review the import summary
2. Click **Confirm** to import
3. Wait for the import to complete
4. Verify by checking a few records and their Company links

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#after-importing-contacts)  After Importing Contacts

Your contacts are now in Twenty! Next steps:

1. **Verify Company links** — open a few People records to confirm they’re linked to the right Company
2. **Import Opportunities** — if needed, link them to People and Companies
3. **Set up email sync** — connect your mailbox to see email history on contact records

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#updating-existing-contacts)  Updating Existing Contacts

To update contacts instead of creating new ones:

1. Include the `email` or `id` column in your file
2. Twenty matches records by this unique identifier
3. Existing contacts are updated; new ones are created

See [How to Update Existing Records](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import) for details.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#faq)  FAQ

Why can\'t two People have the same email?

Email is a unique identifier in Twenty. This prevents duplicate contacts and ensures email sync correctly links emails to the right person.

What if I have people without an email?

You can leave the email empty. However, we recommend adding emails when possible for better data quality and email sync functionality.

How do I link People to Companies during import?

Add a column with the Company’s domain (e.g., `https://acme.com`) or ID. During mapping, connect this column to the Company relation field.

What if the Company doesn\'t exist yet?

Import Companies first, then import People. The Company must exist before you can reference it.

Can I import the ID from my previous CRM?

Yes! Create a custom field marked as “unique” in your data model to store the external ID. Note: the field name `id` is reserved for Twenty’s internal ID.

How do I fix \'relation not found\' errors?

The Company you’re referencing doesn’t exist. Either import the Company first, or check that the domain/ID exactly matches an existing Company.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv\\#troubleshooting)  Troubleshooting

Having issues? Check:

- [How to Fix Import Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors)
- [How to Import Relations](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv)
- [Field Mapping Reference](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping)

Was this page helpful?

YesNo

[Import Companies via CSV\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv) [Import Relations Between Objects via CSV\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![](https://mintcdn.com/twenty/GMeQVDsw5ST_LXpE/images/user-guide/import-export-data/match-columns.png?w=840&fit=max&auto=format&n=GMeQVDsw5ST_LXpE&q=85&s=5e84dc909d1eddecccf5b653e72b94dc)

---

## Source: https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api

[Skip to main content](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

How-Tos

Import Data via API

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

- How-Tos


##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference

- How-Tos



  - [Prepare Your CSV Files](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files)
  - [Import Companies via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv)
  - [Import Contacts via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv)
  - [Import Relations Between Objects via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv)
  - [Update Existing Records via Import](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import)
  - [Fix Import Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors)
  - [Export Your Data](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data)
  - [Import Data via API](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api)
  - [Migrating from Other CRMs](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms)
  - [Migrating from Self-Hosted to Cloud](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud)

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

- [Overview](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#overview)
- [When to Use API Import](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#when-to-use-api-import)
- [API Rate Limits](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#api-rate-limits)
- [Getting Started](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#getting-started)
- [Step 1: Get Your API Key](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#step-1-get-your-api-key)
- [Step 2: Choose Your API](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#step-2-choose-your-api)
- [Step 3: Plan Your Import Order](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#step-3-plan-your-import-order)
- [Best Practices](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#best-practices)
- [Batch Your Requests](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#batch-your-requests)
- [Handle Rate Limits](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#handle-rate-limits)
- [Validate Data First](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#validate-data-first)
- [Log Everything](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#log-everything)
- [Test First](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#test-first)
- [Upsert to Avoid Duplicates](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#upsert-to-avoid-duplicates)
- [Finding Object and Field Names](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#finding-object-and-field-names)
- [Professional Services](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#professional-services)
- [FAQ](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#faq)
- [API Documentation](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api#api-documentation)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#overview)  Overview

Twenty provides both **GraphQL** and **REST APIs** for programmatic data import. Use the API when CSV import isn’t practical for your data volume or when you need automated, recurring imports.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#when-to-use-api-import)  When to Use API Import

| Scenario | Recommended Method |
| --- | --- |
| Under 10,000 records | CSV Import |
| 10,000 - 50,000 records | CSV Import (split into files) |
| **50,000+ records** | **API Import** |
| One-time migration | Either (based on volume) |
| **Recurring imports** | **API Import** |
| **Real-time sync** | **API Import** |
| **Integration with other systems** | **API Import** |

For datasets in the hundreds of thousands, the API is significantly faster and more reliable than multiple CSV imports.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#api-rate-limits)  API Rate Limits

Twenty enforces rate limits to ensure system stability:

| Limit | Value |
| --- | --- |
| **Requests per minute** | 100 |
| **Records per batch call** | 60 |
| **Maximum throughput** | ~6,000 records/minute |

**Plan your import around these limits.**For 100,000 records at maximum throughput, expect approximately 17 minutes of import time. Add buffer time for error handling and retries.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#getting-started)  Getting Started

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#step-1-get-your-api-key)  Step 1: Get Your API Key

1. Go to **Settings → Developers**
2. Click **\\+ Create API key**
3. Give your key a descriptive name
4. Copy the API key immediately (it won’t be shown again)
5. Store it securely

**Keep your API key secret.**Anyone with your API key can access and modify your workspace data. Never commit it to code repositories or share it publicly.

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#step-2-choose-your-api)  Step 2: Choose Your API

Twenty supports two API types:

| API | Best For | Documentation |
| --- | --- | --- |
| **GraphQL** | Flexible queries, fetching related data, complex operations | [API Docs](https://docs.twenty.com/developers/extend/api) |
| **REST** | Simple CRUD operations, familiar REST patterns | [API Docs](https://docs.twenty.com/developers/extend/api) |

Both APIs support:

- Creating, reading, updating, and deleting records
- **Batch operations** — create or update up to 60 records per call

**For imports, use batch operations** to maximize throughput within rate limits.

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#step-3-plan-your-import-order)  Step 3: Plan Your Import Order

Just like CSV imports, **order matters** for relations:

1. **Companies** first (no dependencies)
2. **People** second (can link to Companies)
3. **Opportunities** third (can link to Companies and People)
4. **Tasks/Notes** (can link to any of the above)
5. **Custom objects** (following their dependencies)

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#best-practices)  Best Practices

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#batch-your-requests)  Batch Your Requests

- Don’t send records one at a time
- Group up to **60 records per API call**
- This maximizes throughput within rate limits

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#handle-rate-limits)  Handle Rate Limits

- Implement delays between requests (600ms minimum for sustained imports)
- Use exponential backoff when you hit limits
- Monitor for 429 (Too Many Requests) responses

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#validate-data-first)  Validate Data First

- Clean and validate your data before importing
- Check required fields are populated
- Verify formats match Twenty’s requirements (see [Field Mapping](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping))

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#log-everything)  Log Everything

- Log every record imported (including IDs)
- Log errors with full context
- This helps debug issues and verify completion

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#test-first)  Test First

- Test with a small batch (10-20 records)
- Verify data appears correctly in Twenty
- Then run the full import

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#upsert-to-avoid-duplicates)  Upsert to Avoid Duplicates

The GraphQL API supports **batch upsert** — update if the record exists, create if not. This prevents duplicates when re-running imports.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#finding-object-and-field-names)  Finding Object and Field Names

To see available objects and fields:

1. Go to **Settings → API and Webhooks**
2. Browse the **Metadata API**
3. View all standard and custom objects with their fields

The documentation shows all standard and custom objects, their fields, and the expected data types.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#professional-services)  Professional Services

For complex API migrations, our partners can help:

| Service | What’s Included |
| --- | --- |
| **Data Model Design** | design your optimal data structure |
| **Migration Scripts** | write and run the import scripts |
| **Data Transformation** | handle complex mapping and cleanup |
| **Validation & QA** | verify the migration is complete |

**Best for:**

- Migrations of 100,000+ records
- Complex data transformations
- Tight timelines
- Teams without developer resources

Contact us at [contact@twenty.com](mailto:contact@twenty.com) or explore our [Implementation Services](https://docs.twenty.com/user-guide/getting-started/capabilities/implementation-services).

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#faq)  FAQ

What\'s the difference between GraphQL and REST?

GraphQL lets you request exactly the data you need in a single query and is better for complex operations. REST uses standard HTTP methods (GET, POST, PUT, DELETE) and may be more familiar if you’ve worked with traditional APIs.

Can I update existing records via API?

Yes! Use update mutations (GraphQL) or PUT/PATCH requests (REST) with the record’s `id`.

How do I handle duplicates?

Query for existing records first using unique identifiers (email, domain). Update if exists, create if not.

Can I delete records via API?

Yes, use delete mutations (GraphQL) or DELETE requests (REST).

Is there a Python or Node.js SDK?

Not currently, but both APIs work with any HTTP client in any language.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api\\#api-documentation)  API Documentation

For full implementation details, code examples, and schema reference:

- [API Documentation](https://docs.twenty.com/developers/extend/api)

Was this page helpful?

YesNo

[Export Your Data\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data) [Migrating from Other CRMs\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv

[Skip to main content](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

How-Tos

Import Relations Between Objects via CSV

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

- How-Tos


##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference

- How-Tos



  - [Prepare Your CSV Files](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files)
  - [Import Companies via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv)
  - [Import Contacts via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv)
  - [Import Relations Between Objects via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv)
  - [Update Existing Records via Import](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import)
  - [Fix Import Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors)
  - [Export Your Data](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data)
  - [Import Data via API](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api)
  - [Migrating from Other CRMs](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms)
  - [Migrating from Self-Hosted to Cloud](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud)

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

- [Overview](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#overview)
- [Understanding Relations](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#understanding-relations)
- [What is a “One-to-Many” Relation?](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#what-is-a-%E2%80%9Cone-to-many%E2%80%9D-relation)
- [Common Relations in Twenty](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#common-relations-in-twenty)
- [Step 1: Identify the “One” and “Many” Sides](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#step-1-identify-the-%E2%80%9Cone%E2%80%9D-and-%E2%80%9Cmany%E2%80%9D-sides)
- [Step 2: Import the Parent Records First](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#step-2-import-the-parent-records-first)
- [Step 3: Note the Parent’s Unique Identifier](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#step-3-note-the-parent%E2%80%99s-unique-identifier)
- [Finding the Identifier](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#finding-the-identifier)
- [Step 4: Verify the Relation Field Exists](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#step-4-verify-the-relation-field-exists)
- [Step 5: Prepare Your CSV File](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#step-5-prepare-your-csv-file)
- [Example: People Linking to Companies](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#example-people-linking-to-companies)
- [Format Requirements](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#format-requirements)
- [Important Rules](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#important-rules)
- [Step 6: Upload and Map the Relation](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#step-6-upload-and-map-the-relation)
- [Step 7: Verify the Import](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#step-7-verify-the-import)
- [Common Mistakes to Avoid](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#common-mistakes-to-avoid)
- [Linking to Workspace Members](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#linking-to-workspace-members)
- [FAQ](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#faq)
- [Troubleshooting](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv#troubleshooting)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#overview)  Overview

This guide walks you through importing relations between objects—for example, linking People to Companies, or Opportunities to People.

**What can be imported:** Only one-to-many relations pointing to a single object type. Relations pointing to multiple object types (like Notes linking to People AND Companies) are not yet supported for import.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#understanding-relations)  Understanding Relations

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#what-is-a-%E2%80%9Cone-to-many%E2%80%9D-relation)  What is a “One-to-Many” Relation?

In a one-to-many relation:

- **One** Company has **many** People (employees)
- **One** Company has **many** Opportunities
- **One** Person has **many** Tasks

The “one” side is the **parent**. The “many” side is the **child**.

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#common-relations-in-twenty)  Common Relations in Twenty

| Relation | ”One” Side (Parent) | “Many” Side (Child) |
| --- | --- | --- |
| Companies → People | Company | People |
| Companies → Opportunities | Company | Opportunities |
| People → Tasks | Person | Tasks |
| People → Notes | Person | Notes |

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#step-1-identify-the-%E2%80%9Cone%E2%80%9D-and-%E2%80%9Cmany%E2%80%9D-sides)  Step 1: Identify the “One” and “Many” Sides

Before importing, determine which object is the parent and which is the child.**Ask yourself:** “Does ONE \\[Object A\\] have MANY \\[Object B\\]?”

- One Company → Many People ✓ (Company is parent)
- One Person → Many Companies ✗ (This is wrong—a person belongs to one company)

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#step-2-import-the-parent-records-first)  Step 2: Import the Parent Records First

The parent (“one” side) must exist in Twenty before you can reference it.**Import order:**

1. **Companies** first (no dependencies)
2. **People** second (link to Companies)
3. **Opportunities** third (link to Companies and/or People)
4. **Tasks/Notes** (link to any of the above)

**If the parent record doesn’t exist, the import will fail.**Always verify that Companies are imported before importing People with company references.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#step-3-note-the-parent%E2%80%99s-unique-identifier)  Step 3: Note the Parent’s Unique Identifier

You need to reference the parent record using a **unique identifier**. Available options:

| Parent Object | Available Unique Identifiers |
| --- | --- |
| **Companies** | `id` (UUID), `domain` (recommended), or any custom unique field |
| **People** | `id` (UUID), `email`, or any custom unique field |
| **Workspace Members** | `id` (UUID), `email` (not name) |
| **Custom Objects** | `id` (UUID), or any field marked as unique |

**Recommended:** Use `domain` for Companies and `email` for People. These are human-readable and easy to verify in your spreadsheet.

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#finding-the-identifier)  Finding the Identifier

If you need the `id`:

1. Export the parent records from Twenty
2. The export includes the `id` column
3. Use these IDs in your child records file

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#step-4-verify-the-relation-field-exists)  Step 4: Verify the Relation Field Exists

Before importing, ensure the relation field exists between your objects.**To check or create:**

1. Go to **Settings → Data Model**
2. Select your child object (e.g., People)
3. Look for a relation field pointing to the parent (e.g., Company)
4. If it doesn’t exist, create it:
   - Click **\\+ Add field**
   - Select **Relation** type
   - Choose the parent object

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#step-5-prepare-your-csv-file)  Step 5: Prepare Your CSV File

Add a column to your child CSV that references the parent using its unique identifier.

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#example-people-linking-to-companies)  Example: People Linking to Companies

**Your People CSV:**

```
firstName,lastName,email,jobTitle,companyDomain
John,Smith,john@acme.com,CEO,https://acme.com
Jane,Doe,jane@widgets.co,CTO,https://widgets.co
Bob,Johnson,bob@techstart.io,Developer,https://techstart.io
```

The `companyDomain` column references the Company’s domain.

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#format-requirements)  Format Requirements

| Identifier | Format | Example |
| --- | --- | --- |
| Domain | URL format | `https://acme.com` |
| Email | Standard email | `john@acme.com` |
| ID | UUID | `c776ee49-f608-4a77-8cc8-6fe96ae1e43f` |

**Domain format matters!**Use `https://domain.com` (not just `domain.com`). This matches how Twenty stores Company domains and prevents matching errors.

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#important-rules)  Important Rules

1. **Exact match required** — the value must exactly match the parent record
2. **Map only ONE unique identifier** — don’t include both `companyId` AND `companyDomain`
3. **Case sensitive** — `Acme.com` ≠ `acme.com`

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#step-6-upload-and-map-the-relation)  Step 6: Upload and Map the Relation

1. Navigate to the child object (e.g., People)
2. Click **⋮** → **Import records**
3. Upload your CSV file
4. In the field mapping step:
   - Find your relation column (e.g., `companyDomain`)
   - Map it to the **Company** relation field
5. Complete the remaining mapping
6. Review errors and confirm

Twenty will automatically link each child record to the matching parent.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#step-7-verify-the-import)  Step 7: Verify the Import

After importing:

1. Open a few child records (e.g., People)
2. Verify the relation field shows the correct parent (e.g., Company)
3. Open a parent record and check the related records section

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#common-mistakes-to-avoid)  Common Mistakes to Avoid

| Mistake | Problem | Solution |
| --- | --- | --- |
| **Wrong import order** | Importing People before Companies | Always import parents first, then children |
| **Wrong domain format** | Using `acme.com` instead of `https://acme.com` | Use full URL format with `https://` |
| **Multiple unique fields** | Mapping both `companyId` AND `companyDomain` | Map only ONE unique identifier |
| **Missing relation field** | The relation field doesn’t exist in the data model | Create it in **Settings → Data Model** before importing |
| **Non-existent records** | The parent record doesn’t exist in Twenty | Import parent records first, or check for typos |
| **Case mismatch** | `Acme.com` in file but `acme.com` in Twenty | Ensure exact case matching |

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#linking-to-workspace-members)  Linking to Workspace Members

When linking to Workspace Members (your team):

- Use their **email address**, not their name
- Example: `owner@yourcompany.com`, not “John Smith”

```
taskName,assignedTo
Follow up with client,john@yourcompany.com
Review proposal,jane@yourcompany.com
```

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#faq)  FAQ

What if my parent record doesn\'t have a domain or email?

You have two options:

1. Use the Twenty `id` (export parent records to get their IDs)
2. Create a custom unique field in your data model to store an external ID from your previous system

Can I update relations on existing records?

Yes! Include the child record’s unique identifier (e.g., `email` for People) and the new relation value. The import will update the relation.

Can I import Many-to-Many relationships?

Many-to-Many relations are not yet supported for import. This is planned for H1 2026.

Can I link to multiple object types (like Notes to People AND Companies)?

Relations pointing to multiple object types are not yet supported for import/export. This is on our roadmap.

What happens if a parent record doesn\'t exist?

The import will show an error for that row. You can either:

- Import the parent record first, then re-import
- Fix the reference value
- Remove the row from import

Why is my relation not linking correctly?

Common causes:

- Wrong format (use `https://domain.com` for domains)
- Case mismatch (check exact spelling)
- Parent doesn’t exist (import parents first)
- Mapping multiple identifiers (use only one)

**Remember: Soft-deleted records count toward uniqueness.**If you’re getting “not found” errors but the record seems to exist, check Command Menu → See deleted records. The parent may have been soft-deleted.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv\\#troubleshooting)  Troubleshooting

Having issues? Check:

- [How to Fix Import Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors)
- [Import Relations Capabilities](https://docs.twenty.com/user-guide/data-migration/capabilities/import-relations)
- [Uniqueness Constraints](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints)

Was this page helpful?

YesNo

[Import Contacts via CSV\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv) [Update Existing Records via Import\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms

[Skip to main content](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

How-Tos

Migrating from Other CRMs

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

- How-Tos


##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference

- How-Tos



  - [Prepare Your CSV Files](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files)
  - [Import Companies via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv)
  - [Import Contacts via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv)
  - [Import Relations Between Objects via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv)
  - [Update Existing Records via Import](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import)
  - [Fix Import Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors)
  - [Export Your Data](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data)
  - [Import Data via API](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api)
  - [Migrating from Other CRMs](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms)
  - [Migrating from Self-Hosted to Cloud](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud)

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

- [Overview](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#overview)
- [Step 1: Audit Your Current Data](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#step-1-audit-your-current-data)
- [Step 2: Map Your Data Model](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#step-2-map-your-data-model)
- [Step 3: Set Up Your Twenty Workspace](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#step-3-set-up-your-twenty-workspace)
- [Create Custom Objects and Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#create-custom-objects-and-fields)
- [Invite Your Team](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#invite-your-team)
- [Step 4: Export from Your Current CRM](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#step-4-export-from-your-current-crm)
- [Step 5: Clean and Format Your Data](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#step-5-clean-and-format-your-data)
- [Remove Duplicates](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#remove-duplicates)
- [Format Fields Correctly](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#format-fields-correctly)
- [Add Relation Columns](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#add-relation-columns)
- [Update User References](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#update-user-references)
- [Step 6: Import to Twenty](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#step-6-import-to-twenty)
- [Import Each Object](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#import-each-object)
- [Step 7: Large Migrations (50,000+ Records)](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#step-7-large-migrations-50000%2B-records)
- [Step 8: Post-Migration Setup](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#step-8-post-migration-setup)
- [Recreate Views](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#recreate-views)
- [Recreate Workflows](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#recreate-workflows)
- [Configure Roles and Permissions](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#configure-roles-and-permissions)
- [Connect Email and Calendar](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#connect-email-and-calendar)
- [Train Your Team](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#train-your-team)
- [Common Issues and Solutions](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#common-issues-and-solutions)
- [Post-Migration Checklist](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#post-migration-checklist)
- [Data Integrity](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#data-integrity)
- [Configuration](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#configuration)
- [Team Readiness](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#team-readiness)
- [FAQ](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#faq)
- [Need Help?](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms#need-help)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#overview)  Overview

This guide walks you through migrating your data from any CRM to Twenty. The process involves auditing your data, preparing your Twenty workspace, exporting from your current system, and importing into Twenty.

Views, workflows, and permissions must be recreated manually after migration. Plan time for this configuration work.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#step-1-audit-your-current-data)  Step 1: Audit Your Current Data

Migration is an opportunity for a fresh start. Don’t bring over clutter.**What to keep:**

- Active contacts and companies
- Open opportunities and deals
- Important notes and activities
- Custom fields you actually use

**What to leave behind:**

- Outdated contacts (no activity in 2+ years)
- Duplicate records
- Test data
- Unused custom fields

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#step-2-map-your-data-model)  Step 2: Map Your Data Model

Create a mapping document between your current CRM and Twenty:

| Your CRM | Twenty |
| --- | --- |
| Account / Organization | **Company** |
| Contact / Person | **People** |
| Deal / Opportunity | **Opportunity** |
| Activity | **Task** or **Note** |
| Custom Object | **Custom Object** |

**For each field, document:**

- The source field name
- The target Twenty field
- Any format transformations needed (dates, phone numbers, etc.)

Keep this mapping document handy during import—you’ll reference it when mapping columns.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#step-3-set-up-your-twenty-workspace)  Step 3: Set Up Your Twenty Workspace

Before importing data, prepare your Twenty workspace:

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#create-custom-objects-and-fields)  Create Custom Objects and Fields

1. Go to **Settings → Data Model**
2. Create any custom objects you need
3. Add custom fields to standard and custom objects
4. Configure field settings (unique, required, select options, etc.)

**Fields must exist before import.**The CSV import creates records, not fields. Create all custom fields in Settings → Data Model before importing.

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#invite-your-team)  Invite Your Team

**Invite users BEFORE importing data.**If your data includes user references (Account Owner, Assignee, etc.), those users must exist in Twenty before import. Otherwise, those relations cannot be mapped.

1. Go to **Settings → Members**
2. Invite all team members
3. **Wait for everyone to accept** their invitation
4. Verify all users appear in your Members list

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#step-4-export-from-your-current-crm)  Step 4: Export from Your Current CRM

Export your data from your current CRM:

1. Look for an **Export** function (usually under Settings, Data Management, or Admin)
2. Export to **CSV format** when possible\n3. Export each object type separately (Companies, Contacts, Deals, etc.)
4. Include all fields you want to migrate

**Export these objects (in this order for reference):**

1. Companies / Accounts / Organizations
2. Contacts / People
3. Deals / Opportunities
4. Notes and Activities
5. Custom objects

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#step-5-clean-and-format-your-data)  Step 5: Clean and Format Your Data

Open each exported CSV in a spreadsheet application and prepare it for Twenty.

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#remove-duplicates)  Remove Duplicates

1. Sort by the unique field (email for People, domain for Companies)
2. Remove or merge duplicate rows
3. Verify no duplicates exist in Twenty already

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#format-fields-correctly)  Format Fields Correctly

| Field Type | Required Format |
| --- | --- |
| **Domain** | `https://domain.com` |
| **Email** | `name@domain.com` (must be unique) |
| **Date** | `YYYY-MM-DD` |
| **Phone** | Three columns: Number, Country Code, Calling Code |
| **Boolean** | `TRUE` or `FALSE` (uppercase) |
| **Select fields** | Use API names, not display labels |

**Domain format is critical.**Use `https://domain.com` (not `domain.com` or `www.domain.com`). This matches Twenty’s format and prevents duplicates when you connect email/calendar sync.

See [How to Prepare Your CSV Files](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files) for complete formatting requirements for all field types.

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#add-relation-columns)  Add Relation Columns

To link records (e.g., People to Companies), add a column with the parent’s unique identifier.**Example: People CSV with Company link**

```\nfirstName,lastName,email,companyDomain\nJohn,Smith,john@acme.com,https://acme.com\nJane,Doe,jane@widgets.co,https://widgets.co\n```\n
See [How to Import Relations](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv) for detailed instructions on linking records.

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#update-user-references)  Update User References

If your data includes user assignments (Owner, Assignee):

1. Add a column with the **user’s email** (not just their ID from the old system)
2. Use the same email addresses that users used to join your Twenty workspace

See [How to Prepare Your CSV Files](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files) for complete formatting guide.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#step-6-import-to-twenty)  Step 6: Import to Twenty

**Import Order Matters!**Always import in this order:

1. **Companies** first (no dependencies)
2. **People** second (link to Companies)
3. **Opportunities** third (link to Companies/People)
4. **Notes and Tasks** (link to records)
5. **Custom objects** following their dependencies

The parent record must exist before you can reference it.

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#import-each-object)  Import Each Object

For each CSV file, in order:

1. Navigate to the object in Twenty
2. Click **⋮ → Import records**
3. Upload the CSV file
4. Map columns to fields:
   - Map user email columns to the appropriate relation fields
   - Map relation columns (like `companyDomain`) to relation fields
5. Review and fix any errors in the UI
6. Confirm the import
7. Verify a few records before proceeding to the next file

**Detailed guides:**

- [How to Import Companies](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv)
- [How to Import Contacts](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv)
- [How to Import Relations](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv)

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#step-7-large-migrations-50000+-records)  Step 7: Large Migrations (50,000+ Records)

For large migrations:

| Volume | Recommended Approach |
| --- | --- |
| Under 10,000 records | Single CSV import |
| 10,000 - 50,000 records | Split into multiple CSV files |
| 50,000+ records | Use the API |

**For API imports:**

- Faster and more reliable for large datasets
- Supports batch operations (up to 60 records per call)
- See [How to Import Data via API](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api)

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#step-8-post-migration-setup)  Step 8: Post-Migration Setup

After importing data, complete your workspace configuration:

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#recreate-views)  Recreate Views

- Set up saved views with filters, sorts, and column configurations
- Create any kanban or calendar views you need

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#recreate-workflows)  Recreate Workflows

- Rebuild your automations in **Settings → Workflows**
- Start with the most critical workflows
- Test each one before relying on it

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#configure-roles-and-permissions)  Configure Roles and Permissions

- Set up roles in **Settings → Roles**
- Assign users to appropriate roles

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#connect-email-and-calendar)  Connect Email and Calendar

- Each user connects their own account in **Settings → Accounts**
- Twenty will start syncing emails to contact records
- See [Email & Calendar](https://docs.twenty.com/user-guide/calendar-emails/overview)

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#train-your-team)  Train Your Team

- Walk through the new interface together
- Document any team-specific processes

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#common-issues-and-solutions)  Common Issues and Solutions

| Issue | Cause | Solution |
| --- | --- | --- |
| **Duplicate errors** | Email/domain already exists | Remove duplicates from file, or include unique identifier to update existing records |
| **Relation not found** | Parent record doesn’t exist | Import parent objects first (Companies before People) |
| **Missing fields** | Custom field doesn’t exist | Create field in Settings → Data Model before importing |
| **Select field errors** | Using display labels | Use API names (enable Advanced mode in Settings to find them) |
| **User relation empty** | User hasn’t accepted invite | Ensure all users accept invitations before importing |

See [How to Fix Import Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors) for detailed troubleshooting steps.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#post-migration-checklist)  Post-Migration Checklist

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#data-integrity)  Data Integrity

All records imported (compare counts with source system)

Relations working correctly (People linked to Companies)

User assignments mapped correctly (Owner, Assignee)

Custom fields populated

No unexpected duplicates

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#configuration)  Configuration

Views recreated

Workflows recreated and tested

Roles and permissions configured

Email/calendar sync connected

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#team-readiness)  Team Readiness

Team trained on new system

Old CRM access plan decided (keep for reference? When to disable?)

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms\\#faq)  FAQ

Can I migrate workflows automatically?

Not currently. Workflows must be recreated manually in Twenty.

What about file attachments?

File attachments are not included in CSV exports. You’ll need to re-upload them manually, migrate via API, or contact our team for assistance.

Can I keep both systems running during migration?

Yes, we recommend keeping your old CRM running until you’ve verified t...

---

## Source: https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud

[Skip to main content](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

How-Tos

Migrating from Self-Hosted to Cloud

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

- How-Tos


##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference

- How-Tos



  - [Prepare Your CSV Files](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files)
  - [Import Companies via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv)
  - [Import Contacts via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv)
  - [Import Relations Between Objects via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv)
  - [Update Existing Records via Import](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import)
  - [Fix Import Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors)
  - [Export Your Data](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data)
  - [Import Data via API](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api)
  - [Migrating from Other CRMs](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms)
  - [Migrating from Self-Hosted to Cloud](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud)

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

- [Overview](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud#overview)
- [Step 1: Create Your Cloud Workspace](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud#step-1-create-your-cloud-workspace)
- [Step 2: Recreate Your Data Model](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud#step-2-recreate-your-data-model)
- [Step 3: Invite All Users](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud#step-3-invite-all-users)
- [Step 4: Export Data from Self-Hosted](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud#step-4-export-data-from-self-hosted)
- [Step 5: Update Workspace Member References](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud#step-5-update-workspace-member-references)
- [Step 6: Plan Your Import Order](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud#step-6-plan-your-import-order)
- [Step 7: Import to Cloud](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud#step-7-import-to-cloud)
- [Step 8: Recreate Configuration](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud#step-8-recreate-configuration)
- [Views](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud#views)
- [Workflows](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud#workflows)
- [Roles and Permissions](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud#roles-and-permissions)
- [Integrations](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud#integrations)
- [Post-Migration Checklist](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud#post-migration-checklist)
- [FAQ](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud#faq)
- [Need Help?](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud#need-help)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud\\#overview)  Overview

This guide walks you through migrating your data from a Twenty self-hosted instance to Twenty Cloud. The process involves setting up your cloud workspace, exporting your data, and re-importing it.

Views, workflows, and roles must be recreated manually after migration. Plan time for this configuration work.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud\\#step-1-create-your-cloud-workspace)  Step 1: Create Your Cloud Workspace

1. Go to [app.twenty.com](https://app.twenty.com/) and create a new workspace
2. Complete the initial setup wizard
3. Note your new workspace URL

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud\\#step-2-recreate-your-data-model)  Step 2: Recreate Your Data Model

Before importing data, recreate your custom objects and fields:

1. Go to **Settings → Data Model** in your cloud instance
2. Create custom objects that match your self-hosted setup
3. Add custom fields to standard and custom objects
4. Configure field settings (unique, required, etc.)

Take screenshots of your self-hosted data model for reference, or keep both instances open side by side.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud\\#step-3-invite-all-users)  Step 3: Invite All Users

**Critical: Invite users BEFORE importing data.**Users must accept their invitations before you import any records that reference them (like Account Owner fields). If users don’t exist yet, those relations cannot be mapped.

1. Go to **Settings → Members** in your cloud instance
2. Invite all team members who had accounts on self-hosted
3. **Wait for everyone to accept** their invitation
4. Verify all users appear in your Members list

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud\\#step-4-export-data-from-self-hosted)  Step 4: Export Data from Self-Hosted

Export each object from your self-hosted instance:

1. Navigate to each object (Companies, People, Opportunities, etc.)
2. Configure the view to show **all columns** you want to migrate
3. Click **⋮ → Export view**
4. Save each CSV file with a clear name (e.g., `companies-export.csv`)

**Export in this order** (for reference when importing):

1. Companies
2. People
3. Opportunities
4. Custom objects (following their dependencies)
5. Tasks, Notes

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud\\#step-5-update-workspace-member-references)  Step 5: Update Workspace Member References

The exported CSVs contain user IDs from your self-hosted instance. These IDs won’t match your cloud instance, so you need to replace them with emails.**For each CSV file with user references (Owner, Assignee, etc.):**

1. Open the CSV in a spreadsheet application
2. Add a new column next to each user ID column (e.g., `accountOwnerEmail` next to `accountOwnerId`)
3. Fill in the **email address** of each user
4. You can delete the old ID column or leave it (it will be skipped during import)

**Example:**Before:

```
name,domain,accountOwnerId
Acme Corp,https://acme.com,old-uuid-123
```

After:

```
name,domain,accountOwnerEmail
Acme Corp,https://acme.com,john@yourcompany.com
```

Use the same email addresses that users used to accept their cloud workspace invitation.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud\\#step-6-plan-your-import-order)  Step 6: Plan Your Import Order

Import files in the correct order to maintain relationships:

1. **Companies** first (no dependencies)
2. **People** second (link to Companies)
3. **Opportunities** third (link to Companies and People)
4. **Custom objects** (following their dependencies)
5. **Tasks and Notes** last (link to other records)

See [How to Import Relations](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv) for details on maintaining relationships.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud\\#step-7-import-to-cloud)  Step 7: Import to Cloud

For each CSV file, in order:

1. Navigate to the object in your cloud instance
2. Click **⋮ → Import records**
3. Upload the CSV file
4. Map columns to fields:
   - Map user email columns to the appropriate relation fields
   - Map other columns as usual
5. Review and fix any errors
6. Confirm the import
7. Verify a few records before proceeding to the next file

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud\\#step-8-recreate-configuration)  Step 8: Recreate Configuration

After importing data, manually recreate:

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud\\#views)  Views

- Recreate saved views with filters, sorts, and column configurations
- Set up any kanban or calendar views

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud\\#workflows)  Workflows

- Recreate automations in **Settings → Workflows**
- Test each workflow before relying on it

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud\\#roles-and-permissions)  Roles and Permissions

- Configure roles in **Settings → Roles**
- Assign users to appropriate roles

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud\\#integrations)  Integrations

- Reconnect email and calendar sync for each user
- Reconfigure any API integrations with new API keys

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud\\#post-migration-checklist)  Post-Migration Checklist

All data imported successfully

Relations between objects working correctly

User assignments (Owner, Assignee) mapped correctly

Views recreated

Workflows recreated and tested

Roles and permissions configured

Email/calendar sync reconnected

API integrations updated with new keys

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud\\#faq)  FAQ

Can I migrate workflows automatically?

Not currently. Workflows must be recreated manually in your cloud instance.

What about file attachments and images?

File attachments are not included in CSV exports. You’ll need to re-upload any attachments manually, migrate them via API or contact our team for assistance with large migrations.

Can I keep both instances running during migration?

Yes, we recommend keeping your self-hosted instance running until you’ve verified the cloud migration is complete. Just be careful not to create new data in both places.

What if a user hasn\'t accepted their invitation yet?

Records referencing that user will fail to import or the relation will be empty. Ensure all users accept invitations before importing data.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud\\#need-help)  Need Help?

For complex migrations or large datasets, contact us at [contact@twenty.com](mailto:contact@twenty.com) or explore our [Implementation Services](https://docs.twenty.com/user-guide/getting-started/capabilities/implementation-services).

Was this page helpful?

YesNo

[Migrating from Other CRMs\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms) [Calendar & Emails\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/calendar-emails/overview)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files

[Skip to main content](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

How-Tos

Prepare Your CSV Files

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

- How-Tos


##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference

- How-Tos



  - [Prepare Your CSV Files](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files)
  - [Import Companies via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv)
  - [Import Contacts via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv)
  - [Import Relations Between Objects via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv)
  - [Update Existing Records via Import](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import)
  - [Fix Import Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors)
  - [Export Your Data](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data)
  - [Import Data via API](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api)
  - [Migrating from Other CRMs](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms)
  - [Migrating from Self-Hosted to Cloud](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud)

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

- [Overview](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#overview)
- [Step 1: Check File Requirements](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#step-1-check-file-requirements)
- [Step 2: Download the Sample File](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#step-2-download-the-sample-file)
- [Step 3: Remove Duplicate Values](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#step-3-remove-duplicate-values)
- [Step 4: Format Each Field Type Correctly](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#step-4-format-each-field-type-correctly)
- [Text Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#text-fields)
- [Email Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#email-fields)
- [Domain Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#domain-fields)
- [Phone Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#phone-fields)
- [Address Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#address-fields)
- [Date Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#date-fields)
- [Number Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#number-fields)
- [Currency Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#currency-fields)
- [Boolean Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#boolean-fields)
- [Select Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#select-fields)
- [Multi-Select Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#multi-select-fields)
- [Array Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#array-fields)
- [Rating Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#rating-fields)
- [Links/URL Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#links%2Furl-fields)
- [JSON Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#json-fields)
- [ID Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#id-fields)
- [Step 5: Add Relation Columns (If Linking Records)](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#step-5-add-relation-columns-if-linking-records)
- [Step 6: Ensure Fields Exist in Twenty](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#step-6-ensure-fields-exist-in-twenty)
- [Step 7: Final Checklist](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#step-7-final-checklist)
- [Common Mistakes to Avoid](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#common-mistakes-to-avoid)
- [Next Steps](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files#next-steps)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#overview)  Overview

This guide walks you through preparing your CSV file for a successful import. Follow these steps in order to avoid errors.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#step-1-check-file-requirements)  Step 1: Check File Requirements

Before you start, ensure your file meets these requirements:

| Requirement | Details |
| --- | --- |
| **Format** | CSV, XLSX, or XLS |
| **Size limit** | 10,000 records per file |
| **Encoding** | UTF-8 recommended |
| **Structure** | One object type per file |

For datasets larger than 10,000 records, split into multiple files or use the [API import](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api).

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#step-2-download-the-sample-file)  Step 2: Download the Sample File

**This is the most important step.** The sample file shows you the exact column names and format Twenty expects.

1. Go to the object view (People, Companies, etc.)
2. Click **⋮** → **Import records**
3. Click **Download sample file**
4. Use this file as your template

**Pro tip:** Export a few existing records instead. This gives you real examples of how data should be formatted, and the column names will map automatically during import.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#step-3-remove-duplicate-values)  Step 3: Remove Duplicate Values

Twenty enforces uniqueness on certain fields. Duplicates will cause import errors.

| Object | Unique Fields |
| --- | --- |
| **People** | `id`, `email` |
| **Companies** | `id`, `domain` |
| **Custom objects** | `id`, plus any field you marked as unique |

**Before importing:**

1. Sort your spreadsheet by the unique field (email or domain)
2. Remove or merge duplicate rows
3. Check for duplicates that already exist in Twenty

**Soft-deleted records count toward uniqueness.** Records in Command Menu → See deleted records will cause duplicate errors. Delete them permanently or restore and update them.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#step-4-format-each-field-type-correctly)  Step 4: Format Each Field Type Correctly

Different field types require specific formats. Here’s the complete reference:

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#text-fields)  Text Fields

- No special formatting required
- Leading/trailing spaces are automatically trimmed

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#email-fields)  Email Fields

- Must be valid email format: `name@domain.com`
- Must be unique (no duplicates in file or in Twenty)
- For additional emails, use this format in the **Emails / Additional Emails** column:

```
[\"jane@twenty.com\",\"jane.doe@twenty.com\"]
```

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#domain-fields)  Domain Fields

- **Recommended format**: `https://domain.com`
- This matches the format used by mailbox/calendar sync (prevents duplicates)
- Fill both columns:
  - **Domain / Domain Label**: `domain.com`
  - **Domain / Domain URL**: `https://domain.com`
- Must be unique within your file and in Twenty

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#phone-fields)  Phone Fields

Phone is a **nested field** requiring multiple columns:

| Column | Example |
| --- | --- |
| **Phones / Primary Phone Number** | `4159095555` |
| **Phones / Primary Phone Country Code** | `US` |
| **Phones / Primary Phone Calling Code** | `+1` |

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#address-fields)  Address Fields

Address is a **nested field** with multiple columns (some can be left empty):

- **Address / Address 1**: Street address line 1
- **Address / Address 2**: Street address line 2 (optional)
- **Address / City**: City name
- **Address / State**: State or province
- **Address / Country**: Country name
- **Address / Post Code**: Postal/ZIP code

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#date-fields)  Date Fields

Use consistent formatting throughout your file:

- `YYYY-MM-DD` (recommended): `2024-03-15`
- ISO 8601: `2024-03-15T10:30:00Z`

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#number-fields)  Number Fields

- Numbers only (no text)
- Use period for decimals: `1234.56`
- No thousands separators (not `1,234.56`)

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#currency-fields)  Currency Fields

Currency is a **nested field** requiring two columns that **both must be filled**:

| Column | Example |
| --- | --- |
| **Amount / Amount** | `1234.56` |
| **Amount / Currency** | `USD` |

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#boolean-fields)  Boolean Fields

Use uppercase: `TRUE` or `FALSE`

Lowercase `true` or `false` will not work.

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#select-fields)  Select Fields

Use the **API name** of the option, not the display label.**How to find API names:**

1. Go to **Settings → Data Model**
2. Select the object and field
3. Enable **Advanced mode** (toggle at bottom right)
4. Copy the API name (e.g., `OPTION_1`, not “Option 1”)

New select options are not created automatically. Add them in **Settings → Data Model** before importing.

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#multi-select-fields)  Multi-Select Fields

Use API names in array format:

```
[\"VALUE1\",\"VALUE2\"]
```

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#array-fields)  Array Fields

Use JSON array format:

```
[\"value1\",\"value2\"]
```

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#rating-fields)  Rating Fields

Use the format: `RATING_1`, `RATING_2`, `RATING_3`, `RATING_4`, or `RATING_5`

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#links/url-fields)  Links/URL Fields

Fill both columns:

- **Links / Link Label**: `Twenty`
- **Links / Link URL**: `https://twenty.com`

For secondary links, use the **Links / Secondary Links** column:

```
[{\"url\":\"https://twenty.com\",\"label\":\"Twenty\"}]
```

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#json-fields)  JSON Fields

Use valid JSON format:

```
{\"key\":\"value\",\"key2\":\"value2\"}
```

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#id-fields)  ID Fields

- **Optional**: Twenty auto-generates IDs if not provided
- **Format**: UUID (e.g., `c776ee49-f608-4a77-8cc8-6fe96ae1e43f`)
- **Use case**: Include ID to update existing records instead of creating new ones

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#step-5-add-relation-columns-if-linking-records)  Step 5: Add Relation Columns (If Linking Records)

To link records to other objects (e.g., People to Companies), add a column with the unique identifier of the related record.**Example**: Linking People to CompaniesAdd a column to your People CSV:

```
firstName,lastName,email,companyDomain
John,Smith,john@acme.com,https://acme.com
Jane,Doe,jane@widgets.co,https://widgets.co
```

**Important rules for relations:**

- The parent record must already exist in Twenty
- Use the **Domain URL** format (`https://domain.com`), not the label
- Map only ONE unique identifier (don’t include both `companyId` AND `companyDomain`)
- For Workspace Members, use their **email** (not name)

**Import Order Matters!**Import the “one” side before the “many” side:

1. **Companies** first
2. **People** second (with company reference)
3. **Opportunities** third

The parent record must exist before you can reference it.

See [How to Import Relations](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv) for detailed instructions.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#step-6-ensure-fields-exist-in-twenty)  Step 6: Ensure Fields Exist in Twenty

The import creates **records**, not **fields**. All fields you want to import must already exist in your data model.**Before importing:**

1. Go to **Settings → Data Model**
2. Select your object
3. Create any custom fields you need
4. Note the exact field names (they must match your column headers)

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#step-7-final-checklist)  Step 7: Final Checklist

Before uploading your file, verify:

File is CSV, XLSX, or XLS format

File has fewer than 10,000 records

Encoding is UTF-8

No duplicate emails (for People) or domains (for Companies)

Dates use consistent format throughout

Domains use `https://domain.com` format

Boolean fields use `TRUE` or `FALSE` (uppercase)

Select fields use API names, not display labels

All custom fields exist in Settings → Data Model

Parent records imported before child records

Relation columns reference existing records

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#common-mistakes-to-avoid)  Common Mistakes to Avoid

| Mistake | Solution |
| --- | --- |
| Using `true` instead of `TRUE` | Boolean values must be uppercase |
| Using display labels for Select fields | Find and use API names in Settings |
| Importing People before Companies | Always import parent objects first |
| Missing currency code for Currency fields | Fill both Amount and Currency columns |
| Wrong domain format | Use `https://domain.com` consistently |
| Mapping multiple unique fields for relations | Map only ONE (domain OR id, not both) |

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files\\#next-steps)  Next Steps

Your file is ready! Now:

- [Import Companies](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv) (import these first)
- [Import Contacts](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv)
- [Fix any import errors](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors)

Was this page helpful?

YesNo

[Error Handling & Validation\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-migration/capabilities/error-handling) [Import Companies via CSV\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import

[Skip to main content](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

How-Tos

Update Existing Records via Import

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

- How-Tos


##### Data Migration

- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)
- Reference

- How-Tos



  - [Prepare Your CSV Files](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files)
  - [Import Companies via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-companies-via-csv)
  - [Import Contacts via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-contacts-via-csv)
  - [Import Relations Between Objects via CSV](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv)
  - [Update Existing Records via Import](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import)
  - [Fix Import Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors)
  - [Export Your Data](https://docs.twenty.com/user-guide/data-migration/how-tos/export-your-data)
  - [Import Data via API](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api)
  - [Migrating from Other CRMs](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-other-crms)
  - [Migrating from Self-Hosted to Cloud](https://docs.twenty.com/user-guide/data-migration/how-tos/migrating-from-self-hosted-to-cloud)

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

- [Overview](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import#overview)
- [How It Works](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import#how-it-works)
- [Step 1: Export Your Current Data](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import#step-1-export-your-current-data)
- [What Gets Exported](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import#what-gets-exported)
- [Step 2: Edit the CSV File](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import#step-2-edit-the-csv-file)
- [Example: Updating Job Titles](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import#example-updating-job-titles)
- [Step 3: Import the Updated File](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import#step-3-import-the-updated-file)
- [Choosing the Right Unique Identifier](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import#choosing-the-right-unique-identifier)
- [Using Custom Unique Fields](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import#using-custom-unique-fields)
- [Step 4: Verify the Updates](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import#step-4-verify-the-updates)
- [What About Fields Not in Your File?](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import#what-about-fields-not-in-your-file)
- [Combining Updates and New Records](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import#combining-updates-and-new-records)
- [Common Mistakes to Avoid](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import#common-mistakes-to-avoid)
- [FAQ](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import#faq)
- [Best Practices](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import#best-practices)
- [Troubleshooting](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import#troubleshooting)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import\\#overview)  Overview

Need to update many records at once? Instead of editing them one by one, use the CSV import to bulk update existing records.**Use cases:**

- Update job titles for multiple people
- Change company information in bulk
- Add data to new custom fields
- Correct data errors across many records

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import\\#how-it-works)  How It Works

When you import a file containing a **unique identifier** that matches an existing record, Twenty updates that record instead of creating a duplicate.

| If unique identifier… | Twenty will… |
| --- | --- |
| Matches an existing record | **Update** the existing record |
| Doesn’t match any record | **Create** a new record |
| Is missing from your file | **Create** a new record (with auto-generated ID) |

**Multi-Select fields are overwritten, not merged.**If a record has `Option A` and `Option B` selected, and you import `[\"Option C\"]`, the record will only have `Option C` after import. The import replaces all previous selections—it does not add to them.To keep existing values, include them all in your import: `[\"Option A\",\"Option B\",\"Option C\"]`

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import\\#step-1-export-your-current-data)  Step 1: Export Your Current Data

First, export the records you want to update:

1. Navigate to the object (People, Companies, etc.)
2. **Add the columns you need** — click **Options → Fields** to show the fields you want to update
3. **Filter if needed** — narrow down to only the records you want to update
4. Click **⋮** → **Export view**
5. Save the CSV file

**Why export first?** The exported file has the correct format, includes unique identifiers, and maps automatically during import.

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import\\#what-gets-exported)  What Gets Exported

- All visible columns in your current view
- The record’s unique identifiers (`id`, `email`, `domain`)
- Current field values you can modify

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import\\#step-2-edit-the-csv-file)  Step 2: Edit the CSV File

Open the exported file in your spreadsheet application (Excel, Google Sheets, etc.):

1. **Keep the unique identifier column** — don’t delete `id`, `email`, or `domain`
2. **Update the values** in the columns you want to change
3. **Remove columns you don’t need to update** (optional, but cleaner)
4. **Don’t change unique identifier values** — or Twenty will create new records

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import\\#example-updating-job-titles)  Example: Updating Job Titles

**Exported file:**

```
id,email,firstName,lastName,jobTitle
550e8400-e29b-41d4-a716-446655440001,john@acme.com,John,Smith,Sales Rep
550e8400-e29b-41d4-a716-446655440002,jane@acme.com,Jane,Doe,Sales Rep
550e8400-e29b-41d4-a716-446655440003,bob@acme.com,Bob,Johnson,Sales Rep
```

**After your edits:**

```
id,email,firstName,lastName,jobTitle
550e8400-e29b-41d4-a716-446655440001,john@acme.com,John,Smith,Account Executive
550e8400-e29b-41d4-a716-446655440002,jane@acme.com,Jane,Doe,Senior Account Executive
550e8400-e29b-41d4-a716-446655440003,bob@acme.com,Bob,Johnson,Account Executive
```

**Don’t change the unique identifier values.**If you change `john@acme.com` to `john.smith@acme.com`, Twenty will create a new record instead of updating the existing one.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import\\#step-3-import-the-updated-file)  Step 3: Import the Updated File

1. Navigate to the object
2. Click **⋮** → **Import records**
3. Upload your edited CSV file
4. **Ensure the unique identifier is mapped** — verify `email`, `domain`, or `id` is mapped correctly
5. Review the field mappings
6. Check for errors
7. Click **Confirm**

Twenty matches records by the unique identifier and updates them with new values.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import\\#choosing-the-right-unique-identifier)  Choosing the Right Unique Identifier

| Object | Recommended | Alternative | Notes |
| --- | --- | --- | --- |
| **People** | `email` | `id` | Email is human-readable |
| **Companies** | `domain` | `id` | Domain is human-readable |
| **Custom objects** | Any unique field | `id` | Use your custom unique field |

**Use only ONE unique identifier.** Don’t map both `email` AND `id`. This can cause confusion and errors.

### [​](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import\\#using-custom-unique-fields)  Using Custom Unique Fields

If you have a custom field marked as unique (like an external ID from another system):

1. Include that field in your export and import
2. Map it during import
3. Twenty will match on that field

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import\\#step-4-verify-the-updates)  Step 4: Verify the Updates

After importing:

1. Open a few updated records
2. Verify the changes were applied
3. Check that no duplicate records were created

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import\\#what-about-fields-not-in-your-file)  What About Fields Not in Your File?

**Fields not included in your import file remain unchanged.**

| Your file includes… | Result |
| --- | --- |
| `email`, `jobTitle` | Only `jobTitle` is updated; other fields stay the same |
| `email`, `jobTitle`, `phone` | `jobTitle` and `phone` are updated |

This means you only need to include the fields you want to change (plus the unique identifier).

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import\\#combining-updates-and-new-records)  Combining Updates and New Records

You can update existing records AND create new ones in the same import:

```
email,firstName,lastName,jobTitle
john@acme.com,John,Smith,Senior Manager    ← Updates existing (email matches)
newperson@acme.com,New,Person,Analyst      ← Creates new (email doesn\'t match)
```

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import\\#common-mistakes-to-avoid)  Common Mistakes to Avoid

| Mistake | Problem | Result | Solution |
| --- | --- | --- | --- |
| **Changing unique identifier** | Changed `john@acme.com` to `john.smith@acme.com` | Creates new record instead of updating | Keep unique identifiers unchanged |
| **Multiple unique fields** | Mapping both `email` AND `id` | Potential matching conflicts | Map only ONE unique identifier |
| **No unique identifier** | File only has `firstName`, `lastName`, `jobTitle` | All rows create new records | Always include `email`, `domain`, or `id` |
| **Case mismatch** | File has `John@acme.com` but Twenty has `john@acme.com` | Creates new record | Export from Twenty to get exact values |

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import\\#faq)  FAQ

What if some records don\'t exist yet?

Records with unique identifiers that don’t match existing records will be created as new records. This lets you update and create in the same import.

Can I clear/empty a field value?

Yes, leave the cell empty in your CSV. The import will clear that field’s value on the existing record.

What happens to fields I don\'t include in the import?

Fields not in your import file remain unchanged on existing records. Only fields you include are updated.

Can I update relation fields (like Company)?

Yes! Include the relation’s unique identifier (e.g., `companyDomain`) and map it to the relation field. The relation will be updated.

How do I know which records will be updated vs. created?

During the import review step, Twenty shows you how many records will be updated vs. created based on unique identifier matches.

Can I undo a bulk update?

There’s no automatic undo. We recommend exporting your data as a backup before making bulk updates.

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import\\#best-practices)  Best Practices

1. **Export first** — always start from an export to ensure correct format
2. **Backup before updating** — export your data before making bulk changes
3. **Test with a few records** — try updating 5-10 records first before doing a large batch
4. **Use human-readable identifiers** — `email` and `domain` are easier to verify than `id`
5. **Only include necessary columns** — fewer columns means less chance for errors

## [​](https://docs.twenty.com/user-guide/data-migration/how-tos/update-existing-records-via-import\\#troubleshooting)  Troubleshooting

Having issues? Check:

- [How to Fix Import Errors](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors)
- [Uniqueness Constraints](https://docs.twenty.com/user-guide/data-migration/capabilities/uniqueness-constraints)
- [Field Mapping Reference](https://docs.twenty.com/user-guide/data-migration/capabilities/field-mapping)

Was this page helpful?

YesNo

[Import Relations Between Objects via CSV\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv) [Fix Import Errors\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-migration/how-tos/fix-import-errors)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/data-migration/overview

[Skip to main content](https://docs.twenty.com/user-guide/data-migration/overview#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Data Migration

Data Migration

Search...

Ctrl K

##### Overview

- [User Guide](https://docs.twenty.com/user-guide/introduction)

##### Data Model

- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)
- Reference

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

- [Import Methods](https://docs.twenty.com/user-guide/data-migration/overview#import-methods)
- [CSV Import Basics](https://docs.twenty.com/user-guide/data-migration/overview#csv-import-basics)
- [Steps](https://docs.twenty.com/user-guide/data-migration/overview#steps)
- [Importing relations between objects](https://docs.twenty.com/user-guide/data-migration/overview#importing-relations-between-objects)
- [Export Data](https://docs.twenty.com/user-guide/data-migration/overview#export-data)
- [Steps](https://docs.twenty.com/user-guide/data-migration/overview#steps-2)
- [Permissions](https://docs.twenty.com/user-guide/data-migration/overview#permissions)
- [Next Steps](https://docs.twenty.com/user-guide/data-migration/overview#next-steps)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>\n> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/data-migration/overview\\#import-methods)  Import Methods

Twenty supports two main methods for importing data:

| Method | Best For | Volume Limit |
| --- | --- | --- |
| **CSV Import** | Standard migrations, regular updates | 10,000 records per file |
| **API Import** | Large-scale migrations, automation | Unlimited |

For very large datasets (hundreds of thousands of records), use the API. Our [implementation partners](https://docs.twenty.com/user-guide/getting-started/capabilities/implementation-services) can help run these scripts if needed.

## [​](https://docs.twenty.com/user-guide/data-migration/overview\\#csv-import-basics)  CSV Import Basics

You can import data for any object using CSV, XLSX, or XLS files. Each file should contain **only one type of object** (e.g., only People records).

**Fields must exist before import.** Uploading a CSV creates records but does not create fields. If you need custom fields, create them first under **Settings → Data Model**.

### [​](https://docs.twenty.com/user-guide/data-migration/overview\\#steps)  Steps

1. Navigate to the object where you want to import data
2. Click the **⋮** icon on the top right (this is the Command Menu) and click on **Import records**
3. Download the template file to ensure your data is in the expected format
4. Upload your formatted CSV file
5. Map your columns to Twenty fields
6. Review errors (highlighted in yellow) and fix them, directly editing in the UI
7. Confirm the import

### [​](https://docs.twenty.com/user-guide/data-migration/overview\\#importing-relations-between-objects)  Importing relations between objects

You can import relations between objects using the csv import function. You need to reference the related object using a unique field from this object: the `id`, the `email` for People and Workspace Members, the `domain` for companies, any other field set as unique in the data model for any other object.

**Deleted records count toward uniqueness.** Soft-deleted records (visible under Command Menu → See deleted records) are included in uniqueness checks. If you import a record with the same unique value as a deleted record, the deleted record will be restored.

**Import Order Matters!**When importing related objects, upload files in this order:

1. **Companies** first (the “one” side of relationships)
2. **People** second (linked to companies via companyId)
3. **Opportunities** third (linked to companies/people)
4. **Custom objects** with relations last

Why? The “one” side of a one-to-many relationship must exist before you can reference it. For example, the Company record must exist before you import a Person with that company’s ID.

Please refer to [this article](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv) for a step-by-step guide on how to proceed.

## [​](https://docs.twenty.com/user-guide/data-migration/overview\\#export-data)  Export Data

Export your workspace data for backups, reporting, or migration.

### [​](https://docs.twenty.com/user-guide/data-migration/overview\\#steps-2)  Steps

1. Navigate to the object you want to export
2. Configure the view with the columns you need
3. Click **⋮** → **Export view**
4. Save the CSV file

**Only visible columns are exported.** The CSV file will only contain the columns displayed in your current view. Add or hide columns before exporting to control what data is included.

**Export limits**: Up to 20,000 records per export.

## [​](https://docs.twenty.com/user-guide/data-migration/overview\\#permissions)  Permissions

Data import and export require specific permissions:

- **Import**: Requires “Import CSV” permission
- **Export**: Requires “Export CSV” permission

Contact your workspace admin if you don’t have these permissions.

## [​](https://docs.twenty.com/user-guide/data-migration/overview\\#next-steps)  Next Steps

- [Prepare your CSV files](https://docs.twenty.com/user-guide/data-migration/how-tos/prepare-your-csv-files)
- [Import relations between objects](https://docs.twenty.com/user-guide/data-migration/how-tos/import-relations-between-objects-via-csv)
- [Import via API for large datasets](https://docs.twenty.com/user-guide/data-migration/how-tos/import-data-via-api)

Was this page helpful?

YesNo

[Data Model FAQ\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/data-model/how-tos/data-model-faq) [Supported File Formats\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/data-migration/capabilities/file-formats)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

