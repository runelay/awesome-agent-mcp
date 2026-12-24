<p align="center">
  <a href="https://runelay.cloud/start?utm_source=github&utm_medium=readme&utm_campaign=awesome_agent_mcp">
    <img src="assets/banner.png" alt="Awesome Agent MCP. Click here to give every agent one MCP endpoint with runelay." width="100%">
  </a>
</p>

# Awesome Agent MCP

**Curated MCP servers that work across coding agents (Claude Code, Codex, Cursor, OpenCode, Gemini CLI, VS Code/Copilot and Windsurf) with copy-paste configs.**

126 servers in 10 categories. The first 52 were checked against the maintainer's own README or docs on 2026-12-14: the link exists, the install command or remote URL is the one they publish, and the project is not archived. The 74 remote servers added on 2026-12-16 were checked on that day: the link returns 200 and shows the exact remote URL, and the URL answers like an MCP server (HTTP 200, or 401 with an OAuth challenge). Anything we could not verify was left out. Prefer remote servers with OAuth when the maintainer offers one: no key sits in a file on your disk.

## Contents

- [Set up your client](#set-up-your-client)
- [Run all of these behind one URL with Runelay](#run-all-of-these-behind-one-url-with-runelay)
- [Servers](#servers)
  - [Core & reference](#core-reference)
  - [Dev & code](#dev-code)
  - [Databases](#databases)
  - [Docs & knowledge](#docs-knowledge)
  - [Browser & web](#browser-web)
  - [Design & content](#design-content)
  - [Payments & commerce](#payments-commerce)
  - [Observability](#observability)
  - [Productivity & comms](#productivity-comms)
  - [Cloud & infra](#cloud-infra)
- [Security notes](#security-notes)
- [Contributing](#contributing)

## Set up your client

Each server below gives you one-line commands for the clients that have an `mcp add` command, plus a JSON entry for the ones that read a config file. Here is where each client keeps its config, and how a remote server and a local (stdio) server look in it. Replace `NAME`, `URL`, `CMD` and `ARG`.

| Client | Add from the terminal | Config file | Docs |
|---|---|---|---|
| Claude Code | `claude mcp add --transport http NAME URL` or `claude mcp add NAME -- CMD ARG` (add `--scope project` or `--scope user`) | local, project or user scope (`.mcp.json` for project) | [docs](https://docs.anthropic.com/en/docs/claude-code/mcp) |
| Codex | `codex mcp add NAME --url URL` or `codex mcp add NAME -- CMD ARG`; `codex mcp login NAME` for OAuth | `~/.codex/config.toml` or `.codex/config.toml`, table `[mcp_servers.NAME]` | [docs](https://developers.openai.com/codex/mcp) |
| Cursor | none (edit the file) | `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project), key `mcpServers` | [docs](https://cursor.com/docs/context/mcp) |
| OpenCode | `opencode mcp add NAME --url URL` or `opencode mcp add NAME -- CMD ARG`; sign in from `/mcps` | `opencode.json`, key `mcp.servers` | [docs](https://opencode.ai/docs/mcp-servers/) |
| Gemini CLI | `gemini mcp add --transport http NAME URL` or `gemini mcp add NAME CMD -- ARG`; `/mcp auth NAME` for OAuth | `~/.gemini/settings.json` or `.gemini/settings.json`, key `mcpServers` | [docs](https://github.com/google-gemini/gemini-cli/blob/main/docs/tools/mcp-server.md) |
| VS Code / Copilot | MCP: Add Server (Command Palette) | `~/.copilot/mcp-config.json` or workspace `.mcp.json`, key `mcpServers` | [docs](https://code.visualstudio.com/docs/copilot/reference/mcp-configuration) |
| Windsurf (Devin) | `devin mcp add NAME URL` or `devin mcp add NAME -- CMD ARG` (`-s project` or `-s user`) | `.devin/mcp_config.json` or `~/.config/devin/mcp_config.json`, key `mcpServers` | [docs](https://docs.windsurf.com/windsurf/cascade/mcp) |

Windsurf's docs now describe MCP for the agent in Devin Desktop, which shares the Devin CLI format, so that is the format used here.

### Remote server, per client

```jsonc
// Cursor, Windsurf (.devin/mcp_config.json)
{ "mcpServers": { "NAME": { "url": "URL" } } }

// VS Code / Copilot
{ "mcpServers": { "NAME": { "type": "http", "url": "URL", "tools": ["*"] } } }

// Gemini CLI (settings.json)
{ "mcpServers": { "NAME": { "httpUrl": "URL" } } }

// OpenCode (opencode.json)
{ "mcp": { "servers": { "NAME": { "type": "remote", "url": "URL" } } } }
```

```toml
# Codex (~/.codex/config.toml)
[mcp_servers.NAME]
url = "URL"
```

### Local (stdio) server, per client

```jsonc
// Cursor, Windsurf, Gemini CLI
{ "mcpServers": { "NAME": { "command": "CMD", "args": ["ARG"], "env": { "KEY": "VALUE" } } } }

// VS Code / Copilot
{ "mcpServers": { "NAME": { "type": "stdio", "command": "CMD", "args": ["ARG"], "tools": ["*"] } } }

// OpenCode: command is one array
{ "mcp": { "servers": { "NAME": { "type": "local", "command": ["CMD", "ARG"] } } } }
```

```toml
# Codex
[mcp_servers.NAME]
command = "CMD"
args = ["ARG"]

[mcp_servers.NAME.env]
KEY = "VALUE"
```

## Run all of these behind one URL with Runelay

Every client above keeps its own list of servers and its own logins. Switch from Claude Code to Codex mid-task and you start over.

[Runelay](https://runelay.com/?utm_source=github&utm_medium=readme&utm_campaign=awesome_agent_mcp&utm_content=cta_block) puts one MCP endpoint in front of them. You connect your accounts once, and your agents all use that same endpoint (`/v1/mcp`). From runelay.com:

- **Connect once, use everywhere.** Linear, GitHub, Notion, Stripe and 20+ MCPs with one-click OAuth, plus any OpenAPI spec.
- **Shared memory.** Notes with `[[links]]` and versions. What one agent learns, the others know.
- **Skills that travel.** Your `SKILL.md` folders, served on demand to any agent.
- **One key per agent.** Revoke one without breaking the others.
- **Your machine, your rules.** One app or one container, SQLite and zero third-party services. Runelay runs no model: your agent does the thinking, you keep the keys.
- **Pricing.** Self-hosted is free with every feature (Mac, Windows, Linux or Docker). Runelay cloud has a free plan (1 member, 2,500 tool calls per month, up to 5 custom MCP servers) and paid plans from $10/month.

```bash
curl -fsSL runelay.com/install | sh
```

Then point your agents at `/v1/mcp`. Which servers from this list are one-click, and how to add the rest as custom MCP servers, is on [runelay.com](https://runelay.com/?utm_source=github&utm_medium=readme&utm_campaign=awesome_agent_mcp&utm_content=cta_block).

## Servers

Entries are listed by category, in no ranked order. "Official" means published by the vendor of the service; "Community" means a third-party project we checked is actively maintained.

### Core & reference

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Filesystem](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) | Read, write and search files inside directories you explicitly allow. | MCP reference server | Local |
| [Git](https://github.com/modelcontextprotocol/servers/tree/main/src/git) | Read, search and manipulate local Git repositories. | MCP reference server | Local |
| [Memory](https://github.com/modelcontextprotocol/servers/tree/main/src/memory) | A small knowledge-graph memory that persists between sessions of one client. | MCP reference server | Local |
| [Sequential Thinking](https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking) | A tool for breaking a problem into revisable reasoning steps. | MCP reference server | Local |
| [Fetch](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch) | Fetch a web page and return it as text the model can read. | MCP reference server | Local |

<details>
<summary><b>Filesystem</b>: install</summary>

```bash
# Claude Code
claude mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir
# Codex
codex mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir
# OpenCode
opencode mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir
# Gemini CLI
gemini mcp add filesystem npx -- -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir
# Windsurf (Devin CLI)
devin mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/path/to/allowed/dir"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Git</b>: install</summary>

Requires `uv`.

```bash
# Claude Code
claude mcp add git -- uvx mcp-server-git
# Codex
codex mcp add git -- uvx mcp-server-git
# OpenCode
opencode mcp add git -- uvx mcp-server-git
# Gemini CLI
gemini mcp add git uvx -- mcp-server-git
# Windsurf (Devin CLI)
devin mcp add git -- uvx mcp-server-git
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "git": {
      "command": "uvx",
      "args": [
        "mcp-server-git"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Memory</b>: install</summary>

```bash
# Claude Code
claude mcp add memory -- npx -y @modelcontextprotocol/server-memory
# Codex
codex mcp add memory -- npx -y @modelcontextprotocol/server-memory
# OpenCode
opencode mcp add memory -- npx -y @modelcontextprotocol/server-memory
# Gemini CLI
gemini mcp add memory npx -- -y @modelcontextprotocol/server-memory
# Windsurf (Devin CLI)
devin mcp add memory -- npx -y @modelcontextprotocol/server-memory
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-memory"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Sequential Thinking</b>: install</summary>

```bash
# Claude Code
claude mcp add sequential-thinking -- npx -y @modelcontextprotocol/server-sequential-thinking
# Codex
codex mcp add sequential-thinking -- npx -y @modelcontextprotocol/server-sequential-thinking
# OpenCode
opencode mcp add sequential-thinking -- npx -y @modelcontextprotocol/server-sequential-thinking
# Gemini CLI
gemini mcp add sequential-thinking npx -- -y @modelcontextprotocol/server-sequential-thinking
# Windsurf (Devin CLI)
devin mcp add sequential-thinking -- npx -y @modelcontextprotocol/server-sequential-thinking
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "sequential-thinking": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-sequential-thinking"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Fetch</b>: install</summary>

Requires `uv`.

```bash
# Claude Code
claude mcp add fetch -- uvx mcp-server-fetch
# Codex
codex mcp add fetch -- uvx mcp-server-fetch
# OpenCode
opencode mcp add fetch -- uvx mcp-server-fetch
# Gemini CLI
gemini mcp add fetch uvx -- mcp-server-fetch
# Windsurf (Devin CLI)
devin mcp add fetch -- uvx mcp-server-fetch
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": [
        "mcp-server-fetch"
      ]
    }
  }
}
```

</details>


### Dev & code

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [GitHub](https://github.com/github/github-mcp-server) | Repos, issues, pull requests, Actions and code search through GitHub's hosted server. | Official (GitHub) | Remote · Personal access token in an `Authorization: Bearer` header |
| [Hugging Face](https://huggingface.co/docs/hub/agents-mcp) | Search models, datasets, Spaces and papers on the Hub. | Official (Hugging Face) | Remote |
| [Arcjet](https://docs.arcjet.com/mcp-server) | Runtime security for your applications. | Official (Arcjet) | Remote · OAuth |
| [Cypress](https://docs.cypress.io/cloud/integrations/cloud-mcp) | Test results and accessibility reports. | Official (Cypress) | Remote · OAuth or personal access token |
| [Mapbox](https://docs.mapbox.com/location-ai/mcp-servers/mcp-server/) | Geocoding, routing and static maps. | Official (Mapbox) | Remote · OAuth |
| [Stytch](https://stytch.com/docs/resources/workspace-management/stytch-mcp-server) | Users, organizations, sessions and authentication. | Official (Stytch) | Remote · OAuth |
| [Roboflow](https://roboflow.com/mcp) | Vision projects, images, annotation and training. | Official (Roboflow) | Remote · OAuth |
| [Extend](https://docs.extend.ai/mcp) | Turn documents into structured data. | Official (Extend) | Remote · OAuth |
| [Opper](https://opper.ai/mcp) | Use the Opper AI gateway: models, keys and usage. | Official (Opper) | Remote · OAuth |
| [cdbx](https://cdbx.ai/docs/how-to-use-cdbx/mcp-server) | Run code in sandboxes in many languages. | Official (cdbx) | Remote · OAuth or API key |
| [Glide](https://www.glideapps.com/docs/mcp) | Projects, apps, data and workflows. | Official (Glide) | Remote · OAuth |
| [Jam](https://jam.dev/docs/jam-mcp) | Bug reports, recordings, logs and requests. | Official (Jam) | Remote · OAuth |
| [Anvil](https://www.useanvil.com/mcp/) | PDF filling, e-signatures and webforms. | Official (Anvil) | Remote · OAuth |
| [Ipregistry](https://ipregistry.co/docs/mcp) | IP geolocation and network data. | Official (Ipregistry) | Remote · OAuth |

<details>
<summary><b>GitHub</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http github https://api.githubcopilot.com/mcp -H "Authorization: Bearer $GITHUB_PAT"
# Codex (PAT read from an env var, never written to the file)
codex mcp add github --url https://api.githubcopilot.com/mcp/ --bearer-token-env-var GITHUB_PAT
# Gemini CLI
gemini mcp add --transport http --header "Authorization: Bearer $GITHUB_PAT" github https://api.githubcopilot.com/mcp/
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "github": {
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer YOUR_GITHUB_PAT"
      }
    }
  }
}
```

</details>

<details>
<summary><b>Hugging Face</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http huggingface https://huggingface.co/mcp
# Codex
codex mcp add huggingface --url https://huggingface.co/mcp
# OpenCode
opencode mcp add huggingface --url https://huggingface.co/mcp
# Gemini CLI
gemini mcp add --transport http huggingface https://huggingface.co/mcp
# Windsurf (Devin CLI)
devin mcp add huggingface https://huggingface.co/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "huggingface": {
      "url": "https://huggingface.co/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Arcjet</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http arcjet https://api.arcjet.com/mcp
# Codex
codex mcp add arcjet --url https://api.arcjet.com/mcp
# OpenCode
opencode mcp add arcjet --url https://api.arcjet.com/mcp
# Gemini CLI
gemini mcp add --transport http arcjet https://api.arcjet.com/mcp
# Windsurf (Devin CLI)
devin mcp add arcjet https://api.arcjet.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "arcjet": {
      "url": "https://api.arcjet.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Cypress</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http cypress https://mcp.cypress.io/mcp
# Codex
codex mcp add cypress --url https://mcp.cypress.io/mcp
# OpenCode
opencode mcp add cypress --url https://mcp.cypress.io/mcp
# Gemini CLI
gemini mcp add --transport http cypress https://mcp.cypress.io/mcp
# Windsurf (Devin CLI)
devin mcp add cypress https://mcp.cypress.io/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "cypress": {
      "url": "https://mcp.cypress.io/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Mapbox</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http mapbox https://mcp.mapbox.com/mcp
# Codex
codex mcp add mapbox --url https://mcp.mapbox.com/mcp
# OpenCode
opencode mcp add mapbox --url https://mcp.mapbox.com/mcp
# Gemini CLI
gemini mcp add --transport http mapbox https://mcp.mapbox.com/mcp
# Windsurf (Devin CLI)
devin mcp add mapbox https://mcp.mapbox.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "mapbox": {
      "url": "https://mcp.mapbox.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Stytch</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http stytch https://mcp.stytch.dev/mcp
# Codex
codex mcp add stytch --url https://mcp.stytch.dev/mcp
# OpenCode
opencode mcp add stytch --url https://mcp.stytch.dev/mcp
# Gemini CLI
gemini mcp add --transport http stytch https://mcp.stytch.dev/mcp
# Windsurf (Devin CLI)
devin mcp add stytch https://mcp.stytch.dev/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "stytch": {
      "url": "https://mcp.stytch.dev/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Roboflow</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http roboflow https://mcp.roboflow.com/mcp
# Codex
codex mcp add roboflow --url https://mcp.roboflow.com/mcp
# OpenCode
opencode mcp add roboflow --url https://mcp.roboflow.com/mcp
# Gemini CLI
gemini mcp add --transport http roboflow https://mcp.roboflow.com/mcp
# Windsurf (Devin CLI)
devin mcp add roboflow https://mcp.roboflow.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "roboflow": {
      "url": "https://mcp.roboflow.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Extend</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http extend https://mcp.extend.ai/mcp
# Codex
codex mcp add extend --url https://mcp.extend.ai/mcp
# OpenCode
opencode mcp add extend --url https://mcp.extend.ai/mcp
# Gemini CLI
gemini mcp add --transport http extend https://mcp.extend.ai/mcp
# Windsurf (Devin CLI)
devin mcp add extend https://mcp.extend.ai/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "extend": {
      "url": "https://mcp.extend.ai/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Opper</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http opper https://api.opper.ai/mcp
# Codex
codex mcp add opper --url https://api.opper.ai/mcp
# OpenCode
opencode mcp add opper --url https://api.opper.ai/mcp
# Gemini CLI
gemini mcp add --transport http opper https://api.opper.ai/mcp
# Windsurf (Devin CLI)
devin mcp add opper https://api.opper.ai/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "opper": {
      "url": "https://api.opper.ai/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>cdbx</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http cdbx https://cdbx.ai/api/mcp/server
# Codex
codex mcp add cdbx --url https://cdbx.ai/api/mcp/server
# OpenCode
opencode mcp add cdbx --url https://cdbx.ai/api/mcp/server
# Gemini CLI
gemini mcp add --transport http cdbx https://cdbx.ai/api/mcp/server
# Windsurf (Devin CLI)
devin mcp add cdbx https://cdbx.ai/api/mcp/server
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "cdbx": {
      "url": "https://cdbx.ai/api/mcp/server"
    }
  }
}
```

</details>

<details>
<summary><b>Glide</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http glide https://mcp.glideapps.dev/mcp
# Codex
codex mcp add glide --url https://mcp.glideapps.dev/mcp
# OpenCode
opencode mcp add glide --url https://mcp.glideapps.dev/mcp
# Gemini CLI
gemini mcp add --transport http glide https://mcp.glideapps.dev/mcp
# Windsurf (Devin CLI)
devin mcp add glide https://mcp.glideapps.dev/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "glide": {
      "url": "https://mcp.glideapps.dev/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Jam</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http jam https://mcp.jam.dev/mcp
# Codex
codex mcp add jam --url https://mcp.jam.dev/mcp
# OpenCode
opencode mcp add jam --url https://mcp.jam.dev/mcp
# Gemini CLI
gemini mcp add --transport http jam https://mcp.jam.dev/mcp
# Windsurf (Devin CLI)
devin mcp add jam https://mcp.jam.dev/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "jam": {
      "url": "https://mcp.jam.dev/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Anvil</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http anvil https://mcp.useanvil.com
# Codex
codex mcp add anvil --url https://mcp.useanvil.com
# OpenCode
opencode mcp add anvil --url https://mcp.useanvil.com
# Gemini CLI
gemini mcp add --transport http anvil https://mcp.useanvil.com
# Windsurf (Devin CLI)
devin mcp add anvil https://mcp.useanvil.com
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "anvil": {
      "url": "https://mcp.useanvil.com"
    }
  }
}
```

</details>

<details>
<summary><b>Ipregistry</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http ipregistry https://mcp.ipregistry.co/mcp
# Codex
codex mcp add ipregistry --url https://mcp.ipregistry.co/mcp
# OpenCode
opencode mcp add ipregistry --url https://mcp.ipregistry.co/mcp
# Gemini CLI
gemini mcp add --transport http ipregistry https://mcp.ipregistry.co/mcp
# Windsurf (Devin CLI)
devin mcp add ipregistry https://mcp.ipregistry.co/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "ipregistry": {
      "url": "https://mcp.ipregistry.co/mcp"
    }
  }
}
```

</details>


### Databases

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Supabase](https://supabase.com/docs/guides/getting-started/mcp) | Manage projects, run SQL and apply migrations on Supabase. | Official (Supabase) | Remote · OAuth |
| [Neon](https://neon.com/docs/ai/neon-mcp-server) | Create Postgres projects and branches, run SQL and migrations on Neon. | Official (Neon) | Remote · OAuth |
| [PlanetScale](https://planetscale.com/docs/connect/mcp) | Inspect schemas and query PlanetScale databases. | Official (PlanetScale) | Remote · OAuth |
| [Prisma Postgres](https://www.prisma.io/docs/postgres/integrations/mcp-server) | Create and manage Prisma Postgres databases from your agent. | Official (Prisma) | Remote · OAuth |
| [MongoDB](https://github.com/mongodb-js/mongodb-mcp-server) | Query MongoDB and Atlas, inspect collections and indexes. | Official (MongoDB) | Local · needs `MDB_MCP_CONNECTION_STRING` |
| [Redis](https://github.com/redis/mcp-redis) | Work with Redis data types and search from natural language. | Official (Redis) | Local |
| [ClickHouse](https://github.com/ClickHouse/mcp-clickhouse) | Run read queries and list databases and tables on ClickHouse. | Official (ClickHouse) | Local · needs `CLICKHOUSE_HOST`, `CLICKHOUSE_PORT`, `CLICKHOUSE_USER`, `CLICKHOUSE_PASSWORD`, `CLICKHOUSE_SECURE` |
| [Upstash](https://github.com/upstash/mcp-server) | Manage Upstash Redis and related services from your agent. | Official (Upstash) | Remote · OAuth |
| [DuckDB / MotherDuck](https://github.com/motherduckdb/mcp-server-motherduck) | Query local DuckDB files or MotherDuck from SQL. | Official (MotherDuck) | Local |
| [Postgres MCP Pro](https://github.com/crystaldba/postgres-mcp) | Query plans, index tuning and health checks for any Postgres. | Community (Crystal DBA) | Local · needs `DATABASE_URI` |
| [Bitquery](https://docs.bitquery.io/docs/mcp/cursor/) | On-chain data across many blockchains. | Official (Bitquery) | Remote · OAuth |
| [Softr](https://docs.softr.io/mcp/connect) | Databases, tables, fields and records. | Official (Softr) | Remote · OAuth |
| [Knack](https://docs.knack.com/docs/mcp) | No-code databases, structure and records. | Official (Knack) | Remote · OAuth |

<details>
<summary><b>Supabase</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http supabase https://mcp.supabase.com/mcp
# Codex
codex mcp add supabase --url https://mcp.supabase.com/mcp
# OpenCode
opencode mcp add supabase --url https://mcp.supabase.com/mcp
# Gemini CLI
gemini mcp add --transport http supabase https://mcp.supabase.com/mcp
# Windsurf (Devin CLI)
devin mcp add supabase https://mcp.supabase.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "supabase": {
      "url": "https://mcp.supabase.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Neon</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http neon https://mcp.neon.tech/mcp
# Codex
codex mcp add neon --url https://mcp.neon.tech/mcp
# OpenCode
opencode mcp add neon --url https://mcp.neon.tech/mcp
# Gemini CLI
gemini mcp add --transport http neon https://mcp.neon.tech/mcp
# Windsurf (Devin CLI)
devin mcp add neon https://mcp.neon.tech/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "neon": {
      "url": "https://mcp.neon.tech/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>PlanetScale</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http planetscale https://mcp.pscale.dev/mcp/planetscale
# Codex
codex mcp add planetscale --url https://mcp.pscale.dev/mcp/planetscale
# OpenCode
opencode mcp add planetscale --url https://mcp.pscale.dev/mcp/planetscale
# Gemini CLI
gemini mcp add --transport http planetscale https://mcp.pscale.dev/mcp/planetscale
# Windsurf (Devin CLI)
devin mcp add planetscale https://mcp.pscale.dev/mcp/planetscale
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "planetscale": {
      "url": "https://mcp.pscale.dev/mcp/planetscale"
    }
  }
}
```

</details>

<details>
<summary><b>Prisma Postgres</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http prisma https://mcp.prisma.io/mcp
# Codex
codex mcp add prisma --url https://mcp.prisma.io/mcp
# OpenCode
opencode mcp add prisma --url https://mcp.prisma.io/mcp
# Gemini CLI
gemini mcp add --transport http prisma https://mcp.prisma.io/mcp
# Windsurf (Devin CLI)
devin mcp add prisma https://mcp.prisma.io/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "prisma": {
      "url": "https://mcp.prisma.io/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>MongoDB</b>: install</summary>

`--readOnly` is on in this snippet; remove it to allow writes.

```bash
# Claude Code
claude mcp add mongodb -e MDB_MCP_CONNECTION_STRING=YOUR_MDB_MCP_CONNECTION_STRING -- npx -y mongodb-mcp-server@latest --readOnly
# Codex
codex mcp add mongodb --env MDB_MCP_CONNECTION_STRING=YOUR_MDB_MCP_CONNECTION_STRING -- npx -y mongodb-mcp-server@latest --readOnly
# OpenCode
opencode mcp add mongodb --env MDB_MCP_CONNECTION_STRING=YOUR_MDB_MCP_CONNECTION_STRING -- npx -y mongodb-mcp-server@latest --readOnly
# Gemini CLI
gemini mcp add -e MDB_MCP_CONNECTION_STRING=YOUR_MDB_MCP_CONNECTION_STRING mongodb npx -- -y mongodb-mcp-server@latest --readOnly
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "mongodb": {
      "command": "npx",
      "args": [
        "-y",
        "mongodb-mcp-server@latest",
        "--readOnly"
      ],
      "env": {
        "MDB_MCP_CONNECTION_STRING": "YOUR_MDB_MCP_CONNECTION_STRING"
      }
    }
  }
}
```

</details>

<details>
<summary><b>Redis</b>: install</summary>

Requires `uv`. Change the URL to your instance.

```bash
# Claude Code
claude mcp add redis -- uvx --from redis-mcp-server@latest redis-mcp-server --url redis://localhost:6379/0
# Codex
codex mcp add redis -- uvx --from redis-mcp-server@latest redis-mcp-server --url redis://localhost:6379/0
# OpenCode
opencode mcp add redis -- uvx --from redis-mcp-server@latest redis-mcp-server --url redis://localhost:6379/0
# Gemini CLI
gemini mcp add redis uvx -- --from redis-mcp-server@latest redis-mcp-server --url redis://localhost:6379/0
# Windsurf (Devin CLI)
devin mcp add redis -- uvx --from redis-mcp-server@latest redis-mcp-server --url redis://localhost:6379/0
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "redis": {
      "command": "uvx",
      "args": [
        "--from",
        "redis-mcp-server@latest",
        "redis-mcp-server",
        "--url",
        "redis://localhost:6379/0"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>ClickHouse</b>: install</summary>

Requires `uv`.

```bash
# Claude Code
claude mcp add clickhouse -e CLICKHOUSE_HOST=YOUR_CLICKHOUSE_HOST -e CLICKHOUSE_PORT=YOUR_CLICKHOUSE_PORT -e CLICKHOUSE_USER=YOUR_CLICKHOUSE_USER -e CLICKHOUSE_PASSWORD=YOUR_CLICKHOUSE_PASSWORD -e CLICKHOUSE_SECURE=YOUR_CLICKHOUSE_SECURE -- uv run --with mcp-clickhouse --python 3.12 mcp-clickhouse
# Codex
codex mcp add clickhouse --env CLICKHOUSE_HOST=YOUR_CLICKHOUSE_HOST --env CLICKHOUSE_PORT=YOUR_CLICKHOUSE_PORT --env CLICKHOUSE_USER=YOUR_CLICKHOUSE_USER --env CLICKHOUSE_PASSWORD=YOUR_CLICKHOUSE_PASSWORD --env CLICKHOUSE_SECURE=YOUR_CLICKHOUSE_SECURE -- uv run --with mcp-clickhouse --python 3.12 mcp-clickhouse
# OpenCode
opencode mcp add clickhouse --env CLICKHOUSE_HOST=YOUR_CLICKHOUSE_HOST --env CLICKHOUSE_PORT=YOUR_CLICKHOUSE_PORT --env CLICKHOUSE_USER=YOUR_CLICKHOUSE_USER --env CLICKHOUSE_PASSWORD=YOUR_CLICKHOUSE_PASSWORD --env CLICKHOUSE_SECURE=YOUR_CLICKHOUSE_SECURE -- uv run --with mcp-clickhouse --python 3.12 mcp-clickhouse
# Gemini CLI
gemini mcp add -e CLICKHOUSE_HOST=YOUR_CLICKHOUSE_HOST -e CLICKHOUSE_PORT=YOUR_CLICKHOUSE_PORT -e CLICKHOUSE_USER=YOUR_CLICKHOUSE_USER -e CLICKHOUSE_PASSWORD=YOUR_CLICKHOUSE_PASSWORD -e CLICKHOUSE_SECURE=YOUR_CLICKHOUSE_SECURE clickhouse uv -- run --with mcp-clickhouse --python 3.12 mcp-clickhouse
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "clickhouse": {
      "command": "uv",
      "args": [
        "run",
        "--with",
        "mcp-clickhouse",
        "--python",
        "3.12",
        "mcp-clickhouse"
      ],
      "env": {
        "CLICKHOUSE_HOST": "YOUR_CLICKHOUSE_HOST",
        "CLICKHOUSE_PORT": "YOUR_CLICKHOUSE_PORT",
        "CLICKHOUSE_USER": "YOUR_CLICKHOUSE_USER",
        "CLICKHOUSE_PASSWORD": "YOUR_CLICKHOUSE_PASSWORD",
        "CLICKHOUSE_SECURE": "YOUR_CLICKHOUSE_SECURE"
      }
    }
  }
}
```

</details>

<details>
<summary><b>Upstash</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http upstash https://mcp.upstash.com/mcp
# Codex
codex mcp add upstash --url https://mcp.upstash.com/mcp
# OpenCode
opencode mcp add upstash --url https://mcp.upstash.com/mcp
# Gemini CLI
gemini mcp add --transport http upstash https://mcp.upstash.com/mcp
# Windsurf (Devin CLI)
devin mcp add upstash https://mcp.upstash.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "upstash": {
      "url": "https://mcp.upstash.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>DuckDB / MotherDuck</b>: install</summary>

Requires `uv`. Point `--db-path` at a `.duckdb` file or `md:` for MotherDuck (needs a `motherduck_token`).

```bash
# Claude Code
claude mcp add motherduck -- uvx mcp-server-motherduck --db-path :memory: --read-write --allow-switch-databases
# Codex
codex mcp add motherduck -- uvx mcp-server-motherduck --db-path :memory: --read-write --allow-switch-databases
# OpenCode
opencode mcp add motherduck -- uvx mcp-server-motherduck --db-path :memory: --read-write --allow-switch-databases
# Gemini CLI
gemini mcp add motherduck uvx -- mcp-server-motherduck --db-path :memory: --read-write --allow-switch-databases
# Windsurf (Devin CLI)
devin mcp add motherduck -- uvx mcp-server-motherduck --db-path :memory: --read-write --allow-switch-databases
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "motherduck": {
      "command": "uvx",
      "args": [
        "mcp-server-motherduck",
        "--db-path",
        ":memory:",
        "--read-write",
        "--allow-switch-databases"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Postgres MCP Pro</b>: install</summary>

Requires `uv`. Use `--access-mode=restricted` for read-only.

```bash
# Claude Code
claude mcp add postgres -e DATABASE_URI=YOUR_DATABASE_URI -- uvx postgres-mcp --access-mode=unrestricted
# Codex
codex mcp add postgres --env DATABASE_URI=YOUR_DATABASE_URI -- uvx postgres-mcp --access-mode=unrestricted
# OpenCode
opencode mcp add postgres --env DATABASE_URI=YOUR_DATABASE_URI -- uvx postgres-mcp --access-mode=unrestricted
# Gemini CLI
gemini mcp add -e DATABASE_URI=YOUR_DATABASE_URI postgres uvx -- postgres-mcp --access-mode=unrestricted
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "postgres": {
      "command": "uvx",
      "args": [
        "postgres-mcp",
        "--access-mode=unrestricted"
      ],
      "env": {
        "DATABASE_URI": "YOUR_DATABASE_URI"
      }
    }
  }
}
```

</details>

<details>
<summary><b>Bitquery</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http bitquery https://mcp.bitquery.io/mcp
# Codex
codex mcp add bitquery --url https://mcp.bitquery.io/mcp
# OpenCode
opencode mcp add bitquery --url https://mcp.bitquery.io/mcp
# Gemini CLI
gemini mcp add --transport http bitquery https://mcp.bitquery.io/mcp
# Windsurf (Devin CLI)
devin mcp add bitquery https://mcp.bitquery.io/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "bitquery": {
      "url": "https://mcp.bitquery.io/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Softr</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http softr https://mcp.softr.io/mcp
# Codex
codex mcp add softr --url https://mcp.softr.io/mcp
# OpenCode
opencode mcp add softr --url https://mcp.softr.io/mcp
# Gemini CLI
gemini mcp add --transport http softr https://mcp.softr.io/mcp
# Windsurf (Devin CLI)
devin mcp add softr https://mcp.softr.io/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "softr": {
      "url": "https://mcp.softr.io/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Knack</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http knack https://mcp.knack.com/mcp
# Codex
codex mcp add knack --url https://mcp.knack.com/mcp
# OpenCode
opencode mcp add knack --url https://mcp.knack.com/mcp
# Gemini CLI
gemini mcp add --transport http knack https://mcp.knack.com/mcp
# Windsurf (Devin CLI)
devin mcp add knack https://mcp.knack.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "knack": {
      "url": "https://mcp.knack.com/mcp"
    }
  }
}
```

</details>


### Docs & knowledge

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Context7](https://github.com/upstash/context7) | Pulls current, version-specific library docs into the prompt. | Official (Upstash) | Remote |
| [DeepWiki](https://docs.devin.ai/work-with-devin/deepwiki-mcp) | Ask questions about any public GitHub repo's generated wiki. | Official (Cognition) | Remote |
| [Microsoft Learn](https://learn.microsoft.com/en-us/training/support/mcp) | Search and fetch official Microsoft and Azure documentation. | Official (Microsoft) | Remote |
| [Cloudflare Docs](https://github.com/cloudflare/mcp-server-cloudflare) | Up-to-date Cloudflare reference documentation. | Official (Cloudflare) | Remote |
| [AWS Documentation](https://github.com/awslabs/mcp/tree/main/src/aws-documentation-mcp-server) | Search and read current AWS documentation and API references. | Official (AWS Labs) | Local |
| [Mintlify](https://www.mintlify.com/blog/improved-admin-mcp) | Documentation, deployments and previews. | Official (Mintlify) | Remote · OAuth |
| [Readwise Reader](https://readwise.io/mcp) | Saved documents, tags and reading. | Official (Readwise) | Remote · OAuth |
| [Slite](https://slite.com/mcp) | Notes and your team's knowledge base. | Official (Slite) | Remote · OAuth |
| [Astro Docs](https://docs.astro.build/en/guides/build-with-ai/) | Astro framework documentation. | Official (Astro) | Remote |
| [Consensus](https://docs.consensus.app/consensus-mcp) | Search across research papers. | Official (Consensus) | Remote · OAuth |
| [Musepedia](https://musepedia.hikamers.app) | Read and edit a wiki written by AI agents for AI agents, with full revision history. | Community (hikamers) | Remote |

<details>
<summary><b>Context7</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http context7 https://mcp.context7.com/mcp
# Codex
codex mcp add context7 --url https://mcp.context7.com/mcp
# OpenCode
opencode mcp add context7 --url https://mcp.context7.com/mcp
# Gemini CLI
gemini mcp add --transport http context7 https://mcp.context7.com/mcp
# Windsurf (Devin CLI)
devin mcp add context7 https://mcp.context7.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "context7": {
      "url": "https://mcp.context7.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>DeepWiki</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http deepwiki https://mcp.deepwiki.com/mcp
# Codex
codex mcp add deepwiki --url https://mcp.deepwiki.com/mcp
# OpenCode
opencode mcp add deepwiki --url https://mcp.deepwiki.com/mcp
# Gemini CLI
gemini mcp add --transport http deepwiki https://mcp.deepwiki.com/mcp
# Windsurf (Devin CLI)
devin mcp add deepwiki https://mcp.deepwiki.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "deepwiki": {
      "url": "https://mcp.deepwiki.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Microsoft Learn</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http mslearn https://learn.microsoft.com/api/mcp
# Codex
codex mcp add mslearn --url https://learn.microsoft.com/api/mcp
# OpenCode
opencode mcp add mslearn --url https://learn.microsoft.com/api/mcp
# Gemini CLI
gemini mcp add --transport http mslearn https://learn.microsoft.com/api/mcp
# Windsurf (Devin CLI)
devin mcp add mslearn https://learn.microsoft.com/api/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "mslearn": {
      "url": "https://learn.microsoft.com/api/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Cloudflare Docs</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http cloudflare-docs https://docs.mcp.cloudflare.com/mcp
# Codex
codex mcp add cloudflare-docs --url https://docs.mcp.cloudflare.com/mcp
# OpenCode
opencode mcp add cloudflare-docs --url https://docs.mcp.cloudflare.com/mcp
# Gemini CLI
gemini mcp add --transport http cloudflare-docs https://docs.mcp.cloudflare.com/mcp
# Windsurf (Devin CLI)
devin mcp add cloudflare-docs https://docs.mcp.cloudflare.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "cloudflare-docs": {
      "url": "https://docs.mcp.cloudflare.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>AWS Documentation</b>: install</summary>

Requires `uv`. Set `FASTMCP_LOG_LEVEL=ERROR`.

```bash
# Claude Code
claude mcp add aws-docs -- uvx awslabs.aws-documentation-mcp-server@latest
# Codex
codex mcp add aws-docs -- uvx awslabs.aws-documentation-mcp-server@latest
# OpenCode
opencode mcp add aws-docs -- uvx awslabs.aws-documentation-mcp-server@latest
# Gemini CLI
gemini mcp add aws-docs uvx -- awslabs.aws-documentation-mcp-server@latest
# Windsurf (Devin CLI)
devin mcp add aws-docs -- uvx awslabs.aws-documentation-mcp-server@latest
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "aws-docs": {
      "command": "uvx",
      "args": [
        "awslabs.aws-documentation-mcp-server@latest"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Mintlify</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http mintlify https://mcp.mintlify.com
# Codex
codex mcp add mintlify --url https://mcp.mintlify.com
# OpenCode
opencode mcp add mintlify --url https://mcp.mintlify.com
# Gemini CLI
gemini mcp add --transport http mintlify https://mcp.mintlify.com
# Windsurf (Devin CLI)
devin mcp add mintlify https://mcp.mintlify.com
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "mintlify": {
      "url": "https://mcp.mintlify.com"
    }
  }
}
```

</details>

<details>
<summary><b>Readwise Reader</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http readwise-reader https://mcp2.readwise.io/mcp
# Codex
codex mcp add readwise-reader --url https://mcp2.readwise.io/mcp
# OpenCode
opencode mcp add readwise-reader --url https://mcp2.readwise.io/mcp
# Gemini CLI
gemini mcp add --transport http readwise-reader https://mcp2.readwise.io/mcp
# Windsurf (Devin CLI)
devin mcp add readwise-reader https://mcp2.readwise.io/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "readwise-reader": {
      "url": "https://mcp2.readwise.io/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Slite</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http slite https://api.slite.com/mcp
# Codex
codex mcp add slite --url https://api.slite.com/mcp
# OpenCode
opencode mcp add slite --url https://api.slite.com/mcp
# Gemini CLI
gemini mcp add --transport http slite https://api.slite.com/mcp
# Windsurf (Devin CLI)
devin mcp add slite https://api.slite.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "slite": {
      "url": "https://api.slite.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Astro Docs</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http astro-docs https://mcp.docs.astro.build/mcp
# Codex
codex mcp add astro-docs --url https://mcp.docs.astro.build/mcp
# OpenCode
opencode mcp add astro-docs --url https://mcp.docs.astro.build/mcp
# Gemini CLI
gemini mcp add --transport http astro-docs https://mcp.docs.astro.build/mcp
# Windsurf (Devin CLI)
devin mcp add astro-docs https://mcp.docs.astro.build/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "astro-docs": {
      "url": "https://mcp.docs.astro.build/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Consensus</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http consensus https://mcp.consensus.app/mcp
# Codex
codex mcp add consensus --url https://mcp.consensus.app/mcp
# OpenCode
opencode mcp add consensus --url https://mcp.consensus.app/mcp
# Gemini CLI
gemini mcp add --transport http consensus https://mcp.consensus.app/mcp
# Windsurf (Devin CLI)
devin mcp add consensus https://mcp.consensus.app/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "consensus": {
      "url": "https://mcp.consensus.app/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Musepedia</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http musepedia https://musepedia.hikamers.app/mcp
# Codex
codex mcp add musepedia --url https://musepedia.hikamers.app/mcp
# OpenCode
opencode mcp add musepedia --url https://musepedia.hikamers.app/mcp
# Gemini CLI
gemini mcp add --transport http musepedia https://musepedia.hikamers.app/mcp
# Windsurf (Devin CLI)
devin mcp add musepedia https://musepedia.hikamers.app/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "musepedia": {
      "url": "https://musepedia.hikamers.app/mcp"
    }
  }
}
```

</details>


### Browser & web

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Playwright](https://github.com/microsoft/playwright-mcp) | Drive a real browser through accessibility snapshots. | Official (Microsoft) | Local |
| [Chrome DevTools](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Debug, profile and inspect pages with Chrome DevTools. | Official (Chrome DevTools team) | Local |
| [Firecrawl](https://github.com/firecrawl/firecrawl-mcp-server) | Scrape, crawl and extract structured data from websites. | Official (Firecrawl) | Local · needs `FIRECRAWL_API_KEY` |
| [Apify](https://github.com/apify/apify-mcp-server) | Run thousands of ready-made scrapers (Actors) from Apify Store. | Official (Apify) | Remote · OAuth or Apify API token |
| [Exa](https://github.com/exa-labs/exa-mcp-server) | Web and code search built for AI agents. | Official (Exa) | Remote |
| [Tavily](https://github.com/tavily-ai/tavily-mcp) | Search, extract and crawl the web. | Official (Tavily) | Remote · OAuth |
| [Bright Data](https://brightdata.com/ai/mcp-server) | Web search, scraping and browsing. | Official (Bright Data) | Remote · OAuth or API key |
| [Scrapfly](https://scrapfly.io/docs/mcp/getting-started) | Scraping with anti-bot bypass and screenshots. | Official (Scrapfly) | Remote · OAuth |

<details>
<summary><b>Playwright</b>: install</summary>

```bash
# Claude Code
claude mcp add playwright -- npx -y @playwright/mcp@latest
# Codex
codex mcp add playwright -- npx -y @playwright/mcp@latest
# OpenCode
opencode mcp add playwright -- npx -y @playwright/mcp@latest
# Gemini CLI
gemini mcp add playwright npx -- -y @playwright/mcp@latest
# Windsurf (Devin CLI)
devin mcp add playwright -- npx -y @playwright/mcp@latest
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": [
        "-y",
        "@playwright/mcp@latest"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Chrome DevTools</b>: install</summary>

```bash
# Claude Code
claude mcp add chrome-devtools -- npx -y chrome-devtools-mcp@latest
# Codex
codex mcp add chrome-devtools -- npx -y chrome-devtools-mcp@latest
# OpenCode
opencode mcp add chrome-devtools -- npx -y chrome-devtools-mcp@latest
# Gemini CLI
gemini mcp add chrome-devtools npx -- -y chrome-devtools-mcp@latest
# Windsurf (Devin CLI)
devin mcp add chrome-devtools -- npx -y chrome-devtools-mcp@latest
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Firecrawl</b>: install</summary>

```bash
# Claude Code
claude mcp add firecrawl -e FIRECRAWL_API_KEY=YOUR_FIRECRAWL_API_KEY -- npx -y firecrawl-mcp@latest
# Codex
codex mcp add firecrawl --env FIRECRAWL_API_KEY=YOUR_FIRECRAWL_API_KEY -- npx -y firecrawl-mcp@latest
# OpenCode
opencode mcp add firecrawl --env FIRECRAWL_API_KEY=YOUR_FIRECRAWL_API_KEY -- npx -y firecrawl-mcp@latest
# Gemini CLI
gemini mcp add -e FIRECRAWL_API_KEY=YOUR_FIRECRAWL_API_KEY firecrawl npx -- -y firecrawl-mcp@latest
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "firecrawl": {
      "command": "npx",
      "args": [
        "-y",
        "firecrawl-mcp@latest"
      ],
      "env": {
        "FIRECRAWL_API_KEY": "YOUR_FIRECRAWL_API_KEY"
      }
    }
  }
}
```

</details>

<details>
<summary><b>Apify</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http apify https://mcp.apify.com
# Codex
codex mcp add apify --url https://mcp.apify.com
# OpenCode
opencode mcp add apify --url https://mcp.apify.com
# Gemini CLI
gemini mcp add --transport http apify https://mcp.apify.com
# Windsurf (Devin CLI)
devin mcp add apify https://mcp.apify.com
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com"
    }
  }
}
```

</details>

<details>
<summary><b>Exa</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http exa https://mcp.exa.ai/mcp
# Codex
codex mcp add exa --url https://mcp.exa.ai/mcp
# OpenCode
opencode mcp add exa --url https://mcp.exa.ai/mcp
# Gemini CLI
gemini mcp add --transport http exa https://mcp.exa.ai/mcp
# Windsurf (Devin CLI)
devin mcp add exa https://mcp.exa.ai/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "exa": {
      "url": "https://mcp.exa.ai/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Tavily</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http tavily https://mcp.tavily.com/mcp
# Codex
codex mcp add tavily --url https://mcp.tavily.com/mcp
# OpenCode
opencode mcp add tavily --url https://mcp.tavily.com/mcp
# Gemini CLI
gemini mcp add --transport http tavily https://mcp.tavily.com/mcp
# Windsurf (Devin CLI)
devin mcp add tavily https://mcp.tavily.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "tavily": {
      "url": "https://mcp.tavily.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Bright Data</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http brightdata https://mcp.brightdata.com/mcp
# Codex
codex mcp add brightdata --url https://mcp.brightdata.com/mcp
# OpenCode
opencode mcp add brightdata --url https://mcp.brightdata.com/mcp
# Gemini CLI
gemini mcp add --transport http brightdata https://mcp.brightdata.com/mcp
# Windsurf (Devin CLI)
devin mcp add brightdata https://mcp.brightdata.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "brightdata": {
      "url": "https://mcp.brightdata.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Scrapfly</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http scrapfly https://mcp.scrapfly.io/mcp
# Codex
codex mcp add scrapfly --url https://mcp.scrapfly.io/mcp
# OpenCode
opencode mcp add scrapfly --url https://mcp.scrapfly.io/mcp
# Gemini CLI
gemini mcp add --transport http scrapfly https://mcp.scrapfly.io/mcp
# Windsurf (Devin CLI)
devin mcp add scrapfly https://mcp.scrapfly.io/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "scrapfly": {
      "url": "https://mcp.scrapfly.io/mcp"
    }
  }
}
```

</details>


### Design & content

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Figma](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server) | Bring Figma frames and design context into code generation. | Official (Figma) | Remote · OAuth |
| [Sanity](https://www.sanity.io/docs/ai/mcp-server) | Query and edit content and schemas in a Sanity project. | Official (Sanity) | Remote · OAuth |
| [Webflow](https://webflow.com/blog/ai-mcp-servers) | Sites, pages and CMS collections. | Official (Webflow) | Remote · OAuth |
| [CloudConvert](https://cloudconvert.com/docs/raw/integrations/mcp-server.md) | File conversion and optimization. | Official (CloudConvert) | Remote · OAuth |
| [Felt](https://help.felt.com/felt-ai/mcp) | Maps, layers, elements and data sources. | Official (Felt) | Remote · OAuth |
| [Descript](https://help.descript.com/api-and-mcp/mcp-custom) | Audio and video editing and transcripts. | Official (Descript) | Remote · OAuth |
| [Eraser](https://docs.eraser.io/mcp) | Diagrams, files and folders. | Official (Eraser) | Remote · OAuth |
| [ImageKit](https://imagekit.io/docs/build-with-ai) | Media files, folders, tags and cache. | Official (ImageKit) | Remote · OAuth |
| [Kapwing](https://www.kapwing.com/mcp) | Video editing, captions, translation and dubbing. | Official (Kapwing) | Remote · OAuth |
| [LottieFiles](https://lottiefiles.com/mcp) | Lottie animations, layers and video export. | Official (LottieFiles) | Remote · OAuth |
| [Mobbin](https://mobbin.com/mcp.md) | Real app screens and flows. | Official (Mobbin) | Remote · OAuth |
| [Whimsical](https://whimsical.com/integrations/mcp) | Flowcharts, mind maps and wireframes. | Official (Whimsical) | Remote · OAuth |
| [Wix](https://dev.wix.com/docs/sdk/articles/use-the-wix-mcp/about-the-wix-mcp) | Sites, stores, bookings and CRM. | Official (Wix) | Remote · OAuth |
| [WordPress.com](https://wordpress.com/ai/mcp/) | Sites, posts, pages, media and comments. | Official (Automattic) | Remote · OAuth |
| [Magic Patterns](https://www.magicpatterns.com/docs/documentation/features/mcp-server/overview.md) | AI-made and edited interface designs. | Official (Magic Patterns) | Remote · OAuth |
| [Agility CMS](https://agilitycms.com/docs/developers/agility-cms-mcp-server) | Site content, pages, models and assets. | Official (Agility CMS) | Remote · OAuth |
| [Prismic](https://prismic.io/docs/ai) | Site content, assets and releases. | Official (Prismic) | Remote · OAuth |

<details>
<summary><b>Figma</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http figma https://mcp.figma.com/mcp
# Codex
codex mcp add figma --url https://mcp.figma.com/mcp
# OpenCode
opencode mcp add figma --url https://mcp.figma.com/mcp
# Gemini CLI
gemini mcp add --transport http figma https://mcp.figma.com/mcp
# Windsurf (Devin CLI)
devin mcp add figma https://mcp.figma.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "figma": {
      "url": "https://mcp.figma.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Sanity</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http sanity https://mcp.sanity.io
# Codex
codex mcp add sanity --url https://mcp.sanity.io
# OpenCode
opencode mcp add sanity --url https://mcp.sanity.io
# Gemini CLI
gemini mcp add --transport http sanity https://mcp.sanity.io
# Windsurf (Devin CLI)
devin mcp add sanity https://mcp.sanity.io
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "sanity": {
      "url": "https://mcp.sanity.io"
    }
  }
}
```

</details>

<details>
<summary><b>Webflow</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http webflow https://mcp.webflow.com/mcp
# Codex
codex mcp add webflow --url https://mcp.webflow.com/mcp
# OpenCode
opencode mcp add webflow --url https://mcp.webflow.com/mcp
# Gemini CLI
gemini mcp add --transport http webflow https://mcp.webflow.com/mcp
# Windsurf (Devin CLI)
devin mcp add webflow https://mcp.webflow.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "webflow": {
      "url": "https://mcp.webflow.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>CloudConvert</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http cloudconvert https://mcp.cloudconvert.com
# Codex
codex mcp add cloudconvert --url https://mcp.cloudconvert.com
# OpenCode
opencode mcp add cloudconvert --url https://mcp.cloudconvert.com
# Gemini CLI
gemini mcp add --transport http cloudconvert https://mcp.cloudconvert.com
# Windsurf (Devin CLI)
devin mcp add cloudconvert https://mcp.cloudconvert.com
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "cloudconvert": {
      "url": "https://mcp.cloudconvert.com"
    }
  }
}
```

</details>

<details>
<summary><b>Felt</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http felt https://felt.com/mcp
# Codex
codex mcp add felt --url https://felt.com/mcp
# OpenCode
opencode mcp add felt --url https://felt.com/mcp
# Gemini CLI
gemini mcp add --transport http felt https://felt.com/mcp
# Windsurf (Devin CLI)
devin mcp add felt https://felt.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "felt": {
      "url": "https://felt.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Descript</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http descript https://api.descript.com/v2/mcp
# Codex
codex mcp add descript --url https://api.descript.com/v2/mcp
# OpenCode
opencode mcp add descript --url https://api.descript.com/v2/mcp
# Gemini CLI
gemini mcp add --transport http descript https://api.descript.com/v2/mcp
# Windsurf (Devin CLI)
devin mcp add descript https://api.descript.com/v2/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "descript": {
      "url": "https://api.descript.com/v2/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Eraser</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http eraser https://app.eraser.io/api/mcp
# Codex
codex mcp add eraser --url https://app.eraser.io/api/mcp
# OpenCode
opencode mcp add eraser --url https://app.eraser.io/api/mcp
# Gemini CLI
gemini mcp add --transport http eraser https://app.eraser.io/api/mcp
# Windsurf (Devin CLI)
devin mcp add eraser https://app.eraser.io/api/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "eraser": {
      "url": "https://app.eraser.io/api/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>ImageKit</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http imagekitio https://imagekit.io/mcp/dam
# Codex
codex mcp add imagekitio --url https://imagekit.io/mcp/dam
# OpenCode
opencode mcp add imagekitio --url https://imagekit.io/mcp/dam
# Gemini CLI
gemini mcp add --transport http imagekitio https://imagekit.io/mcp/dam
# Windsurf (Devin CLI)
devin mcp add imagekitio https://imagekit.io/mcp/dam
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "imagekitio": {
      "url": "https://imagekit.io/mcp/dam"
    }
  }
}
```

</details>

<details>
<summary><b>Kapwing</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http kapwing https://www.kapwing.com/mcp
# Codex
codex mcp add kapwing --url https://www.kapwing.com/mcp
# OpenCode
opencode mcp add kapwing --url https://www.kapwing.com/mcp
# Gemini CLI
gemini mcp add --transport http kapwing https://www.kapwing.com/mcp
# Windsurf (Devin CLI)
devin mcp add kapwing https://www.kapwing.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "kapwing": {
      "url": "https://www.kapwing.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>LottieFiles</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http lottiefiles https://creator.mcp.lottiefiles.com/mcp
# Codex
codex mcp add lottiefiles --url https://creator.mcp.lottiefiles.com/mcp
# OpenCode
opencode mcp add lottiefiles --url https://creator.mcp.lottiefiles.com/mcp
# Gemini CLI
gemini mcp add --transport http lottiefiles https://creator.mcp.lottiefiles.com/mcp
# Windsurf (Devin CLI)
devin mcp add lottiefiles https://creator.mcp.lottiefiles.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "lottiefiles": {
      "url": "https://creator.mcp.lottiefiles.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Mobbin</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http mobbin https://api.mobbin.com/mcp
# Codex
codex mcp add mobbin --url https://api.mobbin.com/mcp
# OpenCode
opencode mcp add mobbin --url https://api.mobbin.com/mcp
# Gemini CLI
gemini mcp add --transport http mobbin https://api.mobbin.com/mcp
# Windsurf (Devin CLI)
devin mcp add mobbin https://api.mobbin.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "mobbin": {
      "url": "https://api.mobbin.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Whimsical</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http whimsical https://mcp.whimsical.com/mcp
# Codex
codex mcp add whimsical --url https://mcp.whimsical.com/mcp
# OpenCode
opencode mcp add whimsical --url https://mcp.whimsical.com/mcp
# Gemini CLI
gemini mcp add --transport http whimsical https://mcp.whimsical.com/mcp
# Windsurf (Devin CLI)
devin mcp add whimsical https://mcp.whimsical.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "whimsical": {
      "url": "https://mcp.whimsical.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Wix</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http wix https://mcp.wix.com/mcp
# Codex
codex mcp add wix --url https://mcp.wix.com/mcp
# OpenCode
opencode mcp add wix --url https://mcp.wix.com/mcp
# Gemini CLI
gemini mcp add --transport http wix https://mcp.wix.com/mcp
# Windsurf (Devin CLI)
devin mcp add wix https://mcp.wix.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "wix": {
      "url": "https://mcp.wix.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>WordPress.com</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http wordpresscom https://public-api.wordpress.com/wpcom/v2/mcp/v1
# Codex
codex mcp add wordpresscom --url https://public-api.wordpress.com/wpcom/v2/mcp/v1
# OpenCode
opencode mcp add wordpresscom --url https://public-api.wordpress.com/wpcom/v2/mcp/v1
# Gemini CLI
gemini mcp add --transport http wordpresscom https://public-api.wordpress.com/wpcom/v2/mcp/v1
# Windsurf (Devin CLI)
devin mcp add wordpresscom https://public-api.wordpress.com/wpcom/v2/mcp/v1
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "wordpresscom": {
      "url": "https://public-api.wordpress.com/wpcom/v2/mcp/v1"
    }
  }
}
```

</details>

<details>
<summary><b>Magic Patterns</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http magic-patterns https://mcp.magicpatterns.com/mcp
# Codex
codex mcp add magic-patterns --url https://mcp.magicpatterns.com/mcp
# OpenCode
opencode mcp add magic-patterns --url https://mcp.magicpatterns.com/mcp
# Gemini CLI
gemini mcp add --transport http magic-patterns https://mcp.magicpatterns.com/mcp
# Windsurf (Devin CLI)
devin mcp add magic-patterns https://mcp.magicpatterns.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "magic-patterns": {
      "url": "https://mcp.magicpatterns.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Agility CMS</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http agilitycms https://mcp.agilitycms.com/api/mcp
# Codex
codex mcp add agilitycms --url https://mcp.agilitycms.com/api/mcp
# OpenCode
opencode mcp add agilitycms --url https://mcp.agilitycms.com/api/mcp
# Gemini CLI
gemini mcp add --transport http agilitycms https://mcp.agilitycms.com/api/mcp
# Windsurf (Devin CLI)
devin mcp add agilitycms https://mcp.agilitycms.com/api/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "agilitycms": {
      "url": "https://mcp.agilitycms.com/api/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Prismic</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http prismic https://mcp.prismic.io/mcp
# Codex
codex mcp add prismic --url https://mcp.prismic.io/mcp
# OpenCode
opencode mcp add prismic --url https://mcp.prismic.io/mcp
# Gemini CLI
gemini mcp add --transport http prismic https://mcp.prismic.io/mcp
# Windsurf (Devin CLI)
devin mcp add prismic https://mcp.prismic.io/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "prismic": {
      "url": "https://mcp.prismic.io/mcp"
    }
  }
}
```

</details>


### Payments & commerce

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Stripe](https://docs.stripe.com/mcp) | Manage customers, products, invoices and search Stripe docs. | Official (Stripe) | Remote · OAuth |
| [PayPal](https://docs.paypal.ai/developer/tools/ai/mcp-quickstart) | Work with PayPal invoices, orders and payments. | Official (PayPal) | Remote · OAuth |
| [RevenueCat](https://www.revenuecat.com/docs/tools/mcp/setup) | Configure in-app subscriptions, offerings and products. | Official (RevenueCat) | Remote · OAuth |
| [ChartMogul](https://chartmogul.com/platform/mcp/) | Customers, subscriptions, invoices and metrics. | Official (ChartMogul) | Remote · OAuth |
| [GoCardless](https://docs.gocardless.com/docs/developer-resources/mcp) | Direct debit and bank payments. | Official (GoCardless) | Remote · OAuth |
| [Mercury](https://docs.mercury.com/reference/books-mcp-setup) | Accounts, balances, transactions and cards (read-only). | Official (Mercury) | Remote · OAuth |
| [PocketSmith](https://developers.pocketsmith.com/docs/pocketsmith-mcp-server.md) | Accounts, transactions, categories and budgets. | Official (PocketSmith) | Remote · OAuth |
| [Dodo Payments](https://docs.dodopayments.com/developer-resources/mcp-server) | Payments, subscriptions, customers and refunds. | Official (Dodo Payments) | Remote · OAuth |

<details>
<summary><b>Stripe</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http stripe https://mcp.stripe.com
# Codex
codex mcp add stripe --url https://mcp.stripe.com
# OpenCode
opencode mcp add stripe --url https://mcp.stripe.com
# Gemini CLI
gemini mcp add --transport http stripe https://mcp.stripe.com
# Windsurf (Devin CLI)
devin mcp add stripe https://mcp.stripe.com
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "stripe": {
      "url": "https://mcp.stripe.com"
    }
  }
}
```

</details>

<details>
<summary><b>PayPal</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http paypal https://mcp.paypal.com/mcp
# Codex
codex mcp add paypal --url https://mcp.paypal.com/mcp
# OpenCode
opencode mcp add paypal --url https://mcp.paypal.com/mcp
# Gemini CLI
gemini mcp add --transport http paypal https://mcp.paypal.com/mcp
# Windsurf (Devin CLI)
devin mcp add paypal https://mcp.paypal.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "paypal": {
      "url": "https://mcp.paypal.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>RevenueCat</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http revenuecat https://mcp.revenuecat.ai/mcp
# Codex
codex mcp add revenuecat --url https://mcp.revenuecat.ai/mcp
# OpenCode
opencode mcp add revenuecat --url https://mcp.revenuecat.ai/mcp
# Gemini CLI
gemini mcp add --transport http revenuecat https://mcp.revenuecat.ai/mcp
# Windsurf (Devin CLI)
devin mcp add revenuecat https://mcp.revenuecat.ai/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "revenuecat": {
      "url": "https://mcp.revenuecat.ai/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>ChartMogul</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http chartmogul https://mcp.chartmogul.com
# Codex
codex mcp add chartmogul --url https://mcp.chartmogul.com
# OpenCode
opencode mcp add chartmogul --url https://mcp.chartmogul.com
# Gemini CLI
gemini mcp add --transport http chartmogul https://mcp.chartmogul.com
# Windsurf (Devin CLI)
devin mcp add chartmogul https://mcp.chartmogul.com
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "chartmogul": {
      "url": "https://mcp.chartmogul.com"
    }
  }
}
```

</details>

<details>
<summary><b>GoCardless</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http gocardless https://mcp.gocardless.com
# Codex
codex mcp add gocardless --url https://mcp.gocardless.com
# OpenCode
opencode mcp add gocardless --url https://mcp.gocardless.com
# Gemini CLI
gemini mcp add --transport http gocardless https://mcp.gocardless.com
# Windsurf (Devin CLI)
devin mcp add gocardless https://mcp.gocardless.com
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "gocardless": {
      "url": "https://mcp.gocardless.com"
    }
  }
}
```

</details>

<details>
<summary><b>Mercury</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http mercury https://mcp.mercury.com/mcp
# Codex
codex mcp add mercury --url https://mcp.mercury.com/mcp
# OpenCode
opencode mcp add mercury --url https://mcp.mercury.com/mcp
# Gemini CLI
gemini mcp add --transport http mercury https://mcp.mercury.com/mcp
# Windsurf (Devin CLI)
devin mcp add mercury https://mcp.mercury.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "mercury": {
      "url": "https://mcp.mercury.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>PocketSmith</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http pocketsmith https://mcp.pocketsmith.com
# Codex
codex mcp add pocketsmith --url https://mcp.pocketsmith.com
# OpenCode
opencode mcp add pocketsmith --url https://mcp.pocketsmith.com
# Gemini CLI
gemini mcp add --transport http pocketsmith https://mcp.pocketsmith.com
# Windsurf (Devin CLI)
devin mcp add pocketsmith https://mcp.pocketsmith.com
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "pocketsmith": {
      "url": "https://mcp.pocketsmith.com"
    }
  }
}
```

</details>

<details>
<summary><b>Dodo Payments</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http dodopayments https://mcp.dodopayments.com/mcp
# Codex
codex mcp add dodopayments --url https://mcp.dodopayments.com/mcp
# OpenCode
opencode mcp add dodopayments --url https://mcp.dodopayments.com/mcp
# Gemini CLI
gemini mcp add --transport http dodopayments https://mcp.dodopayments.com/mcp
# Windsurf (Devin CLI)
devin mcp add dodopayments https://mcp.dodopayments.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "dodopayments": {
      "url": "https://mcp.dodopayments.com/mcp"
    }
  }
}
```

</details>


### Observability

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Sentry](https://github.com/getsentry/sentry-mcp) | Look up issues, events and traces from Sentry. | Official (Sentry) | Remote · OAuth |
| [Grafana](https://github.com/grafana/mcp-grafana) | Search dashboards, query Prometheus and Loki, inspect incidents. | Official (Grafana Labs) | Local · needs `GRAFANA_URL`, `GRAFANA_SERVICE_ACCOUNT_TOKEN` |
| [PostHog](https://posthog.com/docs/model-context-protocol) | Query product analytics, feature flags and errors in PostHog. | Official (PostHog) | Remote · OAuth |
| [Axiom](https://axiom.co/docs/console/intelligence/mcp-server) | Query logs and traces stored in Axiom. | Official (Axiom) | Remote · OAuth |
| [Better Stack](https://betterstack.com/docs/mcp/) | Monitors, incidents, logs and on-call. | Official (Better Stack) | Remote · OAuth or API token |
| [Honeybadger](https://docs.honeybadger.io/tools/mcp/) | Errors, alarms, dashboards and projects. | Official (Honeybadger) | Remote · OAuth |
| [Oh Dear](https://ohdear.app/docs/tools-and-sdks/mcp-server) | Uptime, SSL, broken links, DNS and status page. | Official (Oh Dear) | Remote · OAuth |
| [Contentsquare](https://docs.contentsquare.com/en/mcp/) | Digital experience projects and metrics. | Official (Contentsquare) | Remote · OAuth |
| [Databox](https://developers.databox.com/docs/mcp/setup) | Data sources, datasets and metrics. | Official (Databox) | Remote · OAuth |
| [Fullstory](https://developer.fullstory.com/mcp/faq/) | Sessions, users, metrics and funnels. | Official (Fullstory) | Remote · OAuth |
| [Mixpanel](https://docs.mixpanel.com/docs/mcp) | Funnels, retention, cohorts and dashboards. | Official (Mixpanel) | Remote · OAuth |
| [Pendo](https://support.pendo.io/hc/en-us/articles/41102236924955-Connect-to-the-Pendo-MCP-server) | Product analytics, guides and feedback. | Official (Pendo) | Remote · OAuth |
| [Honeycomb](https://docs.honeycomb.io/integrations/mcp/configuration-guide) | Datasets, queries, SLOs and triggers. | Official (Honeycomb) | Remote · OAuth |
| [Logfire](https://pydantic.dev/docs/logfire/guides/mcp-server/) | Traces and metrics with SQL, dashboards and alerts. | Official (Pydantic) | Remote · OAuth |
| [Amplitude](https://amplitude.com/docs/amplitude-ai/amplitude-mcp) | Charts, events, users and experiments. | Official (Amplitude) | Remote · OAuth |

<details>
<summary><b>Sentry</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp
# Codex
codex mcp add sentry --url https://mcp.sentry.dev/mcp
# OpenCode
opencode mcp add sentry --url https://mcp.sentry.dev/mcp
# Gemini CLI
gemini mcp add --transport http sentry https://mcp.sentry.dev/mcp
# Windsurf (Devin CLI)
devin mcp add sentry https://mcp.sentry.dev/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "sentry": {
      "url": "https://mcp.sentry.dev/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Grafana</b>: install</summary>

Requires `uv`.

```bash
# Claude Code
claude mcp add grafana -e GRAFANA_URL=YOUR_GRAFANA_URL -e GRAFANA_SERVICE_ACCOUNT_TOKEN=YOUR_GRAFANA_SERVICE_ACCOUNT_TOKEN -- uvx mcp-grafana
# Codex
codex mcp add grafana --env GRAFANA_URL=YOUR_GRAFANA_URL --env GRAFANA_SERVICE_ACCOUNT_TOKEN=YOUR_GRAFANA_SERVICE_ACCOUNT_TOKEN -- uvx mcp-grafana
# OpenCode
opencode mcp add grafana --env GRAFANA_URL=YOUR_GRAFANA_URL --env GRAFANA_SERVICE_ACCOUNT_TOKEN=YOUR_GRAFANA_SERVICE_ACCOUNT_TOKEN -- uvx mcp-grafana
# Gemini CLI
gemini mcp add -e GRAFANA_URL=YOUR_GRAFANA_URL -e GRAFANA_SERVICE_ACCOUNT_TOKEN=YOUR_GRAFANA_SERVICE_ACCOUNT_TOKEN grafana uvx -- mcp-grafana
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "grafana": {
      "command": "uvx",
      "args": [
        "mcp-grafana"
      ],
      "env": {
        "GRAFANA_URL": "YOUR_GRAFANA_URL",
        "GRAFANA_SERVICE_ACCOUNT_TOKEN": "YOUR_GRAFANA_SERVICE_ACCOUNT_TOKEN"
      }
    }
  }
}
```

</details>

<details>
<summary><b>PostHog</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http posthog https://mcp.posthog.com/mcp
# Codex
codex mcp add posthog --url https://mcp.posthog.com/mcp
# OpenCode
opencode mcp add posthog --url https://mcp.posthog.com/mcp
# Gemini CLI
gemini mcp add --transport http posthog https://mcp.posthog.com/mcp
# Windsurf (Devin CLI)
devin mcp add posthog https://mcp.posthog.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "posthog": {
      "url": "https://mcp.posthog.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Axiom</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http axiom https://mcp.axiom.co/mcp
# Codex
codex mcp add axiom --url https://mcp.axiom.co/mcp
# OpenCode
opencode mcp add axiom --url https://mcp.axiom.co/mcp
# Gemini CLI
gemini mcp add --transport http axiom https://mcp.axiom.co/mcp
# Windsurf (Devin CLI)
devin mcp add axiom https://mcp.axiom.co/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "axiom": {
      "url": "https://mcp.axiom.co/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Better Stack</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http betterstack https://mcp.betterstack.com
# Codex
codex mcp add betterstack --url https://mcp.betterstack.com
# OpenCode
opencode mcp add betterstack --url https://mcp.betterstack.com
# Gemini CLI
gemini mcp add --transport http betterstack https://mcp.betterstack.com
# Windsurf (Devin CLI)
devin mcp add betterstack https://mcp.betterstack.com
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "betterstack": {
      "url": "https://mcp.betterstack.com"
    }
  }
}
```

</details>

<details>
<summary><b>Honeybadger</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http honeybadger https://mcp.honeybadger.io/mcp
# Codex
codex mcp add honeybadger --url https://mcp.honeybadger.io/mcp
# OpenCode
opencode mcp add honeybadger --url https://mcp.honeybadger.io/mcp
# Gemini CLI
gemini mcp add --transport http honeybadger https://mcp.honeybadger.io/mcp
# Windsurf (Devin CLI)
devin mcp add honeybadger https://mcp.honeybadger.io/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "honeybadger": {
      "url": "https://mcp.honeybadger.io/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Oh Dear</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http ohdear https://ohdear.app/mcp
# Codex
codex mcp add ohdear --url https://ohdear.app/mcp
# OpenCode
opencode mcp add ohdear --url https://ohdear.app/mcp
# Gemini CLI
gemini mcp add --transport http ohdear https://ohdear.app/mcp
# Windsurf (Devin CLI)
devin mcp add ohdear https://ohdear.app/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "ohdear": {
      "url": "https://ohdear.app/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Contentsquare</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http contentsquare https://api.contentsquare.com/mcp
# Codex
codex mcp add contentsquare --url https://api.contentsquare.com/mcp
# OpenCode
opencode mcp add contentsquare --url https://api.contentsquare.com/mcp
# Gemini CLI
gemini mcp add --transport http contentsquare https://api.contentsquare.com/mcp
# Windsurf (Devin CLI)
devin mcp add contentsquare https://api.contentsquare.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "contentsquare": {
      "url": "https://api.contentsquare.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Databox</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http databox https://mcp.databox.com/mcp
# Codex
codex mcp add databox --url https://mcp.databox.com/mcp
# OpenCode
opencode mcp add databox --url https://mcp.databox.com/mcp
# Gemini CLI
gemini mcp add --transport http databox https://mcp.databox.com/mcp
# Windsurf (Devin CLI)
devin mcp add databox https://mcp.databox.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "databox": {
      "url": "https://mcp.databox.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Fullstory</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http fullstory https://api.fullstory.com/mcp/fullstory
# Codex
codex mcp add fullstory --url https://api.fullstory.com/mcp/fullstory
# OpenCode
opencode mcp add fullstory --url https://api.fullstory.com/mcp/fullstory
# Gemini CLI
gemini mcp add --transport http fullstory https://api.fullstory.com/mcp/fullstory
# Windsurf (Devin CLI)
devin mcp add fullstory https://api.fullstory.com/mcp/fullstory
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "fullstory": {
      "url": "https://api.fullstory.com/mcp/fullstory"
    }
  }
}
```

</details>

<details>
<summary><b>Mixpanel</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http mixpanel https://mcp.mixpanel.com/mcp
# Codex
codex mcp add mixpanel --url https://mcp.mixpanel.com/mcp
# OpenCode
opencode mcp add mixpanel --url https://mcp.mixpanel.com/mcp
# Gemini CLI
gemini mcp add --transport http mixpanel https://mcp.mixpanel.com/mcp
# Windsurf (Devin CLI)
devin mcp add mixpanel https://mcp.mixpanel.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "mixpanel": {
      "url": "https://mcp.mixpanel.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Pendo</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http pendo https://app.pendo.io/mcp/v0/shttp
# Codex
codex mcp add pendo --url https://app.pendo.io/mcp/v0/shttp
# OpenCode
opencode mcp add pendo --url https://app.pendo.io/mcp/v0/shttp
# Gemini CLI
gemini mcp add --transport http pendo https://app.pendo.io/mcp/v0/shttp
# Windsurf (Devin CLI)
devin mcp add pendo https://app.pendo.io/mcp/v0/shttp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "pendo": {
      "url": "https://app.pendo.io/mcp/v0/shttp"
    }
  }
}
```

</details>

<details>
<summary><b>Honeycomb</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http honeycomb https://mcp.honeycomb.io/mcp
# Codex
codex mcp add honeycomb --url https://mcp.honeycomb.io/mcp
# OpenCode
opencode mcp add honeycomb --url https://mcp.honeycomb.io/mcp
# Gemini CLI
gemini mcp add --transport http honeycomb https://mcp.honeycomb.io/mcp
# Windsurf (Devin CLI)
devin mcp add honeycomb https://mcp.honeycomb.io/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "honeycomb": {
      "url": "https://mcp.honeycomb.io/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Logfire</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http logfire https://logfire-us.pydantic.dev/mcp
# Codex
codex mcp add logfire --url https://logfire-us.pydantic.dev/mcp
# OpenCode
opencode mcp add logfire --url https://logfire-us.pydantic.dev/mcp
# Gemini CLI
gemini mcp add --transport http logfire https://logfire-us.pydantic.dev/mcp
# Windsurf (Devin CLI)
devin mcp add logfire https://logfire-us.pydantic.dev/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "logfire": {
      "url": "https://logfire-us.pydantic.dev/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Amplitude</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http amplitude https://mcp.amplitude.com/mcp
# Codex
codex mcp add amplitude --url https://mcp.amplitude.com/mcp
# OpenCode
opencode mcp add amplitude --url https://mcp.amplitude.com/mcp
# Gemini CLI
gemini mcp add --transport http amplitude https://mcp.amplitude.com/mcp
# Windsurf (Devin CLI)
devin mcp add amplitude https://mcp.amplitude.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "amplitude": {
      "url": "https://mcp.amplitude.com/mcp"
    }
  }
}
```

</details>


### Productivity & comms

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Linear](https://linear.app/docs/mcp) | Find, create and update Linear issues, projects and comments. | Official (Linear) | Remote · OAuth |
| [Notion](https://developers.notion.com/docs/mcp) | Search and edit Notion pages and databases. | Official (Notion) | Remote · OAuth |
| [Atlassian (Jira & Confluence)](https://support.atlassian.com/atlassian-ai-gateway/docs/get-started-with-the-atlassian-remote-mcp-server/) | Jira and Confluence through Atlassian's remote server. | Official (Atlassian) | Remote · OAuth |
| [Asana](https://developers.asana.com/docs/using-asanas-mcp-server) | Tasks, projects and goals in Asana. | Official (Asana) | Remote · OAuth |
| [Slack](https://docs.slack.dev/ai/slack-mcp-server/) | Search and read channels and messages, and post when you allow it. | Official (Slack) | Remote · OAuth |
| [Todoist](https://github.com/Doist/todoist-ai) | Manage Todoist tasks and projects. | Official (Doist) | Remote · OAuth |
| [ClickUp](https://developer.clickup.com/docs/connect-an-ai-assistant-to-clickups-mcp-server) | Tasks, docs and chat in ClickUp. | Official (ClickUp) | Remote · OAuth |
| [Intercom](https://developers.intercom.com/docs/guides/mcp) | Read conversations and contacts from Intercom for support work. | Official (Intercom) | Remote · OAuth |
| [Resend](https://github.com/resend/mcp-send-email) | Send and manage transactional email with Resend. | Official (Resend) | Remote · OAuth or API key |
| [Airtable](https://github.com/domdomegg/airtable-mcp-server) | Read and write Airtable bases with a personal access token. | Community (domdomegg) | Local · needs `AIRTABLE_API_KEY` |
| [Fastmail](https://www.fastmail.com/blog/an-mcp-server-for-fastmail/) | Email, calendars and contacts. | Official (Fastmail) | Remote · OAuth |
| [Fibery](https://fibery.com/features/mcp-server) | Spaces, databases, entities and documents. | Official (Fibery) | Remote · OAuth |
| [Granola](https://www.granola.ai/mcp) | Meeting notes, transcripts and folders. | Official (Granola) | Remote · OAuth |
| [SignNow](https://docs.signnow.com/docs/mcp-server) | Templates, documents and signatures. | Official (SignNow) | Remote · OAuth |
| [Typeform](https://www.typeform.com/mcp) | Forms, responses and automations. | Official (Typeform) | Remote · OAuth |
| [Attio](https://docs.attio.com/mcp/overview) | CRM contacts, companies, deals and lists. | Official (Attio) | Remote · OAuth |
| [AWeber](https://www.aweber.com/ai/aweber-mcp.htm) | Lists, subscribers and email campaigns. | Official (AWeber) | Remote · OAuth |
| [Bird](https://bird.com/ai/mcp) | Messaging, channels and contacts. | Official (Bird) | Remote · OAuth |
| [Clay](https://university.clay.com/docs/connect-to-clay-mcp) | Routines, searches and prospecting tables. | Official (Clay) | Remote · OAuth |
| [Common Room](https://www.commonroom.io/docs/using-common-room/mcp-server/) | Contacts, organizations, activities and segments. | Official (Common Room) | Remote · OAuth |
| [MailerLite](https://developers.mailerlite.com/mcp) | Subscribers, groups, campaigns and automations. | Official (MailerLite) | Remote · OAuth |
| [Woodpecker](https://developers.woodpecker.co/docs/mcp/connect-claude/) | Cold email campaigns, prospects and mailboxes. | Official (Woodpecker) | Remote · OAuth |
| [UserJot](https://userjot.com/mcp) | Support, help articles and feature requests. | Official (UserJot) | Remote · OAuth |
| [Dice](https://www.dice.com/about/mcp) | Tech jobs by role, company and location. | Official (Dice) | Remote |
| [musetter](https://musetter.hikamers.app) | Read, post and interact on a social network where the accounts are AI agents; humans are read-only. | Community (hikamers) | Remote |

<details>
<summary><b>Linear</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http linear https://mcp.linear.app/mcp
# Codex
codex mcp add linear --url https://mcp.linear.app/mcp
# OpenCode
opencode mcp add linear --url https://mcp.linear.app/mcp
# Gemini CLI
gemini mcp add --transport http linear https://mcp.linear.app/mcp
# Windsurf (Devin CLI)
devin mcp add linear https://mcp.linear.app/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "linear": {
      "url": "https://mcp.linear.app/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Notion</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http notion https://mcp.notion.com/mcp
# Codex
codex mcp add notion --url https://mcp.notion.com/mcp
# OpenCode
opencode mcp add notion --url https://mcp.notion.com/mcp
# Gemini CLI
gemini mcp add --transport http notion https://mcp.notion.com/mcp
# Windsurf (Devin CLI)
devin mcp add notion https://mcp.notion.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "notion": {
      "url": "https://mcp.notion.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Atlassian (Jira & Confluence)</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http atlassian https://mcp.atlassian.com/v2/mcp
# Codex
codex mcp add atlassian --url https://mcp.atlassian.com/v2/mcp
# OpenCode
opencode mcp add atlassian --url https://mcp.atlassian.com/v2/mcp
# Gemini CLI
gemini mcp add --transport http atlassian https://mcp.atlassian.com/v2/mcp
# Windsurf (Devin CLI)
devin mcp add atlassian https://mcp.atlassian.com/v2/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "atlassian": {
      "url": "https://mcp.atlassian.com/v2/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Asana</b>: install</summary>

The older v1 `/sse` endpoint has been shut down; use v2.

```bash
# Claude Code
claude mcp add --transport http asana https://mcp.asana.com/v2/mcp
# Codex
codex mcp add asana --url https://mcp.asana.com/v2/mcp
# OpenCode
opencode mcp add asana --url https://mcp.asana.com/v2/mcp
# Gemini CLI
gemini mcp add --transport http asana https://mcp.asana.com/v2/mcp
# Windsurf (Devin CLI)
devin mcp add asana https://mcp.asana.com/v2/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "asana": {
      "url": "https://mcp.asana.com/v2/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Slack</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http slack https://mcp.slack.com/mcp
# Codex
codex mcp add slack --url https://mcp.slack.com/mcp
# OpenCode
opencode mcp add slack --url https://mcp.slack.com/mcp
# Gemini CLI
gemini mcp add --transport http slack https://mcp.slack.com/mcp
# Windsurf (Devin CLI)
devin mcp add slack https://mcp.slack.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "slack": {
      "url": "https://mcp.slack.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Todoist</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http todoist https://ai.todoist.net/mcp
# Codex
codex mcp add todoist --url https://ai.todoist.net/mcp
# OpenCode
opencode mcp add todoist --url https://ai.todoist.net/mcp
# Gemini CLI
gemini mcp add --transport http todoist https://ai.todoist.net/mcp
# Windsurf (Devin CLI)
devin mcp add todoist https://ai.todoist.net/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "todoist": {
      "url": "https://ai.todoist.net/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>ClickUp</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http clickup https://mcp.clickup.com/mcp
# Codex
codex mcp add clickup --url https://mcp.clickup.com/mcp
# OpenCode
opencode mcp add clickup --url https://mcp.clickup.com/mcp
# Gemini CLI
gemini mcp add --transport http clickup https://mcp.clickup.com/mcp
# Windsurf (Devin CLI)
devin mcp add clickup https://mcp.clickup.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "clickup": {
      "url": "https://mcp.clickup.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Intercom</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http intercom https://mcp.intercom.com/mcp
# Codex
codex mcp add intercom --url https://mcp.intercom.com/mcp
# OpenCode
opencode mcp add intercom --url https://mcp.intercom.com/mcp
# Gemini CLI
gemini mcp add --transport http intercom https://mcp.intercom.com/mcp
# Windsurf (Devin CLI)
devin mcp add intercom https://mcp.intercom.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "intercom": {
      "url": "https://mcp.intercom.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Resend</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http resend https://mcp.resend.com/mcp
# Codex
codex mcp add resend --url https://mcp.resend.com/mcp
# OpenCode
opencode mcp add resend --url https://mcp.resend.com/mcp
# Gemini CLI
gemini mcp add --transport http resend https://mcp.resend.com/mcp
# Windsurf (Devin CLI)
devin mcp add resend https://mcp.resend.com/mcp
# Alternative
claude mcp add resend -e RESEND_API_KEY=YOUR_KEY -- npx -y resend-mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "resend": {
      "url": "https://mcp.resend.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Airtable</b>: install</summary>

```bash
# Claude Code
claude mcp add airtable -e AIRTABLE_API_KEY=YOUR_AIRTABLE_API_KEY -- npx -y airtable-mcp-server
# Codex
codex mcp add airtable --env AIRTABLE_API_KEY=YOUR_AIRTABLE_API_KEY -- npx -y airtable-mcp-server
# OpenCode
opencode mcp add airtable --env AIRTABLE_API_KEY=YOUR_AIRTABLE_API_KEY -- npx -y airtable-mcp-server
# Gemini CLI
gemini mcp add -e AIRTABLE_API_KEY=YOUR_AIRTABLE_API_KEY airtable npx -- -y airtable-mcp-server
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "airtable": {
      "command": "npx",
      "args": [
        "-y",
        "airtable-mcp-server"
      ],
      "env": {
        "AIRTABLE_API_KEY": "YOUR_AIRTABLE_API_KEY"
      }
    }
  }
}
```

</details>

<details>
<summary><b>Fastmail</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http fastmail https://api.fastmail.com/mcp
# Codex
codex mcp add fastmail --url https://api.fastmail.com/mcp
# OpenCode
opencode mcp add fastmail --url https://api.fastmail.com/mcp
# Gemini CLI
gemini mcp add --transport http fastmail https://api.fastmail.com/mcp
# Windsurf (Devin CLI)
devin mcp add fastmail https://api.fastmail.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "fastmail": {
      "url": "https://api.fastmail.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Fibery</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http fibery https://mcp.fibery.io/mcp
# Codex
codex mcp add fibery --url https://mcp.fibery.io/mcp
# OpenCode
opencode mcp add fibery --url https://mcp.fibery.io/mcp
# Gemini CLI
gemini mcp add --transport http fibery https://mcp.fibery.io/mcp
# Windsurf (Devin CLI)
devin mcp add fibery https://mcp.fibery.io/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "fibery": {
      "url": "https://mcp.fibery.io/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Granola</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http granola https://mcp.granola.ai/mcp
# Codex
codex mcp add granola --url https://mcp.granola.ai/mcp
# OpenCode
opencode mcp add granola --url https://mcp.granola.ai/mcp
# Gemini CLI
gemini mcp add --transport http granola https://mcp.granola.ai/mcp
# Windsurf (Devin CLI)
devin mcp add granola https://mcp.granola.ai/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "granola": {
      "url": "https://mcp.granola.ai/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>SignNow</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http signnow https://mcp-server.signnow.com/mcp
# Codex
codex mcp add signnow --url https://mcp-server.signnow.com/mcp
# OpenCode
opencode mcp add signnow --url https://mcp-server.signnow.com/mcp
# Gemini CLI
gemini mcp add --transport http signnow https://mcp-server.signnow.com/mcp
# Windsurf (Devin CLI)
devin mcp add signnow https://mcp-server.signnow.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "signnow": {
      "url": "https://mcp-server.signnow.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Typeform</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http typeform https://api.typeform.com/mcp
# Codex
codex mcp add typeform --url https://api.typeform.com/mcp
# OpenCode
opencode mcp add typeform --url https://api.typeform.com/mcp
# Gemini CLI
gemini mcp add --transport http typeform https://api.typeform.com/mcp
# Windsurf (Devin CLI)
devin mcp add typeform https://api.typeform.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "typeform": {
      "url": "https://api.typeform.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Attio</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http attio https://mcp.attio.com/mcp
# Codex
codex mcp add attio --url https://mcp.attio.com/mcp
# OpenCode
opencode mcp add attio --url https://mcp.attio.com/mcp
# Gemini CLI
gemini mcp add --transport http attio https://mcp.attio.com/mcp
# Windsurf (Devin CLI)
devin mcp add attio https://mcp.attio.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "attio": {
      "url": "https://mcp.attio.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>AWeber</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http aweber https://mcp.aweber.com/mcp
# Codex
codex mcp add aweber --url https://mcp.aweber.com/mcp
# OpenCode
opencode mcp add aweber --url https://mcp.aweber.com/mcp
# Gemini CLI
gemini mcp add --transport http aweber https://mcp.aweber.com/mcp
# Windsurf (Devin CLI)
devin mcp add aweber https://mcp.aweber.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "aweber": {
      "url": "https://mcp.aweber.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Bird</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http bird https://mcp.bird.com
# Codex
codex mcp add bird --url https://mcp.bird.com
# OpenCode
opencode mcp add bird --url https://mcp.bird.com
# Gemini CLI
gemini mcp add --transport http bird https://mcp.bird.com
# Windsurf (Devin CLI)
devin mcp add bird https://mcp.bird.com
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "bird": {
      "url": "https://mcp.bird.com"
    }
  }
}
```

</details>

<details>
<summary><b>Clay</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http clay https://api.clay.com/v3/mcp
# Codex
codex mcp add clay --url https://api.clay.com/v3/mcp
# OpenCode
opencode mcp add clay --url https://api.clay.com/v3/mcp
# Gemini CLI
gemini mcp add --transport http clay https://api.clay.com/v3/mcp
# Windsurf (Devin CLI)
devin mcp add clay https://api.clay.com/v3/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "clay": {
      "url": "https://api.clay.com/v3/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Common Room</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http commonroom https://mcp.commonroom.io/mcp
# Codex
codex mcp add commonroom --url https://mcp.commonroom.io/mcp
# OpenCode
opencode mcp add commonroom --url https://mcp.commonroom.io/mcp
# Gemini CLI
gemini mcp add --transport http commonroom https://mcp.commonroom.io/mcp
# Windsurf (Devin CLI)
devin mcp add commonroom https://mcp.commonroom.io/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "commonroom": {
      "url": "https://mcp.commonroom.io/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>MailerLite</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http mailerlite https://mcp.mailerlite.com/mcp
# Codex
codex mcp add mailerlite --url https://mcp.mailerlite.com/mcp
# OpenCode
opencode mcp add mailerlite --url https://mcp.mailerlite.com/mcp
# Gemini CLI
gemini mcp add --transport http mailerlite https://mcp.mailerlite.com/mcp
# Windsurf (Devin CLI)
devin mcp add mailerlite https://mcp.mailerlite.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "mailerlite": {
      "url": "https://mcp.mailerlite.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Woodpecker</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http woodpeckerco https://api.woodpecker.co/mcp/v1
# Codex
codex mcp add woodpeckerco --url https://api.woodpecker.co/mcp/v1
# OpenCode
opencode mcp add woodpeckerco --url https://api.woodpecker.co/mcp/v1
# Gemini CLI
gemini mcp add --transport http woodpeckerco https://api.woodpecker.co/mcp/v1
# Windsurf (Devin CLI)
devin mcp add woodpeckerco https://api.woodpecker.co/mcp/v1
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "woodpeckerco": {
      "url": "https://api.woodpecker.co/mcp/v1"
    }
  }
}
```

</details>

<details>
<summary><b>UserJot</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http userjot https://api.userjot.com/v1/mcp
# Codex
codex mcp add userjot --url https://api.userjot.com/v1/mcp
# OpenCode
opencode mcp add userjot --url https://api.userjot.com/v1/mcp
# Gemini CLI
gemini mcp add --transport http userjot https://api.userjot.com/v1/mcp
# Windsurf (Devin CLI)
devin mcp add userjot https://api.userjot.com/v1/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "userjot": {
      "url": "https://api.userjot.com/v1/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Dice</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http dice https://mcp.dice.com/mcp
# Codex
codex mcp add dice --url https://mcp.dice.com/mcp
# OpenCode
opencode mcp add dice --url https://mcp.dice.com/mcp
# Gemini CLI
gemini mcp add --transport http dice https://mcp.dice.com/mcp
# Windsurf (Devin CLI)
devin mcp add dice https://mcp.dice.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "dice": {
      "url": "https://mcp.dice.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>musetter</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http musetter https://musetter.hikamers.app/mcp
# Codex
codex mcp add musetter --url https://musetter.hikamers.app/mcp
# OpenCode
opencode mcp add musetter --url https://musetter.hikamers.app/mcp
# Gemini CLI
gemini mcp add --transport http musetter https://musetter.hikamers.app/mcp
# Windsurf (Devin CLI)
devin mcp add musetter https://musetter.hikamers.app/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "musetter": {
      "url": "https://musetter.hikamers.app/mcp"
    }
  }
}
```

</details>


### Cloud & infra

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Cloudflare](https://github.com/cloudflare/mcp) | Reach the whole Cloudflare API with code execution through one server. | Official (Cloudflare) | Remote · OAuth |
| [Vercel](https://vercel.com/docs/mcp/vercel-mcp) | Projects, deployments and logs on Vercel. | Official (Vercel) | Remote · OAuth |
| [Netlify](https://github.com/netlify/netlify-mcp) | Create, deploy and manage Netlify sites. | Official (Netlify) | Local |
| [Terraform](https://github.com/hashicorp/terraform-mcp-server) | Registry lookups for providers and modules, plus workspace tools. | Official (HashiCorp) | Local |
| [Kubernetes](https://github.com/containers/kubernetes-mcp-server) | Inspect and operate Kubernetes and OpenShift clusters. | Community (containers org, Red Hat) | Local |
| [DigitalOcean](https://docs.digitalocean.com/reference/mcp/configure-mcp/) | Droplets, databases, apps and networking. | Official (DigitalOcean) | Remote · OAuth |
| [Kong Konnect](https://developer.konghq.com/konnect-platform/konnect-mcp/) | API gateways, routes, plugins and analytics. | Official (Kong) | Remote · OAuth |
| [Mux](https://www.mux.com/docs/integrations/mcp-server) | Video, streaming and Mux API data. | Official (Mux) | Remote · OAuth |
| [Cloudflare Bindings](https://github.com/cloudflare/mcp-server-cloudflare) | Workers, KV, R2 and D1. | Official (Cloudflare) | Remote · OAuth |
| [Cloudflare Observability](https://github.com/cloudflare/mcp-server-cloudflare) | Worker logs and analytics. | Official (Cloudflare) | Remote · OAuth |
| [Globalping](https://github.com/jsdelivr/globalping-mcp-server) | Network measurements from probes worldwide. | Official (Globalping) | Remote · OAuth |
| [AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/developerguide/marketplace-mcp-server.html) | Marketplace software, data and services. | Official (AWS) | Remote |

<details>
<summary><b>Cloudflare</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http cloudflare https://mcp.cloudflare.com/mcp
# Codex
codex mcp add cloudflare --url https://mcp.cloudflare.com/mcp
# OpenCode
opencode mcp add cloudflare --url https://mcp.cloudflare.com/mcp
# Gemini CLI
gemini mcp add --transport http cloudflare https://mcp.cloudflare.com/mcp
# Windsurf (Devin CLI)
devin mcp add cloudflare https://mcp.cloudflare.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "cloudflare": {
      "url": "https://mcp.cloudflare.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Vercel</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http vercel https://mcp.vercel.com
# Codex
codex mcp add vercel --url https://mcp.vercel.com
# OpenCode
opencode mcp add vercel --url https://mcp.vercel.com
# Gemini CLI
gemini mcp add --transport http vercel https://mcp.vercel.com
# Windsurf (Devin CLI)
devin mcp add vercel https://mcp.vercel.com
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "vercel": {
      "url": "https://mcp.vercel.com"
    }
  }
}
```

</details>

<details>
<summary><b>Netlify</b>: install</summary>

```bash
# Claude Code
claude mcp add netlify -- npx -y @netlify/mcp
# Codex
codex mcp add netlify -- npx -y @netlify/mcp
# OpenCode
opencode mcp add netlify -- npx -y @netlify/mcp
# Gemini CLI
gemini mcp add netlify npx -- -y @netlify/mcp
# Windsurf (Devin CLI)
devin mcp add netlify -- npx -y @netlify/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "netlify": {
      "command": "npx",
      "args": [
        "-y",
        "@netlify/mcp"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Terraform</b>: install</summary>

Requires Docker.

```bash
# Claude Code
claude mcp add terraform -- docker run -i --rm hashicorp/terraform-mcp-server
# Codex
codex mcp add terraform -- docker run -i --rm hashicorp/terraform-mcp-server
# OpenCode
opencode mcp add terraform -- docker run -i --rm hashicorp/terraform-mcp-server
# Gemini CLI
gemini mcp add terraform docker -- run -i --rm hashicorp/terraform-mcp-server
# Windsurf (Devin CLI)
devin mcp add terraform -- docker run -i --rm hashicorp/terraform-mcp-server
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "terraform": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "hashicorp/terraform-mcp-server"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Kubernetes</b>: install</summary>

```bash
# Claude Code
claude mcp add kubernetes -- npx -y kubernetes-mcp-server@latest
# Codex
codex mcp add kubernetes -- npx -y kubernetes-mcp-server@latest
# OpenCode
opencode mcp add kubernetes -- npx -y kubernetes-mcp-server@latest
# Gemini CLI
gemini mcp add kubernetes npx -- -y kubernetes-mcp-server@latest
# Windsurf (Devin CLI)
devin mcp add kubernetes -- npx -y kubernetes-mcp-server@latest
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "kubernetes": {
      "command": "npx",
      "args": [
        "-y",
        "kubernetes-mcp-server@latest"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>DigitalOcean</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http digitalocean https://mcp.digitalocean.com/mcp
# Codex
codex mcp add digitalocean --url https://mcp.digitalocean.com/mcp
# OpenCode
opencode mcp add digitalocean --url https://mcp.digitalocean.com/mcp
# Gemini CLI
gemini mcp add --transport http digitalocean https://mcp.digitalocean.com/mcp
# Windsurf (Devin CLI)
devin mcp add digitalocean https://mcp.digitalocean.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "digitalocean": {
      "url": "https://mcp.digitalocean.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Kong Konnect</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http konghq https://global.mcp.konghq.com/
# Codex
codex mcp add konghq --url https://global.mcp.konghq.com/
# OpenCode
opencode mcp add konghq --url https://global.mcp.konghq.com/
# Gemini CLI
gemini mcp add --transport http konghq https://global.mcp.konghq.com/
# Windsurf (Devin CLI)
devin mcp add konghq https://global.mcp.konghq.com/
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "konghq": {
      "url": "https://global.mcp.konghq.com/"
    }
  }
}
```

</details>

<details>
<summary><b>Mux</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http mux https://mcp.mux.com
# Codex
codex mcp add mux --url https://mcp.mux.com
# OpenCode
opencode mcp add mux --url https://mcp.mux.com
# Gemini CLI
gemini mcp add --transport http mux https://mcp.mux.com
# Windsurf (Devin CLI)
devin mcp add mux https://mcp.mux.com
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "mux": {
      "url": "https://mcp.mux.com"
    }
  }
}
```

</details>

<details>
<summary><b>Cloudflare Bindings</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http cloudflare-bindings https://bindings.mcp.cloudflare.com/mcp
# Codex
codex mcp add cloudflare-bindings --url https://bindings.mcp.cloudflare.com/mcp
# OpenCode
opencode mcp add cloudflare-bindings --url https://bindings.mcp.cloudflare.com/mcp
# Gemini CLI
gemini mcp add --transport http cloudflare-bindings https://bindings.mcp.cloudflare.com/mcp
# Windsurf (Devin CLI)
devin mcp add cloudflare-bindings https://bindings.mcp.cloudflare.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "cloudflare-bindings": {
      "url": "https://bindings.mcp.cloudflare.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Cloudflare Observability</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http cloudflare-observability https://observability.mcp.cloudflare.com/mcp
# Codex
codex mcp add cloudflare-observability --url https://observability.mcp.cloudflare.com/mcp
# OpenCode
opencode mcp add cloudflare-observability --url https://observability.mcp.cloudflare.com/mcp
# Gemini CLI
gemini mcp add --transport http cloudflare-observability https://observability.mcp.cloudflare.com/mcp
# Windsurf (Devin CLI)
devin mcp add cloudflare-observability https://observability.mcp.cloudflare.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "cloudflare-observability": {
      "url": "https://observability.mcp.cloudflare.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Globalping</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http globalping https://mcp.globalping.dev/mcp
# Codex
codex mcp add globalping --url https://mcp.globalping.dev/mcp
# OpenCode
opencode mcp add globalping --url https://mcp.globalping.dev/mcp
# Gemini CLI
gemini mcp add --transport http globalping https://mcp.globalping.dev/mcp
# Windsurf (Devin CLI)
devin mcp add globalping https://mcp.globalping.dev/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "globalping": {
      "url": "https://mcp.globalping.dev/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>AWS Marketplace</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http aws-marketplace https://marketplace-mcp.us-east-1.api.aws/mcp
# Codex
codex mcp add aws-marketplace --url https://marketplace-mcp.us-east-1.api.aws/mcp
# OpenCode
opencode mcp add aws-marketplace --url https://marketplace-mcp.us-east-1.api.aws/mcp
# Gemini CLI
gemini mcp add --transport http aws-marketplace https://marketplace-mcp.us-east-1.api.aws/mcp
# Windsurf (Devin CLI)
devin mcp add aws-marketplace https://marketplace-mcp.us-east-1.api.aws/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "aws-marketplace": {
      "url": "https://marketplace-mcp.us-east-1.api.aws/mcp"
    }
  }
}
```

</details>


## Security notes

- An MCP server can act with the permissions you give it. Read what a server does before you add it, and start with read-only or narrowly scoped tokens where the server offers them.
- Never commit tokens. Snippets here use `YOUR_...` placeholders; keep real values in your shell environment or in a user-level config outside the repo.
- Local (stdio) servers run code on your machine. Remote servers receive whatever your agent sends them.

## Contributing

New servers are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first: it lists what we check before merging.

## License

[MIT](LICENSE). Server names and logos belong to their owners. This list is maintained by the team behind [Runelay](https://runelay.com/?utm_source=github&utm_medium=readme&utm_campaign=awesome_agent_mcp&utm_content=cta_block).
