# Twenty CRM - Permissions & Access Control

## Table of Contents
- Permissions overview
- SSO configuration
- Permissions FAQ

## Source: https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration

[Skip to main content](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Reference

SSO Configuration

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



  - [Permissions](https://docs.twenty.com/user-guide/permissions-access/capabilities/permissions)
  - [SSO Configuration](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration)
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

- [About SSO](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#about-sso)
- [Supported Providers](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#supported-providers)
- [Setting Up SSO](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#setting-up-sso)
- [Prerequisites](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#prerequisites)
- [Configuration Steps](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#configuration-steps)
- [1\\. Access SSO Settings](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#1-access-sso-settings)
- [2\\. Choose Your Provider](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#2-choose-your-provider)
- [3\\. Configure Your Identity Provider](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#3-configure-your-identity-provider)
- [4\\. Enter Provider Details in Twenty](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#4-enter-provider-details-in-twenty)
- [5\\. Test and Enable](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#5-test-and-enable)
- [User Provisioning](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#user-provisioning)
- [Just-in-Time (JIT) Provisioning](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#just-in-time-jit-provisioning)
- [Manual Provisioning](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#manual-provisioning)
- [Managing SSO Users](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#managing-sso-users)
- [Role Assignment](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#role-assignment)
- [Access Revocation](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#access-revocation)
- [Best Practices](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#best-practices)
- [Security](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#security)
- [User Management](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#user-management)
- [Troubleshooting](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#troubleshooting)
- [Common Issues](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#common-issues)
- [Getting Help](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration#getting-help)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#about-sso)  About SSO

Single Sign-On (SSO) allows your team members to log into Twenty using your organization’s identity provider. This provides:

- **Centralized access control**: Manage access from one place
- **Enhanced security**: Leverage your existing security policies
- **Better user experience**: One set of credentials for all tools

## [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#supported-providers)  Supported Providers

Twenty supports SSO with:

- **SAML 2.0**: Works with most enterprise identity providers
- **Google Workspace**: For organizations using Google
- **Microsoft Entra ID**: (formerly Azure AD) For Microsoft environments

## [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#setting-up-sso)  Setting Up SSO

### [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#prerequisites)  Prerequisites

- Organization plan (cloud and self-hosted workspaces)
- Admin access to your identity provider
- Admin access to Twenty workspace

**For self-hosting users willing to set up SSO**, reach out to [contact@twenty.com](mailto:contact@twenty.com)

### [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#configuration-steps)  Configuration Steps

#### [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#1-access-sso-settings)  1\\. Access SSO Settings

1. Go to **Settings → Security**
2. Find the **SSO Configuration** section
3. Click **Configure SSO**

#### [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#2-choose-your-provider)  2\\. Choose Your Provider

Select your identity provider from the list or choose “Custom SAML” for other providers.

#### [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#3-configure-your-identity-provider)  3\\. Configure Your Identity Provider

You’ll need to configure your identity provider with:

- **Entity ID**: Provided by Twenty
- **ACS URL**: The callback URL for authentication
- **Certificate**: For secure communication

#### [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#4-enter-provider-details-in-twenty)  4\\. Enter Provider Details in Twenty

- **SSO URL**: Login URL from your provider
- **Entity ID**: Your provider’s identifier
- **Certificate**: X.509 certificate from your provider

#### [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#5-test-and-enable)  5\\. Test and Enable

1. Click **Test Configuration** to verify setup
2. Enable SSO when testing is successful
3. Configure user provisioning preferences

## [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#user-provisioning)  User Provisioning

### [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#just-in-time-jit-provisioning)  Just-in-Time (JIT) Provisioning

- Users are created automatically on first login
- Assigned default role automatically
- No manual user creation needed

### [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#manual-provisioning)  Manual Provisioning

- Invite users before they can log in
- Pre-assign specific roles
- More control over who can access

## [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#managing-sso-users)  Managing SSO Users

### [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#role-assignment)  Role Assignment

SSO users can be assigned roles like regular users:

1. Go to **Settings → Members**
2. Find the user
3. Change their role as needed

### [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#access-revocation)  Access Revocation

To remove access for SSO users:

- Remove them from your identity provider, or
- Remove them from the Twenty workspace

## [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#best-practices)  Best Practices

### [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#security)  Security

- **Require SSO**: Disable password login for SSO users
- **Regular audits**: Review access periodically
- **Strong IdP policies**: Enforce MFA at the identity provider

### [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#user-management)  User Management

- **Clear naming**: Use consistent naming from your directory
- **Group mapping**: Map IdP groups to Twenty roles (if available)
- **Offboarding process**: Include Twenty in your deprovisioning workflow

## [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#troubleshooting)  Troubleshooting

### [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#common-issues)  Common Issues

- **Certificate errors**: Ensure certificate hasn’t expired
- **URL mismatches**: Verify ACS URL matches exactly
- **User not found**: Check JIT provisioning settings

### [​](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration\#getting-help)  Getting Help

If you encounter issues, contact support with:

- Error messages received
- Identity provider being used
- Configuration details (without sensitive data)

Was this page helpful?

YesNo

[Permissions\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/permissions-access/capabilities/permissions) [Permissions FAQ\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/permissions-access/how-tos/permissions-faq)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/permissions-access/how-tos/permissions-faq

[Skip to main content](https://docs.twenty.com/user-guide/permissions-access/how-tos/permissions-faq#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

How-Tos

Permissions FAQ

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



  - [Permissions FAQ](https://docs.twenty.com/user-guide/permissions-access/how-tos/permissions-faq)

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

- [Roles](https://docs.twenty.com/user-guide/permissions-access/how-tos/permissions-faq#roles)
- [Permissions](https://docs.twenty.com/user-guide/permissions-access/how-tos/permissions-faq#permissions)
- [Settings & Actions](https://docs.twenty.com/user-guide/permissions-access/how-tos/permissions-faq#settings-%26-actions)
- [SSO](https://docs.twenty.com/user-guide/permissions-access/how-tos/permissions-faq#sso)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\n## [​](https://docs.twenty.com/user-guide/permissions-access/how-tos/permissions-faq\\#roles)  Roles\n\nWhat roles come with Twenty by default?\n\nTwenty comes with an **Admin** and **Member** roles by default. You can create additional custom roles based on your team’s needs (e.g., Sales Rep, Manager, Read-Only User).\n\nCan I delete the Admin role?\n\nNo, the Admin role cannot be deleted. There must always be at least one member assigned to the Admin role.\n\nWhat happens when I delete a role?\n\nAny workspace member assigned to that role will be automatically reassigned to the default role.\n\nHow do I set a default role for new members?\n\nGo to **Settings → Roles**, find the **Default Role** option, and select which role new members should automatically receive when they join.\n\nCan I assign multiple roles to one user?\n\nNo, each user can only have one role at a time. Create a custom role if you need a combination of permissions.\n\n## [​](https://docs.twenty.com/user-guide/permissions-access/how-tos/permissions-faq\\#permissions)  Permissions\n\nWhat\'s the difference between object and field permissions?\n\n- **Object permissions**: Control access to entire records (e.g., can see/edit/delete People records)\n- **Field permissions**: Control access to specific fields within an object (e.g., can see but not edit the Salary field)\n\nField permissions allow more granular control over sensitive data.\n\nHow do permission overrides work?\n\nPermissions cascade from global to specific:\n\n1. **All Objects** sets the baseline for all objects\n2. **Object-Level Permissions** can override the global setting for specific objects\n3. **Field-Level Permissions** can override the object setting for specific fields\n\nMore specific settings always take precedence.\n\nWhat do the different permission levels mean?\n\nFor objects:\n\n- **See Records**: View records in lists and detail pages\n- **Edit Records**: Modify existing records\n- **Delete Records**: Soft-delete records (can be restored)\n- **Destroy Records**: Permanently delete records\n\nFor fields:\n\n- **See Field**: View the field value\n- **Edit Field**: Modify the field value\n- **No Access**: Field is completely hidden\n\nCan I restrict access to specific records (row-level permissions)?\n\nRow-level permissions will be available on the **Organization** plan by Q1 2026. This allows you to restrict access to specific records based on criteria (e.g., only see your own opportunities).\n\nHow do I make a field read-only for certain users?\n\n1. Go to **Settings → Roles**\n2. Select the role\n3. Navigate to the object containing the field\n4. Set the field permission to **See Field** (without Edit Field)\n\n## [​](https://docs.twenty.com/user-guide/permissions-access/how-tos/permissions-faq\\#settings-&-actions)  Settings & Actions\n\nWhat settings permissions are available?\n\nYou can control access to:\n\n- API key generation\n- Workspace preferences\n- Role assignment\n- Data model configuration\n- Security settings\n- Workflow management\n\nUse **Settings All Access** to grant full access, or enable specific permissions.\n\nWhat action permissions are available?\n\nYou can control:\n\n- **Send Email**: Ability to send emails from Twenty\n- **Import CSV**: Ability to import data via CSV\n- **Export CSV**: Ability to export data to CSV\n\nUse **Application All Access** to grant all actions, or enable specific ones.\n\n## [​](https://docs.twenty.com/user-guide/permissions-access/how-tos/permissions-faq\\#sso)  SSO\n\nIs SSO available on all plans?\n\nNo, SSO is a Premium feature available on the **Organization** plan only.\n\nWhich identity providers are supported?\n\nTwenty supports:\n\n- **SAML 2.0** (works with most enterprise identity providers)\n- **Google Workspace**\n- **Microsoft Entra ID** (formerly Azure AD)\n\nWhat is Just-in-Time (JIT) provisioning?\n\nWith JIT provisioning, user accounts are automatically created in Twenty when someone logs in via SSO for the first time. They’re assigned the default role automatically.\n\nCan I require SSO for all users?\n\nYes, once SSO is configured, you can disable password login for SSO users to enforce authentication through your identity provider.\n\nWas this page helpful?\n\nYesNo\n\n[SSO Configuration\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration) [Billing\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/billing/overview)\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/permissions-access/overview

[Skip to main content](https://docs.twenty.com/user-guide/permissions-access/overview#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Permissions & Access

Permissions & Access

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

- [What’s in this section](https://docs.twenty.com/user-guide/permissions-access/overview#what%E2%80%99s-in-this-section)
- [Key features](https://docs.twenty.com/user-guide/permissions-access/overview#key-features)
- [Quick links](https://docs.twenty.com/user-guide/permissions-access/overview#quick-links)

> ## Documentation Index
>
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>
> Use this file to discover all available pages before exploring further.

Twenty’s permission system lets you control who can access and modify data in your workspace. Create roles, assign permissions, and configure SSO for secure access.

## [​](https://docs.twenty.com/user-guide/permissions-access/overview\\#what%E2%80%99s-in-this-section)  What’s in this section

[**Permissions** \\\\\n\\\\\nCreate roles and configure object, field, and settings permissions.](https://docs.twenty.com/user-guide/permissions-access/capabilities/permissions)

[**SSO Configuration** \\\\\n\\\\\nSet up Single Sign-On with your identity provider.](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration)

[**FAQ** \\\\\n\\\\\nCommon questions about roles, permissions, and SSO.](https://docs.twenty.com/user-guide/permissions-access/how-tos/permissions-faq)

## [​](https://docs.twenty.com/user-guide/permissions-access/overview\\#key-features)  Key features

- **Role-based access**: Create custom roles with specific permissions
- **Object permissions**: Control who can view, edit, or delete records
- **Field permissions**: Restrict access to sensitive fields
- **Settings permissions**: Control access to workspace configuration
- **SSO integration**: Configure single sign-on for enterprise security (Organization plan)

## [​](https://docs.twenty.com/user-guide/permissions-access/overview\\#quick-links)  Quick links

- [Create a role](https://docs.twenty.com/user-guide/permissions-access/capabilities/permissions#create-a-role)
- [Configure SSO](https://docs.twenty.com/user-guide/permissions-access/capabilities/sso-configuration)
- [Manage team members](https://docs.twenty.com/user-guide/settings/capabilities/member-management)

Was this page helpful?

YesNo

[Widget FAQ\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/dashboards/how-tos/widget-faq) [Permissions\\\\\n\\\\\nNext](https://twenty.com/user-guide/permissions-access/capabilities/permissions)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

