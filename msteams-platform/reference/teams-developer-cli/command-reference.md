---
title: "Teams Developer CLI Command Reference"
description: "Teams Developer CLI commands manage apps, Agent 365 agents, projects, and configuration. Explore global options, command groups, and interactive workflows."
ms.topic: reference
ms.date: 12/03/2026
ai-usage: ai-generated
---

# Command Reference

All teams commands. Run any command with `--help` for inline usage.

## Global options

| Flag | Description |
|------|-------------|
| `-v, --verbose` | Enable verbose logging |
| `-y, --yes` | Auto-confirm prompts (for CI/agent use) |
| `--disable-auto-update` | Disable automatic update checks |
| `-V, --version` | Show version |
| `-h, --help` | Show help (use with `--json` for structured output) |

## Command tree

```
teams
├── login                                      Log in to Microsoft 365
├── logout                                     Log out of Microsoft 365
├── status                                     Show current CLI status
├── feedback                                   Open the CLI feedback issue form on GitHub
├── app                                        Manage Teams apps (interactive menu)
│   ├── list                                   List your Teams apps
│   ├── create                                 Create a new Teams app with a bot
│   ├── get [appId]                            Get a Teams app
│   ├── update [appId]                         Update app properties
│   ├── doctor [appId]                         Run diagnostic checks
│   ├── manifest
│   │   ├── download [appId]                   Download manifest
│   │   ├── upload <file-path> [appId]         Upload manifest
│   │   └── update [appId]                     Update manifest fields
│   ├── package
│   │   └── download [appId]                   Download app package
│   ├── bot
│   │   ├── get [appId]                        Get bot location
│   │   └── migrate [appId]                    Migrate bot to Azure
│   ├── rsc
│   │   ├── list <teamsAppId>                  List RSC permissions
│   │   ├── add <teamsAppId>                   Add RSC permission
│   │   ├── remove <teamsAppId>                Remove RSC permission
│   │   └── set <teamsAppId>                   Declaratively set RSC permissions
│   └── auth
│       └── secret
│           └── create [appId]                 Generate client secret
├── agent                                      Manage Microsoft Agent 365 agents
│   ├── blueprint                              Manage agent blueprints
│   │   ├── create [name]                      Create an agent blueprint
│   │   ├── update [blueprintId]               Update name or messaging endpoint
│   │   ├── delete [blueprintId]               Delete a blueprint and its resources
│   │   └── permissions
│   │       ├── list <blueprintId>             List granted and inheritable permissions
│   │       ├── add <blueprintId> <scopes>     Grant delegated scopes
│   │       ├── remove <blueprintId> <scopes>  Revoke delegated scopes
│   │       └── set <blueprintId> <scopes>     Set exact delegated scopes
│   └── user                                   Manage agentic users
│       ├── create [blueprintId]               Create an agentic user and identity
│       ├── update [userIdOrUpn]               Update name, usage location, license, or UPN
│       ├── delete [userIdOrUpn]               Delete user and identity, keeping blueprint
│       └── permissions
│           ├── list <userIdOrUpn>             List directly granted permissions
│           ├── add <userIdOrUpn> <scopes>     Grant delegated scopes
│           ├── remove <userIdOrUpn> <scopes>  Revoke delegated scopes
│           └── set <userIdOrUpn> <scopes>     Set exact delegated scopes
├── project                                    Create and configure Teams app projects
│   └── new                                    Create a new Teams app project
│       ├── typescript [name]                  Create a new TypeScript Teams app
│       ├── csharp [name]                      Create a new C# Teams app
│       └── python [name]                      Create a new Python Teams app
├── config                                     Manage CLI configuration
│   ├── get [key]                              Show configuration values
│   └── set <key> [value]                      Set a configuration value
└── self-update                                Update to latest version
```

## Structured help

Use `--help --json` on any command to get the command tree as structured JSON — useful for AI agents and tooling that need to discover CLI capabilities programmatically:

```bash
teams --help --json          # Full command tree with version
teams app --help --json      # Subtree for 'app'
teams app rsc --help --json  # Subtree for 'app rsc'
```

## Interactive and scripted modes

Most commands work in two modes:

- **Interactive** — omit the `[appId]` argument and the CLI presents a searchable app picker. Subcommands like `app` and `app manifest` show action menus.
- **Scripted** — pass `[appId]` and all required flags directly for CI/CD or automation. Use `--json` where available for structured output.

Set `TEAMS_NO_INTERACTIVE=1` to disable interactive prompts entirely.

## Messaging mode commands

Socket mode receives bot messages without a public HTTP endpoint or tunnel. HTTP mode uses a public HTTPS endpoint and is recommended for production. Both modes are supported for Teams-managed and Azure-managed bot registrations, subject to the [current socket-mode limitations](app.md#messaging-mode-for-app-create).

| Task | Command |
|------|---------|
| Create a socket-mode bot | `teams app create --name "My Bot" --messaging-mode socket --env .env` |
| Enable socket mode | `teams app update <appId> --messaging-mode socket` |
| Switch to HTTP and set an endpoint | `teams app update <appId> --messaging-mode http --endpoint https://mybot.azurewebsites.net/api/messages` |
| Inspect the configured mode | `teams app get <appId> --json` |
| Check bot configuration | `teams app doctor <appId>` |

Restart your Teams SDK application after changing modes; changing `--endpoint` alone does not switch modes.

## Command pages

- [teams login](login.md)
- [teams logout](logout.md)
- [teams status](status.md)
- [teams feedback](feedback.md)
- [teams app](app.md)
  - [teams app manifest](app-manifest.md)
  - [teams app package](app-package.md)
  - [teams app bot](app-bot.md)
  - [teams app rsc](app-rsc.md)
  - [teams app auth](app-auth.md)
    - [teams app auth secret](app-auth-secret.md)
- [teams agent](agent.md)
  - [teams agent blueprint](agent-blueprint.md)
    - [teams agent blueprint permissions](agent-blueprint-permissions.md)
  - [teams agent user](agent-user.md)
    - [teams agent user permissions](agent-user-permissions.md)
- [teams project](project.md)
  - [teams project new](project-new.md)
- [teams config and all config subcommands](config.md)
- [teams self-update](self-update.md)
