# Twenty CRM - Self-Hosting

## Table of Contents
- Cloud providers (Railway, Coolify, EasyPanel, Kubernetes, Sealos)
- Docker Compose setup
- Environment variable reference
- Upgrade guide
- Troubleshooting

## Source: https://docs.twenty.com/developers/self-host/capabilities/cloud-providers

[Skip to main content](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Self-Host

Other methods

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

- [Kubernetes via Terraform and Manifests](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers#kubernetes-via-terraform-and-manifests)
- [Coolify](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers#coolify)
- [EasyPanel](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers#easypanel)
- [Elest.io](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers#elest-io)
- [Twenty on Railway](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers#twenty-on-railway)
- [Twenty on Sealos](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers#twenty-on-sealos)
- [Others](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers#others)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

This document is maintained by the community. It might contain issues.

## [​](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers\\#kubernetes-via-terraform-and-manifests)  Kubernetes via Terraform and Manifests

Community-led documentation for Kubernetes deployment is available [here](https://github.com/twentyhq/twenty/tree/main/packages/twenty-docker/k8s)

### [​](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers\\#coolify)  Coolify

Deploy Twenty on servers using Coolify. (official image on Coolify will be available soon)[Coolify documentation](https://coolify.io/docs/get-started/introduction)

### [​](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers\\#easypanel)  EasyPanel

Deploy Twenty on EasyPanel with the community maintained template below.[Deploy on EasyPanel](https://easypanel.io/docs/templates/twenty)

### [​](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers\\#elest-io)  Elest.io

Deploy Twenty on servers with Elest.io using link below.[Deploy on Elest.io](https://elest.io/open-source/twenty)

### [​](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers\\#twenty-on-railway)  Twenty on Railway

Deploy Twenty on Railway with the community maintained template below.[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nAL3hA)

### [​](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers\\#twenty-on-sealos)  Twenty on Sealos

Deploy Twenty on Sealos with the community maintained template below.[![Deploy on Sealos](https://sealos.io/Deploy-on-Sealos.svg)](https://sealos.io/products/app-store/twenty)

## [​](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers\\#others)  Others

Please feel free to Open a PR to add more Cloud Provider options.

Was this page helpful?

YesNo

[Upgrade guide\\\\\n\\\\\nPrevious](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide) [Troubleshooting\\\\\n\\\\\nNext](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![Deploy on Railway](https://railway.com/button.svg)

![Deploy on Sealos](https://sealos.io/Deploy-on-Sealos.svg)

---

## Source: https://docs.twenty.com/developers/self-host/capabilities/docker-compose

[Skip to main content](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Self-Host

Docker Compose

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

- [Overview](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#overview)
- [System Requirements](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#system-requirements)
- [Option 1: One-line script](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#option-1-one-line-script)
- [Option 2: Manual steps](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#option-2-manual-steps)
- [Step 1: Set Up the Environment File](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#step-1-set-up-the-environment-file)
- [Step 2: Obtain the Docker Compose File](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#step-2-obtain-the-docker-compose-file)
- [Step 3: Launch the Application](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#step-3-launch-the-application)
- [Step 4: Access the Application](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#step-4-access-the-application)
- [Configuration](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#configuration)
- [Expose Twenty to External Access](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#expose-twenty-to-external-access)
- [Understanding SERVER\\_URL](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#understanding-server_url)
- [SSL Requirements](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#ssl-requirements)
- [Configuring SERVER\\_URL](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#configuring-server_url)
- [Considerations](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#considerations)
- [Persistence](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#persistence)
- [Backup and Restore](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#backup-and-restore)
- [Create a Database Backup](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#create-a-database-backup)
- [Automate Daily Backups](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#automate-daily-backups)
- [Restore from Backup](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#restore-from-backup)
- [Backup Best Practices](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#backup-best-practices)
- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/docker-compose#troubleshooting)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

Docker containers are for production hosting or self-hosting. For contributing, please check the [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup).

## [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#overview)  Overview

This guide provides step-by-step instructions to install and configure the Twenty application using Docker Compose. The aim is to make the process straightforward and prevent common pitfalls that could break your setup.**Important:** Only modify settings explicitly mentioned in this guide. Altering other configurations may lead to issues.See [Setup Environment Variables](https://docs.twenty.com/developers/self-host/capabilities/setup) for advanced configuration. All environment variables must be declared in the `docker-compose.yml` file at the server and/or worker level, depending on the variable.

## [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#system-requirements)  System Requirements

- RAM: Ensure your environment has at least 2GB of RAM. Insufficient memory can cause processes to crash.
- Docker & Docker Compose: Make sure both are installed and up-to-date.

## [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#option-1-one-line-script)  Option 1: One-line script

Install the latest stable version of Twenty with a single command:

```
bash <(curl -sL https://raw.githubusercontent.com/twentyhq/twenty/main/packages/twenty-docker/scripts/install.sh)
```

To install a specific version or branch:

```
VERSION=vx.y.z BRANCH=branch-name bash <(curl -sL https://raw.githubusercontent.com/twentyhq/twenty/main/packages/twenty-docker/scripts/install.sh)
```

- Replace x.y.z with the desired version number.
- Replace branch-name with the name of the branch you want to install.

## [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#option-2-manual-steps)  Option 2: Manual steps

Follow these steps for a manual setup.

### [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#step-1-set-up-the-environment-file)  Step 1: Set Up the Environment File

1. **Create the .env File**Copy the example environment file to a new .env file in your working directory:



















```
curl -o .env https://raw.githubusercontent.com/twentyhq/twenty/refs/heads/main/packages/twenty-docker/.env.example
```

2. **Generate Secret Tokens**Run the following command to generate a unique random string:



















```
openssl rand -base64 32
```











**Important:** Keep this value secret / do not share it.
3. **Update the `.env`**Replace the placeholder value in your .env file with the generated token:



















```
APP_SECRET=first_random_string
```

4. **Set the Postgres Password**Update the `PG_DATABASE_PASSWORD` value in the .env file with a strong password without special characters.



















```
PG_DATABASE_PASSWORD=my_strong_password
```


### [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#step-2-obtain-the-docker-compose-file)  Step 2: Obtain the Docker Compose File

Download the `docker-compose.yml` file to your working directory:

```
curl -o docker-compose.yml https://raw.githubusercontent.com/twentyhq/twenty/refs/heads/main/packages/twenty-docker/docker-compose.yml
```

### [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#step-3-launch-the-application)  Step 3: Launch the Application

Start the Docker containers:

```
docker compose up -d
```

### [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#step-4-access-the-application)  Step 4: Access the Application

If you host twentyCRM on your own computer, open your browser and navigate to [http://localhost:3000](http://localhost:3000/).If you host it on a server, check that the server is running and that everything is ok with

```
curl http://localhost:3000
```

## [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#configuration)  Configuration

### [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#expose-twenty-to-external-access)  Expose Twenty to External Access

By default, Twenty runs on `localhost` at port `3000`. To access it via an external domain or IP address, you need to configure the `SERVER_URL` in your `.env` file.

#### [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#understanding-server_url)  Understanding `SERVER_URL`

- **Protocol:** Use `http` or `https` depending on your setup.

  - Use `http` if you haven’t set up SSL.
  - Use `https` if you have SSL configured.
- **Domain/IP:** This is the domain name or IP address where your application is accessible.
- **Port:** Include the port number if you’re not using the default ports (`80` for `http`, `443` for `https`).

### [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#ssl-requirements)  SSL Requirements

SSL (HTTPS) is required for certain browser features to work properly. While these features might work during local development (as browsers treat localhost differently), a proper SSL setup is needed when hosting Twenty on a regular domain.For example, the clipboard API might require a secure context - some features like copy buttons throughout the application might not work without HTTPS enabled.We strongly recommend setting up Twenty behind a reverse proxy with SSL termination for optimal security and functionality.

#### [​](https://twenty.com/developers/self-host/capabilities/docker-compose\\#configuring-server_url)  Configuring `SERVER_URL`

1. **Determine Your Access URL**   - **Without Reverse Proxy (Direct Access):**If you’re accessing the application directly without a reverse proxy:



















        ```
        SERVER_URL=http://your-domain-or-ip:3000
        ```

   - **With Reverse Proxy (Standard Ports):**If you’re using a reverse proxy like Nginx or Traefik and have SSL configured:



















     ```
     SERVER_URL=https://your-domain-or-ip
     ```

   - **With Reverse Proxy (Custom Ports):**If you’re using non-standard ports:



















     ```
     SERVER_URL=https://your-domain-or-ip:custom-port
     ```
2. **Update the `.env` File**Open your `.env` file and update the `SERVER_URL`:



















```
SERVER_URL=http(s)://your-domain-or-ip:your-port
```











**Examples:**   - Direct access without SSL:




















        ```
        SERVER_URL=http://123.45.67.89:3000
        ```

   - Access via domain with SSL:




















     ```
     SERVER_URL=https://mytwentyapp.com
     ```
3. **Restart the Application**For changes to take effect, restart the Docker containers:



















```
docker compose down
docker compose up -d
```


#### [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#considerations)  Considerations

- **Reverse Proxy Configuration:**Ensure your reverse proxy forwards requests to the correct internal port (`3000` by default). Configure SSL termination and any necessary headers.
- **Firewall Settings:**Open necessary ports in your firewall to allow external access.
- **Consistency:**The `SERVER_URL` must match how users access your application in their browsers.

#### [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#persistence)  Persistence

- **Data Volumes:**The Docker Compose configuration uses volumes to persist data for the database and server storage.
- **Stateless Environments:**If deploying to a stateless environment (e.g., certain cloud services), configure external storage to persist data.

## [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#backup-and-restore)  Backup and Restore

Regular backups protect your CRM data from loss.

### [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#create-a-database-backup)  Create a Database Backup

```
docker exec twenty-postgres pg_dump -U postgres twenty > backup_$(date +%Y%m%d).sql
```

### [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#automate-daily-backups)  Automate Daily Backups

Add to your crontab (`crontab -e`):

```
0 2 * * * docker exec twenty-postgres pg_dump -U postgres twenty > /backups/twenty_$(date +\\%Y\\%m\\%d).sql
```

### [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#restore-from-backup)  Restore from Backup

1. Stop the application:

```
docker compose stop twenty-server twenty-front
```

2. Restore the database:

```
docker exec -i twenty-postgres psql -U postgres twenty < backup_20240115.sql
```

3. Restart services:

```
docker compose up -d
```

### [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#backup-best-practices)  Backup Best Practices

- **Test restores regularly** — verify backups actually work
- **Store backups off-site** — use cloud storage (S3, GCS, etc.)\n- **Encrypt sensitive data** — protect backups with encryption\n- **Retain multiple copies** — keep daily, weekly, and monthly backups\n\n## [​](https://docs.twenty.com/developers/self-host/capabilities/docker-compose\\#troubleshooting)  Troubleshooting\n\nIf you encounter any problem, check [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting) for solutions.\n\nWas this page helpful?\n\nYesNo\n\n[OAuth\\\\\n\\\\\nPrevious](https://docs.twenty.com/developers/extend/oauth) [Setup\\\\\n\\\\\nNext](https://docs.twenty.com/developers/self-host/capabilities/setup)\n\nCtrl+I\n
Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/developers/self-host/capabilities/setup

[Skip to main content](https://docs.twenty.com/developers/self-host/capabilities/setup#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Self-Host

Setup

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

- [Configuration Management](https://docs.twenty.com/developers/self-host/capabilities/setup#configuration-management)
- [1\. Admin Panel Configuration (Default)](https://docs.twenty.com/developers/self-host/capabilities/setup#1-admin-panel-configuration-default)
- [2\. Environment-Only Configuration](https://docs.twenty.com/developers/self-host/capabilities/setup#2-environment-only-configuration)
- [Multi-Workspace Mode](https://docs.twenty.com/developers/self-host/capabilities/setup#multi-workspace-mode)
- [Single-Workspace Mode (Default)](https://docs.twenty.com/developers/self-host/capabilities/setup#single-workspace-mode-default)
- [Enabling Multi-Workspace Mode](https://docs.twenty.com/developers/self-host/capabilities/setup#enabling-multi-workspace-mode)
- [DNS Configuration for Multi-Workspace](https://docs.twenty.com/developers/self-host/capabilities/setup#dns-configuration-for-multi-workspace)
- [Restricting Workspace Creation](https://docs.twenty.com/developers/self-host/capabilities/setup#restricting-workspace-creation)
- [Gmail & Google Calendar Integration](https://docs.twenty.com/developers/self-host/capabilities/setup#gmail-%26-google-calendar-integration)
- [Create Google Cloud Project](https://docs.twenty.com/developers/self-host/capabilities/setup#create-google-cloud-project)
- [Configure OAuth](https://docs.twenty.com/developers/self-host/capabilities/setup#configure-oauth)
- [Configure in Twenty](https://docs.twenty.com/developers/self-host/capabilities/setup#configure-in-twenty)
- [If your app is in test mode](https://docs.twenty.com/developers/self-host/capabilities/setup#if-your-app-is-in-test-mode)
- [Microsoft 365 Integration](https://docs.twenty.com/developers/self-host/capabilities/setup#microsoft-365-integration)
- [Create a project in Microsoft Azure](https://docs.twenty.com/developers/self-host/capabilities/setup#create-a-project-in-microsoft-azure)
- [Enable APIs](https://docs.twenty.com/developers/self-host/capabilities/setup#enable-apis)
- [Authorized redirect URIs](https://docs.twenty.com/developers/self-host/capabilities/setup#authorized-redirect-uris)
- [Configure in Twenty](https://docs.twenty.com/developers/self-host/capabilities/setup#configure-in-twenty-2)
- [Configure scopes](https://docs.twenty.com/developers/self-host/capabilities/setup#configure-scopes)
- [If your app is in test mode](https://docs.twenty.com/developers/self-host/capabilities/setup#if-your-app-is-in-test-mode-2)
- [Background Jobs for Calendar & Messaging](https://docs.twenty.com/developers/self-host/capabilities/setup#background-jobs-for-calendar-%26-messaging)
- [Email Configuration](https://docs.twenty.com/developers/self-host/capabilities/setup#email-configuration)
- [S3 Storage](https://docs.twenty.com/developers/self-host/capabilities/setup#s3-storage)
- [Logic Functions & Code Interpreter](https://docs.twenty.com/developers/self-host/capabilities/setup#logic-functions-%26-code-interpreter)
- [Security Defaults](https://docs.twenty.com/developers/self-host/capabilities/setup#security-defaults)
- [Logic Functions - Available Drivers](https://docs.twenty.com/developers/self-host/capabilities/setup#logic-functions-available-drivers)
- [Logic Functions - Recommended Configuration](https://docs.twenty.com/developers/self-host/capabilities/setup#logic-functions-recommended-configuration)
- [Code Interpreter - Available Drivers](https://docs.twenty.com/developers/self-host/capabilities/setup#code-interpreter-available-drivers)

> ## Documentation Index
>
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
>
> Use this file to discover all available pages before exploring further.

# [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#configuration-management)  Configuration Management

**First time installing?** Follow the [Docker Compose installation guide](https://docs.twenty.com/developers/self-host/capabilities/docker-compose) to get Twenty running, then return here for configuration.

Twenty offers **two configuration modes** to suit different deployment needs:**Admin panel access:** Only users with admin privileges (`canAccessFullAdminPanel: true`) can access the configuration interface.

## [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#1-admin-panel-configuration-default)  1\. Admin Panel Configuration (Default)

```
IS_CONFIG_VARIABLES_IN_DB_ENABLED=true  # default
```

**Most configuration happens through the UI** after installation:

1. Access your Twenty instance (usually `http://localhost:3000`)
2. Go to **Settings / Admin Panel / Configuration Variables**
3. Configure integrations, email, storage, and more
4. Changes take effect immediately (within 15 seconds for multi-container deployments)

**Multi-Container Deployments:** When using database configuration (`IS_CONFIG_VARIABLES_IN_DB_ENABLED=true`), both server and worker containers read from the same database. Admin panel changes affect both automatically, eliminating the need to duplicate environment variables between containers (except for infrastructure variables).

**What you can configure through the admin panel:**

- **Authentication** \\- Google/Microsoft OAuth, password settings
- **Email** \\- SMTP settings, templates, verification
- **Storage** \\- S3 configuration, local storage paths
- **Integrations** \\- Gmail, Google Calendar, Microsoft services
- **Workflow & Rate Limiting** \\- Execution limits, API throttling
- **And much more…**

![Admin Panel Configuration Variables](https://mintcdn.com/twenty/GMeQVDsw5ST_LXpE/images/user-guide/setup/admin-panel-config-variables.png?fit=max&auto=format&n=GMeQVDsw5ST_LXpE&q=85&s=90c73bf43dbdef9a4f78285354247c13)

Each variable is documented with descriptions in your admin panel at **Settings → Admin Panel → Configuration Variables**.
Some infrastructure settings like database connections (`PG_DATABASE_URL`), server URLs (`SERVER_URL`), and app secrets (`APP_SECRET`) can only be configured via `.env` file.[Complete technical reference →](https://github.com/twentyhq/twenty/blob/main/packages/twenty-server/src/engine/core-modules/twenty-config/config-variables.ts)

## [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#2-environment-only-configuration)  2\. Environment-Only Configuration

```
IS_CONFIG_VARIABLES_IN_DB_ENABLED=false
```

**All configuration managed through `.env` files:**

1. Set `IS_CONFIG_VARIABLES_IN_DB_ENABLED=false` in your `.env` file
2. Add all configuration variables to your `.env` file
3. Restart containers for changes to take effect
4. Admin panel will show current values but cannot modify them

## [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#multi-workspace-mode)  Multi-Workspace Mode

By default, Twenty runs in **single-workspace mode** — ideal for most self-hosted deployments where you need one CRM instance for your organization.

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#single-workspace-mode-default)  Single-Workspace Mode (Default)

```
IS_MULTIWORKSPACE_ENABLED=false  # default
```

- One workspace per Twenty instance
- First user automatically becomes admin with full privileges (`canImpersonate` and `canAccessFullAdminPanel`)
- New signups are disabled after the first workspace is created
- Simple URL structure: `https://your-domain.com`

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#enabling-multi-workspace-mode)  Enabling Multi-Workspace Mode

```
IS_MULTIWORKSPACE_ENABLED=true
DEFAULT_SUBDOMAIN=app  # default value
```

Enable multi-workspace mode for SaaS-like deployments where multiple independent teams need their own workspaces on the same Twenty instance.**Key differences from single-workspace mode:**

- Multiple workspaces can be created on the same instance
- Each workspace gets its own subdomain (e.g., `sales.your-domain.com`, `marketing.your-domain.com`)
- Users sign up and log in at `{DEFAULT_SUBDOMAIN}.your-domain.com` (e.g., `app.your-domain.com`)
- No automatic admin privileges — first user in each workspace is a regular user
- Workspace-specific settings like subdomain and custom domain become available in workspace settings

**Environment-only setting:**`IS_MULTIWORKSPACE_ENABLED` can only be configured via `.env` file and requires a restart. It cannot be changed through the admin panel.

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#dns-configuration-for-multi-workspace)  DNS Configuration for Multi-Workspace

When using multi-workspace mode, configure your DNS with a wildcard record to allow dynamic subdomain creation:

```
*.your-domain.com -> your-server-ip
```

This enables automatic subdomain routing for new workspaces without manual DNS configuration.

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#restricting-workspace-creation)  Restricting Workspace Creation

In multi-workspace mode, you may want to limit who can create new workspaces:

```
IS_WORKSPACE_CREATION_LIMITED_TO_SERVER_ADMINS=true
```

When enabled, only users with `canAccessFullAdminPanel` can create additional workspaces. Users can still create their first workspace during initial signup.

## [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#gmail-&-google-calendar-integration)  Gmail & Google Calendar Integration

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#create-google-cloud-project)  Create Google Cloud Project

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable these APIs:

- [Gmail API](https://console.cloud.google.com/apis/library/gmail.googleapis.com)
- [Google Calendar API](https://console.cloud.google.com/apis/library/calendar-json.googleapis.com)
- [People API](https://console.cloud.google.com/apis/library/people.googleapis.com)

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#configure-oauth)  Configure OAuth

1. Go to [Credentials](https://console.cloud.google.com/apis/credentials)
2. Create OAuth 2.0 Client ID
3. Add these redirect URIs:
   - `https://{your-domain}/auth/google/redirect` (for SSO)
   - `https://{your-domain}/auth/google-apis/get-access-token` (for integrations)

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#configure-in-twenty)  Configure in Twenty

1. Go to **Settings → Admin Panel → Configuration Variables**
2. Find the **Google Auth** section
3. Set these variables:
   - `MESSAGING_PROVIDER_GMAIL_ENABLED=true`
   - `CALENDAR_PROVIDER_GOOGLE_ENABLED=true`
   - `AUTH_GOOGLE_CLIENT_ID={client-id}`
   - `AUTH_GOOGLE_CLIENT_SECRET={client-secret}`
   - `AUTH_GOOGLE_CALLBACK_URL=https://{your-domain}/auth/google/redirect`
   - `AUTH_GOOGLE_APIS_CALLBACK_URL=https://{your-domain}/auth/google-apis/get-access-token`

**Environment-only mode:** If you set `IS_CONFIG_VARIABLES_IN_DB_ENABLED=false`, add these variables to your `.env` file instead.

**Required scopes** (automatically configured):
[See relevant source code](https://github.com/twentyhq/twenty/blob/main/packages/twenty-server/src/engine/core-modules/auth/utils/get-google-apis-oauth-scopes.ts#L4-L10)

- `https://www.googleapis.com/auth/calendar.events`
- `https://www.googleapis.com/auth/gmail.readonly`
- `https://www.googleapis.com/auth/profile.emails.read`

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#if-your-app-is-in-test-mode)  If your app is in test mode

If your app is in test mode, you will need to add test users to your project.Under [OAuth consent screen](https://console.cloud.google.com/apis/credentials/consent), add your test users to the “Test users” section.

## [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#microsoft-365-integration)  Microsoft 365 Integration

Users must have a [Microsoft 365 Licence](https://admin.microsoft.com/Adminportal/Home) to be able to use the Calendar and Messaging API. They will not be able to sync their account on Twenty without one.

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#create-a-project-in-microsoft-azure)  Create a project in Microsoft Azure

You will need to create a project in [Microsoft Azure](https://portal.azure.com/#view/Microsoft_AAD_IAM/AppGalleryBladeV2) and get the credentials.

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#enable-apis)  Enable APIs

On Microsoft Azure Console enable the following APIs in “Permissions”:

- Microsoft Graph: Mail.ReadWrite
- Microsoft Graph: Mail.Send
- Microsoft Graph: Calendars.Read
- Microsoft Graph: User.Read
- Microsoft Graph: openid
- Microsoft Graph: email
- Microsoft Graph: profile
- Microsoft Graph: offline\\_access

Note: “Mail.ReadWrite” and “Mail.Send” are only mandatory if you want to send emails using our workflow actions. You can use “Mail.Read” instead if you only want to receive emails.

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#authorized-redirect-uris)  Authorized redirect URIs

You need to add the following redirect URIs to your project:

- `https://{your-domain}/auth/microsoft/redirect` if you want to use Microsoft SSO
- `https://{your-domain}/auth/microsoft-apis/get-access-token`

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#configure-in-twenty-2)  Configure in Twenty

1. Go to **Settings → Admin Panel → Configuration Variables**
2. Find the **Microsoft Auth** section
3. Set these variables:
   - `MESSAGING_PROVIDER_MICROSOFT_ENABLED=true`
   - `CALENDAR_PROVIDER_MICROSOFT_ENABLED=true`
   - `AUTH_MICROSOFT_ENABLED=true`
   - `AUTH_MICROSOFT_CLIENT_ID={client-id}`
   - `AUTH_MICROSOFT_CLIENT_SECRET={client-secret}`
   - `AUTH_MICROSOFT_CALLBACK_URL=https://{your-domain}/auth/microsoft/redirect`
   - `AUTH_MICROSOFT_APIS_CALLBACK_URL=https://{your-domain}/auth/microsoft-apis/get-access-token`

**Environment-only mode:** If you set `IS_CONFIG_VARIABLES_IN_DB_ENABLED=false`, add these variables to your `.env` file instead.

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#configure-scopes)  Configure scopes

[See relevant source code](https://github.com/twentyhq/twenty/blob/main/packages/twenty-server/src/engine/core-modules/auth/utils/get-microsoft-apis-oauth-scopes.ts#L2-L9)

- ‘openid’
- ‘email’
- ‘profile’
- ‘offline\\_access’
- ‘Mail.ReadWrite’
- ‘Mail.Send’
- ‘Calendars.Read’

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#if-your-app-is-in-test-mode-2)  If your app is in test mode

If your app is in test mode, you will need to add test users to your project.Add your test users to the “Users and groups” section.

## [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#background-jobs-for-calendar-&-messaging)  Background Jobs for Calendar & Messaging

After configuring Gmail, Google Calendar, or Microsoft 365 integrations, you need to start the background jobs that sync data.Register the following recurring jobs in your worker container:

```
# from your worker container
yarn command:prod cron:messaging:messages-import
yarn command:prod cron:messaging:message-list-fetch
yarn command:prod cron:calendar:calendar-event-list-fetch
yarn command:prod cron:calendar:calendar-events-import
yarn command:prod cron:messaging:ongoing-stale
yarn command:prod cron:calendar:ongoing-stale
yarn command:prod cron:workflow:automated-cron-trigger
```

## [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#email-configuration)  Email Configuration

1. Go to **Settings → Admin Panel → Configuration Variables**
2. Find the **Email** section
3. Configure your SMTP settings:

**Environment-only mode:** If you set `IS_CONFIG_VARIABLES_IN_DB_ENABLED=false`, add these variables to your `.env` file instead.

## [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#s3-storage)  S3 Storage

By default, Twenty stores uploaded files on the local filesystem. For production deployments, use S3 or an S3-compatible service (MinIO, DigitalOcean Spaces, etc.) to ensure files persist across container restarts and scale across multiple server instances.

Set `STORAGE_TYPE=S_3` and configure the `STORAGE_S3_*` variables through the admin panel or `.env`. See the [config-variables.ts reference](https://github.com/twentyhq/twenty/blob/main/packages/twenty-server/src/engine/core-modules/twenty-config/config-variables.ts) for the full list of S3 variables.When using S3 with CORS-dependent features (e.g. in-browser file downloads), make sure your bucket allows your Twenty frontend origin in its CORS configuration.

## [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#logic-functions-&-code-interpreter)  Logic Functions & Code Interpreter

Twenty allows you to extend its functionality with custom logic functions and a code interpreter. These can be configured to use different drivers and settings.

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#security-defaults)  Security Defaults

By default, Twenty has security measures in place for logic functions and the code interpreter. It's important to review and understand these defaults for secure operation.

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#logic-functions-available-drivers)  Logic Functions - Available Drivers

Twenty supports various drivers for logic functions. You can choose the driver that best suits your needs and environment.

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#logic-functions-recommended-configuration)  Logic Functions - Recommended Configuration

For optimal performance and security, certain configurations are recommended for logic functions. Refer to the documentation for detailed recommendations.

### [​](https://docs.twenty.com/developers/self-host/capabilities/setup\\#code-interpreter-available-drivers)  Code Interpreter - Available Drivers

Similar to logic functions, the code interpreter also supports different drivers. Select the appropriate driver based on your requirements.

---

## Source: https://docs.twenty.com/developers/self-host/capabilities/troubleshooting

[Skip to main content](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#content-area)\n\n[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)\n\n[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)\n\nSearch...\n\nNavigation\n\nSelf-Host\n\nTroubleshooting\n\nSearch...\n\nCtrl K\n\n##### Overview\n\n- [Developers](https://docs.twenty.com/developers/introduction)\n\n##### Apps\n\n- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)\n- [Architecture](https://docs.twenty.com/developers/extend/apps/building)\n- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)\n- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)\n- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)\n- [Layout](https://docs.twenty.com/developers/extend/apps/layout)\n- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)\n- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)\n- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)\n\n##### API\n\n- [APIs](https://docs.twenty.com/developers/extend/api)\n- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)\n- [OAuth](https://docs.twenty.com/developers/extend/oauth)\n\n##### Self-Host\n\n- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)\n- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)\n- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)\n- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)\n- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)\n\n##### Contribute\n\n- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)\n- [Commands](https://docs.twenty.com/developers/contribute/commands)\n- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)\n\n![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)\n\nEnglish\n\nOn this page\n\n- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#troubleshooting)\n- [Self-hosting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#self-hosting)\n- [First install results in password authentication failed for user \"postgres\"](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#first-install-results-in-password-authentication-failed-for-user-postgres)\n- [CR line breaks found \\[Windows\\]](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#cr-line-breaks-found-windows)\n- [Missing metadata schema](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#missing-metadata-schema)\n- [Cannot find module ‘twenty-emails’ or its corresponding type declarations.](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#cannot-find-module-%E2%80%98twenty-emails%E2%80%99-or-its-corresponding-type-declarations)\n- [Missing twenty-x package](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#missing-twenty-x-package)\n- [Lint on Save not working](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#lint-on-save-not-working)\n- [While running npx nx start or npx nx start twenty-front, Out of memory error is thrown](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#while-running-npx-nx-start-or-npx-nx-start-twenty-front-out-of-memory-error-is-thrown)\n- [While running npx nx start there are weird \\[0\\] and \\[1\\] in logs](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#while-running-npx-nx-start-there-are-weird-0-and-1-in-logs)\n- [No emails are sent](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#no-emails-are-sent)\n- [Cannot connect my Microsoft 365 account](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#cannot-connect-my-microsoft-365-account)\n- [While running yarn warnings appear in console](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#while-running-yarn-warnings-appear-in-console)\n- [When user accesses login page, error about unauthorized user trying to access workspace appears in logs](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#when-user-accesses-login-page-error-about-unauthorized-user-trying-to-access-workspace-appears-in-logs)\n- [How to check if your worker is running?](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#how-to-check-if-your-worker-is-running)\n- [Front-end fails to start and returns error TS5042: Option ‘project’ cannot be mixed with source files on a command line](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#front-end-fails-to-start-and-returns-error-ts5042-option-%E2%80%98project%E2%80%99-cannot-be-mixed-with-source-files-on-a-command-line)\n- [Admin panel not accessible](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#admin-panel-not-accessible)\n- [When running workflow, workflow run fails with “Logic function execution is disabled. Set LOGIC\\_FUNCTION\\_TYPE to LOCAL or LAMBDA to enable.”](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#when-running-workflow-workflow-run-fails-with-%E2%80%9Clogic-function-execution-is-disabled-set-logic_function_type-to-local-or-lambda-to-enable-%E2%80%9D)\n- [1-click Docker compose](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#1-click-docker-compose)\n- [Unable to Log In](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#unable-to-log-in)\n- [Connection Issues Behind a Reverse Proxy](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#connection-issues-behind-a-reverse-proxy)\n- [Error when uploading an image - permission denied](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#error-when-uploading-an-image-permission-denied)\n- [Getting Help](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting#getting-help)\n\n> ## Documentation Index\n>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\n## [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#troubleshooting)  Troubleshooting\n\nIf you encounter any problem while setting up environment for development, upgrading your instance or self-hosting,\nhere are some solutions for common problems.\n\n### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#self-hosting)  Self-hosting\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#first-install-results-in-password-authentication-failed-for-user-postgres)  First install results in `password authentication failed for user \"postgres\"`\n\n🚨 **IMPORTANT: This solution is ONLY for fresh installations** 🚨\nIf you have an existing Twenty instance with production data, **DO NOT** follow these steps as they will permanently delete your database!While installing Twenty for the first time, you might want to change the default database password.\nThe password you set during the first installation becomes permanently stored in the database volume. If you later try to change this password in your configuration without removing the old volume, you’ll get authentication errors because the database is still using the original password.⚠️ WARNING: Following steps will PERMANENTLY DELETE all database data! ⚠️\nOnly proceed if this is a fresh installation with no important data.In order to update the `PG_DATABASE_PASSWORD` you need to:\n\n```\n# Update the PG_DATABASE_PASSWORD in .env\ndocker compose down --volumes\ndocker compose up -d\n```\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#cr-line-breaks-found-windows)  CR line breaks found \\[Windows\\]\n\nThis is due to the line break characters of Windows and the git configuration. Try running:\n\n```\ngit config --global core.autocrlf false\n```\n\nThen delete the repository and clone it again.\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#missing-metadata-schema)  Missing metadata schema\n\nDuring Twenty installation, you need to provision your postgres database with the right schemas, extensions, and users.\nIf you’re successful in running this provisioning, you should have `default` and `metadata` schemas in your database.\nIf you don’t, make sure you don’t have more than one postgres instance running on your computer.\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#cannot-find-module-%E2%80%98twenty-emails%E2%80%99-or-its-corresponding-type-declarations)  Cannot find module ‘twenty-emails’ or its corresponding type declarations.\n\nYou have to build the package `twenty-emails` before running the initialization of the database with `npx nx run twenty-emails:build`\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#missing-twenty-x-package)  Missing twenty-x package\n\nMake sure to run yarn in the root directory and then run `npx nx server:dev twenty-server`. If this still doesn’t work try building the missing package manually.\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#lint-on-save-not-working)  Lint on Save not working\n\nThis should work out of the box with the Oxc extension (`oxc.oxc-vscode`) installed. If this doesn’t work try adding this to your vscode setting (on the dev container scope):\n\n```\n\"editor.codeActionsOnSave\": {\n\n  \"source.fixAll.oxc\": \"explicit\"\n\n}\n```\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#while-running-npx-nx-start-or-npx-nx-start-twenty-front-out-of-memory-error-is-thrown)  While running `npx nx start` or `npx nx start twenty-front`, Out of memory error is thrown\n\nRun only the services you need, instead of `npx nx start`. For instance, if you work on the server, run only `npx nx worker twenty-server`**If it does not work:**\nIf you tried to run only `npx nx run twenty-server:start` on WSL and it’s failing with the below memory error:`FATAL ERROR: Ineffective mark-compacts near heap limit Allocation failed - JavaScript heap out of memory`Workaround is to execute below command in terminal or add it in .bashrc profile to get setup automatically:`export NODE_OPTIONS=\"--max-old-space-size=8192\"`The —max-old-space-size=8192 flag sets an upper limit of 8GB for the Node.js heap; usage scales with application demand.\nReference: [https://stackoverflow.com/questions/56982005/where-do-i-set-node-options-max-old-space-size-2048](https://stackoverflow.com/questions/56982005/where-do-i-set-node-options-max-old-space-size-2048)**If it does not work:**\nInvestigate which processes are taking you most of your machine RAM. At Twenty, we noticed that some VScode extensions were taking a lot of RAM so we temporarily disable them.**If it does not work:**\nRestart your machine helps to clean up ghost processes.\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#while-running-npx-nx-start-there-are-weird-0-and-1-in-logs)  While running `npx nx start` there are weird \\[0\\] and \\[1\\] in logs\n\nThat’s expected as command `npx nx start` is running more commands under the hood\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#no-emails-are-sent)  No emails are sent\n\nMost of the time, it’s because the `worker` is not running in the background. Try to run\n\n```\nnpx nx worker twenty-server\n```\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#cannot-connect-my-microsoft-365-account)  Cannot connect my Microsoft 365 account\n\nMost of the time, it’s because your admin has not enabled the Microsoft 365 Licence for your account. Check [https://admin.microsoft.com/](https://admin.microsoft.com/Adminportal/Home).If you have an error code `AADSTS50020`, it probably means that you are using a personal Microsoft account. This is not supported yet. More info [here](https://learn.microsoft.com/fr-fr/troubleshoot/entra/entra-id/app-integration/error-code-aadsts50020-user-account-identity-provider-does-not-exist)\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#while-running-yarn-warnings-appear-in-console)  While running `yarn` warnings appear in console\n\nWarnings are informing about pulling additional dependencies which aren’t explicitly stated in `package.json`, so as long as no breaking error appears, everything should work as expected.\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#when-user-accesses-login-page-error-about-unauthorized-user-trying-to-access-workspace-appears-in-logs)  When user accesses login page, error about unauthorized user trying to access workspace appears in logs\n\nThat’s expected as user is unauthorized when logged out since its identity is not verified.\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#how-to-check-if-your-worker-is-running)  How to check if your worker is running?\n\n- Go to [webhook-test.com](https://webhook-test.com/) and copy **Your Unique Webhook URL**.\n\n![Webhook test](https://mintcdn.com/twenty/atnwUMW3i9uFeVTX/images/docs/developers/self-hosting/webhook-test.jpg?fit=max&auto=format&n=atnwUMW3i9uFeVTX&q=85&s=d70e190bc2d158020532322f4e4678f2)\n\n- Open your Twenty app, navigate to `/settings`, and enable the **Advanced** toggle at the bottom left of the screen.\n- Create a new webhook.\n- Paste **Your Unique Webhook URL** in the **Endpoint Url** field in Twenty. Set the **Filters** to `Companies` and `Created`.\n\n![Webhook settings](https://mintcdn.com/twenty/atnwUMW3i9uFeVTX/images/docs/developers/self-hosting/webhook-settings.jpg?fit=max&auto=format&n=atnwUMW3i9uFeVTX&q=85&s=757010ec5614e366e7c02430b27b7c34)\n\n- Go to `/objects/companies` and create a new company record.\n- Return to [webhook-test.com](https://webhook-test.com/) and check if a new **POST request** has been received.\n\n![Webhook test result](https://mintcdn.com/twenty/atnwUMW3i9uFeVTX/images/docs/developers/self-hosting/webhook-test-result.jpg?fit=max&auto=format&n=atnwUMW3i9uFeVTX&q=85&s=5a9a41dc221278c4ea985f9830e5c5a8)\n\n- If a **POST request** is received, your worker is running successfully. Otherwise, you need to troubleshoot your worker.\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#front-end-fails-to-start-and-returns-error-ts5042-option-%E2%80%98project%E2%80%99-cannot-be-mixed-with-source-files-on-a-command-line)  Front-end fails to start and returns error TS5042: Option ‘project’ cannot be mixed with source files on a command line\n\nComment out checker plugin in `packages/twenty-ui/vite-config.ts` like in example below\n\n```\nplugins: [\\\n      react({ jsxImportSource: \'react\' }),\\\n      tsconfigPaths(),\\\n      svgr(),\\\n      dts(dtsConfig),\\\n      // checker(checkersConfig),\\\n      wyw({\\\n        include: [\\\n          \'**/OverflowingTextWithTooltip.tsx\',\\\n          \'**/Chip.tsx\',\\\n          \'**/Tag.tsx\',\\\n          \'**/Avatar.tsx\',\\\n          \'**/AvatarChip.tsx\',\\\n        ],\\\n        babelOptions: {\\\n          presets: [\'@babel/preset-typescript\', \'@babel/preset-react\'],\\\n        },\\\n      }),\\\n    ],\n```\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#admin-panel-not-accessible)  Admin panel not accessible\n\nRun `UPDATE core.\"user\" SET \"canAccessFullAdminPanel\" = TRUE WHERE email = \'you@yourdomain.com\';` in database container to get access to admin panel.\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#when-running-workflow-workflow-run-fails-with-%E2%80%9Clogic-function-execution-is-disabled-set-logic_function_type-to-local-or-lambda-to-enable-%E2%80%9D)  When running workflow, workflow run fails with “Logic function execution is disabled. Set LOGIC\\_FUNCTION\\_TYPE to LOCAL or LAMBDA to enable.”\n\nIn production, logic functions are disabled by default. Set the `LOGIC_FUNCTION_TYPE` environment variable to `LOCAL` or `LAMBDA` to enable them. This can be configured via environment variables or through the admin panel database variables. See the [Logic Functions setup guide](https://docs.twenty.com/developers/self-host/capabilities/setup#logic-functions-available-drivers) for details.\n\n### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#1-click-docker-compose)  1-click Docker compose\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#unable-to-log-in)  Unable to Log In\n\nIf you can’t log in after setup:\n\n1. Run the following commands:\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n```\ndocker exec -it twenty-server-1 yarn\ndocker exec -it twenty-server-1 npx nx database:reset  --configuration=no-seed\n```\n\n2. Restart the Docker containers:\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n```\ndocker compose down\ndocker compose up -d\n```\n\n\nNote the database:reset command will completely erase your database and recreate it from scratch.\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#connection-issues-behind-a-reverse-proxy)  Connection Issues Behind a Reverse Proxy\n\nIf you’re running Twenty behind a reverse proxy and experiencing connection issues:\n\n1. **Verify SERVER\\_URL:**Ensure `SERVER_URL` in your `.env` file matches your external access URL, including `https` if SSL is enabled.\n2. **Check Reverse Proxy Settings:**   - Confirm that your reverse proxy is correctly forwarding requests to the Twenty server.\n   - Ensure headers like `X-Forwarded-For` and `X-Forwarded-Proto` are properly set.\n3. **Restart Services:**After making changes, restart both the reverse proxy and Twenty containers.\n\n#### [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#error-when-uploading-an-image-permission-denied)  Error when uploading an image - permission denied\n\nSwitching the data folder ownership on the host from root to another user and group resolves this problem.\n\n## [​](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting\\#getting-help)  Getting Help\n\nIf you encounter issues not covered in this guide:\n\n- Check Logs:View container logs for error messages:\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n```\ndocker compose logs\n```\n\n- Community Support:Reach out to the [Twenty community](https://github.com/twentyhq/twenty/issues) or [support channels](https://discord.gg/cx5n4Jzs57) for assistance.\n\nWas this page helpful?\n\nYesNo\n\n[Other methods...(content truncated)

---

## Source: https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide

[Skip to main content](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide#content-area)

[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)

[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)

Search...

Navigation

Self-Host

Upgrade guide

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

- [General guidelines](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide#general-guidelines)
- [Cross-version upgrades (v1.22+)](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide#cross-version-upgrades-v1-22%2B)
- [Checking upgrade status](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide#checking-upgrade-status)
- [Options](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide#options)
- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide#troubleshooting)
- [Before v1.22](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide#before-v1-22)

> ## Documentation Index
> 
> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)
> 
> Use this file to discover all available pages before exploring further.

## [​](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide\\#general-guidelines)  General guidelines

**Always back up your database before starting the upgrade process** by running:

```
docker exec -it {db_container_name_or_id} pg_dumpall -U {postgres_user} > databases_backup.sql
```

To restore from backup:

```
cat databases_backup.sql | docker exec -i {db_container_name_or_id} psql -U {postgres_user}
```

If you use Docker Compose, follow these steps:

1. Stop Twenty: `docker compose down`
2. Change the `TAG` value in the `.env` file next to your `docker-compose.yml`
3. Start Twenty: `docker compose up -d`

The server runs all required upgrade migrations automatically on startup. No manual command is needed.

## [​](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide\\#cross-version-upgrades-v1-22+)  Cross-version upgrades (v1.22+)

Starting from **v1.22**, Twenty supports cross-version upgrades. You can jump directly from any supported version to the latest release without stepping through each intermediate version.For example, upgrading from v1.22 straight to v2.0 is fully supported.

## [​](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide\\#checking-upgrade-status)  Checking upgrade status

The `upgrade:status` command lets you inspect the current state of your instance and workspace migrations. It is useful for debugging upgrade issues or when filing a support request.Run it from the server container:

```
docker exec -it {server_container_name_or_id} yarn command:prod upgrade:status
```

Example output:

```
APP_VERSION: v1.23.0

Instance
    Inferred version: 1.23.0
    Latest command:   1.23.0_DropWorkspaceVersionColumnFastInstanceCommand_1785000000000
    Status:           Up to date
    Executed by:      v1.23.0
    At:               2026-04-16T11:43:58.823Z

Workspace
  Apple (20202020-1c25-4d02-bf25-6aeccf7ea419)
      Inferred version: 1.23.0
      Latest command:   1.23.0_UpdateGlobalObjectContextCommandMenuItemsCommand_1780000005000
      Status:           Up to date
      Executed by:      v1.23.0
      At:               2026-04-16T11:44:09.361Z

Summary
    Instance: Up to date
    Workspaces: 1 up to date, 0 behind, 0 failed (1 total)
```

### [​](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide\\#options)  Options

| Flag | Description |
| --- | --- |
| `-w, --workspace-id <id>` | Filter to a specific workspace. Can be passed multiple times. |
| `-f, --failed-only` | Hide up-to-date workspaces, only show behind and failed entries. |

## [​](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide\\#troubleshooting)  Troubleshooting

If the upgrade fails on some workspaces, the server will not advance past the failing step. Restarting the server (`docker compose up -d`) will retry the upgrade from where it left off.To quickly identify problems, run:

```
docker exec -it {server_container_name_or_id} yarn command:prod upgrade:status --failed-only
```

This shows only workspaces that are behind or have failed, along with the error message for each failure.

## [​](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide\\#before-v1-22)  Before v1.22

If your instance is older than v1.22, you must upgrade incrementally through each major tagged version (v1.6 to v1.7, then v1.7 to v1.8, and so on) until you reach v1.22. From there, you can jump directly to the latest version.

Was this page helpful?

YesNo

[Setup\\\\\n\\\\\nPrevious](https://docs.twenty.com/developers/self-host/capabilities/setup) [Other methods\\\\\n\\\\\nNext](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

---

## Source: https://docs.twenty.com/developers/self-host/self-host

[Skip to main content](https://docs.twenty.com/developers/self-host/self-host#content-area)\n\n[Twenty Documentation home page![light logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)![dark logo](https://mintcdn.com/twenty/vG9yThgsV6f7S2k3/logo.svg?fit=max&auto=format&n=vG9yThgsV6f7S2k3&q=85&s=8c6cbd9599fa6e3dd24b6b737a4c8d49)](https://docs.twenty.com/getting-started/introduction)\n\n[Getting Started](https://docs.twenty.com/getting-started/introduction) [User Guide](https://docs.twenty.com/user-guide/introduction) [Developers](https://docs.twenty.com/developers/introduction)\n\nSearch...\n\nNavigation\n\nSelf-Host\n\nSearch...\n\nCtrl K\n\n##### Overview\n\n- [Developers](https://docs.twenty.com/developers/introduction)\n\n##### Apps\n\n- [Getting Started](https://docs.twenty.com/developers/extend/apps/getting-started)\n- [Architecture](https://docs.twenty.com/developers/extend/apps/building)\n- [Data Model](https://docs.twenty.com/developers/extend/apps/data-model)\n- [Logic Functions](https://docs.twenty.com/developers/extend/apps/logic-functions)\n- [Front Components](https://docs.twenty.com/developers/extend/apps/front-components)\n\n- [Layout](https://docs.twenty.com/developers/extend/apps/layout)\n- [Skills & Agents](https://docs.twenty.com/developers/extend/apps/skills-and-agents)\n- [CLI & Testing](https://docs.twenty.com/developers/extend/apps/cli-and-testing)\n- [Publishing](https://docs.twenty.com/developers/extend/apps/publishing)\n\n##### API\n\n- [APIs](https://docs.twenty.com/developers/extend/api)\n- [Webhooks](https://docs.twenty.com/developers/extend/webhooks)\n- [OAuth](https://docs.twenty.com/developers/extend/oauth)\n\n##### Self-Host\n\n- [Docker Compose](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)\n- [Setup](https://docs.twenty.com/developers/self-host/capabilities/setup)\n- [Upgrade guide](https://docs.twenty.com/developers/self-host/capabilities/upgrade-guide)\n- [Other methods](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)\n- [Troubleshooting](https://docs.twenty.com/developers/self-host/capabilities/troubleshooting)\n\n##### Contribute\n\n- [Local Setup](https://docs.twenty.com/developers/contribute/capabilities/local-setup)\n- [Commands](https://docs.twenty.com/developers/contribute/commands)\n- [Style Guide](https://docs.twenty.com/developers/contribute/style-guide)\n\n![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)\n\nEnglish\n\nOn this page\n\n- [Overview](https://docs.twenty.com/developers/self-host/self-host#overview)\n- [Why Self-Host?](https://docs.twenty.com/developers/self-host/self-host#why-self-host)\n- [Getting Started](https://docs.twenty.com/developers/self-host/self-host#getting-started)\n\n> ## Documentation Index\n>\n> Fetch the complete documentation index at: [https://docs.twenty.com/llms.txt](https://docs.twenty.com/llms.txt)\n>\n> Use this file to discover all available pages before exploring further.\n\n![AI](https://mintcdn.com/twenty/GMeQVDsw5ST_LXpE/images/user-guide/what-is-twenty/20.png?fit=max&auto=format&n=GMeQVDsw5ST_LXpE&q=85&s=2063e7c602fea7329b99090fcbeac21c)\n\n## [​](https://docs.twenty.com/developers/self-host/self-host\\#overview)  Overview\n\nTwenty can be self-hosted on your own infrastructure, giving you full control over your data and deployment.\n\n## [​](https://docs.twenty.com/developers/self-host/self-host\\#why-self-host)  Why Self-Host?\n\n- **Data ownership**: Keep all CRM data on your own servers\n- **Compliance**: Meet regulatory requirements for data residency\n- **Customization**: Full access to modify and extend the platform\n\n## [​](https://docs.twenty.com/developers/self-host/self-host\\#getting-started)  Getting Started\n\n[**Docker Compose** \\\\\n\\\\\nQuick setup with Docker](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)\n\n[**Cloud Providers** \\\\\n\\\\\nDeploy on AWS, GCP, or Azure](https://docs.twenty.com/developers/self-host/capabilities/cloud-providers)\n\nWas this page helpful?\n\nYesNo\n\nCtrl+I\n\nAssistant\n\nResponses are generated using AI and may contain mistakes.\n\n![AI](https://mintcdn.com/twenty/GMeQVDsw5ST_LXpE/images/user-guide/what-is-twenty/20.png?w=840&fit=max&auto=format&n=GMeQVDsw5ST_LXpE&q=85&s=69d633e96490798b0630db85f2f7331b)

---

