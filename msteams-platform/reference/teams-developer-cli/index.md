---
title: "Teams Developer CLI Overview and Setup"
description: "Teams Developer CLI helps you manage Microsoft Teams apps from the command line. Learn how to install the CLI, sign in, and choose a development workflow."
ms.topic: conceptual
ms.date: 12/01/2026
ai-usage: ai-generated
---

# Teams Developer CLI

The Teams Developer CLI (`teams`) is a command-line tool for creating, managing, and configuring Microsoft Teams apps. It combines app registration, bot registration, manifest operations, and credential management in a single workflow.

## Features

- **App lifecycle** — Create, get, update, and manage Teams apps including manifest and package operations.
- **Bot registration** — Register bots with Teams or Azure, migrate between them, and configure messaging endpoints.
- **Messaging modes** — Use sockets for local bot development without a public endpoint or tunnel, or HTTP for deployed endpoints. See [messaging-mode commands](command-reference.md#messaging-mode-commands) for setup and current availability requirements.
- **Authentication** — Generate client secrets for your Microsoft Entra app registrations and manage bot credentials.
- **AI agent friendly** — Structured JSON help output for AI consumption.


## Installation

### Prerequisites

- **Node.js** 22.12 or later
- **npm** (comes with Node.js)
- **Azure CLI** (`az`) — only needed for Azure-managed bot operations (optional)

### Install

Install `teams` globally from npm:

```bash
npm install -g @microsoft/teams.cli
```

### Verify

```bash
teams --version
```

### Update

The CLI checks for updates automatically once per day. To update manually:

```bash
teams self-update
```

### Azure CLI (optional)

If you plan to create Azure-managed bots or configure OAuth/SSO, install the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli):

```bash
# macOS
brew install azure-cli

# Windows
winget install Microsoft.AzureCLI
```

Then sign in:

```bash
az login
```

## Authentication

The Teams Developer CLI uses the Microsoft Authentication Library (MSAL) to authenticate with Microsoft 365. Your Teams CLI session and Azure CLI session are separate.

### Sign in

```bash
teams login
```

In an interactive local session, this opens your default browser to sign in with your Microsoft 365 account. In remote or non-interactive sessions, the CLI automatically uses device code flow. To request device code flow explicitly:

```bash
teams login --device-code
```

You'll get a code and URL — open the URL on any device, enter the code, and complete sign-in.

Your session is cached locally and persists across CLI invocations. You don't need to log in every time.

### Sign out

```bash
teams logout
```

Clears your cached session.

### Check status

```bash
teams status
```

Shows your current login state, including your username. With `-v`, also shows your tenant ID and additional diagnostic details.

```bash
teams status -v
```

### Azure CLI authentication

Some operations (Azure-managed bots, OAuth connections, SSO setup) require the Azure CLI. These use your separate Azure CLI login — run `az login` before using these features.

The `teams status` command shows both your Microsoft 365 login state and your Azure CLI connection status.

## Next steps

- [Create your first Teams bot app](getting-started/quickstart.md).
- [Explore the command reference](command-reference.md).
- [Manage Teams apps](app.md).
- [Create a Teams app project](project.md).
- [Configure the CLI](config.md).
