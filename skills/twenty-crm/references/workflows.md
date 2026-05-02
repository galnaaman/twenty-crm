# Twenty CRM - Workflows & Automations

## Table of Contents
- Workflow overview and triggers
- Workflow actions (create record, update record, send email, HTTP request, code action)
- Branches and iterators
- Workflow versions and runs
- Workflow credits
- CRM automation recipes (closed-won, stale opportunities, email alerts, auto-reply, notify teammates)
- Connecting to other tools (webhook trigger, Typeform, product data, PDF, invoices)
- Advanced configurations (arrays in code actions)
- Troubleshooting and FAQ

## Source: https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows

[Skip to main content](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Reference

Send Emails from Workflows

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



  - [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)
  - [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)
  - [Workflow Branches](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches)
  - [Workflow Runs](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs)
  - [Workflow Versions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions)
  - [Workflow Credits](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits)
  - [Use Branches in Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows)
  - [Use Iterator](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator)
  - [Send Emails from Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows)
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

- [Prerequisites](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#prerequisites)
- [Basic Email Workflow](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#basic-email-workflow)
- [Example: Welcome Email for New Contacts](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#example-welcome-email-for-new-contacts)
- [Using Variables in Emails](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#using-variables-in-emails)
- [Available Variables from Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#available-variables-from-triggers)
- [Advanced: Conditional Emails](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#advanced-conditional-emails)
- [Example: Different Emails Based on Lead Source](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#example-different-emails-based-on-lead-source)
- [Sending Emails to Multiple Recipients](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#sending-emails-to-multiple-recipients)
- [Example: Notify Team When Deal Closes](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#example-notify-team-when-deal-closes)
- [Scheduled Follow-up Emails](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#scheduled-follow-up-emails)
- [Example: Follow Up 3 Days After Meeting](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#example-follow-up-3-days-after-meeting)
- [Email Attachments](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#email-attachments)
- [How to Add an Attachment](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#how-to-add-an-attachment)
- [Common Use Cases](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#common-use-cases)
- [Best Practices](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#best-practices)
- [Email Content](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#email-content)
- [Deliverability](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#deliverability)
- [Troubleshooting](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#troubleshooting)
- [Related](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows#related)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

Automatically send emails when specific events occur in your CRM—welcome new contacts, follow up on opportunities, or notify team members.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#prerequisites)  Prerequisites

Before you can send emails from workflows:

1. Connect an email account under **Settings → Accounts**
2. Ensure the account has sending permissions enabled

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#basic-email-workflow)  Basic Email Workflow

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#example-welcome-email-for-new-contacts)  Example: Welcome Email for New Contacts

**Goal**: Send a welcome email when a new person is added to the CRM.**Setup**:

1. **Create workflow**: Go to **Settings → Workflows** and click **\\+ New Workflow**
2. **Add trigger**: Select **Record is Created** → **People**
3. **Add Send Email action**:   - Click **+** to add an action
   - Select **Send Email**
   - Configure the email:

| Field | Value |
| --- | --- |
| **To** | `{{trigger.object.email}}` |
| **Subject** | `Welcome to {{Your Company Name}}` |
| **Body** | `Hi {{trigger.object.firstName}}, ...` |

4. **Test and activate**: Test with a sample record, then activate

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#using-variables-in-emails)  Using Variables in Emails

Reference data from previous steps using `{{variable}}` syntax:

```
Hi {{trigger.object.firstName}},

Thank you for connecting with us!

Your company, {{trigger.object.company.name}}, is now in our system.

Best regards,
The Team
```

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#available-variables-from-triggers)  Available Variables from Triggers

| Trigger Type | Common Variables |
| --- | --- |
| **Record Created/Updated** | `{{trigger.object.fieldName}}` |
| **Manual** | `{{trigger.selectedRecord.fieldName}}` |
| **Webhook** | `{{trigger.body.fieldName}}` |

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#advanced-conditional-emails)  Advanced: Conditional Emails

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#example-different-emails-based-on-lead-source)  Example: Different Emails Based on Lead Source

**Goal**: Send different welcome emails based on where the lead came from.**Setup**:

1. **Trigger**: Record is Created (People)
2. **Add Filter action**:   - Condition: `{{trigger.object.source}}` equals `\"Website\"`
   - If true → continue to website welcome email
3. **Branch for other sources**:   - Create parallel branches for different sources
   - Each branch has its own Send Email action

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#sending-emails-to-multiple-recipients)  Sending Emails to Multiple Recipients

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#example-notify-team-when-deal-closes)  Example: Notify Team When Deal Closes

**Goal**: Email the sales rep and their manager when an opportunity is won.**Setup**:

1. **Trigger**: Record is Updated (Opportunities, Stage = “Closed Won”)
2. **Search Records**: Find the opportunity owner’s manager
3. **Send Email #1**: To opportunity owner   - To: `{{trigger.object.owner.email}}`
   - Subject: `Congratulations on closing {{trigger.object.name}}!`
4. **Send Email #2**: To manager   - To: `{{searchRecords.manager.email}}`
   - Subject: `Deal Won: {{trigger.object.name}}`

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#scheduled-follow-up-emails)  Scheduled Follow-up Emails

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#example-follow-up-3-days-after-meeting)  Example: Follow Up 3 Days After Meeting

**Goal**: Send a follow-up email 3 days after a meeting is logged.**Setup**:

1. **Trigger**: Record is Created (Activities, Type = “Meeting”)
2. **Delay action**: Wait 3 days
3. **Send Email**:   - To: Meeting attendee
   - Subject: Following up on our conversation
   - Body: Reference meeting details from trigger

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#email-attachments)  Email Attachments

You can attach files to emails sent from workflows. The attachment is a static file that you upload when configuring the workflow.

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#how-to-add-an-attachment)  How to Add an Attachment

1. In the **Send Email** action, click on the **Attachments** button
2. Click to upload a file from your computer
3. The file will be attached to all emails sent by this action

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#common-use-cases)  Common Use Cases

| Use Case | Example File |
| --- | --- |
| **Welcome emails** | Company brochure (PDF) |
| **Onboarding sequences** | Getting started guide |
| **Sales follow-ups** | Product catalog or price list |
| **Event confirmations** | Event details or agenda |

Attachments are static—the same file is sent to all recipients. For dynamic documents (like personalized quotes), generate and attach files using a [Logic Function](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty).

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#best-practices)  Best Practices

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#email-content)  Email Content

- Keep subject lines concise and relevant
- Personalize with recipient’s name
- Include a clear call to action
- Test emails before activating

### [​](https://twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#deliverability)  Deliverability

- Don’t send too many emails too quickly
- Use professional email signatures
- Avoid spam trigger words
- Ensure unsubscribe options for marketing emails

### [​](https://twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#troubleshooting)  Troubleshooting

- Verify email account is connected and active
- Check recipient email address is valid
- Review workflow runs for error messages
- Test with your own email address first

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows\\#related)  Related

- [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)
- [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)

Was this page helpful?

YesNo

[Use Iterator\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator) [Send Email Alerts with Tasks Due\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows

[Skip to main content](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Reference

Use Branches in Workflows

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



  - [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)
  - [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)
  - [Workflow Branches](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches)
  - [Workflow Runs](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs)
  - [Workflow Versions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions)
  - [Workflow Credits](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits)
  - [Use Branches in Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows)
  - [Use Iterator](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator)
  - [Send Emails from Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows)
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

- [How Branches Work](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows#how-branches-work)
- [Controlling Which Branch Runs](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows#controlling-which-branch-runs)
- [Example Setup](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows#example-setup)
- [How Filters Work](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows#how-filters-work)
- [Example: Route by Deal Size](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows#example-route-by-deal-size)
- [Creating Branches](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows#creating-branches)
- [Merging Branches Back Together](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows#merging-branches-back-together)
- [Example: Process Then Notify](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows#example-process-then-notify)
- [Best Practices](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows#best-practices)
- [Related](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows#related)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows\\#how-branches-work)  How Branches Work

In the workflow editor, you can create multiple paths (branches) going out from a single node. This allows you to build complex automations with different outcomes.**Important**: When a workflow runs, **all branches execute in parallel by default**. There is no built-in “if/else” logic to choose one branch over another—every path will run simultaneously.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows\\#controlling-which-branch-runs)  Controlling Which Branch Runs

To execute only one branch based on specific conditions, **add a Filter node at the beginning of each branch**.

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows\\#example-setup)  Example Setup

1. Create your workflow with multiple branches from a single node
2. Add a **Filter** node as the first step in each branch
3. Set conditions on each Filter to determine when that branch should continue
4. Only the branch(es) whose Filter conditions are met will proceed

![](https://mintlify.s3.us-west-1.amazonaws.com/twenty/images/user-guide/workflows/branches-with-filters.png)

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows\\#how-filters-work)  How Filters Work

- If the Filter condition is **met**: The branch continues executing
- If the Filter condition is **not met**: The branch stops at the Filter node

This effectively creates conditional logic where only the appropriate branch runs based on your data.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows\\#example-route-by-deal-size)  Example: Route by Deal Size

**Scenario**: When a deal is closed, send different notifications based on deal size.

1. **Trigger**: Opportunity updated (Stage = Closed Won)
2. **Branch 1**: Filter for Amount > $10,000 → Send Slack message to #big-deals
3. **Branch 2**: Filter for Amount ≤ $10,000 → Send email to sales manager

Both branches start, but only the one matching the deal amount will continue past its Filter.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows\\#creating-branches)  Creating Branches

To create a new branch from an existing step, click the **+** button on the step and add your action. You can add multiple branches by clicking **+** multiple times.

1. In the workflow editor, select the step you want to branch from
2. Click the **+** button to add an action
3. This creates one branch
4. Click **+** again on the same step to create additional branches
5. Each branch can have its own sequence of actions

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows\\#merging-branches-back-together)  Merging Branches Back Together

After parallel branches complete their work, you can merge them back into a single path:

1. Complete your branched actions
2. Add a new step that should run after all branches
3. Drag a connection from the last step of each branch to this new step
4. The merged step waits for all connected branches to complete before executing

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows\\#example-process-then-notify)  Example: Process Then Notify

```
Trigger
   │
   ├── Branch A: Update Customer Record
   │
   └── Branch B: Create Support Ticket

       ↘  ↙

   Merged Step: Send Confirmation Email
```

The confirmation email sends only after both the customer update and ticket creation are done.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows\\#best-practices)  Best Practices

- Always use **Filter nodes** at the start of branches when you want conditional execution
- Keep branch conditions **mutually exclusive** to avoid duplicate actions
- Test your workflows with different data to ensure the correct branches run
- **Rename branch steps** descriptively so it’s clear what each path does
- **Merge branches** when you need a final action after parallel processing

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows\\#related)  Related

- [Workflows FAQ](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflows-faq) — answers about parallel execution
- [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions) — available actions for branches

Was this page helpful?

YesNo

[Workflow Credits\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits) [Use Iterator\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![](https://mintlify.s3.us-west-1.amazonaws.com/twenty/images/user-guide/workflows/branches-with-filters.png)

---

## Source: https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator

[Skip to main content](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#content-area)\n\n[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)\n\n[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)\n\nSearch...\n\nNavigation\n\nReference\n\nUse Iterator\n\nSearch...\n\nCtrl K\n\n##### Overview\n\n- [User Guide](https://docs.twenty.com/user-guide/introduction)\n\n##### Data Model\n\n- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)\n- Reference\n\n- How-Tos\n\n\n##### Data Migration\n\n- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)\n- Reference\n\n- How-Tos\n\n\n##### Calendar & Emails\n\n- [Calendar & Emails](https://docs.twenty.com/user-guide/calendar-emails/overview)\n- Reference\n\n- How-Tos\n\n\n##### Workflows\n\n- [Workflows](https://docs.twenty.com/user-guide/workflows/overview)\n- Reference\n\n\n\n  - [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)\n  - [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)\n  - [Workflow Branches](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches)\n  - [Workflow Runs](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs)\n  - [Workflow Versions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions)\n  - [Workflow Credits](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits)\n  - [Use Branches in Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows)\n  - [Use Iterator](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator)\n  - [Send Emails from Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows)\n- How-Tos\n\n\n##### AI\n\n- [AI](https://docs.twenty.com/user-guide/ai/overview)\n- Reference\n\n- How-Tos\n\n\n##### Layout\n\n- [Layout](https://docs.twenty.com/user-guide/layout/overview)\n- Reference\n\n- How-Tos\n\n\n##### Dashboards\n\n- [Dashboards](https://docs.twenty.com/user-guide/dashboards/overview)\n- Reference\n\n- How-Tos\n\n\n##### Permissions & Access\n\n- [Permissions & Access](https://docs.twenty.com/user-guide/permissions-access/overview)\n- Reference\n\n- How-Tos\n\n\n##### Billing\n\n- [Billing](https://docs.twenty.com/user-guide/billing/overview)\n- Reference\n\n- How-Tos\n\n\n##### Settings\n\n- [Settings](https://docs.twenty.com/user-guide/settings/overview)\n- Reference\n\n- How-Tos\n\n\n![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)\n\nEnglish\n\nOn this page\n\n- [When to Use Iterator](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#when-to-use-iterator)\n- [Understanding Iterator](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#understanding-iterator)\n- [Basic Setup](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#basic-setup)\n- [Example: Email Everyone in Search Results](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#example-email-everyone-in-search-results)\n- [Step 1: Search for Records](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#step-1-search-for-records)\n- [Step 2: Check Results Exist](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#step-2-check-results-exist)\n- [Step 3: Add Iterator](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#step-3-add-iterator)\n- [Step 4: Add Actions Inside Iterator](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#step-4-add-actions-inside-iterator)\n- [Result](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#result)\n- [Accessing Current Item Data](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#accessing-current-item-data)\n- [Common Patterns](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#common-patterns)\n- [Update Multiple Records](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#update-multiple-records)\n- [Create Records from Array](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#create-records-from-array)\n- [Conditional Processing Inside Loop](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#conditional-processing-inside-loop)\n- [Troubleshooting](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#troubleshooting)\n- [”Iterator expects an array”](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#%E2%80%9Diterator-expects-an-array%E2%80%9D)\n- [Iterator Doesn’t Run](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#iterator-doesn%E2%80%99t-run)\n- [Actions Run Too Many Times](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#actions-run-too-many-times)\n- [Performance Considerations](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#performance-considerations)\n- [Best Practices](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#best-practices)\n- [Related](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator#related)\n\n> ## Documentation Index\n>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\nIterator lets you loop through an array of records and perform actions on each one. It’s essential for workflows that need to process multiple records returned by Search Records or received via webhooks.\n\n## [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#when-to-use-iterator)  When to Use Iterator\n\n| Scenario | Example |\n| --- | --- |\n| **Process search results** | Send email to each person found |\n| **Handle webhook arrays** | Create records for each item in order |\n| **Bulk updates** | Update multiple records with calculated values |\n| **Notifications** | Alert multiple people about an event |\n\n## [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#understanding-iterator)  Understanding Iterator\n\nIterator expects an **array** as input. It then:\n\n1. Takes the first item from the array\n2. Runs all actions inside the iterator with that item\n3. Moves to the next item\n4. Repeats until all items are processed\n\n## [​](https://twenty.com/user-guide/workflows/capabilities/use-iterator\\#basic-setup)  Basic Setup\n\n### [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#example-email-everyone-in-search-results)  Example: Email Everyone in Search Results\n\n**Goal**: Find all contacts in a specific company and send each one a personalized email.\n\n### [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#step-1-search-for-records)  Step 1: Search for Records\n\n1. Add **Search Records** action\n2. Object: **People**\n3. Filter: Company equals “Acme Inc”\n4. This returns an array of people\n\n### [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#step-2-check-results-exist)  Step 2: Check Results Exist\n\n1. Add **Filter** action\n2. Condition: `{{searchRecords.length}}` is greater than 0\n3. This prevents Iterator errors on empty results\n\n### [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#step-3-add-iterator)  Step 3: Add Iterator\n\n1. Add **Iterator** action\n2. Array input: Select `{{searchRecords}}`\n3. This creates a loop\n\n### [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#step-4-add-actions-inside-iterator)  Step 4: Add Actions Inside Iterator\n\nActions placed after Iterator run for each item:\n\n1. Add **Send Email** action (inside iterator)\n2. To: `{{iterator.currentItem.email}}`\n3. Subject: Hello `{{iterator.currentItem.firstName}}`!\n4. Body: Personalized message using current item fields\n\n### [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#result)  Result\n\nIf Search Records returns 5 people, the Iterator:\n\n- Sends email to person 1\n- Sends email to person 2\n- … continues for all 5\n\n## [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#accessing-current-item-data)  Accessing Current Item Data\n\nInside Iterator, use `{{iterator.currentItem}}` to access the current record:\n\n| Variable | Description |\n| --- | --- |\n| `{{iterator.currentItem}}` | The entire current record object |\n| `{{iterator.currentItem.id}}` | Record ID |\n| `{{iterator.currentItem.email}}` | Email field |\n| `{{iterator.currentItem.company.name}}` | Related company name |\n| `{{iterator.index}}` | Current position in array (0-based) |\n\n## [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#common-patterns)  Common Patterns\n\n### [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#update-multiple-records)  Update Multiple Records\n\n**Goal**: Mark all overdue tasks as “Late”\n\n```\n1. Search Records (Tasks, Due Date < Today, Status ≠ Completed)\n2. Filter (length > 0)\n3. Iterator (searchRecords)\n   └── Update Record\n       - Object: Tasks\n       - Record: {{iterator.currentItem.id}}\n       - Status: Late\n```\n\n### [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#create-records-from-array)  Create Records from Array\n\n**Goal**: Webhook receives order with multiple items, create a record for each\n\n```\n1. Webhook Trigger (receives items array)\n2. Filter (items.length > 0)\n3. Iterator (trigger.body.items)\n   └── Create Record\n       - Object: Order Items\n       - Name: {{iterator.currentItem.name}}\n       - Quantity: {{iterator.currentItem.qty}}\n       - Related Order: {{trigger.body.orderId}}\n```\n\n### [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#conditional-processing-inside-loop)  Conditional Processing Inside Loop\n\n**Goal**: Only send email to contacts with valid emails\n\n```\n1. Search Records (People)\n2. Iterator (searchRecords)\n   └── Filter (currentItem.email is not empty)\n       └── Send Email\n           - To: {{iterator.currentItem.email}}\n```\n\n## [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#troubleshooting)  Troubleshooting\n\n### [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#%E2%80%9Diterator-expects-an-array%E2%80%9D)  ”Iterator expects an array”\n\n**Cause**: You passed a single record instead of an array.**Fix**: Make sure you’re passing the result of Search Records or an array field, not a single record.\n\n```\n✅ Correct: {{searchRecords}}\n❌ Wrong: {{searchRecords[0]}}\n```\n\n### [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#iterator-doesn%E2%80%99t-run)  Iterator Doesn’t Run\n\n**Cause**: The array is empty.**Fix**: Add a Filter before Iterator to check array length:\n\n```\nFilter: {{searchRecords.length}} > 0\n```\n\n### [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#actions-run-too-many-times)  Actions Run Too Many Times\n\n**Cause**: Search Records returned more records than expected.**Fix**:\n\n- Add more specific filters to Search Records\n- Set a limit on Search Records (max 200)\n- Add Filter inside Iterator for additional conditions\n\n## [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#performance-considerations)  Performance Considerations\n\n- **Credit usage**: Each iteration consumes credits for its actions\n- **Time**: Large arrays take longer to process\n- **Limits**: Consider batching very large operations\n- **Rate limits**: External API calls may hit rate limits with many iterations\n\n## [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#best-practices)  Best Practices\n\n1. **Always check array length** before Iterator to avoid errors\n2. **Add filters inside loops** when not all items need processing\n3. **Rename your Iterator step** to describe what it’s looping through\n4. **Test with small arrays** before processing large datasets\n5. **Monitor workflow runs** to ensure iterations complete as expected\n\n## [​](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator\\#related)  Related\n\n- [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)\n- [How to Use Branches](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows)\n- [Workflows FAQ](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflows-faq)\n\nWas this page helpful?\n\nYesNo\n\n[Use Branches in Workflows\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows) [Send Emails from Workflows\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows)\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes.", "url": "https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator"}))

---

## Source: https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions

[Skip to main content](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Reference

Workflow Actions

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



  - [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)
  - [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)
  - [Workflow Branches](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches)
  - [Workflow Runs](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs)
  - [Workflow Versions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions)
  - [Workflow Credits](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits)
  - [Use Branches in Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows)
  - [Use Iterator](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator)
  - [Send Emails from Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows)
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

- [About Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#about-actions)
- [Record Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#record-actions)
- [Create a Record](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#create-a-record)
- [Update Record](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#update-record)
- [Delete Record](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#delete-record)
- [Search Records](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#search-records)
- [Upsert Record](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#upsert-record)
- [Flow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#flow-actions)
- [Iterator](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#iterator)
- [Filter](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#filter)
- [Delay](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#delay)
- [Communication Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#communication-actions)
- [Send Email](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#send-email)
- [Form](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#form)
- [Integration Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#integration-actions)
- [Code](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#code)
- [HTTP Request](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#http-request)
- [AI Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#ai-actions)
- [AI Agent - Coming Soon](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#ai-agent-coming-soon)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#about-actions)  About Actions

Actions define what happens after a trigger fires. You can chain multiple actions together to build complex automations.

- Use the variable picker (click the `(x+)` icon) to browse available data from previous steps
- Hover over any input field to see which step a variable comes from — helpful when the same field (e.g., ID) exists in multiple previous steps
- Give each action a descriptive name for easier maintenance

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#record-actions)  Record Actions

![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/workflow_actions.png?fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=76371d6cc755528643859025c3fad709)

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#create-a-record)  Create a Record

Adds a new record to a selected object.**Configuration**:

- Select the target object
- Fill out the required and optional fields
- Use data from previous steps or input values manually to populate fields

**Output**: The newly created record data is available for use in subsequent steps.

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#update-record)  Update Record

Modifies an existing record in a selected object.![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/update_record.png?fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=779714633fc4472e6fd67a3de73f1323)**Configuration**:

- Select the target object
- Choose the specific record to update.
  - You can either choose a fixed record, using the drop down menu displaying all available records.
  - Or you can have the record dynamically selected, by designating a record found in a previous step, using the `(x+)`. You cannot search for the record based on different criteria at this stage. If you’ve not yet identified the record, add a `Search Record` step before this `Update Record` step.
- Select fields to modify and enter new values

**Output**: The updated record data is available for use in subsequent steps.

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#delete-record)  Delete Record

Removes a record from a selected object.**Configuration**:

- Select the target object
- Choose the specific record to delete

**Output**: The deleted record data remains available for use in subsequent steps.

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#search-records)  Search Records

Finds records within a selected object using filter conditions.**Configuration**:

- Select the object to search
- Set filter criteria to narrow results
- Configure sorting and limits

**Output**: Returns matching records that can be used in subsequent steps.

**Limit**: Search Records returns a maximum of **200 records**. If you need to process more, add specific filters to reduce results or use scheduled workflows to process in batches.

**Best Practice**: Use [branches](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches) after Search Records to handle “found” vs “not found” scenarios.

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#upsert-record)  Upsert Record

Creates a new record or updates an existing one based on matching criteria. This is useful when you’re not sure if a record already exists.![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/upsert_double_identifier.png?fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=f9e702ec5b631af03515d9e8af633216)**Configuration**:

- Select the target object
- Note which fields can be used for matching: email for People, domain for Companies, ID for any object, or any field marked as Unique. You’ll need to populate at least one of these below.
- Fill out the field values. Do not forget to populate at least one of the unique identifiers.

**Matching usually works even better when adding only one unique identifier.** For example, the screenshot below will match companies based on their domain. The ID is not necessarily needed.

![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/upsert_simple_identifier.png?fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=8bd8daf7e4a064c529337d77f0d17b19)

- Use data from previous steps to populate fields

**How it works**:

1. Searches for a record matching your criteria
2. If found → updates the existing record
3. If not found → creates a new record

**Output**: The created or updated record data is available for use in subsequent steps.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#flow-actions)  Flow Actions

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#iterator)  Iterator

**Loops through an array of records** returned from a previous step, allowing you to perform actions on each record individually.**Configuration**:

- Select the array of records from a previous step (e.g., results from Search Records, from a Manual trigger with Bulk availability, from a code node)
- Define the actions to perform on each record in the loop.

- You can add several actions within an iterator.
- When using branches inside an iterator, make sure the last step of each branch connects back to the iterator to close the loop.

- Access `Current Item` Fields: to use fields from the record currently being processed, click on the **Iterator** step, then select **Current item**. The list of available fields from that record will be displayed and can be selected for use in subsequent actions.

iterator from Thomas Colas des Francs on Vimeo

![video thumbnail](https://i.vimeocdn.com/video/2096057216-3e6b701a6768c3774da004fb648085809a990daf3d62c9bb00db8f107dfa0b1b-d?mw=80&q=85)

Playing in picture-in-picture

Pause

Settings

SpeedNormal

Picture-in-Picture

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#filter)  Filter

Filters records based on specified conditions, allowing only records that meet the criteria to pass through.**Configuration**:

- Select the record to filter
- Define filter conditions and criteria
- Configure which records should pass through to subsequent steps

1. **Output**: Filter nodes don’t return data—they act as gates. If the conditions are met, the workflow continues. If not, the workflow stops at that branch.
2. The `IS` operator can be used with numeric fields. It performs as an `EQUAL`.

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#delay)  Delay

Pauses workflow execution for a specified duration or until a specific date/time.**Delay Types**:

| Type | Description |
| --- | --- |
| **Duration** | Wait for a specific amount of time (days, hours, minutes, seconds) |
| **Scheduled Date** | Wait until a specific date and time |

**Configuration for Duration**:

- Set days, hours, minutes, and/or seconds
- Combine multiple units (e.g., 2 days and 4 hours)

**Configuration for Scheduled Date**:

- Select a date and time
- Can reference a date field from a previous step (e.g., follow up 3 days after a meeting)

**Use cases**:

- Wait 24 hours before sending a follow-up email
- Pause until an opportunity’s close date
- Schedule actions for business hours

The scheduled date cannot be in the past. If a date field from a previous step is used and the date has already passed, the workflow will fail.

**Limits & Credits**:

- **No maximum duration limit**—you can set delays of minutes, days, weeks, or longer
- **1 credit consumed** when the Delay node executes, regardless of duration
- **No credits consumed** while waiting—a 5-minute delay costs the same as a 5-day delay

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#communication-actions)  Communication Actions

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#send-email)  Send Email

Sends an email from your workflow. This is great for templated group emails. Emails will look like the ones you send from your mailbox.
Not suited for newsletters (which require richer formatting) or automated email sequences.**Prerequisites**: Add an email account in Settings → Accounts**Configuration**:

- Select the sender email account

You can only send emails from mailboxes synced to your own Twenty account. Sending from other team members’ mailboxes (e.g., the account owner’s email) is on the roadmap.

For all the following steps, you can reference variables from previous steps for personalization.

- Enter recipient email address.

Only one recipient is possible at the moment.

- Set subject line.
- Compose message body. You can format links, create numbered list, bullet point lists, add attachments.

Adding HTML signatures is not possible at the moment.

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#form)  Form

Prompts a form during workflow execution to collect user input. The responses can then be used in subsequent steps to create records, send emails, or execute any other action based on the input.

**Forms are designed for manual triggers only**. For workflows with other triggers (Record Created, Updated, etc.), forms are only accessible via the workflow run interface, which is not the expected user experience. A notifications center will be released in 2026 to properly support forms in automated workflows.

**Configuration**:

- Configure the fields that users will be asked to fill. For each field, choose
  - a type among text, number, date, a given record, a select field. Select fields from all objects are available.
  - a label
  - a default value under `Placeholder` (optional)
- Edit the form title

**Output**: Form responses are available for use in subsequent steps.**Example**: The “Quick Lead” workflow is available by default in all workspaces, available anywhere in the Command Menu `Cmd + K`.**How to fill the form**:

- Trigger your manual workflow from the command menu `Cmd K`
- Fill the form that is displayed in the side panel and click `Submit`.

The fields cannot be made mandatory.

quick\\_lead\\_form from Thomas Colas des Francs on Vimeo

![video thumbnail](https://i.vimeocdn.com/video/2097003625-6d21be9680df00250afeaf9bf0746956f06a3b203332aeba7f0e24b79075ea3a-d?mw=80&q=85)

Playing in picture-in-picture

Pause

Settings

SpeedNormal

Picture-in-Picture

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#integration-actions)  Integration Actions

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#code)  Code

Runs custom JavaScript within your workflow.**Configuration**:

- Access variables from previous steps. You can edit the variables names dynamically.

update\\_sv\\_function\\_input\\_name from Thomas Colas des Francs on Vimeo

![video thumbnail](https://i.vimeocdn.com/video/2097008716-0e6870a720a434fab636da885dc1b575d996aa3e0a6dd99965bcf8d979325daf-d?mw=80&q=85)

Playing in picture-in-picture

Pause

Settings

SpeedNormal

Picture-in-Picture

- Write JavaScript code in the editor
- Return variables for use in subsequent steps
- Test code directly in the step

If you need to use external API keys in your code, you must input them directly in the function body. You cannot configure API keys elsewhere and reference them in the logic function.

**Working with arrays?** Arrays from external systems or previous steps may come as strings. See [How to handle arrays in Code actions](https://docs.twenty.com/user-guide/workflows/how-tos/advanced-configurations/handle-arrays-in-code-actions) for the solution.

Click the square icon at the top right of the code editor to display it in full screen — helpful since the default editor width is limited.

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#http-request)  HTTP Request

Sends a request to an external API as part of your workflow.![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/http_action.png?fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=5dbab86e7023e617fe37b8fc6e3da7a3)**Configuration**:

- Enter the API endpoint URL. Using parameters from previous steps is possible.
- Select HTTP method (GET, POST, PUT, PATCH, DELETE)
- Add required headers and values
- Provide sample response for structure preview

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#ai-actions)  AI Actions

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions\\#ai-agent-coming-soon)  AI Agent - Coming Soon

Runs an AI agent within your workflow to perform intelligent tasks.**Configuration**:

- **Agent**: Select an existing AI agent or use the default agent
- **Prompt**: Write the instruction for the AI agent
- Reference variables from previous steps in the prompt

**What AI Agents can do**:

- Analyze and summarize data
- Classify or categorize records
- Generate text content
- Make decisions based on data
- Interact with your CRM data using tools

**Output**: The AI agent’s response is available for use in subsequent steps. If the agent has a structured output schema, the response will follow that format.

AI Agent actions consume workflow credits based on the AI model used. See [Workflow Credits](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits) for details.

AI agents respect role-based permissions. You can assign specific roles to agents under **Settings → Roles** to control what data they can access. See [Permissions](https://docs.twenty.com/user-guide/permissions-access/capabilities/permissions) for details.

Was this page helpful?

YesNo

[Workflow Triggers\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers) [Workflow Branches\\\\\...(content truncated)

---

## Source: https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches

[Skip to main content](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Reference

Workflow Branches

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



  - [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)
  - [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)
  - [Workflow Branches](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches)
  - [Workflow Runs](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs)
  - [Workflow Versions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions)
  - [Workflow Credits](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits)
  - [Use Branches in Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows)
  - [Use Iterator](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator)
  - [Send Emails from Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows)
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

- [How Branches Work](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches#how-branches-work)
- [Creating Branches](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches#creating-branches)
- [Add a New Branch](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches#add-a-new-branch)
- [Visual Layout](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches#visual-layout)
- [Conditional Branches](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches#conditional-branches)
- [Merging Branches](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches#merging-branches)
- [Related](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches#related)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>\n> Use this file to discover all available pages before exploring further.\n\nBranches allow you to split your workflow into multiple paths that can run simultaneously or conditionally based on your data.![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/branches.png?fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=63b0c07cb22127c93328e3cfcc41f171)

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches\\#how-branches-work)  How Branches Work

When you create multiple connections from a single node, each path becomes a branch. By default, **all branches execute in parallel**—they don’t wait for each other.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches\\#creating-branches)  Creating Branches

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches\\#add-a-new-branch)  Add a New Branch

1. **Right-click on the main canvas** of the workflow (not on an existing node)
2. Click **Add node**
3. Choose the node type for your new branch
4. Drag an arrow from the bottom of the previous step to the top of this new action
5. Repeat to add more branches from the same node

Each branch is independent. Adding a branch doesn’t affect other existing paths from that node.

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches\\#visual-layout)  Visual Layout

Branches appear as parallel paths in the workflow editor. You can drag nodes to rearrange the visual layout without affecting execution.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches\\#conditional-branches)  Conditional Branches

Since all branches run by default, use **Filter** nodes to control which paths actually execute:

| Branch | Filter Condition | Action |
| --- | --- | --- |
| A | Stage = “Won” | Send congratulations email |
| B | Stage = “Lost” | Create follow-up task |
| C | Stage = “Negotiation” | Notify manager |

1. Create branches from your trigger or action
2. Add a **Filter** node as the first step of each branch
3. Configure each filter with mutually exclusive conditions
4. Add your actions after each filter

Only the branch(es) where the filter condition is met will continue executing.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches\\#merging-branches)  Merging Branches

**Branches don’t automatically merge.** Each branch runs independently until it ends. You have full flexibility in how you handle this:

- **Option 1: Keep branches separate**
Each branch handles its own follow-up actions independently. This is the simplest approach when branches don’t need to converge.
- **Option 2: Merge branches manually**
When creating your workflow, you can manually connect multiple branches to the same downstream action. Simply drag arrows from the end of each branch to a common node.

While you can use a [Delay](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#delay) node to pause execution, it’s not currently configurable to wait “until another branch ends.”

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches\\#related)  Related

- [How to Use Branches in Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows) \\- Step-by-step guide
- [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions) \\- Available actions including Filter

Was this page helpful?

YesNo

[Workflow Actions\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions) [Workflow Runs\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/branches.png?w=840&fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=5983e1479986399d7983efe36a6a0d45)

---

## Source: https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits

[Skip to main content](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits#content-area)\n\n[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)\n\n[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)\n\nSearch...\n\nNavigation\n\nReference\n\nWorkflow Credits\n\nSearch...\n\nCtrl K\n\n##### Overview\n\n- [User Guide](https://docs.twenty.com/user-guide/introduction)\n\n##### Data Model\n\n- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)\n- Reference\n\n- How-Tos\n\n\n##### Data Migration\n\n- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)\n- Reference\n\n- How-Tos\n\n\n##### Calendar & Emails\n\n- [Calendar & Emails](https://docs.twenty.com/user-guide/calendar-emails/overview)\n- Reference\n\n- How-Tos\n\n\n##### Workflows\n\n- [Workflows](https://docs.twenty.com/user-guide/workflows/overview)\n- Reference\n\n\n\n  - [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)\n  - [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)\n  - [Workflow Branches](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches)\n  - [Workflow Runs](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs)\n  - [Workflow Versions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions)\n  - [Workflow Credits](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits)\n  - [Use Branches in Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows)\n  - [Use Iterator](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator)\n  - [Send Emails from Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows)\n- How-Tos\n\n\n##### AI\n\n- [AI](https://docs.twenty.com/user-guide/ai/overview)\n- Reference\n\n- How-Tos\n\n\n##### Layout\n\n- [Layout](https://docs.twenty.com/user-guide/layout/overview)\n- Reference\n\n- How-Tos\n\n\n##### Dashboards\n\n- [Dashboards](https://docs.twenty.com/user-guide/dashboards/overview)\n- Reference\n\n- How-Tos\n\n\n##### Permissions & Access\n\n- [Permissions & Access](https://docs.twenty.com/user-guide/permissions-access/overview)\n- Reference\n\n- How-Tos\n\n\n##### Billing\n\n- [Billing](https://docs.twenty.com/user-guide/billing/overview)\n- Reference\n\n- How-Tos\n\n\n##### Settings\n\n- [Settings](https://docs.twenty.com/user-guide/settings/overview)\n- Reference\n\n- How-Tos\n\n\n![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)\n\nEnglish\n\nOn this page\n\n- [Credit Allocation](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits#credit-allocation)\n- [How Credit Consumption Works](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits#how-credit-consumption-works)\n- [Credit Consumption by Action Type](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits#credit-consumption-by-action-type)\n- [Real-Time Deduction](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits#real-time-deduction)\n- [Managing Credits](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits#managing-credits)\n- [Check Credit Usage](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits#check-credit-usage)\n- [Purchasing Additional Credits](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits#purchasing-additional-credits)\n- [Best Practices](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits#best-practices)\n\n> ## Documentation Index\n>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\nWorkflow credits power your automations in Twenty. Understanding how they work helps you optimize costs and manage your automation budget effectively.\n\n## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits\\#credit-allocation)  Credit Allocation\n\nWorkflow credits are allocated based on your billing cycle, not your plan tier:\n\n| Billing Cycle | Credits |\n| --- | --- |\n| **Monthly subscription** | 5 credits per month |\n| **Yearly subscription** | 50 credits per year |\n\n5 monthly credits are generous for standard automations. Most teams won’t exceed this limit with typical workflow usage. Additional credits are primarily needed for advanced Code actions and AI-powered workflows.\n\n## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits\\#how-credit-consumption-works)  How Credit Consumption Works\n\nCredits are consumed when workflows execute, not when you create them. Each workflow action consumes credits based on its complexity:\n\n### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits\\#credit-consumption-by-action-type)  Credit Consumption by Action Type\n\n- **Basic internal operations**: Very low credit consumption  - Search Records\n  - Create Record\n  - Update Record\n  - Delete Record\n  - Form actions\n- **Complex operations**: Higher credit consumption  - Code actions (JavaScript execution)\n  - HTTP Requests to external services\n- **AI features**: Higher credit consumption  - AI Agent actions consume credits based on the AI model used\n  - More complex prompts and longer outputs use more credits\n- **Delay actions**: Minimal credit consumption  - The Delay node consumes **1 credit** when it executes\n  - **No credits are consumed** during the wait period\n  - A 5-minute delay costs the same as a 5-day delay\n\n### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits\\#real-time-deduction)  Real-Time Deduction\n\nCredits are deducted in real-time as workflows execute. This means:\n\n- Draft workflows don’t consume credits\n- Only active, running workflows use your credit allocation\n- Failed workflows still consume credits for completed steps\n\n## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits\\#managing-credits)  Managing Credits\n\n### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits\\#check-credit-usage)  Check Credit Usage\n\n1. Go to **Settings → Billing**\n2. View your current credit consumption and remaining balance\n3. Monitor usage patterns to optimize your workflows\n\n### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits\\#purchasing-additional-credits)  Purchasing Additional Credits\n\nIf you need more credits beyond your plan allocation:\n\n1. Go to **Settings → Billing**\n2. Click on the option to purchase additional credits. Packages of different sizes are available.\n3. Credits are added to your current balance\n\n## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits\\#best-practices)  Best Practices\n\n- **Batch Processing**: Use bulk operations and Iterator actions efficiently\n- **Manual Trigger Optimization**: For manual triggers, choose `Bulk` availability to process multiple records in a single workflow run\n- Optimize Code actions for efficiency\n- Batch operations to reduce individual action calls\n\nWas this page helpful?\n\nYesNo\n\n[Workflow Versions\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions) [Use Branches in Workflows\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows)\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes."

---

## Source: https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs

[Skip to main content](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Reference

Workflow Runs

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



  - [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)
  - [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)
  - [Workflow Branches](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches)
  - [Workflow Runs](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs)
  - [Workflow Versions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions)
  - [Workflow Credits](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits)
  - [Use Branches in Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows)
  - [Use Iterator](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator)
  - [Send Emails from Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows)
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

- [About Runs](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs#about-runs)
- [Viewing Runs](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs#viewing-runs)
- [From the Workflow Editor](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs#from-the-workflow-editor)
- [From the Workflow Runs View](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs#from-the-workflow-runs-view)
- [Run Statuses](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs#run-statuses)
- [Run Details](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs#run-details)
- [Step-by-Step Execution](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs#step-by-step-execution)
- [Error Handling](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs#error-handling)
- [Re-running Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs#re-running-workflows)
- [Performance Tips](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs#performance-tips)
- [Managing Run History](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs#managing-run-history)
- [Monitoring Best Practices](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs#monitoring-best-practices)
- [Related](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs#related)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs\\#about-runs)  About Runs

A **Run** is a record of a workflow execution. Every time a workflow is triggered—whether by a record event, schedule, manual action, or webhook—a new run is created.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs\\#viewing-runs)  Viewing Runs

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs\\#from-the-workflow-editor)  From the Workflow Editor

1. Open the workflow you want to monitor
2. Click the **Runs** panel on the right side
3. See a list of recent runs with their status

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs\\#from-the-workflow-runs-view)  From the Workflow Runs View

1. Go to **Workflow Runs** in the sidebar
2. View runs across all workflows
3. Filter by status, workflow, or date

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs\\#run-statuses)  Run Statuses

| Status | Description |
| --- | --- |
| **Running** | Workflow is currently executing |
| **Completed** | Workflow finished successfully |
| **Failed** | Workflow encountered an error and stopped |
| **Waiting** | Workflow is paused (e.g., waiting for a Delay action or Form submission) |

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs\\#run-details)  Run Details

Click on any run to see:

- **Status**: Current state of the run
- **Started at**: When the run began
- **Duration**: How long the run took
- **Trigger data**: The input that started the workflow
- **Step outputs**: Data returned by each step
- **Error messages**: If the run failed, what went wrong

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs\\#step-by-step-execution)  Step-by-Step Execution

Each run shows the progression through your workflow:

1. See which steps completed successfully
2. Identify where failures occurred
3. View the data passed between steps
4. Debug issues by examining step inputs and outputs

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs\\#error-handling)  Error Handling

When a run fails:

1. Open the failed run
2. Find the step that caused the failure
3. Check the error message for details
4. Common issues:
   - Missing required fields
   - Invalid data format
   - External API errors
   - Permission issues

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs\\#re-running-workflows)  Re-running Workflows

If a run fails, you can:

- Fix the underlying issue and wait for the next trigger
- For manual workflows, trigger again with the same or updated data
- Review the workflow logic to prevent future failures

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs\\#performance-tips)  Performance Tips

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs\\#managing-run-history)  Managing Run History

- Runs are retained for historical reference
- Very old runs may be archived automatically
- Export run data if you need to keep records

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs\\#monitoring-best-practices)  Monitoring Best Practices

- Check runs regularly after activating new workflows
- Review failed runs to identify patterns

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs\\#related)  Related

- [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)
- [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)
- [Workflow Troubleshooting](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting)

Was this page helpful?

YesNo

[Workflow Branches\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches) [Workflow Versions\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers

[Skip to main content](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Reference

Workflow Triggers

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



  - [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)
  - [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)
  - [Workflow Branches](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches)
  - [Workflow Runs](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs)
  - [Workflow Versions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions)
  - [Workflow Credits](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits)
  - [Use Branches in Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows)
  - [Use Iterator](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator)
  - [Send Emails from Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows)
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

- [About Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers#about-triggers)
- [Record is Created](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers#record-is-created)
- [Record is Updated](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers#record-is-updated)
- [Record is Updated or Created](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers#record-is-updated-or-created)
- [Record is Deleted](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers#record-is-deleted)
- [Manual Trigger](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers#manual-trigger)
- [Time-Based Trigger: On a Schedule](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers#time-based-trigger-on-a-schedule)
- [External Trigger: Webhook](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers#external-trigger-webhook)
- [Choosing the Right Trigger](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers#choosing-the-right-trigger)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>\n> Use this file to discover all available pages before exploring further.
\n## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers\\#about-triggers)  About Triggers

Workflows always start with a single trigger that defines when the automation should run.![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/workflow_triggers.png?fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=6fb01fe83048da345f4f277f1ea9c8d2)

**Advanced objects are supported!** Beyond standard CRM objects (People, Companies, Opportunities), you can also trigger workflows and perform actions on:

- Workspace Members
- Calendar Events
- Messages (Emails)
- Tasks, Notes, and many other system objects

This opens up powerful automations like notifying team members when calendar events are created, or processing incoming emails automatically.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers\\#record-is-created)  Record is Created

Starts the workflow when a new record is created in a selected object (People, Companies, Opportunities, or any custom object).**Configuration**: Select the object type to monitor for new records.

- This trigger is great for records created by csv, mailbox and calendar synchronization, API.
- **It is not recommended for records created manually**: with this trigger, workflows start as soon as the record is created. Since Twenty UI offers auto-save on the fly (there is not an edit mode and then a validation to save records), the workflow will be triggered before the user inputs all the fields.
To trigger this workflow on records created manually, it is recommended to use the trigger `Record is created or updated` instead.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers\\#record-is-updated)  Record is Updated

Starts the workflow when changes are made to an existing record.**Configuration**:

- Select the object type
- Optionally specify which fields to monitor for changes

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers\\#record-is-updated-or-created)  Record is Updated or Created

Starts the workflow when a record is either created or updated in a selected object.**Why This Matters**: This trigger is particularly helpful because records created via different methods behave differently:

- **API/CSV imports**: Records are created with all fields populated immediately
- **Manual creation**: Records are created first, then fields are added in subsequent updates

**Configuration**:

- Select the object type to monitor
- Optionally specify which fields to monitor for changes
- The workflow will trigger both on initial creation and any subsequent updates

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers\\#record-is-deleted)  Record is Deleted

Starts the workflow when a record is removed from an object.**Configuration**: Select the object type to monitor for deletions.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers\\#manual-trigger)  Manual Trigger

Starts the workflow when triggered by a user action. This trigger can be accessed through the `Cmd+K` menu or via a custom button that will be displayed in the top navbar after selecting record(s).![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/add_to_newsletter_button.png?fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=92e3ffcfe8628a71edf7b11eabab186a)**Availability Configuration**:
Choose how the workflow should handle record selection:

- **Global**: No record is required to trigger this workflow. The workflow is triggered from the command menu `Cmd + K` anywhere (from any object) and does not use record(s) as input.
- **Single**: The selected record(s) will be passed to your workflow. This is configured for a given object. Several records can be selected before triggering the workflow. The workflow will run from beginning to end as many times as there are records selected.







**Soft limit: 100 runs/minute**. Beyond this, workflows remain in “Not Started” status and are processed gradually—either by a background job or when another workflow enters the queue. This means you can select more than 100 records with a Single trigger; execution will just be slower.

- **Bulk**: The selected record(s) will be passed to your workflow. This is configured for a given object. Several records can be selected before triggering the workflow. The workflow will run once, providing the entire list of records as input. This means the workflow needs to contain an [Iterator action](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#iterator).

This is more advanced, and best for people who want to optimize the number of workflow runs.

![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/manual_trigger.png?fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=15f43445a7f2c4ca41d450e49d4f637f)**Additional Configuration**:

- Select the target object (for Single and Bulk availability)
- Choose a command icon for the workflow trigger
- Configure navbar placement (Pinned or Not Pinned)

**Access Methods**:

- `Cmd+K` menu to find and launch manual workflows
- Custom button in the top navbar (if configured)

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers\\#time-based-trigger-on-a-schedule)  Time-Based Trigger: On a Schedule

Starts the workflow on a recurring basis you define.**Configuration**:

- Select time unit (minutes, hours, days)
- Enter a value or use custom cron expressions for advanced scheduling)

**Timezone**: Scheduled workflows run in **UTC**. When setting hours for daily schedules, convert your local time to UTC.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers\\#external-trigger-webhook)  External Trigger: Webhook

Starts the workflow when a GET or POST request is received from an external service.![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/webhook_trigger.png?fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=db34beca8950e056695f2383848edf2b)**Configuration**:

- The workflow provides a unique webhook URL—copy this and add it to your external system as the endpoint to call.
- For POST requests, define the expected body structure so Twenty knows what data to expect. Add here the fields you will receive that will be needed below in your workflow.
- Configure authentication (coming soon).

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers\\#choosing-the-right-trigger)  Choosing the Right Trigger

| Use Case | Recommended Trigger |
| --- | --- |
| New leads need processing | Record is Created |
| Data changes need sync | Record is Updated |
| Import/manual data handling | Record is Updated or Created |
| Cleanup after deletion | Record is Deleted |
| User-initiated action | Launch Manually |
| Recurring reports | On a Schedule |
| External integration | Webhook or On a Schedule |

Was this page helpful?

YesNo

[Workflows\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/overview) [Workflow Actions\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/workflow_triggers.png?w=840&fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=038be227c8bb58e93e6eae768ce5f765)

![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/add_to_newsletter_button.png?w=840&fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=5ea9ff1b561f037e12d8147a957f9df9)

![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/manual_trigger.png?w=840&fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=69c3bf637d552b534c8a018cd8b32b35)

![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/webhook_trigger.png?w=840&fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=7b676473e14dbb27563a0341f937597b)

---

## Source: https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions

[Skip to main content](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Reference

Workflow Versions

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



  - [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)
  - [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)
  - [Workflow Branches](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches)
  - [Workflow Runs](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs)
  - [Workflow Versions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions)
  - [Workflow Credits](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits)
  - [Use Branches in Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/use-branches-in-workflows)
  - [Use Iterator](https://docs.twenty.com/user-guide/workflows/capabilities/use-iterator)
  - [Send Emails from Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows)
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

- [About Versions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions#about-versions)
- [Version Statuses](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions#version-statuses)
- [Working with Drafts](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions#working-with-drafts)
- [Version History](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions#version-history)
- [Viewing Past Versions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions#viewing-past-versions)
- [Restoring a Version](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions#restoring-a-version)
- [Best Practices](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions#best-practices)
- [Version Management](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions#version-management)
- [Reverting Changes](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions#reverting-changes)
- [Common Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions#common-workflows)
- [Quick Edit](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions#quick-edit)
- [Major Revision](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions#major-revision)
- [Rollback](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions#rollback)
- [Related](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions#related)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions\\#about-versions)  About Versions

Every time you activate a workflow, a new version is created. This allows you to track changes over time and revert to previous configurations if needed.

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions\\#version-statuses)  Version Statuses

| Status | Description |
| --- | --- |
| **Draft** | Being edited, not yet published |
| **Active** | Live version responding to triggers |
| **Deactivated** | Previously active but manually stopped |
| **Archived** | Past versions kept for history |

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions\\#working-with-drafts)  Working with Drafts

When you edit an active workflow, your changes are saved as a **draft**. The active version continues to run while you work on updates.Once you’re done editing, you can:

- **Activate**: Publish the draft as the new active version (the previous version is archived)
- **Discard**: Delete the draft and keep the current active version

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions\\#version-history)  Version History

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions\\#viewing-past-versions)  Viewing Past Versions

1. Open the workflow
2. Click the **Versions** tab
3. See all previous versions with timestamps

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions\\#restoring-a-version)  Restoring a Version

1. Find the version you want to restore
2. Click **Use as draft**
3. The version is copied to a new draft
4. Make any necessary updates
5. Activate when ready

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions\\#best-practices)  Best Practices

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions\\#version-management)  Version Management

- Activate only when ready for production
- Keep meaningful changes between versions
- Document major changes in workflow names or descriptions
- Test in draft mode before activating

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions\\#reverting-changes)  Reverting Changes

- If a new version causes issues, restore the previous version
- Use the version history to track what changed
- Always test restored versions before activating

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions\\#common-workflows)  Common Workflows

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions\\#quick-edit)  Quick Edit

1. Make minor changes to an active workflow
2. Test in draft mode
3. Activate the new version

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions\\#major-revision)  Major Revision

1. Use the previous version as a starting point
2. Make significant changes in draft
3. Thoroughly test all scenarios
4. Activate when confident

### [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions\\#rollback)  Rollback

1. Identify the issue with the current version
2. Find the last working version in history
3. Click **Use as draft**
4. Activate to restore the old behavior

## [​](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-versions\\#related)  Related

- [Getting Started with Workflows](https://docs.twenty.com/user-guide/workflows/overview)
- [Workflow Runs](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs)

Was this page helpful?

YesNo

[Workflow Runs\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs) [Workflow Credits\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-credits)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/workflows/how-tos/advanced-configurations/handle-arrays-in-code-actions

[Skip to main content](https://docs.twenty.com/user-guide/workflows/how-tos/advanced-configurations/handle-arrays-in-code-actions#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Advanced Configurations

Handle Arrays in Code Actions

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



  - CRM Automations

  - Connect to Other Tools

  - Advanced Configurations



    - [Handle Arrays in Code Actions](https://docs.twenty.com/user-guide/workflows/how-tos/advanced-configurations/handle-arrays-in-code-actions)
  - Need More Help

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

- [Parsing Arrays from Strings](https://docs.twenty.com/user-guide/workflows/how-tos/advanced-configurations/handle-arrays-in-code-actions#parsing-arrays-from-strings)
- [Extracting Individual Fields from Arrays](https://docs.twenty.com/user-guide/workflows/how-tos/advanced-configurations/handle-arrays-in-code-actions#extracting-individual-fields-from-arrays)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n
When working with arrays in Code actions, you may encounter two common challenges:\n\n1. **Arrays passed as strings** — data from external systems or previous steps arrives as a string instead of an actual array\n2. **Can’t select individual items** — you can only select the entire array, not specific fields within it\n\nBoth can be solved with a Code node.\n\n## [​](https://docs.twenty.com/user-guide/workflows/how-tos/advanced-configurations/handle-arrays-in-code-actions\\#parsing-arrays-from-strings)  Parsing Arrays from Strings\n\nArrays are often passed between workflow steps as strings or JSON rather than native arrays. This happens when:\n\n- Receiving data from external APIs via HTTP Request\n- Processing webhook payloads\n- Passing data between workflow steps\n\n**Solution**: Add this pattern at the start of your Code action:\n\n```\nexport const main = async (params: {\n  users: any;\n}): Promise<object> => {\n  const { users } = params;\n\n  // Handle input that may come as a string or an array\n  const usersFormatted = typeof users === \"string\" ? JSON.parse(users) : users;\n\n  // Now you can safely work with usersFormatted as an array\n  return {\n    users: usersFormatted.map((user) => ({\n      ...user,\n      activityStatus: String(user.activityStatus).toUpperCase(),\n    })),\n  };\n};\n```\n\nThe key line `typeof users === \"string\" ? JSON.parse(users) : users` checks if the input is a string, parses it if needed, or uses it directly if it’s already an array.\n\n## [​](https://docs.twenty.com/user-guide/workflows/how-tos/advanced-configurations/handle-arrays-in-code-actions\\#extracting-individual-fields-from-arrays)  Extracting Individual Fields from Arrays\n\nA webhook might return an array like `answers: [...]`, but in subsequent workflow steps you can only select the **entire array** — not individual items within it.**Solution**: Add a Code node to extract specific fields and return them as a structured object:\n\n```\nexport const main = async (params: {\n  answers: any;\n}): Promise<object> => {\n  const { answers } = params;\n\n  // Handle input that may come as a string or an array\n  const answersFormatted = typeof answers === \"string\"\n    ? JSON.parse(answers)\n    : answers;\n\n  // Extract specific fields from the array\n  const firstname = answersFormatted[0]?.text || \"\";\n  const name = answersFormatted[1]?.text || \"\";\n\n  return {\n    answer: {\n      firstname,\n      name\n    }\n  };\n};\n```\n\nThe Code node returns a structured object instead of an array. In subsequent steps, you can now select individual fields like `answer.firstname` and `answer.name` from the variable picker.\n\nWe’re actively working on making array handling easier in future updates.\n\nClick the square icon at the top right of the code editor to display it in full screen — helpful since the default editor width is limited.\n\nWas this page helpful?\n\nYesNo\n\n[Generate a PDF from Twenty\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty) [Workflow Troubleshooting\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting)\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes.", 

---

## Source: https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty

[Skip to main content](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty#content-area)\n\n[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)\n\n[Getting Started](https://twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)\n\nSearch...\n\nNavigation\n\nConnect to Other Tools\n\nBring Product Data into Twenty\n\nSearch...\n\nCtrl K\n\n##### Overview\n\n- [User Guide](https://docs.twenty.com/user-guide/introduction)\n\n##### Data Model\n\n- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)\n- Reference\n\n- How-Tos\n\n\n##### Data Migration\n\n- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)\n- Reference\n\n- How-Tos\n\n\n##### Calendar & Emails\n\n- [Calendar & Emails](https://docs.twenty.com/user-guide/calendar-emails/overview)\n- Reference\n\n- How-Tos\n\n\n##### Workflows\n\n- [Workflows](https://docs.twenty.com/user-guide/workflows/overview)\n- Reference\n\n- How-Tos\n\n\n\n  - CRM Automations\n\n  - Connect to Other Tools\n\n\n\n    - [Set Up a Webhook Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger)\n    - [Bring Typeform Submissions into Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty)\n    - [Bring Product Data into Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty)\n    - [Generate a Quote or Invoice from Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty)\n    - [Generate a PDF from Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty)\n  - Advanced Configurations\n\n  - Need More Help\n\n##### AI\n\n- [AI](https://docs.twenty.com/user-guide/ai/overview)\n- Reference\n\n- How-Tos\n\n\n##### Layout\n\n- [Layout](https://docs.twenty.com/user-guide/layout/overview)\n- Reference\n\n- How-Tos\n\n\n##### Dashboards\n\n- [Dashboards](https://docs.twenty.com/user-guide/dashboards/overview)\n- Reference\n\n- How-Tos\n\n\n##### Permissions & Access\n\n- [Permissions & Access](https://docs.twenty.com/user-guide/permissions-access/overview)\n- Reference\n\n- How-Tos\n\n\n##### Billing\n\n- [Billing](https://docs.twenty.com/user-guide/billing/overview)\n- Reference\n\n- How-Tos\n\n\n##### Settings\n\n- [Settings](https://docs.twenty.com/user-guide/settings/overview)\n- Reference\n\n- How-Tos\n\n\n![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)\n\nEnglish\n\nOn this page\n\n- [Workflow Structure](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty#workflow-structure)\n- [Step 1: Schedule the Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty#step-1-schedule-the-trigger)\n- [Step 2: Query Your Data Warehouse](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty#step-2-query-your-data-warehouse)\n- [Step 3: Format Data (Optional)](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty#step-3-format-data-optional)\n- [Example: User Data with Boolean and Status Fields](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty#example-user-data-with-boolean-and-status-fields)\n- [Example: Product Data with Type Conversions](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty#example-product-data-with-type-conversions)\n- [Example: Date and Currency Formatting](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty#example-date-and-currency-formatting)\n- [Common Transformations](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty#common-transformations)\n- [Step 4: Iterate Through Products](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty#step-4-iterate-through-products)\n- [Step 5: Upsert Each Record](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty#step-5-upsert-each-record)\n- [Example Use Cases](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty#example-use-cases)\n- [Related](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty#related)\n\n> ## Documentation Index\n>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\nUse this pattern to keep Twenty in sync with product data from your data warehouse (e.g., Snowflake, BigQuery, PostgreSQL).\n\n## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty\\#workflow-structure)  Workflow Structure\n\n1. **Trigger**: On a Schedule\n2. **Code**: Query your data warehouse\n3. **Code** (optional): Format data as array\n4. **Iterator**: Loop through each product\n5. **Upsert Record**: Create or update in Twenty\n\n![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/create_users_workflow.png?fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=8542bb62659bb0e7d1de08c6f36d83d5)\n\n## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty\\#step-1-schedule-the-trigger)  Step 1: Schedule the Trigger\n\nSet the workflow to run at a frequency matching your data freshness needs:\n\n- Every 5 minutes for near real-time sync\n- Every hour for less critical data\n- Daily for batch updates\n\n## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty\\#step-2-query-your-data-warehouse)  Step 2: Query Your Data Warehouse\n\nAdd a **Code** action to fetch recent data:\n\n```\nexport const main = async () => {\n  const intervalMinutes = 10; // Match your schedule frequency\n  const cutoffTime = new Date(Date.now() - intervalMinutes * 60 * 1000).toISOString();\n\n  // Replace with your actual data warehouse connection\n  const response = await fetch(\"https://your-warehouse-api.com/query\", {\n    method: \"POST\",\n    headers: {\n      \"Authorization\": \"Bearer YOUR_API_KEY\",\n      \"Content-Type\": \"application/json\"\n    },\n    body: JSON.stringify({\n      query: `\n        SELECT id, name, sku, price, stock_quantity, updated_at\n        FROM products\n        WHERE updated_at >= \'${cutoffTime}\'\n      `\n    })\n  });\n\n  const data = await response.json();\n  return { products: data.results };\n};\n```\n\nFilter by `updated_at >= last X minutes` to retrieve only recently changed records. This keeps the sync efficient.\n\n## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty\\#step-3-format-data-optional)  Step 3: Format Data (Optional)\n\nIf your warehouse returns data in a format that needs transformation, add another **Code** action. Common transformations include type conversions, field renaming, and data cleanup.\n\n### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty\\#example-user-data-with-boolean-and-status-fields)  Example: User Data with Boolean and Status Fields\n\n```\nexport const main = async (params: {\n  users: any;\n}): Promise<object> => {\n  const { users } = params;\n  const usersFormatted = typeof users === \"string\" ? JSON.parse(users) : users;\n\n  // Convert string \"true\"/\"false\" to actual booleans\n  const toBool = (v: any) => v === true || v === \"true\";\n\n  return {\n    users: usersFormatted.map((user) => ({\n      ...user,\n      activityStatus: String(user.activityStatus).toUpperCase(),\n      isActiveLast30d: toBool(user.isActiveLast30d),\n      isActiveLast7d: toBool(user.isActiveLast7d),\n      isActiveLast24h: toBool(user.isActiveLast24h),\n      isTwenty: toBool(user.isTwenty),\n    })),\n  };\n};\n```\n\n### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty\\#example-product-data-with-type-conversions)  Example: Product Data with Type Conversions\n\n```\nexport const main = async (params: { products: any }) => {\n  const products = typeof params.products === \"string\"\n    ? JSON.parse(params.products)\n    : params.products;\n\n  return {\n    products: products.map(product => ({\n      externalId: product.id,\n      name: product.name,\n      sku: product.sku,\n      price: parseFloat(product.price),        // String → Number\n      stockQuantity: parseInt(product.stock_quantity),\n      isActive: product.status === \"active\"    // String → Boolean\n    }))\n  };\n};\n```\n\n### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty\\#example-date-and-currency-formatting)  Example: Date and Currency Formatting\n\n```\nexport const main = async (params: { deals: any }) => {\n  const deals = typeof params.deals === \"string\"\n    ? JSON.parse(params.deals)\n    : params.deals;\n\n  return {\n    deals: deals.map(deal => ({\n      ...deal,\n      // Convert Unix timestamp to ISO date\n      closedAt: deal.closed_timestamp\n        ? new Date(deal.closed_timestamp * 1000).toISOString()\n        : null,\n      // Ensure amount is a number (remove currency symbols)\n      amount: parseFloat(String(deal.amount).replace(/[^0-9.-]/g, \"\")),\n      // Normalize stage names\n      stage: deal.stage?.toLowerCase().replace(/_/g, \" \")\n    }))\n  };\n};\n```\n\n### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty\\#common-transformations)  Common Transformations\n\n| Source Format | Target Format | Code |\n| --- | --- | --- |\n| `\"true\"` / `\"false\"` | `true` / `false` | `v === true || v === \"true\"` |\n| `\"123.45\"` | `123.45` | `parseFloat(value)` |\n| `\"active\"` | `\"ACTIVE\"` | `value.toUpperCase()` |\n| `1704067200` (Unix) | ISO date | `new Date(v * 1000).toISOString()` |\n| `\"$1,234.56\"` | `1234.56` | `parseFloat(v.replace(/[^0-9.-]/g, \"\"))` |\n| `null` / `undefined` | `\"\"` | `value || \"\"` |\n\n## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty\\#step-4-iterate-through-products)  Step 4: Iterate Through Products\n\nAdd an **Iterator** action:\n\n- Input: `{{code.products}}`\n\nThis loops through each product in the array.\n\n## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty\\#step-5-upsert-each-record)  Step 5: Upsert Each Record\n\nInside the iterator, add an **Upsert Record** action:\n\n| Setting | Value |\n| --- | --- |\n| **Object** | Your custom Product object |\n| **Match by** | External ID or SKU (unique identifier) |\n| **Name** | `{{iterator.item.name}}` |\n| **SKU** | `{{iterator.item.sku}}` |\n| **Price** | `{{iterator.item.price}}` |\n\nUse **Upsert** (update or create) instead of building separate branches for create vs. update. It’s faster to build and easier to debug.\n\n## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty\\#example-use-cases)  Example Use Cases\n\n| Source | Data |\n| --- | --- |\n| **ERP system** | Product catalog, pricing, inventory |\n| **E-commerce platform** | Orders, customers, product updates |\n| **Data warehouse** | Aggregated metrics, enriched data |\n| **Inventory system** | Stock levels, reorder alerts |\n\n## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty\\#related)  Related\n\n- [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)\n- [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)\n- [Handle Arrays in Code Actions](https://docs.twenty.com/user-guide/workflows/how-tos/advanced-configurations/handle-arrays-in-code-actions)\n\nWas this page helpful?\n\nYesNo\n\n[Bring Typeform Submissions into Twenty\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty) [Generate a Quote or Invoice from Twenty\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty)\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes.\n\n![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/create_users_workflow.png?w=840&fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=56df343fd7675f4061f4f9a4b0e168c8)

---

## Source: https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty

[Skip to main content](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Connect to Other Tools

Bring Typeform Submissions into Twenty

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



  - CRM Automations

  - Connect to Other Tools



    - [Set Up a Webhook Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger)
    - [Bring Typeform Submissions into Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty)
    - [Bring Product Data into Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty)
    - [Generate a Quote or Invoice from Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty)
    - [Generate a PDF from Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty)
  - Advanced Configurations

  - Need More Help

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

- [Step 1: Create a Webhook Workflow](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty#step-1-create-a-webhook-workflow)
- [Step 2: Configure Typeform](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty#step-2-configure-typeform)
- [Step 3: Understand the Typeform Payload](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty#step-3-understand-the-typeform-payload)
- [Step 4: Extract Fields from the Answers Array](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty#step-4-extract-fields-from-the-answers-array)
- [Step 5: Create the Record](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty#step-5-create-the-record)
- [Step 6: Test and Activate](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty#step-6-test-and-activate)
- [Related](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty#related)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

For standard webhook setup, see [Set Up a Webhook Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger). This article covers the specific handling required for Typeform’s custom payload structure.

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty\\#step-1-create-a-webhook-workflow)  Step 1: Create a Webhook Workflow

1. Go to **Settings → Workflows**
2. Click **\\+ New Workflow**
3. Select **Webhook** as the trigger
4. Copy the webhook URL

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty\\#step-2-configure-typeform)  Step 2: Configure Typeform

1. In Typeform, open your form
2. Go to **Connect → Webhooks**
3. Paste your Twenty webhook URL
4. Save

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty\\#step-3-understand-the-typeform-payload)  Step 3: Understand the Typeform Payload

Typeform sends a nested JSON structure. Here’s a simplified example:

```
{
  \"event_type\": \"form_response\",
  \"form_response\": {
    \"form_id\": \"abc123\",
    \"submitted_at\": \"2025-01-15T10:30:00Z\",
    \"answers\": [\\\n      {\\\n        \"text\": \"Jane\",\\\n        \"type\": \"text\",\\\n        \"field\": { \"id\": \"field1\", \"type\": \"short_text\", \"title\": \"First Name\" }\\\n      },\\\n      {\\\n        \"text\": \"Smith\",\\\n        \"type\": \"text\",\\\n        \"field\": { \"id\": \"field2\", \"type\": \"short_text\", \"title\": \"Last Name\" }\\\n      },\\\n      {\\\n        \"text\": \"Acme Corp\",\\\n        \"type\": \"text\",\\\n        \"field\": { \"id\": \"field3\", \"type\": \"short_text\", \"title\": \"Company\" }\\\n      },\\\n      {\\\n        \"email\": \"jane@acme.com\",\\\n        \"type\": \"email\",\\\n        \"field\": { \"id\": \"field4\", \"type\": \"email\", \"title\": \"Email\" }\\\n      },\\\n      {\\\n        \"type\": \"choice\",\\\n        \"field\": { \"id\": \"field5\", \"type\": \"dropdown\", \"title\": \"Team Size\" },\\\n        \"choice\": { \"label\": \"10-50\" }\\\n      }\\\n    ]
  }
}
```

Key things to note:

- Form data is nested under `form_response`
- **Answers are returned as an array**, not as named fields
- Each answer includes the field type and title for reference

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty\\#step-4-extract-fields-from-the-answers-array)  Step 4: Extract Fields from the Answers Array

Since `answers` is an array, you can only select the entire array in subsequent steps — not individual fields. Add a **Code** action to extract the fields you need:

```
export const main = async (params: {\n  answers: any;\n}): Promise<object> => {\n  const { answers } = params;\n\n  // Handle input that may come as a string or an array\n  const answersFormatted = typeof answers === \"string\"\n    ? JSON.parse(answers)\n    : answers;

  // Extract fields by position or by finding the field type\n  const firstName = answersFormatted[0]?.text || \"\";\n  const lastName = answersFormatted[1]?.text || \"\";\n  const company = answersFormatted[2]?.text || \"\";\n  const email = answersFormatted.find(a => a.type === \"email\")?.email || \"\";\n  const teamSize = answersFormatted.find(a => a.type === \"choice\")?.choice?.label || \"\";

  return {\n    contact: {\n      firstName,\n      lastName,\n      company,\n      email,\n      teamSize
    }\n  };
};
```

Now in subsequent steps, you can select `contact.firstName`, `contact.email`, etc. from the variable picker.

For more details on handling arrays in Code actions, see [Handle Arrays in Code Actions](https://docs.twenty.com/user-guide/workflows/how-tos/advanced-configurations/handle-arrays-in-code-actions).

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty\\#step-5-create-the-record)  Step 5: Create the Record

Add a **Create Record** action:

| Field | Value |
| --- | --- |
| **Object** | People |
| **First Name** | `{{code.contact.firstName}}` |
| **Last Name** | `{{code.contact.lastName}}` |
| **Email** | `{{code.contact.email}}` |
| **Company** | Search or create based on `{{code.contact.company}}` |

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty\\#step-6-test-and-activate)  Step 6: Test and Activate

1. Submit a test response in Typeform
2. Check the workflow run to verify data was captured
3. Activate the workflow

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty\\#related)  Related

- [Set Up a Webhook Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger)
- [Handle Arrays in Code Actions](https://docs.twenty.com/user-guide/workflows/how-tos/advanced-configurations/handle-arrays-in-code-actions)

Was this page helpful?

YesNo

[Set Up a Webhook Trigger\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger) [Bring Product Data into Twenty\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty

[Skip to main content](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Connect to Other Tools

Generate a PDF from Twenty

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



  - CRM Automations

  - Connect to Other Tools



    - [Set Up a Webhook Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger)
    - [Bring Typeform Submissions into Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty)
    - [Bring Product Data into Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty)
    - [Generate a Quote or Invoice from Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty)
    - [Generate a PDF from Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty)
  - Advanced Configurations

  - Need More Help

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

- [Overview](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty#overview)
- [Prerequisites](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty#prerequisites)
- [Step-by-Step Setup](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty#step-by-step-setup)
- [Step 1: Configure the Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty#step-1-configure-the-trigger)
- [Step 2: Add a Logic Function](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty#step-2-add-a-logic-function)
- [Input Parameters](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty#input-parameters)
- [Logic Function Code](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty#logic-function-code)
- [Step 3: Customize for Your Use Case](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty#step-3-customize-for-your-use-case)
- [To attach to a different object](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty#to-attach-to-a-different-object)
- [To use a dynamic PDF URL](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty#to-use-a-dynamic-pdf-url)
- [Step 4: Test and Activate](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty#step-4-test-and-activate)
- [Combining with PDF Generation Services](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty#combining-with-pdf-generation-services)
- [Example: Generate Quote → Attach PDF](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty#example-generate-quote-%E2%86%92-attach-pdf)
- [Popular PDF Generation Services](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty#popular-pdf-generation-services)
- [Troubleshooting](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty#troubleshooting)
- [Related](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty#related)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

Automatically generate or fetch a PDF and attach it to a record in Twenty. This is commonly used to create quotes, invoices, or reports that are linked to Companies, Opportunities, or other objects.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty\\#overview)  Overview

This workflow uses a **Manual Trigger** so users can generate a PDF on demand for any selected record. A **Logic Function** handles:

1. Downloading the PDF from a URL (from a PDF generation service)
2. Uploading the file to Twenty
3. Creating an Attachment linked to the record

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty\\#prerequisites)  Prerequisites

Before setting up the workflow:

1. **Create an API Key**: Go to **Settings → APIs** and create a new API key. You’ll need this token for the logic function.
2. **Set up a PDF generation service** (optional): If you want to dynamically generate PDFs (e.g., quotes), use a service like Carbone, PDFMonkey, or DocuSeal to create the PDF and get a download URL.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty\\#step-by-step-setup)  Step-by-Step Setup

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty\\#step-1-configure-the-trigger)  Step 1: Configure the Trigger

1. Go to **Workflows** and create a new workflow
2. Select **Manual Trigger**
3. Choose the object you want to attach PDFs to (e.g., **Company** or **Opportunity**)

With a Manual Trigger, users can run this workflow using a button that appears on the top right once a record is selected, to generate and attach a PDF.

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty\\#step-2-add-a-logic-function)  Step 2: Add a Logic Function

1. Add a **Code** action (logic function)
2. Create a new function with the code below
3. Configure the input parameters

#### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty\\#input-parameters)  Input Parameters

| Parameter | Value |
| --- | --- |
| `companyId` | `{{trigger.object.id}}` |

If attaching to a different object (Person, Opportunity, etc.), rename the parameter accordingly (e.g., `personId`, `opportunityId`) and update the logic function.

#### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty\\#logic-function-code)  Logic Function Code

```
export const main = async (
  params: { companyId: string },
) => {
  const { companyId } = params;
  // Replace with your Twenty GraphQL endpoints (/metadata for metadata and files or /graphql for your records)
  // Cloud: https://api.twenty.com/graphql
  // Self-hosted: https://your-domain.com/graphql

  const metadataGraphqlEndpoint = 'https://api.twenty.com/metadata';
  const dataGraphqlEndpoint = 'https://api.twenty.com/graphql';

  // Replace with your API key from Settings → APIs
  const authToken = 'YOUR_API_KEY';

  // Replace with your PDF URL
  // This could be from a PDF generation service or a static URL
  const pdfUrl = 'https://your-pdf-service.com/generated-quote.pdf';
  const filename = 'quote.pdf';

  // Step 1: Download the PDF file
  const pdfResponse = await fetch(pdfUrl);

  if (!pdfResponse.ok) {
    throw new Error(`Failed to download PDF: ${pdfResponse.status}`);
  }

  const pdfBlob = await pdfResponse.blob();
  const pdfFile = new File([pdfBlob], filename, { type: 'application/pdf' });

  const fieldMetadataIdQuery = `
    query FindUploadFileFieldMetadataId {
      objects {
        edges {
          node {
            nameSingular
            fieldsList {
              id
              name
            }
          }
        }
      }
    }
  `;

  // Step 2: Find a fieldMetadataId of \"Attachment file\" field in Attachments object with GraphQL API
  const response = await fetch(metadataGraphqlEndpoint, {
      method: 'POST',
      headers: {
        Authorization: `Bearer ${authToken}`
      },
      body: {
        query: fieldMetadataIdQuery,
      }
    });
  const result = await response.json();
  const uploadFileFieldMetadataId = result.data.objects.edges.find(object => object.node.nameSingular === 'attachment').node.fieldsList.find(field => field.name === 'file').id;

  // Step 3: Upload the file via GraphQL multipart upload
  const uploadMutation = `
    mutation UploadFilesFieldFile($file: Upload!, $fieldMetadataId: String!) {
      uploadFilesFieldFile(file: $file, fieldMetadataId: $fieldMetadataId) {
        id
      }
    }
  `;

  const uploadForm = new FormData();
  uploadForm.append('operations', JSON.stringify({
    query: uploadMutation,
    variables: { file: null, fieldMetadataId: uploadFileFieldMetadataId },
  }));
  uploadForm.append('map', JSON.stringify({ '0': ['variables.file'] }));
  uploadForm.append('0', pdfFile);

  const uploadResponse = await fetch(metadataGraphqlEndpoint, {
    method: 'POST',
    headers: { Authorization: `Bearer ${authToken}` },
    body: uploadForm,
  });

  const uploadResult = await uploadResponse.json();

  if (uploadResult.errors?.length) {
    throw new Error(`Upload failed: ${uploadResult.errors[0].message}`);
  }

  const fileId = uploadResult.data?.uploadFilesFieldFile?.id;

  if (!fileId) {
    throw new Error('No file id returned from upload');
  }

  // Step 4: Create the attachment linked to the company
  const attachmentMutation = `
    mutation CreateOneAttachment($data: AttachmentCreateInput!) {
      createAttachment(data: $data) {
        id
        name
      }
    }
  `;

  const attachmentResponse = await fetch(dataGraphqlEndpoint, {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${authToken}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      query: attachmentMutation,
      variables: {
        data: {
          name: filename,
          targetCompanyId: companyId,
          file: [\
            {\
              fileId: fileId,\
              label: filename\
            }\
          ]
        },
      },
    }),
  });

  const attachmentResult = await attachmentResponse.json();

  if (attachmentResult.errors?.length) {
    throw new Error(`Attachment creation failed: ${attachmentResult.errors[0].message}`);
  }

  return attachmentResult.data?.createAttachment;
};
```

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty\\#step-3-customize-for-your-use-case)  Step 3: Customize for Your Use Case

#### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty\\#to-attach-to-a-different-object)  To attach to a different object

Replace `targetCompanyId` with the appropriate field:

| Object | Field Name |
| --- | --- |
| Company | `targetCompanyId` |
| Person | `targetPersonId` |
| Opportunity | `targetOpportunityId` |
| Custom Object | `targetYourCustomObjectId` |

Update both the function parameter and the `variables.data` object in the attachment mutation.

#### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty\\#to-use-a-dynamic-pdf-url)  To use a dynamic PDF URL

If using a PDF generation service, you can:

1. First make an HTTP Request action to generate the PDF
2. Pass the returned PDF URL to the logic function as a parameter

```
export const main = async (
  params: { companyId: string; pdfUrl: string; filename: string },
) => {
  const { companyId, pdfUrl, filename } = params;
  // ... rest of the function
};
```

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty\\#step-4-test-and-activate)  Step 4: Test and Activate

1. Save the workflow
2. Navigate to a Company record
3. Click the **⋮** menu and select your workflow
4. Check the **Attachments** section on the record to verify the PDF was attached
5. Activate the workflow

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty\\#combining-with-pdf-generation-services)  Combining with PDF Generation Services

For creating dynamic quotes or invoices:

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty\\#example-generate-quote-%E2%86%92-attach-pdf)  Example: Generate Quote → Attach PDF

| Step | Action | Purpose |
| --- | --- | --- |
| 1 | Manual Trigger (Company) | User initiates on a record |
| 2 | Search Record | Get Opportunity or line item details |
| 3 | HTTP Request | Call PDF generation API with record data |
| 4 | Serverless Function | Download and attach the generated PDF |

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty\\#popular-pdf-generation-services)  Popular PDF Generation Services

- **Carbone** \- Template-based document generation
- **PDFMonkey** \- Dynamic PDF creation from templates
- **DocuSeal** \- Document automation platform
- **Documint** \- API-first document generation

Each service provides an API that returns a PDF URL, which you can then pass to the logic function.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty\\#troubleshooting)  Troubleshooting

| Issue | Solution |
| --- | --- |
| ”Failed to download PDF” | Check the PDF URL is accessible and returns a valid PDF |
| ”Upload failed” | Verify your API key is valid and has write permissions |
| ”Attachment creation failed” | Ensure the object ID field name matches your target object |

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty\\#related)  Related

- [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)
- [Logic Functions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#code)
- [Generate a Quote or Invoice from Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty)

Was this page helpful?

YesNo

[Generate a Quote or Invoice from Twenty\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty) [Handle Arrays in Code Actions\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/how-tos/advanced-configurations/handle-arrays-in-code-actions)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty

[Skip to main content](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Connect to Other Tools

Generate a Quote or Invoice from Twenty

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



  - CRM Automations

  - Connect to Other Tools



    - [Set Up a Webhook Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger)
    - [Bring Typeform Submissions into Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty)
    - [Bring Product Data into Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty)
    - [Generate a Quote or Invoice from Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty)
    - [Generate a PDF from Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty)
  - Advanced Configurations

  - Need More Help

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

- [Workflow Structure](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty#workflow-structure)
- [Step 1: Set Up the Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty#step-1-set-up-the-trigger)
- [Step 2: Filter for Closed Won](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty#step-2-filter-for-closed-won)
- [Step 3: Get Company Details](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty#step-3-get-company-details)
- [Step 4: Format the Payload (Optional)](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty#step-4-format-the-payload-optional)
- [Step 5: Send to Invoicing System](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty#step-5-send-to-invoicing-system)
- [Example: Stripe Invoice](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty#example-stripe-invoice)
- [Example: QuickBooks Invoice](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty#example-quickbooks-invoice)
- [Complete Workflow Summary](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty#complete-workflow-summary)
- [Tips](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty#tips)
- [Related](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty#related)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

Automatically send deal data to your invoicing system (Stripe, QuickBooks, Xero, etc.) when an opportunity is won.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty\\#workflow-structure)  Workflow Structure

1. **Trigger**: Record is Updated (Opportunity)
2. **Filter**: Stage = Closed Won
3. **Search Record**: Get Company details
4. **Code** (optional): Format payload
5. **HTTP Request**: Send to invoicing system

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty\\#step-1-set-up-the-trigger)  Step 1: Set Up the Trigger

1. Create a new workflow
2. Select **Record is Updated** trigger
3. Choose **Opportunity** as the object

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty\\#step-2-filter-for-closed-won)  Step 2: Filter for Closed Won

Add a **Filter** action to only continue when the deal is won:

| Setting | Value |
| --- | --- |
| **Field** | Stage |
| **Condition** | Equals |
| **Value** | `CLOSED_WON` (or your stage name) |

The trigger fires on any Opportunity update. The Filter ensures the workflow only continues when the stage changes to Closed Won.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty\\#step-3-get-company-details)  Step 3: Get Company Details

The Opportunity record may not include all Company fields you need for the invoice. Add a **Search Record** action:

| Setting | Value |
| --- | --- |
| **Object** | Company |
| **Match by** | ID equals `{{trigger.object.companyId}}` |

This retrieves the full Company record with billing address, tax ID, etc.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty\\#step-4-format-the-payload-optional)  Step 4: Format the Payload (Optional)

If your invoicing system expects a specific format, add a **Code** action:

```
export const main = async (params: {
  opportunity: any;
  company: any;
}): Promise<object> => {
  const { opportunity, company } = params;

  return {
    invoice: {
      // Customer info from Company
      customer_name: company.name,
      customer_email: company.email || "",
      billing_address: {
        line1: company.address?.street || "",
        city: company.address?.city || "",
        postal_code: company.address?.postalCode || "",
        country: company.address?.country || ""
      },
      tax_id: company.taxId || null,

      // Invoice details from Opportunity
      amount: opportunity.amount,
      currency: opportunity.amount,
      description: `Invoice for ${opportunity.name}`,
      due_days: 30,

      // Reference back to Twenty
      metadata: {
        opportunity_id: opportunity.id,
        company_id: company.id
      }
    }
  };
};
```

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty\\#step-5-send-to-invoicing-system)  Step 5: Send to Invoicing System

Add an **HTTP Request** action:

| Setting | Value |
| --- | --- |
| **Method** | POST |
| **URL** | Your invoicing API endpoint |
| **Headers** | `Authorization: Bearer YOUR_API_KEY` |
| **Body** | `{{code.invoice}}` or map fields directly |

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty\\#example-stripe-invoice)  Example: Stripe Invoice

```
POST https://api.stripe.com/v1/invoices
Headers:
  Authorization: Bearer sk_live_xxx
  Content-Type: application/x-www-form-urlencoded

Body:
  customer: {{company.stripeCustomerId}}
  collection_method: send_invoice
  days_until_due: 30
```

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty\\#example-quickbooks-invoice)  Example: QuickBooks Invoice

```
POST https://quickbooks.api.intuit.com/v3/company/{realmId}/invoice
Headers:
  Authorization: Bearer YOUR_ACCESS_TOKEN
  Content-Type: application/json

Body: {{code.invoice}}
```

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty\\#complete-workflow-summary)  Complete Workflow Summary

| Step | Action | Purpose |
| --- | --- | --- |
| 1 | Trigger: Record Updated | Fires when any Opportunity changes |
| 2 | Filter | Only proceed if Stage = Closed Won |
| 3 | Search Record | Get full Company details for billing |
| 4 | Code | Format data for invoicing API |
| 5 | HTTP Request | Create invoice in external system |

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty\\#tips)  Tips

- **Store external IDs**: Save the invoice ID returned by the API back to the Opportunity using an **Update Record** action
- **Error handling**: Add a branch to send a notification if the HTTP request fails
- **Test first**: Use your invoicing system’s sandbox/test mode before going live

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty\\#related)  Related

- [Generate a PDF from Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty) — attach generated PDFs to records
- [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)
- [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)
- [Closed Won Automations](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations)

Was this page helpful?

YesNo

[Bring Product Data into Twenty\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty) [Generate a PDF from Twenty\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger

[Skip to main content](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Connect to Other Tools

Set Up a Webhook Trigger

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



  - CRM Automations

  - Connect to Other Tools



    - [Set Up a Webhook Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger)
    - [Bring Typeform Submissions into Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty)
    - [Bring Product Data into Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-product-data-in-twenty)
    - [Generate a Quote or Invoice from Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-quote-or-invoice-from-twenty)
    - [Generate a PDF from Twenty](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/generate-pdf-from-twenty)
  - Advanced Configurations

  - Need More Help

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

- [When to Use Webhooks](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger#when-to-use-webhooks)
- [Step-by-Step Setup](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger#step-by-step-setup)
- [Step 1: Create the Workflow](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger#step-1-create-the-workflow)
- [Step 2: Configure the Webhook Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger#step-2-configure-the-webhook-trigger)
- [Step 3: Define Expected Data Structure](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger#step-3-define-expected-data-structure)
- [Step 4: Add Actions](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger#step-4-add-actions)
- [Step 5: Test the Webhook](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger#step-5-test-the-webhook)
- [Step 6: Activate](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger#step-6-activate)
- [Handling Different Data Structures](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger#handling-different-data-structures)
- [Nested Data](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger#nested-data)
- [Arrays](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger#arrays)
- [Related](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger#related)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n
Webhook triggers allow external services to start your workflows by sending data to a unique URL. Use them to connect forms, third-party apps, and custom integrations.\n
## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger\\#when-to-use-webhooks)  When to Use Webhooks\n
| Use Case | Example |\n| --- | --- |\n| **Web forms** | Contact form submissions create leads |\n| **Third-party apps** | Stripe payment → create customer record |\n| **Custom integrations** | Your app → Twenty automation |\n| **No-code tools** | Zapier, Make, n8n connections |\n
## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger\\#step-by-step-setup)  Step-by-Step Setup\n
### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger\\#step-1-create-the-workflow)  Step 1: Create the Workflow\n
1. Go to **Settings → Workflows**\n2. Click **\\+ New Workflow**\n3. Name it (e.g., “Website Form Submission”)\n
### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger\\#step-2-configure-the-webhook-trigger)  Step 2: Configure the Webhook Trigger\n
1. Click on the trigger block\n2. Select **Webhook**\n3. You’ll receive a unique webhook URL like:\n
\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n```\nhttps://api.twenty.com/webhooks/workflow/abc123...\n```\n
4. Copy this URL—you’ll need it for your external service\n
### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger\\#step-3-define-expected-data-structure)  Step 3: Define Expected Data Structure\n
For **POST** requests, define the expected body structure:\n
1. Click **Define expected body**\n2. Enter a sample JSON that matches what your service will send:\n
```\n{\n  \"firstName\": \"John\",\n  \"lastName\": \"Doe\",\n  \"email\": \"john@example.com\",\n  \"company\": \"Acme Inc\",\n  \"message\": \"Interested in your product\"\n}\n```\n
3. Click **Save**—this creates variables you can use in subsequent steps\n
### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger\\#step-4-add-actions)  Step 4: Add Actions\n
Now add actions that use the webhook data:**Example: Create a Person record**\n
1. Add **Create Record** action\n2. Select **People** object\n3. Map fields:\n
| Field | Value |\n| --- | --- |\n| First Name | `{{trigger.body.firstName}}` |\n| Last Name | `{{trigger.body.lastName}}` |\n| Email | `{{trigger.body.email}}` |\n| Company | Search or create based on `{{trigger.body.company}}` |\n
### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger\\#step-5-test-the-webhook)  Step 5: Test the Webhook\n
Before activating, test your webhook:**Using cURL**:\n
```\ncurl -X POST https://api.twenty.com/webhooks/workflow/abc123... \\\n  -H \"Content-Type: application/json\" \\\n  -d \'{\"firstName\":\"Test\",\"lastName\":\"User\",\"email\":\"test@example.com\"}\'\n```\n
**Using Postman or similar**:\n
1. Create a POST request to your webhook URL\n2. Set Content-Type header to `application/json`\n3. Add your test JSON body\n4. Send and check workflow runs\n
### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger\\#step-6-activate)  Step 6: Activate\n
Once tested, click **Activate** to make the workflow live.\n
## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger\\#handling-different-data-structures)  Handling Different Data Structures\n
### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger\\#nested-data)  Nested Data\n
If your webhook sends nested data:\n
```\n{\n  \"contact\": {\n    \"name\": \"John Doe\",\n    \"email\": \"john@example.com\"\n  },\n  \"source\": \"website\"\n}\n```\n
Reference with: `{{trigger.body.contact.email}}`\n
### [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger\\#arrays)  Arrays\n
If data includes arrays:\n
```\n{\n  \"items\": [\\\n    {\"name\": \"Product A\", \"qty\": 2},\\\n    {\"name\": \"Product B\", \"qty\": 1}\\\n  ]\n}\n```\n
How you handle arrays depends on your use case:**Unknown number of items → Use Iterator**If you need to process each item in the array (e.g., create a record for each), add a **Code** action to parse the array, then use **Iterator**:\n
```\nexport const main = async (params: { items: any }) => {\n  const items = typeof params.items === \"string\"\n    ? JSON.parse(params.items)\n    : params.items;\n  return { items };\n};\n```\n
Then use Iterator to loop through: `{{code.items}}`**Known/specific fields → Extract to named fields**If the array contains specific fields you want to access individually (e.g., form answers where position 0 is always “first name”, position 1 is always “last name”), add a **Code** action to extract them:\n
```\nexport const main = async (params: { items: any }) => {\n  const items = typeof params.items === \"string\"\n    ? JSON.parse(params.items)\n    : params.items;\n\n  return {\n    product: {\n      name: items[0]?.name || \"\",\n      qty: items[0]?.qty || 0\n    }\n  };\n};\n```\n
Now you can select `product.name` and `product.qty` individually in subsequent steps.\n
For more details on handling arrays, see [Handle Arrays in Code Actions](https://docs.twenty.com/user-guide/workflows/how-tos/advanced-configurations/handle-arrays-in-code-actions).\n
## [​](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger\\#related)  Related\n
- [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)\n- [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)\n\nWas this page helpful?\n\nYesNo\n\n[Auto-Reply to Inbound Emails\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails) [Bring Typeform Submissions into Twenty\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/bring-typeform-submissions-in-twenty)\n
Ctrl+I\n
Assistant\n
Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails

[Skip to main content](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

CRM Automations

Auto-Reply to Inbound Emails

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



  - CRM Automations



    - [Send Email Alerts with Tasks Due](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due)
    - [Notify Teammates of a Note to Review](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review)
    - [Display Number of Emails Received](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received)
    - [Formula Fields](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields)
    - [Display Related Record Data](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data)
    - [Closed Won Automations](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations)
    - [Detect Stale Opportunities](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities)
    - [Auto-Reply to Inbound Emails](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails)
  - Connect to Other Tools

  - Advanced Configurations

  - Need More Help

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

- [How email threading works](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails#how-email-threading-works)
- [Building the workflow](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails#building-the-workflow)
- [Step 1: Create a new workflow](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails#step-1-create-a-new-workflow)
- [Step 2: Trigger on incoming messages](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails#step-2-trigger-on-incoming-messages)
- [Step 3: Look up who sent it](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails#step-3-look-up-who-sent-it)
- [Step 4: AI triage and draft reply](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails#step-4-ai-triage-and-draft-reply)
- [Step 5: Branch on the AI decision](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails#step-5-branch-on-the-ai-decision)
- [Step 6: Send a threaded reply](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails#step-6-send-a-threaded-reply)
- [Step 7: Test and activate](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails#step-7-test-and-activate)
- [Ideas to build on](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails#ideas-to-build-on)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>\n> Use this file to discover all available pages before exploring further.

Respond to inbound emails in seconds — not hours. This workflow uses an AI Agent to filter out noise (newsletters, spam, auto-replies) and draft a personalized response to real messages, then sends it as a threaded reply inside the original conversation.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails\\#how-email-threading-works)  How email threading works

Every email carries a hidden `Message-ID` header — a unique fingerprint assigned by the sender’s mail server. When you reply to an email, your mail client sets an `In-Reply-To` header referencing that fingerprint. That’s how Gmail, Outlook, and every other client groups messages into threads.In Twenty, that fingerprint is stored as `headerMessageId` on the Message object. Your workflow grabs it and passes it into the Send Email action’s In-Reply-To field.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails\\#building-the-workflow)  Building the workflow

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails\\#step-1-create-a-new-workflow)  Step 1: Create a new workflow

Head to **Settings -> Workflows** and click **\\+ New Workflow**.

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails\\#step-2-trigger-on-incoming-messages)  Step 2: Trigger on incoming messages

Pick **When a Record is Created** and choose **Messages**.Every time an email lands in Twenty, this fires.![](https://mintcdn.com/twenty/M0obaMHx4sAZxfpw/images/user-guide/workflows/auto-reply/workflow-overview.png?fit=max&auto=format&n=M0obaMHx4sAZxfpw&q=85&s=c9f94783097adfd9e8116bafcabe0435)

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails\\#step-3-look-up-who-sent-it)  Step 3: Look up who sent it

Add a **Search Records** action.The sender’s address isn’t on the message itself — it’s on the related Message Participant record.

| Field | Value |
| --- | --- |
| **Object** | Message Participants |
| **Filter** | Message **is**`{{trigger.id}}` |
| **Filter** | Role **is** From |
| **Limit** | 1 |

This gives you the sender’s email in `handle` and their name in `displayName`.![](https://mintcdn.com/twenty/M0obaMHx4sAZxfpw/images/user-guide/workflows/auto-reply/find-sender.png?fit=max&auto=format&n=M0obaMHx4sAZxfpw&q=85&s=4ff16df7dfdd89f59f8c4861b63e5313)

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails\\#step-4-ai-triage-and-draft-reply)  Step 4: AI triage and draft reply

Add an **AI Agent** action. This single step does two things: decides whether the email deserves a reply, and if so, writes one.Use a prompt like:\n\n```\nYou are an email triage assistant for a sales team. Read the following\ninbound email and decide if it deserves a reply.\n\nSubject: {{trigger.subject}}\nBody: {{trigger.text}}\nFrom: {{Find Sender.first.displayName}} ({{Find Sender.first.handle}})\n\nIf this email is spam, a newsletter, an automated notification, or\notherwise does not need a human reply, respond with exactly: SKIP\n\nOtherwise, write a short, professional reply (3-4 sentences max) that:\n- Acknowledges their specific message\n- Lets them know someone from the team will follow up shortly\n- Is warm but not overly casual\n\nRespond with only the reply text, no subject line or greeting prefix.\n```\n\nThe AI Agent outputs its response in a `response` field that the next steps can reference.![](https://mintcdn.com/twenty/M0obaMHx4sAZxfpw/images/user-guide/workflows/auto-reply/ai-triage.png?fit=max&auto=format&n=M0obaMHx4sAZxfpw&q=85&s=5a52cb6437ba39ffbb081a564c8e3d38)

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails\\#step-5-branch-on-the-ai-decision)  Step 5: Branch on the AI decision

Add an **If/Else** action to check whether the AI decided to reply or skip.

| Field | Value |
| --- | --- |
| **Condition** | AI Agent `response` **does not contain**`SKIP` |
| **If true** | Continue to Send Email |
| **Else** | Do nothing (workflow ends) |

Spam, newsletters, and auto-generated messages get dropped. Everything else moves to the next step.![](https://mintcdn.com/twenty/M0obaMHx4sAZxfpw/images/user-guide/workflows/auto-reply/should-reply.png?fit=max&auto=format&n=M0obaMHx4sAZxfpw&q=85&s=103d062d6d1ccf4bd77e04acf9c642ea)

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails\\#step-6-send-a-threaded-reply)  Step 6: Send a threaded reply

Add a **Send Email** action on the “if true” branch. Click **Advanced options**, then **Add In-Reply-To**.

| Field | Value |
| --- | --- |
| **To** | `{{Find Sender.first.handle}}` |
| **Subject** | `Re: {{trigger.subject}}` |
| **Body** | `{{AI Triage & Draft Reply.response}}` |
| **In-Reply-To** | `{{trigger.headerMessageId}}` |

The In-Reply-To field is what makes this a reply instead of a new conversation. The recipient sees it threaded under the original email in Gmail, Outlook, or any other client.![](https://mintcdn.com/twenty/M0obaMHx4sAZxfpw/images/user-guide/workflows/auto-reply/send-email.png?fit=max&auto=format&n=M0obaMHx4sAZxfpw&q=85&s=836c33a900cbd1a9cc3fc27be6d02367)

**In-Reply-To** expects a `message.headerMessageId` from the trigger — it’s the email’s unique fingerprint, not a recipient address. If you leave it empty, the email still sends, just as a standalone message.

Gmail uses the subject line to group messages into threads. The subject **must** start with `Re:` (including the colon and space) for Gmail to display the reply inside the original thread. Without it, the reply will appear as a separate conversation — even if the In-Reply-To header is set correctly.

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails\\#step-7-test-and-activate)  Step 7: Test and activate

Hit **Test**, then check your email client. The reply should appear nested under the original message.Activate when you’re happy with it.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails\\#ideas-to-build-on)  Ideas to build on

- **Only reply to VIPs** — add a branch that checks the sender’s domain or whether they exist as a Contact in Twenty
- **Route by intent** — use separate AI Agent prompts to handle sales inquiries differently from support requests
- **Enrich before replying** — add a Search Records step to pull the sender’s company or deal history into the AI prompt for more personalized replies

Was this page helpful?

YesNo

[Detect Stale Opportunities\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities) [Set Up a Webhook Trigger\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/how-tos/connect-to-other-tools/set-up-a-webhook-trigger)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![](https://mintcdn.com/twenty/M0obaMHx4sAZxfpw/images/user-guide/workflows/auto-reply/workflow-overview.png?w=840&fit=max&auto=format&n=M0obaMHx4sAZxfpw&q=85&s=e6d22356817b8cdf754483572c93e7f1)

![](https://mintcdn.com/twenty/M0obaMHx4sAZxfpw/images/user-guide/workflows/auto-reply/find-sender.png?w=840&fit=max&auto=format&n=M0obaMHx4sAZxfpw&q=85&s=f0fbf444bff942bbdd0a3f4c5969f856)

![](https://mintcdn.com/twenty/M0obaMHx4sAZxfpw/images/user-guide/workflows/auto-reply/ai-triage.png?w=840&fit=max&auto=format&n=M0obaMHx4sAZxfpw&q=85&s=e9ae223f91bb7ad21d099c2914deaeaf)

![](https://mintcdn.com/twenty/M0obaMHx4sAZxfpw/images/user-guide/workflows/auto-reply/should-reply.png?w=840&fit=max&auto=format&n=M0obaMHx4sAZxfpw&q=85&s=103d062d6d1ccf4bd77e04acf9c642ea)

![](https://mintcdn.com/twenty/M0obaMHx4sAZxfpw/images/user-guide/workflows/auto-reply/send-email.png?w=840&fit=max&auto=format&n=M0obaMHx4sAZxfpw&q=85&s=836c33a900cbd1a9cc3fc27be6d02367)

---

## Source: https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations

[Skip to main content](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

CRM Automations

Closed Won Automations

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



  - CRM Automations



    - [Send Email Alerts with Tasks Due](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due)
    - [Notify Teammates of a Note to Review](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review)
    - [Display Number of Emails Received](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received)
    - [Formula Fields](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields)
    - [Display Related Record Data](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data)
    - [Closed Won Automations](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations)
    - [Detect Stale Opportunities](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities)
    - [Auto-Reply to Inbound Emails](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails)
  - Connect to Other Tools

  - Advanced Configurations

  - Need More Help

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

- [The Problem](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#the-problem)
- [The Solution](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#the-solution)
- [Complete Workflow Setup](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#complete-workflow-setup)
- [Step 1: Create the Workflow](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#step-1-create-the-workflow)
- [Step 2: Configure the Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#step-2-configure-the-trigger)
- [Step 3: Add Stage Filter](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#step-3-add-stage-filter)
- [Step 4: Update Company Type](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#step-4-update-company-type)
- [Step 5: Create Onboarding Task](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#step-5-create-onboarding-task)
- [Step 6: Notify Customer Success](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#step-6-notify-customer-success)
- [Step 7: Confirm to Sales Rep](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#step-7-confirm-to-sales-rep)
- [Step 8: Test and Activate](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#step-8-test-and-activate)
- [Handling Closed Lost](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#handling-closed-lost)
- [Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#trigger)
- [Actions](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#actions)
- [Advanced: Multi-Step Onboarding](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#advanced-multi-step-onboarding)
- [Customization Ideas](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#customization-ideas)
- [Keep your other tools up-to-date](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#keep-your-other-tools-up-to-date)
- [Conditional Actions](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#conditional-actions)
- [Include Deal Details](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#include-deal-details)
- [Related](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations#related)

> ## Documentation Index
>
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>
> Use this file to discover all available pages before exploring further.

When a deal closes, multiple things need to happen: update company status, notify team members, create onboarding tasks. Automate all of this with a single workflow.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#the-problem)  The Problem

When an opportunity moves to “Closed Won”:

- Company type needs to change from “Prospect” to “Customer”
- Onboarding tasks need to be created
- Customer success team needs to be notified
- Sales rep needs confirmation

Doing this manually is time-consuming and error-prone.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#the-solution)  The Solution

Create a workflow that handles all post-win activities automatically.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#complete-workflow-setup)  Complete Workflow Setup

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#step-1-create-the-workflow)  Step 1: Create the Workflow

1. Go to **Settings → Workflows**
2. Click **\\+ New Workflow**
3. Name it “Deal Won - Post-Win Automation”

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#step-2-configure-the-trigger)  Step 2: Configure the Trigger

1. Select **Record is Updated**
2. Choose **Opportunities**
3. Under “Fields to monitor”, select **Stage**

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#step-3-add-stage-filter)  Step 3: Add Stage Filter

1. Add **Filter** action
2. Condition: `{{trigger.object.stage}}` equals “Closed Won”

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#step-4-update-company-type)  Step 4: Update Company Type

1. Add **Update Record** action
2. Configure:

| Field | Value |
| --- | --- |
| **Object** | Companies |
| **Record** | `{{trigger.object.company.id}}` |
| **Type** | Customer |
| **First Deal Date** | `{{trigger.object.closedAt}}` |
| **Account Owner** | `{{trigger.object.owner.id}}` |

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#step-5-create-onboarding-task)  Step 5: Create Onboarding Task

1. Add **Create Record** action
2. Configure:

| Field | Value |
| --- | --- |
| **Object** | Tasks |
| **Title** | `Onboarding: {{trigger.object.name}}` |
| **Assignee** | Customer Success team member |
| **Due Date** | 3 days from now |
| **Priority** | High |
| **Related Company** | `{{trigger.object.company.id}}` |
| **Related Opportunity** | `{{trigger.object.id}}` |
| **Description** | `New customer onboarding for {{trigger.object.company.name}}. Deal value: {{trigger.object.amount}}` |

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#step-6-notify-customer-success)  Step 6: Notify Customer Success

1. Add **Send Email** action
2. Configure:

| Field | Value |
| --- | --- |
| **To** | [customer-success@yourcompany.com](mailto:customer-success@yourcompany.com) |
| **Subject** | `🎉 New Customer: {{trigger.object.company.name}}` |
| **Body** | See example below |

**Email body example**:

```
Hi CS Team,

We have a new customer!

Company: {{trigger.object.company.name}}
Deal: {{trigger.object.name}}
Value: {{trigger.object.amount}}
Sales Rep: {{trigger.object.owner.name}}
Close Date: {{trigger.object.closedAt}}

An onboarding task has been created automatically.

Let\'s give them a great start!
```

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#step-7-confirm-to-sales-rep)  Step 7: Confirm to Sales Rep

1. Add another **Send Email** action
2. Configure:

| Field | Value |
| --- | --- |
| **To** | `{{trigger.object.owner.email}}` |
| **Subject** | `✅ Deal Closed: {{trigger.object.name}}` |
| **Body** | Congratulations! Your deal has been processed. The customer success team has been notified and onboarding has begun. |

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#step-8-test-and-activate)  Step 8: Test and Activate

1. Test by moving a test opportunity to “Closed Won”
2. Verify:
   - Company type changed to “Customer”
   - Onboarding task created
   - CS team received email
   - Sales rep received confirmation
3. Activate when ready

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#handling-closed-lost)  Handling Closed Lost

Create a similar workflow for lost deals:

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#trigger)  Trigger

- Record is Updated (Opportunities, Stage = “Closed Lost”)

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#actions)  Actions

1. **Create Record**: Task for “Lost Deal Analysis”
2. **Update Record**: Add lost reason to company record
3. **Send Email**: Notify manager of lost deal

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#advanced-multi-step-onboarding)  Advanced: Multi-Step Onboarding

For complex onboarding, create multiple tasks:

```
export const main = async (params) => {\n  const tasks = [\\\n    { title: \"Welcome call\", daysFromNow: 1, assignee: \"CS\" },\\\n    { title: \"Send onboarding materials\", daysFromNow: 2, assignee: \"CS\" },\\\n    { title: \"Technical setup\", daysFromNow: 5, assignee: \"Support\" },\\\n    { title: \"30-day check-in\", daysFromNow: 30, assignee: \"CS\" }\\\n  ];\n\n  return { tasks };\n};\n```

Use **Iterator** to create each task from the array.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#customization-ideas)  Customization Ideas

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#keep-your-other-tools-up-to-date)  Keep your other tools up-to-date

- Create customer in billing system with an **HTTP Request**

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#conditional-actions)  Conditional Actions

Use **Filter** actions to:

- Different onboarding for enterprise vs SMB
- Different assignees based on region
- Skip notifications for small deals

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#include-deal-details)  Include Deal Details

Use **Code** action to format:

- Deal summary documents
- Handoff notes for CS team
- Custom onboarding checklists

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations\\#related)  Related

- [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)
- [Send Emails from Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows)

Was this page helpful?

YesNo

[Display Related Record Data\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data) [Detect Stale Opportunities\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities

[Skip to main content](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

CRM Automations

Detect Stale Opportunities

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



  - CRM Automations



    - [Send Email Alerts with Tasks Due](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due)
    - [Notify Teammates of a Note to Review](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review)
    - [Display Number of Emails Received](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received)
    - [Formula Fields](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields)
    - [Display Related Record Data](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data)
    - [Closed Won Automations](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations)
    - [Detect Stale Opportunities](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities)
    - [Auto-Reply to Inbound Emails](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails)
  - Connect to Other Tools

  - Advanced Configurations

  - Need More Help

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

- [The Problem](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities#the-problem)
- [The Solution](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities#the-solution)
- [Step-by-Step Setup](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities#step-by-step-setup)
- [Step 1: Create the Workflow](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities#step-1-create-the-workflow)
- [Step 2: Configure the Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities#step-2-configure-the-trigger)
- [Step 3: Search for Stale Opportunities](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities#step-3-search-for-stale-opportunities)
- [Step 4: Check If Any Found](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities#step-4-check-if-any-found)
- [Step 5: Format the Alert (Code Action)](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities#step-5-format-the-alert-code-action)
- [Step 6: Send Alert Email](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities#step-6-send-alert-email)
- [Step 7: Test and Activate](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities#step-7-test-and-activate)
- [Customization Options](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities#customization-options)
- [Change Staleness Threshold](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities#change-staleness-threshold)
- [Alert Individual Reps](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities#alert-individual-reps)
- [Add Escalation](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities#add-escalation)
- [Include in Slack](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities#include-in-slack)
- [Related](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities#related)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

Keep your pipeline healthy by alerting managers when opportunities go stale. This workflow checks for opportunities that haven’t been updated in a specified number of days.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities\\#the-problem)  The Problem

Opportunities sitting without updates lead to:

- Deals going cold
- Unreliable forecasts
- Lost revenue

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities\\#the-solution)  The Solution

Create a scheduled workflow that finds stale opportunities and emails their managers.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities\\#step-by-step-setup)  Step-by-Step Setup

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities\\#step-1-create-the-workflow)  Step 1: Create the Workflow

1. Go to **Settings → Workflows**
2. Click **\\+ New Workflow**
3. Name it “Stale Opportunity Alert”

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities\\#step-2-configure-the-trigger)  Step 2: Configure the Trigger

1. Select **On a Schedule**
2. Set to run daily (e.g., every day at 8 AM)

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities\\#step-3-search-for-stale-opportunities)  Step 3: Search for Stale Opportunities

1. Add **Search Records** action
2. Configure:

| Field | Value |
| --- | --- |
| **Object** | Opportunities |
| **Filter** | Updated At is before (today - 7 days) |
| **Filter** | Stage is not “Closed Won” AND not “Closed Lost” |
| **Limit** | 100 |

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities\\#step-4-check-if-any-found)  Step 4: Check If Any Found

1. Add **Filter** action
2. Condition: `{{searchRecords.length}}` is greater than 0
3. If no stale opportunities, the workflow stops here

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities\\#step-5-format-the-alert-code-action)  Step 5: Format the Alert (Code Action)

Add a **Code** action to format the email:

```
export const main = async (params) => {
  const opportunities = params.opportunities;

  // Group opportunities by owner
  const byOwner = {};
  opportunities.forEach(opp => {
    const ownerEmail = opp.owner?.email || 'unassigned';
    if (!byOwner[ownerEmail]) {
      byOwner[ownerEmail] = [];
    }
    byOwner[ownerEmail].push({
      name: opp.name,
      amount: opp.amount,
      lastUpdated: opp.updatedAt,
      stage: opp.stage
    });
  });

  // Format summary for manager
  let summary = \"Stale Opportunities Report\\n\\n\";
  Object.entries(byOwner).forEach(([owner, opps]) => {
    summary += `${owner}: ${opps.length} stale opportunities\\n`;
    opps.forEach(opp => {
      summary += `  - ${opp.name} (${opp.stage})\\n`;
    });
    summary += \"\\n\";
  });

  return {
    summary,
    totalCount: opportunities.length
  };
};
```

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities\\#step-6-send-alert-email)  Step 6: Send Alert Email

Add **Send Email** action:

| Field | Value |
| --- | --- |
| **To** | [sales-manager@yourcompany.com](mailto:sales-manager@yourcompany.com) |
| **Subject** | `🚨 {{code.totalCount}} Stale Opportunities Need Attention` |
| **Body** | `{{code.summary}}` |

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities\\#step-7-test-and-activate)  Step 7: Test and Activate

1. Click **Test** to run the workflow
2. Check that the email contains the right data
3. Activate when ready

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities\\#customization-options)  Customization Options

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities\\#change-staleness-threshold)  Change Staleness Threshold

Modify the Search Records filter to change from 7 days to your preferred period:

- 3 days for high-velocity sales
- 14 days for enterprise deals
- 30 days for long sales cycles

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities\\#alert-individual-reps)  Alert Individual Reps

Instead of one manager email, use **Iterator** to send personalized emails to each rep about their own stale deals.

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities\\#add-escalation)  Add Escalation

Create multiple workflows with increasing severity:

1. Day 7: Email to rep
2. Day 14: Email to rep + manager
3. Day 21: Create task for manager to intervene

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities\\#include-in-slack)  Include in Slack

Use **HTTP Request** to post to a Slack webhook instead of or in addition to email.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities\\#related)  Related

- [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)
- [Send Emails from Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows)

Was this page helpful?

YesNo

[Closed Won Automations\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations) [Auto-Reply to Inbound Emails\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received

[Skip to main content](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received#content-area)\n\n[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)\n\n[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)\n\nSearch...\n\nNavigation\n\nCRM Automations\n\nDisplay Number of Emails Received\n\nSearch...\n\nCtrl K\n\n##### Overview\n\n- [User Guide](https://docs.twenty.com/user-guide/introduction)\n\n##### Data Model\n\n- [Data Model](https://docs.twenty.com/user-guide/data-model/overview)\n- Reference\n\n- How-Tos\n\n\n##### Data Migration\n\n- [Data Migration](https://docs.twenty.com/user-guide/data-migration/overview)\n- Reference\n\n- How-Tos\n\n\n##### Calendar & Emails\n\n- [Calendar & Emails](https://docs.twenty.com/user-guide/calendar-emails/overview)\n- Reference\n\n- How-Tos\n\n\n##### Workflows\n\n- [Workflows](https://docs.twenty.com/user-guide/workflows/overview)\n- Reference\n\n- How-Tos\n\n\n\n  - CRM Automations\n\n\n\n    - [Send Email Alerts with Tasks Due](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due)\n    - [Notify Teammates of a Note to Review](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review)\n    - [Display Number of Emails Received](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received)\n    - [Formula Fields](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields)\n    - [Display Related Record Data](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data)\n    - [Closed Won Automations](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations)\n    - [Detect Stale Opportunities](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities)\n    - [Auto-Reply to Inbound Emails](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails)\n  - Connect to Other Tools\n\n  - Advanced Configurations\n\n  - Need More Help\n\n##### AI\n\n- [AI](https://docs.twenty.com/user-guide/ai/overview)\n- Reference\n\n- How-Tos\n\n\n##### Layout\n\n- [Layout](https://docs.twenty.com/user-guide/layout/overview)\n- Reference\n\n- How-Tos\n\n\n##### Dashboards\n\n- [Dashboards](https://docs.twenty.com/user-guide/dashboards/overview)\n- Reference\n\n- How-Tos\n\n\n##### Permissions & Access\n\n- [Permissions & Access](https://docs.twenty.com/user-guide/permissions-access/overview)\n- Reference\n\n- How-Tos\n\n\n##### Billing\n\n- [Billing](https://docs.twenty.com/user-guide/billing/overview)\n- Reference\n\n- How-Tos\n\n\n##### Settings\n\n- [Settings](https://docs.twenty.com/user-guide/settings/overview)\n- Reference\n\n- How-Tos\n\n\n![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)\n\nEnglish\n\nOn this page\n\n- [Overview](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received#overview)\n- [Prerequisites](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received#prerequisites)\n- [Step-by-Step Setup](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received#step-by-step-setup)\n- [Step 1: Configure the Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received#step-1-configure-the-trigger)\n- [Step 2: Filter on Role](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received#step-2-filter-on-role)\n- [Step 3: Search All Message Participants with Same Handle](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received#step-3-search-all-message-participants-with-same-handle)\n- [Step 4: Update the Person Record with a Create or Update Record action](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received#step-4-update-the-person-record-with-a-create-or-update-record-action)\n- [Related](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received#related)\n\n> ## Documentation Index\n>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\n![](https://mintcdn.com/twenty/9Kj1cPoIfysPjSEH/images/user-guide/workflows/workflow-number-of-emails-received.png?fit=max&auto=format&n=9Kj1cPoIfysPjSEH&q=85&s=662e63b2058fdf12b9901c5ce9e7e930)\n\n## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received\\#overview)  Overview\n\nThis workflow triggers every time a new email is received and updates a custom field on the Person record with the total count of emails from that sender.\n\n## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received\\#prerequisites)  Prerequisites\n\nBefore setting up this workflow, create a custom field on the **People** object:\n\n1. Go to **Settings → Data Model → People**\n2. Add a new **Number** field\n3. Name it something like “Number of emails received from this person”\n\n## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received\\#step-by-step-setup)  Step-by-Step Setup\n\nBuild workflow number of emails received from Thomas Colas des Francs on Vimeo\n\n![video thumbnail](https://i.vimeocdn.com/video/2098995528-86fb5c00aea08a7689dce7f6fd8764765fba1e6ca08aa7a6cbd51ba42b0388c6-d?mw=80&q=85)\n\nPlaying in picture-in-picture\n\nPause\n\nSettings\n\nSpeedNormal\n\nPicture-in-Picture\n\n### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received\\#step-1-configure-the-trigger)  Step 1: Configure the Trigger\n\n1. Go to **Workflows** and create a new workflow\n2. Select **Record is Created** as the trigger\n3. Choose **Message Participants** (available under Advanced objects)\n\nA Message Participant is a combination of a message ID and a person ID, creating one unique record per message. This is easier to track than Messages directly because we can access the `handle` field, which contains the sender’s (or recipient’s) email address.\n\n### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received\\#step-2-filter-on-role)  Step 2: Filter on Role\n\n1. Add a **Filter** action\n2. Set the condition: **Role** equals **FROM**\n\nThis ensures you only count messages sent by this person, not messages sent to them.\n\n### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received\\#step-3-search-all-message-participants-with-same-handle)  Step 3: Search All Message Participants with Same Handle\n\n1. Add a **Search Records** action\n2. Select **Message Participants** as the object\n3. Add filters: **Handle** equals the handle from the trigger (the sender’s email address) and **Role** equals **FROM**\n4. Increase the **Limit** from 1 to **200** (the maximum)\n\nThis finds all messages from this email address to get the total count.\n\nThe Search Records action is limited to returning 200 records maximum. However, since you’re only using the `totalCount` value (not the individual records), this step will return the total number of emails sent by this person.\n\n### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received\\#step-4-update-the-person-record-with a Create or Update Record action)  Step 4: Update the Person Record with a Create or Update Record action\n\n1. Add a **Create or Update Record** action\n\nUse **Upsert Record** instead of **Update Record** here. This lets you identify the person by their email address (the `handle` field) rather than requiring a record ID from a previous step.\n\n2. Select **People** as the object\n3. Find the person by matching their email to the `handle` from the Message Participant\n4. Set your custom “Number of emails received” field to `{{searchRecords.totalCount}}`\n\nThe `totalCount` value from the Search Records action represents the total number of emails received from this person.\n\n## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received\\#related)  Related\n\n- [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)\n- [Create Custom Fields](https://docs.twenty.com/user-guide/data-model/how-tos/customize-your-data-model)\n- [Search Records Action](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions#search-records)\n\nWas this page helpful?\n\nYesNo\n\n[Notify Teammates of a Note to Review\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review) [Formula Fields\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields)\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes.\n\n![](https://mintcdn.com/twenty/9Kj1cPoIfysPjSEH/images/user-guide/workflows/workflow-number-of-emails-received.png?w=840&fit=max&auto=format&n=9Kj1cPoIfysPjSEH&q=85&s=b524aa6068205d76f5959bbb34e223de)

---

## Source: https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data

[Skip to main content](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

CRM Automations

Display Related Record Data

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



  - CRM Automations



    - [Send Email Alerts with Tasks Due](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due)
    - [Notify Teammates of a Note to Review](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review)
    - [Display Number of Emails Received](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received)
    - [Formula Fields](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields)
    - [Display Related Record Data](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data)
    - [Closed Won Automations](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations)
    - [Detect Stale Opportunities](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities)
    - [Auto-Reply to Inbound Emails](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails)
  - Connect to Other Tools

  - Advanced Configurations

  - Need More Help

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

- [Common Use Cases](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#common-use-cases)
- [Basic Field Copy](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#basic-field-copy)
- [Example: Copy Contact Email to Opportunity](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#example-copy-contact-email-to-opportunity)
- [Prerequisite](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#prerequisite)
- [Setup](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#setup)
- [Copy Multiple Fields](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#copy-multiple-fields)
- [Example: Sync Company Info to All Related Opportunities](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#example-sync-company-info-to-all-related-opportunities)
- [Setup](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#setup-2)
- [Copy on Record Creation](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#copy-on-record-creation)
- [Example: Pre-fill Opportunity with Company Data](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#example-pre-fill-opportunity-with-company-data)
- [Prerequisite](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#prerequisite-2)
- [Setup](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#setup-3)
- [Bidirectional Sync](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#bidirectional-sync)
- [Example: Keep Primary Contact in Sync](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#example-keep-primary-contact-in-sync)
- [Workflow 1: Company → Person](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#workflow-1-company-%E2%86%92-person)
- [Workflow 2: Person → Company](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#workflow-2-person-%E2%86%92-company)
- [Using Code for Complex Mapping](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#using-code-for-complex-mapping)
- [Example: Transform Data During Copy](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#example-transform-data-during-copy)
- [Best Practices](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#best-practices)
- [Avoid Loops](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#avoid-loops)
- [Handle Missing Data](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#handle-missing-data)
- [Performance](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#performance)
- [Related](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data#related)

> ## Documentation Index
>
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>
> Use this file to discover all available pages before exploring further.

Display data from related records directly on your records — for example, show the employee count from a Company on its Opportunities. This workflow workaround is useful until nested fields are natively available.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#common-use-cases)  Common Use Cases

| Source | Destination | Fields to Copy |
| --- | --- | --- |
| Company | Opportunity | Industry, Company Size, ARR |
| Person | Opportunity | Email, Phone, Title |
| Opportunity | Company | Last Deal Amount, Last Won Date |

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#basic-field-copy)  Basic Field Copy

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#example-copy-contact-email-to-opportunity)  Example: Copy Contact Email to Opportunity

**Goal**: When setting a Point of Contact on an opportunity, copy their email to the opportunity for easy access.

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#prerequisite)  Prerequisite

Create the destination fields in **Settings → Data Model → Opportunities** before building the workflow:

- Contact Email (type: Email)
- Contact Phone (type: Phone)

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#setup)  Setup

1. **Trigger**: Record is Updated (Opportunities, Point of Contact field)
2. **Filter**: Check that Point of Contact is not empty
3. **Search Records**: Find the linked person   - Object: People
   - Filter: ID equals `{{trigger.object.pointOfContact.id}}`
4. **Update Record**:   - Object: Opportunities
   - Record: `{{trigger.object.id}}`
   - Contact Email: `{{searchRecords[0].email}}`
   - Contact Phone: `{{searchRecords[0].phone}}`

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#copy-multiple-fields)  Copy Multiple Fields

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#example-sync-company-info-to-all-related-opportunities)  Example: Sync Company Info to All Related Opportunities

**Goal**: When company details change, update all related opportunities.

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#setup-2)  Setup

1. **Trigger**: Record is Updated (Companies)   - Fields: Industry, Company Size, Annual Revenue
2. **Search Records**: Find all opportunities for this company   - Object: Opportunities
   - Filter: Company ID equals `{{trigger.object.id}}`
3. **Iterator**: Loop through each opportunity
4. **Update Record** (inside iterator):   - Object: Opportunities
   - Record: `{{iterator.currentItem.id}}`
   - Company Industry: `{{trigger.object.industry}}`
   - Company Size: `{{trigger.object.companySize}}`
   - Company ARR: `{{trigger.object.annualRevenue}}`

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#copy-on-record-creation)  Copy on Record Creation

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#example-pre-fill-opportunity-with-company-data)  Example: Pre-fill Opportunity with Company Data

**Goal**: When creating an opportunity linked to a company, automatically copy key company info.

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#prerequisite-2)  Prerequisite

Create the destination fields in **Settings → Data Model → Opportunities**:

- Company Industry (type: Text)
- Company Size (type: Number)

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#setup-3)  Setup

1. **Trigger**: Record is Created (Opportunities)   - Filter: Company is not empty
2. **Search Records**: Get the linked company’s details   - Object: Companies
   - Filter: ID equals `{{trigger.object.company.id}}`
3. **Update Record**:   - Object: Opportunities
   - Record: `{{trigger.object.id}}`
   - Company Industry: `{{searchRecords[0].industry}}`
   - Company Size: `{{searchRecords[0].employees}}`

**Tasks and Notes limitation**: Relations on Tasks and Notes are hardcoded as many-to-many and are not yet available in workflow triggers or actions. To access these relations, use the [API](https://docs.twenty.com/developers/extend/api) instead.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#bidirectional-sync)  Bidirectional Sync

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#example-keep-primary-contact-in-sync)  Example: Keep Primary Contact in Sync

**Goal**: When a company’s primary contact changes, update the contact. When a person becomes primary, update the company.

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#workflow-1-company-%E2%86%92-person)  Workflow 1: Company → Person

1. **Trigger**: Record is Updated (Companies, Primary Contact field)
2. **Update Record**: Set person’s “Is Primary Contact” to true
3. **Search Records**: Find previous primary contact
4. **Update Record**: Set previous contact’s “Is Primary Contact” to false

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#workflow-2-person-%E2%86%92-company)  Workflow 2: Person → Company

1. **Trigger**: Record is Updated (People, Is Primary Contact = true)
2. **Update Record**: Set company’s Primary Contact to this person

Be careful with bidirectional syncs to avoid infinite loops. Use filters to check if the value actually changed before updating.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#using-code-for-complex-mapping)  Using Code for Complex Mapping

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#example-transform-data-during-copy)  Example: Transform Data During Copy

**Goal**: Copy and format phone number from person to opportunity.

```
export const main = async (params) => {
  const { phone } = params;

  if (!phone) return { formattedPhone: null };

  // Remove non-numeric characters
  const digits = phone.replace(/\\D/g, 
'');

  // Format as (XXX) XXX-XXXX
  const formatted = digits.length === 10
    ? `(${digits.slice(0,3)}) ${digits.slice(3,6)}-${digits.slice(6)}`
    : phone;

  return { formattedPhone: formatted };
};
```

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#best-practices)  Best Practices

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#avoid-loops)  Avoid Loops

- Don’t create workflows that trigger each other endlessly
- Use specific field conditions
- Add checks to see if value actually changed

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#handle-missing-data)  Handle Missing Data

- Always check if source record exists before copying
- Provide default values for optional fields
- Use filters to skip when source field is empty

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#performance)  Performance

- Batch updates when copying to many records
- Use scheduled workflows for bulk sync operations
- Consider using Iterator for multiple record updates

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data\\#related)  Related

- [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)
- [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)

Was this page helpful?

YesNo

[Formula Fields\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields) [Closed Won Automations\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.", 

---

## Source: https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields

[Skip to main content](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

CRM Automations

Formula Fields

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



  - CRM Automations



    - [Send Email Alerts with Tasks Due](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due)
    - [Notify Teammates of a Note to Review](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review)
    - [Display Number of Emails Received](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received)
    - [Formula Fields](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields)
    - [Display Related Record Data](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data)
    - [Closed Won Automations](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations)
    - [Detect Stale Opportunities](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities)
    - [Auto-Reply to Inbound Emails](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails)
  - Connect to Other Tools

  - Advanced Configurations

  - Need More Help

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

- [Common Use Cases](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#common-use-cases)
- [Basic Formula: Concatenation](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#basic-formula-concatenation)
- [Example: Auto-Fill Full Name](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#example-auto-fill-full-name)
- [Setup](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#setup)
- [Numeric Formula: Expected Amount](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#numeric-formula-expected-amount)
- [Example: Calculate Expected Revenue](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#example-calculate-expected-revenue)
- [Quick Setup](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#quick-setup)
- [Date Formula: Days Calculation](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#date-formula-days-calculation)
- [Example: Days Until Task Due](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#example-days-until-task-due)
- [Setup](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#setup-2)
- [Conditional Formula: Lead Score](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#conditional-formula-lead-score)
- [Example: Calculate Lead Score Based on Criteria](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#example-calculate-lead-score-based-on-criteria)
- [Setup](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#setup-3)
- [Text Formula: Domain Extraction](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#text-formula-domain-extraction)
- [Example: Extract Domain from Email](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#example-extract-domain-from-email)
- [Setup](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#setup-4)
- [Best Practices](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#best-practices)
- [Performance](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#performance)
- [Error Handling](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#error-handling)
- [Testing](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#testing)
- [Related](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields#related)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

Twenty doesn’t yet support native formula fields yet (coming in 2026), but you can achieve the same result using workflows. This workaround lets you automatically calculate and populate field values—from simple concatenations to complex business logic.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#common-use-cases)  Common Use Cases

| Use Case | Formula Example |
| --- | --- |
| **Full name** | First Name + ” ” + Last Name |
| **Expected amount** | Amount × Probability |
| **Days until due** | Due Date - Today |
| **Days in stage** | Today - Stage Entry Date |
| **Lead score** | Points based on multiple criteria |

For a complete example of tracking time in pipeline stages, see [Track How Long Opportunities Stay in Each Stage](https://docs.twenty.com/user-guide/views-pipelines/how-tos/track-time-in-stage).

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#basic-formula-concatenation)  Basic Formula: Concatenation

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#example-auto-fill-full-name)  Example: Auto-Fill Full Name

**Goal**: Automatically combine first and last name into a full name field.

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#setup)  Setup

1. **Trigger**: Record is Updated or Created (People)
2. **Filter**: Check that first name or last name changed
3. **Code action**:

```
export const main = async (params) => {
  const { firstName, lastName } = params;

  const fullName = [firstName, lastName]
    .filter(Boolean)
    .join(" ");

  return { fullName };
};
```

4. **Update Record**: Set Full Name to `{{code.fullName}}`

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#numeric-formula-expected-amount)  Numeric Formula: Expected Amount

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#example-calculate-expected-revenue)  Example: Calculate Expected Revenue

**Goal**: Multiply opportunity amount by probability to get expected amount.See [How to Show Expected Amount in Pipeline](https://docs.twenty.com/user-guide/views-pipelines/how-tos/show-expected-amount-in-pipeline) for the complete workflow.

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#quick-setup)  Quick Setup

1. **Trigger**: Record is Updated (Opportunities, Amount OR Probability field)
2. **Code action**:

```
export const main = async (params) => {
  const { amount, probability } = params;

  const expectedAmount = (amount || 0) * (probability || 0) / 100;

  return { expectedAmount };
};
```

3. **Update Record**: Set Expected Amount to `{{code.expectedAmount}}`

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#date-formula-days-calculation)  Date Formula: Days Calculation

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#example-days-until-task-due)  Example: Days Until Task Due

**Goal**: Calculate how many days remain until a task’s due date.

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#setup-2)  Setup

1. **Trigger**: Record is Updated or Created (Tasks, Due Date field)
2. **Code action**:

```
export const main = async (params) => {
  const { dueDate } = params;

  if (!dueDate) {
    return { daysUntilDue: null };
  }

  const due = new Date(dueDate);
  const today = new Date();
  const diffTime = due - today;
  const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));

  return { daysUntilDue: diffDays };
};
```

3. **Update Record**: Set Days Until Due to `{{code.daysUntilDue}}`

Negative values indicate overdue tasks. You can use this field to filter or sort tasks by urgency.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#conditional-formula-lead-score)  Conditional Formula: Lead Score

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#example-calculate-lead-score-based-on-criteria)  Example: Calculate Lead Score Based on Criteria

**Goal**: Score leads based on company size, industry, and engagement.

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#setup-3)  Setup

1. **Trigger**: Record is Updated (People or Companies)
2. **Code action**:

```
export const main = async (params) => {
  const { companySize, industry, hasEmail, hasPhone, source } = params;

  let score = 0;

  // Company size scoring
  if (companySize === 'Enterprise') score += 30;
  else if (companySize === 'Mid-Market') score += 20;
  else if (companySize === 'SMB') score += 10;

  // Industry scoring
  const targetIndustries = ['Technology', 'Finance', 'Healthcare'];
  if (targetIndustries.includes(industry)) score += 25;

  // Contact info scoring
  if (hasEmail) score += 10;
  if (hasPhone) score += 15;

  // Source scoring
  if (source === 'Referral') score += 20;
  else if (source === 'Website') score += 10;

  return { leadScore: score };
};
```

3. **Update Record**: Set Lead Score to `{{code.leadScore}}`

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#text-formula-domain-extraction)  Text Formula: Domain Extraction

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#example-extract-domain-from-email)  Example: Extract Domain from Email

**Goal**: Automatically extract and store the email domain.

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#setup-4)  Setup

1. **Trigger**: Record is Updated (People, Email field)
2. **Code action**:

```
export const main = async (params) => {
  const { email } = params;

  if (!email) return { domain: null };

  const domain = email.split('@')[1]?.toLowerCase();

  return { domain };
};
```

3. **Update Record**: Set Domain field to `{{code.domain}}`

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#best-practices)  Best Practices

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#performance)  Performance

- Only trigger on relevant field changes
- Use filters to skip records that don’t need calculation
- Avoid complex calculations in high-volume workflows

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#error-handling)  Error Handling

- Check for null/undefined values before calculations
- Use default values when data is missing
- Return clear error messages when calculations fail

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#testing)  Testing

- Test with edge cases (empty fields, zero values)
- Verify calculations manually before activating
- Monitor workflow runs for unexpected results

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields\\#related)  Related

- [How to Show Expected Amount in Pipeline](https://docs.twenty.com/user-guide/views-pipelines/how-tos/show-expected-amount-in-pipeline)
- [How to Track Time in Stage](https://docs.twenty.com/user-guide/views-pipelines/how-tos/track-time-in-stage)
- [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)

Was this page helpful?

YesNo

[Display Number of Emails Received\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received) [Display Related Record Data\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review

[Skip to main content](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

CRM Automations

Notify Teammates of a Note to Review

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



  - CRM Automations



    - [Send Email Alerts with Tasks Due](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due)
    - [Notify Teammates of a Note to Review](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review)
    - [Display Number of Emails Received](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received)
    - [Formula Fields](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields)
    - [Display Related Record Data](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data)
    - [Closed Won Automations](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations)
    - [Detect Stale Opportunities](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities)
    - [Auto-Reply to Inbound Emails](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails)
  - Connect to Other Tools

  - Advanced Configurations

  - Need More Help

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

- [The Challenge](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review#the-challenge)
- [The Workaround](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review#the-workaround)
- [Step-by-Step Setup](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review#step-by-step-setup)
- [Step 1: Create the Reviewer Field](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review#step-1-create-the-reviewer-field)
- [Step 2: Create the Workflow](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review#step-2-create-the-workflow)
- [Create the Workflow Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review#create-the-workflow-trigger)
- [Add a Filter to Check Reviewer Was Just Assigned](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review#add-a-filter-to-check-reviewer-was-just-assigned)
- [Search for the Workspace Member](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review#search-for-the-workspace-member)
- [Send the Notification Email](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review#send-the-notification-email)
- [Test and Activate](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review#test-and-activate)
- [Usage](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review#usage)
- [Related](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review#related)

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>\n> Use this file to discover all available pages before exploring further.

**Tagging teammates directly in notes is not yet supported.** This feature is planned for the second half of 2026. In the meantime, this workflow provides a practical workaround.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review\\#the-challenge)  The Challenge

You want to tag a colleague in a note so they receive a notification to review it. Today, Twenty doesn’t support @mentions in notes or tasks.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review\\#the-workaround)  The Workaround

Instead of tagging in the note text, you can:

1. Create a **Reviewer** relation field on the Notes object
2. Assign the reviewer when creating or editing the note
3. A workflow automatically sends an email to the reviewer with a link to the note

**Limitation**: This approach allows assigning one reviewer per field. If you need to notify multiple people, create additional relation fields (e.g., Reviewer 1, Reviewer 2). This won’t scale well if you need to tag many collaborators at once.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review\\#step-by-step-setup)  Step-by-Step Setup

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review\\#step-1-create-the-reviewer-field)  Step 1: Create the Reviewer Field

![](https://mintcdn.com/twenty/SSpS2FClpD53dZtJ/images/user-guide/workflows/reviewer-field-for-note.png?fit=max&auto=format&n=SSpS2FClpD53dZtJ&q=85&s=b85e76736b78bf23734024b45bccc88c)

1. Go to **Settings → Data Model → Notes**
2. Click **Add Field**
3. Configure:

| Setting | Value |
| --- | --- |
| **Name** | Reviewer |
| **Type** | Relation |
| **Related Object** | Workspace Member |
| **Relation Type** | Many Notes → One Workspace Member |

4. Save the field

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review\\#step-2-create-the-workflow)  Step 2: Create the Workflow

notify teammates of a note to review from Thomas Colas des Francs on Vimeo

![video thumbnail](https://i.vimeocdn.com/video/2103246689-526f0d52de825e1f7927f927bf2eb12b959b0b11f5cd7615710865868de589ae-d?mw=80&q=85)

Playing in picture-in-picture

Pause

Settings

SpeedNormal

Picture-in-Picture

#### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review\\#create-the-workflow-trigger)  Create the Workflow Trigger

1. Go to the main view and create a new workflow
2. Select **Record Updated** as the trigger
3. Choose **Note** as the object and specify the Reviewer field.
4. This will trigger whenever the reviewer of a note is updated.

#### [​](https://twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review\\#add-a-filter-to-check-reviewer-was-just-assigned)  Add a Filter to Check Reviewer Was Just Assigned

Add a **Filter** action to ensure the workflow only continues when a reviewer is assigned:

| Condition | Value |
| --- | --- |
| **Reviewer** | is not empty |

#### [​](https://twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review\\#search-for-the-workspace-member)  Search for the Workspace Member

1. Add a **Search Records** action
2. Select **Workspace Member** (under Advanced Objects)
3. Add a filter:

| Condition | Value |
| --- | --- |
| **ID** | equals `{{note.reviewerId}}` |

This retrieves the full workspace member record, including their email address and name.

#### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review\\#send-the-notification-email)  Send the Notification Email

1. Add a **Send Email** action
2. Configure:

| Field | Value |
| --- | --- |
| **To** | Search Record → First Workspace Member → User Email |
| **Subject** | A note needs your review |
| **Body** | See example below |

**Email body example:**

```
Hi {{searchRecord.firstWorkspaceMember.name.firstName}},

You've been assigned to review a note.

View the note here:
https://yourSubDomain.twenty.com/object/note/{{recordIsUpdated.id}}

Best,
Twenty
```

Replace `yourSubDomain` with your actual Twenty workspace subdomain.

#### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review\\#test-and-activate)  Test and Activate

1. Click **Test** to run the workflow manually
2. Create or edit a note and assign a reviewer
3. Check the reviewer’s inbox for the notification email
4. Activate the workflow

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review\\#usage)  Usage

Once set up, your team can use this workflow by:

1. Creating a new note (or editing an existing one)
2. Selecting a colleague in the **Reviewer** field
3. The colleague automatically receives an email with a direct link to the note

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review\\#related)  Related

- [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)
- [Send Emails from Workflows](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows)
- [Create Custom Fields](https://docs.twenty.com/user-guide/data-model/how-tos/create-custom-fields)
- [Create Relation Fields](https://docs.twenty.com/user-guide/data-model/how-tos/create-relation-fields)

Was this page helpful?

YesNo

[Send Email Alerts with Tasks Due\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due) [Display Number of Emails Received\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![](https://mintcdn.com/twenty/SSpS2FClpD53dZtJ/images/user-guide/workflows/reviewer-field-for-note.png?w=840&fit=max&auto=format&n=SSpS2FClpD53dZtJ&q=85&s=e3c44ce022b714e1d7e52704fc36cc57)

---

## Source: https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due

[Skip to main content](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

CRM Automations

Send Email Alerts with Tasks Due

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



  - CRM Automations



    - [Send Email Alerts with Tasks Due](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due)
    - [Notify Teammates of a Note to Review](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review)
    - [Display Number of Emails Received](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-number-of-emails-received)
    - [Formula Fields](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/formula-fields)
    - [Display Related Record Data](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/display-related-record-data)
    - [Closed Won Automations](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations)
    - [Detect Stale Opportunities](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/detect-stale-opportunities)
    - [Auto-Reply to Inbound Emails](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/auto-reply-to-inbound-emails)
  - Connect to Other Tools

  - Advanced Configurations

  - Need More Help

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

- [Overview](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due#overview)
- [Step-by-Step Setup](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due#step-by-step-setup)
- [Step 1: Configure the Trigger](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due#step-1-configure-the-trigger)
- [Step 2: Search for All Workspace Members](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due#step-2-search-for-all-workspace-members)
- [Step 3: Add an Iterator](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due#step-3-add-an-iterator)
- [Step 4: Search for Tasks Due Today (Inside Iterator)](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due#step-4-search-for-tasks-due-today-inside-iterator)
- [Step 5: Format Tasks into Email Body (Inside Iterator)](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due#step-5-format-tasks-into-email-body-inside-iterator)
- [Step 6: Send Email (Inside Iterator)](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due#step-6-send-email-inside-iterator)
- [Step 7: Test and Activate](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due#step-7-test-and-activate)
- [Related](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due#related)

> ## Documentation Index
>
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>
> Use this file to discover all available pages before exploring further.

![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/email_tasks_due.png?fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=029aeb7a1a92767638afea68e90c124a)Send daily email reminders to each team member about their tasks due today.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due\\#overview)  Overview

This workflow runs on a schedule and:

1. Fetches all workspace members
2. Loops through each member
3. Finds their tasks due today
4. Formats and sends a personalized email

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due\\#step-by-step-setup)  Step-by-Step Setup

workflow\\_send\\_email\\_reminder\\_tasks\\_due from Thomas Colas des Francs on Vimeo

![video thumbnail](https://i.vimeocdn.com/video/2097255150-725f4a6e92a717e3d0af3c80112d8a0c46d1ef047a60936dc2378a8f484deab2-d?mw=80&q=85)

Playing in picture-in-picture

Pause

Settings

SpeedNormal

Picture-in-Picture

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due\\#step-1-configure-the-trigger)  Step 1: Configure the Trigger

1. Go to **Settings → Workflows** and create a new workflow
2. Select **On a Schedule** as the trigger
3. Use a cron expression for daily at 8:00 AM: `0 8 * * *`

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due\\#step-2-search-for-all-workspace-members)  Step 2: Search for All Workspace Members

1. Add a **Search Records** action
2. Select **Workspace Members** (under advanced objects)
3. No filters needed — this returns all members

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due\\#step-3-add-an-iterator)  Step 3: Add an Iterator

1. Add an **Iterator** action
2. Set the input array to the workspace members from the previous step
3. All actions inside the iterator will run once per member

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due\\#step-4-search-for-tasks-due-today-inside-iterator)  Step 4: Search for Tasks Due Today (Inside Iterator)

1. Inside the iterator, add a **Search Records** action
2. Select **Tasks** as the object
3. Add filters:
   - **Assignee** = current workspace member (from the iterator)
   - **Due Date** = today

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due\\#step-5-format-tasks-into-email-body-inside-iterator)  Step 5: Format Tasks into Email Body (Inside Iterator)

Add a **Code** action to format the tasks into a readable list with links:

```
export const main = async (params: {
  tasksDue?: Array<{ id: string; title: string }> | null | string;
}) => {
  const tasksDue =
    typeof params.tasksDue === \"string\"
      ? JSON.parse(params.tasksDue)
      : params.tasksDue;

  if (!Array.isArray(tasksDue) || tasksDue.length === 0) {
    return {
      formattedTasks: \"No tasks due today.\"
    };
  }

  const formattedTasks = tasksDue
    .map(
      t =>
        `${t.title}\\nhttps://yourSubDomain.twenty.com/object/task/${t.id}`
    )
    .join(\"\\n\\n\");

  return { formattedTasks };
};
```

Replace `yourSubDomain` with your actual Twenty workspace subdomain.

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due\\#step-6-send-email-inside-iterator)  Step 6: Send Email (Inside Iterator)

1. Add a **Send Email** action (still inside the iterator)
2. Configure:

| Field | Value |
| --- | --- |
| **To** | `{{iterator.currentItem.userEmail}}` (workspace member’s email) |
| **Subject** | Your Tasks Due Today |
| **Body** | `{{code.formattedTasks}}` |

### [​](https://twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due\\#step-7-test-and-activate)  Step 7: Test and Activate

1. Click **Test** to run the workflow manually
2. Check inboxes for the emails
3. Activate the workflow

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/send-email-alerts-with-tasks-due\\#related)  Related

- [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)
- [Send Emails from Workflows](https://twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows)
- [Handle Arrays in Code Actions](https://docs.twenty.com/user-guide/workflows/how-tos/advanced-configurations/handle-arrays-in-code-actions)

Was this page helpful?

YesNo

[Send Emails from Workflows\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/capabilities/send-emails-from-workflows) [Notify Teammates of a Note to Review\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/notify-teammates-of-note-to-review)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/email_tasks_due.png?w=840&fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=359f8253927a2b55c1e021f8cdd4cddc)

---

## Source: https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/professional-services

[Skip to main content](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/professional-services#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Need More Help

Professional Services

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



  - CRM Automations

  - Connect to Other Tools

  - Advanced Configurations

  - Need More Help



    - [Workflow Troubleshooting](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting)
    - [Workflows FAQ](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflows-faq)
    - [Professional Services](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/professional-services)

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

- [When Do You Need Professional Help?](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/professional-services#when-do-you-need-professional-help)
- [Service Options](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/professional-services#service-options)
- [Onboarding Packs](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/professional-services#onboarding-packs)
- [Implementation Partners](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/professional-services#implementation-partners)

> ## Documentation Index
>
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/professional-services\#when-do-you-need-professional-help)  When Do You Need Professional Help?

Consider professional services for:

- Complex multi-system integrations
- Advanced business logic and automation rules
- Large-scale data processing workflows
- Custom API development
- Team training and workflow optimization
- When you don’t have internal resources

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/professional-services\#service-options)  Service Options

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/professional-services\#onboarding-packs)  Onboarding Packs

Get help from our core team with our 4-hour [Onboarding packs](https://twenty.com/onboarding-packages):

- **Workflow Creation**: Build custom workflows for your business processes
- **Data Model Design**: Optimize your data structure for workflow automation
- **Data Migration**: Import existing data with proper workflow integration

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/professional-services\#implementation-partners)  Implementation Partners

Work with certified partners for advanced customizations. Contact us at [contact@twenty.com](mailto:contact@twenty.com) to connect with our [implementation partners](https://twenty.com/partners).

Was this page helpful?

YesNo

[Workflows FAQ\\
\\
Previous](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflows-faq) [AI\\
\\
Next](https://docs.twenty.com/user-guide/ai/overview)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting

[Skip to main content](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Need More Help

Workflow Troubleshooting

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



  - CRM Automations

  - Connect to Other Tools

  - Advanced Configurations

  - Need More Help



    - [Workflow Troubleshooting](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting)
    - [Workflows FAQ](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflows-faq)
    - [Professional Services](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/professional-services)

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

- [Common Issues and Solutions](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting#common-issues-and-solutions)
- [Workflow Not Triggering](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting#workflow-not-triggering)
- [Workflow Triggers Too Early (Empty Fields)](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting#workflow-triggers-too-early-empty-fields)
- [Actions Failing](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting#actions-failing)
- [HTTP Request Errors](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting#http-request-errors)
- [Code Action Errors](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting#code-action-errors)
- [Email Not Sending](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting#email-not-sending)
- [Debugging Workflows](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting#debugging-workflows)
- [Using Workflow Runs](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting#using-workflow-runs)
- [Testing Individual Steps](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting#testing-individual-steps)
- [Common Debugging Patterns](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting#common-debugging-patterns)
- [Best Practices to Avoid Issues](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting#best-practices-to-avoid-issues)
- [Before Activation](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting#before-activation)
- [During Development](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting#during-development)
- [After Activation](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting#after-activation)

> ## Documentation Index
>
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting\\#common-issues-and-solutions)  Common Issues and Solutions

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting\\#workflow-not-triggering)  Workflow Not Triggering

**Symptoms**: Your workflow doesn’t run when you expect it to.**Possible Causes**:

1. **Workflow not activated**: Ensure the workflow is set to “Active” not “Draft”
2. **Trigger conditions not met**: Verify the trigger matches your expected event
3. **Field not monitored**: For “Record is Updated” triggers, ensure the specific field is being watched
4. **Permissions**: Check you have permission to run workflows

**Solutions**:

- Verify workflow status in the workflow list
- Test with the specific action you expect to trigger it
- Review trigger configuration
- Contact your admin about permissions

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting\\#workflow-triggers-too-early-empty-fields)  Workflow Triggers Too Early (Empty Fields)

**Symptoms**: When manually creating a record in the UI, your workflow triggers before you’ve had time to fill in all the fields. The workflow runs with mostly empty field values.**Why this happens**: Twenty saves everything in real-time — there’s no separate “edit” vs “read” mode. When you create a record, it’s saved immediately, triggering the “Record is created” event before you can fill in additional fields.**When “Record is created” works well**:

- Records created via API calls (fields are populated in a single request)
- Records created via import
- Automated record creation from other workflows

**Solution**: For records created manually in the UI, use **“Record is created or updated”** as your trigger instead. This way:

- The workflow triggers after the user has finished filling in and saving the fields
- You get the complete data rather than empty values

If you only want the workflow to run once per record, add a Filter action to check a field like `createdAt equals updatedAt` (first save) or use a custom checkbox field to track if the workflow has already run.

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting\\#actions-failing)  Actions Failing

**Symptoms**: Workflow runs but some actions fail.**Possible Causes**:

1. **Missing data**: Required fields are empty
2. **Invalid references**: Variables from previous steps don’t exist
3. **API errors**: External services returning errors
4. **Permission issues**: Action requires permissions you don’t have

**Solutions**:

- Check the workflow run details for error messages
- Verify all required fields have values
- Test API connections independently
- Review role permissions

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting\\#http-request-errors)  HTTP Request Errors

**Symptoms**: HTTP Request actions fail or return unexpected results.**Common Error Codes**:

- **400**: Bad request - check your request body format
- **401**: Unauthorized - verify API key
- **403**: Forbidden - check API permissions
- **404**: Not found - verify endpoint URL
- **429**: Too many requests - implement rate limiting
- **500**: Server error - external service issue

**Solutions**:

- Verify API endpoint URL
- Check authentication headers
- Test the API call outside of Twenty first
- Add error handling in Code actions

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting\\#code-action-errors)  Code Action Errors

**Symptoms**: JavaScript code fails to execute.**Common Issues**:

1. **Syntax errors**: Typos or invalid JavaScript
2. **Undefined variables**: Referencing variables that don’t exist
3. **Type errors**: Operations on wrong data types
4. **Timeouts**: Code taking too long to execute

**Solutions**:

- Use the built-in code editor validation
- Test code logic in a JavaScript console first
- Add console.log statements for debugging
- Simplify complex operations

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting\\#email-not-sending)  Email Not Sending

**Symptoms**: Send Email action doesn’t deliver emails.**Possible Causes**:

1. **No email account connected**: Check Settings → Accounts
2. **Invalid email address**: Recipient email is malformed
3. **Sending limits**: Email provider rate limits reached
4. **Spam filters**: Emails being blocked

**Solutions**:

- Verify email account connection
- Validate recipient email addresses
- Check email provider limits
- Review email content for spam triggers

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting\\#debugging-workflows)  Debugging Workflows

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting\\#using-workflow-runs)  Using Workflow Runs

1. Go to the workflow editor
2. Open the **Runs** panel
3. Find the failed run
4. Click to see step-by-step details
5. Review error messages and output data

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting\\#testing-individual-steps)  Testing Individual Steps

1. For Code actions, use the **Test** button
2. For HTTP requests, test the endpoint separately
3. Create test records to trigger workflows
4. Use manual triggers for controlled testing

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting\\#common-debugging-patterns)  Common Debugging Patterns

**Add logging**:
Use Code actions to log intermediate values for debugging.**Isolate steps**:
Test each step independently to identify failures.**Check data flow**:
Verify that each step receives the expected input data.

## [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting\\#best-practices-to-avoid-issues)  Best Practices to Avoid Issues

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting\\#before-activation)  Before Activation

- Test thoroughly in draft mode
- Validate all API connections
- Review trigger conditions carefully
- Document expected behavior

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting\\#during-development)  During Development

- Use descriptive step names
- Add comments in Code actions
- Test with realistic data
- Plan for edge cases

### [​](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting\\#after-activation)  After Activation

- Monitor initial runs closely
- Set up alerts for failures
- Review run history regularly
- Keep workflows simple when possible

Was this page helpful?

YesNo

[Handle Arrays in Code Actions\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/how-tos/advanced-configurations/handle-arrays-in-code-actions) [Workflows FAQ\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflows-faq)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflows-faq

[Skip to main content](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflows-faq#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Need More Help

Workflows FAQ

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



  - CRM Automations

  - Connect to Other Tools

  - Advanced Configurations

  - Need More Help



    - [Workflow Troubleshooting](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting)
    - [Workflows FAQ](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflows-faq)
    - [Professional Services](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/professional-services)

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

> ## Documentation Index
>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\nWhy can't I activate a workflow?\n\nThis is likely a permissions issue. You need access to workflows to create and activate them.**Solution**: Contact your workspace administrator to grant you workflow access under **Settings → Roles**.If you don’t see the Workflows section at all in your sidebar, this confirms it’s a permissions issue.\n\nWhy don't I see my manual workflow button in the top navbar?\n\nManual workflows only appear in the navbar if properly configured:\n\n1. The workflow must be **activated** (not in draft mode)\n2. The navbar placement must be set to **Pinned**\n3. For Single/Bulk triggers, you must be on the correct object page\n\n**To check**: Open the workflow → click the trigger → verify “Navbar placement” is set to “Pinned”.You can always access manual workflows via **Cmd + K** (or **Ctrl + K**) regardless of navbar settings.\n\nWhat's the difference between Single, Global, and Bulk manual triggers?\n\n| Type | Records Required | Workflow Runs |\n| --- | --- | --- |\n| **Global** | None | Once, no record input |\n| **Single** | One or more selected | Once per selected record |\n| **Bulk** | One or more selected | Once, with all records as array |\n\n- **Global**: Use when the workflow doesn’t need any record context (e.g., generate a report)\n- **Single**: Use when you want to process each selected record independently (e.g., send individual emails)\n- **Bulk**: Use when you need to process records together or optimize credit usage (requires Iterator action)\n\nSee [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers) for details.\n\nI don't see an If/Else node. What should I do?\n\nAn explicit If/Else node is not yet available but is on our roadmap.**Current workaround**: Create multiple branches from your step, each starting with a **Filter** action:\n\n```\nStep 1\n   │\n   ├── Branch A: Filter (condition = true) → Actions...\n   │\n   └── Branch B: Filter (condition = false) → Actions...\n```\n\nOnly the branch where the filter condition passes will execute its subsequent actions.See [How to Use Branches](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-branches) for a step-by-step guide.\n\nAre workflow branches running in parallel?\n\n**Yes**, branches run in parallel by default.If you want only one branch to execute:\n\n- Add a **Filter** action at the start of each branch\n- Set opposite conditions (e.g., Branch A: status = “Open”, Branch B: status ≠ “Open”)\n\nBranches that fail their filter condition stop executing, while others continue.\n\nCan I merge branches back together?\n\n**Yes**. After your parallel branches complete, you can add a step that both branches connect to.In the workflow editor:\n\n1. Complete your branched actions\n2. Add a new step after the branches\n3. Drag connections from the end of each branch to this new step\n\nThe merged step will execute after all connected branches complete.\n\nWhat's the limit on Search Records results?\n\n**Search Records returns a maximum of 200 records.**If you need to process more:\n\n- Add more specific filters to reduce results\n- Use scheduled workflows to process in batches\n- Consider using the API for bulk operations\n\nFor most workflows, 200 records is sufficient. If you regularly hit this limit, consider restructuring your automation.\n\nCan I CC people on workflow emails?\n\n**Not yet.** CC and BCC fields for the Send Email action are on our roadmap.**Current workaround**: Add multiple Send Email actions to send to additional recipients, or use an HTTP Request to send via an external email service that supports CC.\n\nHow do I use outputs from previous steps?\n\nEvery action produces output data that can be used in subsequent steps.**To reference previous step data**:\n\n- Use the variable picker when configuring a field\n- Or type `{{stepName.fieldName}}` directly\n\n**Examples**:\n\n- Trigger data: `{{trigger.object.email}}`\n- Search results: `{{searchRecords[0].name}}`\n- Code output: `{{code.calculatedValue}}`\n\nHover over any field in the action configuration to see available variables from previous steps.\n\nWhy does my Iterator fail?\n\n**Iterator requires an array input.** Common issues:\n\n1. **Input is not an array**: Ensure you’re passing results from Search Records or another action that returns an array\n2. **Array is empty**: Add a filter before Iterator to check `{{searchRecords.length}} > 0`\n3. **Wrong variable selected**: Make sure you select the array itself, not a single record\n\n**Correct setup**:\n\n1. Search Records (returns array)\n2. Filter: length > 0\n3. Iterator: select `{{searchRecords}}`\n4. Actions inside iterator use `{{iterator.currentItem.fieldName}}`\n\nWhat's the maximum execution time for Code actions?\n\nCode actions (logic functions) have a **default timeout of 5 minutes** (300 seconds).The maximum configurable timeout is **15 minutes** (900 seconds).If your code exceeds this limit, the action will fail with a timeout error.**Tips to avoid timeouts**:\n\n- Break large operations into smaller chunks using Iterator\n- Avoid heavy computations; use external services via HTTP Request for intensive processing\n- Optimize your code to reduce execution time\n- If you need longer processing, consider using scheduled workflows that process data in batches\n\nHow do I read workflow runs?\n\nWorkflow runs show the execution history and help you debug issues.**Access runs**:\n\n- In workflow editor → **Runs** panel on the right\n- Or go to **Workflow Runs** in the sidebar\n\n**Understanding a run**:\n\n- **Status**: Running, Completed, Failed, Waiting\n- **Steps**: See which steps executed and their output\n- **Errors**: Click failed steps to see error messages\n- **Data**: View input/output data at each step\n\nSee [Workflow Runs](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-runs) for details.\n\nWhy don't I see my workflow runs?\n\nWorkflow runs might be failing immediately due to rate limits.**Hard limit: 5,000 runs per hour per workspace.**If you exceed this limit, workflows are immediately marked as failed and won’t appear in your runs list as expected.**Common scenarios that hit this limit**:\n\n- Selecting more than 5,000 records with a Single manual trigger\n- Multiple workflows running simultaneously across your workspace\n- High-frequency automated triggers (e.g., Record Updated on a busy object)\n\n**Solutions**:\n\n- Use **Bulk** triggers instead of Single to process many records in one run\n- Space out large batch operations\n- Use filters to reduce trigger frequency\n- Schedule heavy workflows during off-peak hours\n\nWhat are the workflow rate limits?\n\nTwenty has two rate limits to ensure system stability:\n\n| Limit | Value | Behavior |\n| --- | --- | --- |\n| **Soft limit** | 100 runs/minute | Runs queue in “Not Started” status, processed gradually |\n| **Hard limit** | 5,000 runs/hour | Runs immediately fail |\n\n**Soft limit (100/min)**: Your workflows won’t fail—they just wait in the queue and are processed over time. You can trigger more than 100 records; execution will be slower.**Hard limit (5,000/hr)**: This applies to your entire workspace. If all your workflows combined exceed 5,000 runs in an hour, additional runs will fail immediately.**Tips to stay within limits**:\n\n- Use Bulk triggers with Iterator instead of Single triggers for large batches\n- Combine related automations into fewer workflows\n- Use scheduled workflows to spread load over time\n\nCan I retry a failed workflow run?\n\n**No, there is no automatic retry functionality at the moment.**If a workflow run fails, you’ll need to:\n\n1. Review the error in **Settings → Workflows → \\[Your Workflow\\] → Runs**\n2. Fix the issue (data, configuration, or external service)\n3. Manually trigger the workflow again on the affected record(s)\n\n**Tips to reduce failures**:\n\n- Add **Filter** nodes to validate data before actions\n- Use **Search Records** to check if related records exist\n- Test thoroughly with a few records before bulk operations\n\nAutomatic retry functionality is on our roadmap for a future release.\n\nShould I deactivate workflows before CSV imports?\n\n**Yes, if your workflows are triggered by record creation or updates.**When you import data via CSV, each record created or updated can trigger workflows. A large import (thousands of records) could:\n\n- Hit the 5,000 runs/hour limit\n- Consume significant workflow credits\n- Send unexpected emails or notifications\n- Create duplicate tasks or records\n\n**Before a mass import**:\n\n1. Go to **Settings → Workflows**\n2. Identify workflows triggered by the object you’re importing\n3. **Deactivate** them temporarily\n4. Run your CSV import\n5. **Reactivate** the workflows when done\n\n**Alternative**: If you need the workflows to run on imported data, import in smaller batches to stay within rate limits.\n\nHow do I clean up my workflow layout?\n\nIf your workflow canvas looks messy with nodes scattered around, you can automatically organize it:\n\n1. Right-click anywhere on the workflow canvas\n2. Click **Tidy up workflow**\n\nThis will automatically rearrange all nodes into a clean, organized layout.\n\nWas this page helpful?\n\nYesNo\n\n[Workflow Troubleshooting\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/workflow-troubleshooting) [Professional Services\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/how-tos/need-more-help/professional-services)\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/user-guide/workflows/overview

[Skip to main content](https://docs.twenty.com/user-guide/workflows/overview#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Workflows

Workflows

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

- [Why Workflows Matter](https://docs.twenty.com/user-guide/workflows/overview#why-workflows-matter)
- [What can I do with workflows?](https://docs.twenty.com/user-guide/workflows/overview#what-can-i-do-with-workflows)
- [Building Your First Workflow](https://docs.twenty.com/user-guide/workflows/overview#building-your-first-workflow)
- [Step 1: Create a New Workflow](https://docs.twenty.com/user-guide/workflows/overview#step-1-create-a-new-workflow)
- [Step 2: Add a Trigger](https://docs.twenty.com/user-guide/workflows/overview#step-2-add-a-trigger)
- [Step 3: Add Actions](https://docs.twenty.com/user-guide/workflows/overview#step-3-add-actions)
- [Step 4: Test and Activate](https://docs.twenty.com/user-guide/workflows/overview#step-4-test-and-activate)
- [Workflow Best Practices](https://docs.twenty.com/user-guide/workflows/overview#workflow-best-practices)
- [Next Steps](https://docs.twenty.com/user-guide/workflows/overview#next-steps)

> ## Documentation Index
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/user-guide/workflows/overview\\#why-workflows-matter)  Why Workflows Matter

Twenty was built to bring maximum flexibility to its users. Rather than forcing you to adapt your business processes to rigid, pre-built features, workflows enable you to build automations that create the CRM that best supports your unique business use cases.Workflows are Twenty’s in-app feature for building these automations. They give you the building blocks to create exactly what your business needs, when it needs it.

## [​](https://docs.twenty.com/user-guide/workflows/overview\\#what-can-i-do-with-workflows)  What can I do with workflows?

We recommend building automations for two main purposes:

1. **Internal automations to facilitate your team’s day-to-day**: Reduce the amount of manual entries and repetitive tasks that slow down your team.
2. **Bring data in and out of Twenty**: Connect Twenty via API calls and webhooks to your database and other tools.

## [​](https://docs.twenty.com/user-guide/workflows/overview\\#building-your-first-workflow)  Building Your First Workflow

### [​](https://docs.twenty.com/user-guide/workflows/overview\\#step-1-create-a-new-workflow)  Step 1: Create a New Workflow

1. Go to **Workflows** accessible below the other objects
2. Click **\\+ New Record**
3. Give your workflow a name

### [​](https://docs.twenty.com/user-guide/workflows/overview\\#step-2-add-a-trigger)  Step 2: Add a Trigger

Every workflow starts with a trigger. Choose from:

- **Record events**: When a record is created, updated, or deleted
- **Schedule**: Run at specific times (daily, weekly, etc.)
- **Manual**: Triggered by a user action
- **Webhook**: Triggered by a webhook

![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/workflow_triggers.png?fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=6fb01fe83048da345f4f277f1ea9c8d2)

### [​](https://docs.twenty.com/user-guide/workflows/overview\\#step-3-add-actions)  Step 3: Add Actions

After your trigger, add one or more actions:

- **Create Record**: Add new records to any object
- **Update Record**: Modify existing record data
- **Delete Record**: Remove records from objects
- **Search Records**: Find records matching criteria
- **Upsert Record**: Create or update based on matching criteria
- **Iterator**: Loop through arrays of records
- **Filter**: Control which records proceed
- **Delay**: Wait before continuing (duration or scheduled date)
- **Send Email**: Send emails via your connected account
- **Code**: Run custom JavaScript
- **HTTP Request**: Call external APIs
- **Form**: Get inputs from users within Twenty UI at the time of execution
- **AI Agent** (Coming soon): Run intelligent AI tasks

![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/workflow_actions.png?fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=76371d6cc755528643859025c3fad709)

### [​](https://docs.twenty.com/user-guide/workflows/overview\\#step-4-test-and-activate)  Step 4: Test and Activate

1. Use the **Test** button to run your workflow with sample data
2. Review the results to ensure it works as expected
3. Toggle the workflow **Active** when ready

## [​](https://docs.twenty.com/user-guide/workflows/overview\\#workflow-best-practices)  Workflow Best Practices

- **Edit step names**: Rename your workflow steps to clearly describe what each one does. This helps with maintenance and makes it easier to hand off to coworkers\n- **Leverage previous step data**: You can use fields from records returned by any previous step in your workflow\n- **Start simple**: Begin with basic workflows and add complexity over time as you become more comfortable with the system\n- **Plan before building**: Map out your workflow logic before you start building to avoid getting stuck halfway through\n
## [​](https://docs.twenty.com/user-guide/workflows/overview\\#next-steps)  Next Steps

- [Workflow Triggers](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)
- [Workflow Actions](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-actions)
- [CRM Automations](https://docs.twenty.com/user-guide/workflows/how-tos/crm-automations/closed-won-automations)

Was this page helpful?

YesNo

[I Don\'t See Emails on Records\\\\\n\\\\\nPrevious](https://docs.twenty.com/user-guide/calendar-emails/how-tos/i-dont-see-emails-on-records) [Workflow Triggers\\\\\n\\\\\nNext](https://docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/workflow_triggers.png?w=840&fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=038be227c8bb58e93e6eae768ce5f765)

![](https://mintcdn.com/twenty/ZVHVYG6uDKpO6cME/images/user-guide/workflows/workflow_actions.png?w=840&fit=max&auto=format&n=ZVHVYG6uDKpO6cME&q=85&s=259958e37b56bbafcd2b5ded8a9590cb)

---

