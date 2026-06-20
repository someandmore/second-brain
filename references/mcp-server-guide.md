# MCP Server Guide — KEYSMITH Knowledge Base
**Embedded reference for the KEYSMITH agent. Updated via `evolve_code`.**

---

## What is an MCP Server?

MCP (Model Context Protocol) servers extend Claude's capabilities by giving it access to external tools, data sources, and services. They run as separate processes and communicate with Claude over a local stdio or remote SSE connection.

Claude looks for MCP server configs in:
- **Claude Desktop:** `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows)
- **Claude Code CLI:** `~/.claude/claude_desktop_config.json` or project-level `.claude/mcp.json`

---

## Config Format

```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-name"],
      "env": {
        "API_KEY": "your-key-here"
      }
    }
  }
}
```

For SSE transport:
```json
{
  "mcpServers": {
    "remote-server": {
      "url": "https://your-server.com/sse",
      "headers": {
        "Authorization": "Bearer your-token"
      }
    }
  }
}
```

**Best practice:** Never put raw key values in the config file if it might be committed to version control. Use env var references via your shell profile instead, and reference `$VARIABLE_NAME` in the env block.

---

## Common MCP Servers Catalog

### `@modelcontextprotocol/server-filesystem`
- **What it does:** Gives Claude read/write access to local directories
- **Auth:** None
- **Setup complexity:** 1
- **Config:**
  ```json
  {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allow"]
  }
  ```
- **Key required:** None
- **Notes:** Scope paths tightly. Never point at `/` or `~`.

---

### `@modelcontextprotocol/server-github`
- **What it does:** Manage repos, issues, PRs, branches, files via GitHub API
- **Auth:** Personal Access Token (classic or fine-grained)
- **Setup complexity:** 2
- **Required scopes:** `repo`, `read:org`, `read:user`
- **Key format:** `ghp_XXXX` (classic) or `github_pat_XXXX` (fine-grained)
- **Where to get it:** github.com → Settings → Developer Settings → Personal Access Tokens
- **Config:**
  ```json
  {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-github"],
    "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_..." }
  }
  ```

---

### `@modelcontextprotocol/server-slack`
- **What it does:** Read channels, send messages, search Slack workspace
- **Auth:** Slack Bot Token
- **Setup complexity:** 3
- **Required scopes:** `channels:read`, `channels:history`, `chat:write`, `users:read`
- **Key format:** `xoxb-XXXXXXXX-XXXXXXXX-XXXXXXXXXXXXXXXX`
- **Where to get it:** api.slack.com → Your Apps → OAuth & Permissions
- **Config:**
  ```json
  {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-slack"],
    "env": {
      "SLACK_BOT_TOKEN": "xoxb-...",
      "SLACK_TEAM_ID": "TXXXXXXXX"
    }
  }
  ```

---

### `@modelcontextprotocol/server-brave-search`
- **What it does:** Web search via Brave Search API (privacy-focused, no Google dependency)
- **Auth:** Brave Search API key
- **Setup complexity:** 2
- **Key format:** `BSA_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX`
- **Where to get it:** brave.com/search/api → Subscribe → Free tier available
- **Config:**
  ```json
  {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-brave-search"],
    "env": { "BRAVE_API_KEY": "BSA_..." }
  }
  ```

---

### `@modelcontextprotocol/server-postgres`
- **What it does:** Read-only SQL queries against a PostgreSQL database
- **Auth:** Connection string
- **Setup complexity:** 2
- **Key format:** `postgresql://user:password@host:5432/dbname`
- **Config:**
  ```json
  {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://..."]
  }
  ```
- **Security note:** Use a read-only database role. Never use a superuser connection string.

---

### `@modelcontextprotocol/server-sqlite`
- **What it does:** Read and write to a local SQLite database file
- **Auth:** None
- **Setup complexity:** 1
- **Config:**
  ```json
  {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-sqlite", "--db-path", "/path/to/database.db"]
  }
  ```

---

### `@notionhq/notion-mcp-server`
- **What it does:** Read/write Notion pages, databases, and blocks
- **Auth:** Notion Internal Integration Token
- **Setup complexity:** 3
- **Key format:** `secret_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX`
- **Where to get it:** notion.so/my-integrations → New Integration
- **Required:** Integration must be shared to specific pages/databases from within Notion
- **Config:**
  ```json
  {
    "command": "npx",
    "args": ["-y", "@notionhq/notion-mcp-server"],
    "env": { "OPENAPI_MCP_HEADERS": "{\"Authorization\": \"Bearer secret_...\"}" }
  }
  ```

---

### `linear-mcp` (community)
- **What it does:** Manage Linear issues, projects, and teams
- **Auth:** Linear API key
- **Setup complexity:** 2
- **Key format:** `lin_api_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX`
- **Where to get it:** linear.app → Settings → API → Personal API Keys
- **Config:**
  ```json
  {
    "command": "npx",
    "args": ["-y", "linear-mcp"],
    "env": { "LINEAR_API_KEY": "lin_api_..." }
  }
  ```

---

## API Key Format Validation Patterns

Used by KEYSMITH to validate `key_prefix_hint` before storage:

| Provider | Pattern | Example prefix |
|---|---|---|
| Anthropic | `sk-ant-api03-[A-Za-z0-9_-]{95}` | `sk-ant-ap` |
| OpenAI | `sk-[A-Za-z0-9]{48}` | `sk-proj-` |
| GitHub PAT (classic) | `ghp_[A-Za-z0-9]{36}` | `ghp_1Ab2` |
| GitHub PAT (fine-grained) | `github_pat_[A-Za-z0-9_]{82}` | `github_pa` |
| Slack Bot Token | `xoxb-[0-9]+-[0-9]+-[A-Za-z0-9]+` | `xoxb-123` |
| Notion | `secret_[A-Za-z0-9]{43}` | `secret_AB` |
| Brave Search | `BSA[A-Za-z0-9]{32}` | `BSA_XXXXX` |
| Linear | `lin_api_[A-Za-z0-9]{40}` | `lin_api_X` |

---

## Security Best Practices

### Do
- Store keys in environment variables, not config files
- Use fine-grained tokens over classic PATs when available
- Grant minimum required scopes — start read-only, add write only when needed
- Set expiration dates on all tokens that support it
- Rotate keys on a schedule: 90 days for high-privilege, 180 days for low-privilege
- Use separate keys for development and production

### Don't
- Put raw key values in `mcpServers` JSON that lives in a tracked repo
- Share keys between MCP servers that don't need the same access
- Use personal account OAuth tokens for team/org-level MCP servers
- Ignore expiry warnings — most providers revoke without warning

---

## Troubleshooting Common Failures

| Symptom | Likely Cause | Fix |
|---|---|---|
| Server appears in list but tools return errors | Key is set but has wrong scopes | Regenerate with correct scopes |
| MCP server not showing up in Claude | Config JSON syntax error | Validate JSON before saving |
| `spawn npx ENOENT` error | Node.js not installed or not in PATH | Install Node.js 18+ |
| `401 Unauthorized` | Key is expired or revoked | Rotate key in provider dashboard |
| `403 Forbidden` | Key exists but lacks required scope | Edit token permissions, add scope |
| SSE server times out | Firewall or proxy blocking SSE connection | Check outbound connection rules |
| Tools work but return stale data | Server caching issue | Restart Claude / reload MCP servers |

---

## Workflow → Server Mapping

| User Goal | Required MCP Servers | Keys Needed |
|---|---|---|
| Code review & PR management | github | GITHUB_PERSONAL_ACCESS_TOKEN |
| Web research | brave-search | BRAVE_API_KEY |
| Team communication | slack | SLACK_BOT_TOKEN, SLACK_TEAM_ID |
| Project management | linear | LINEAR_API_KEY |
| Documentation management | notion | NOTION_API_KEY |
| Local file operations | filesystem | None |
| Database queries | postgres or sqlite | DB connection string |
| Full knowledge worker stack | filesystem, github, brave-search, notion | All of above |

---

*Maintained by KEYSMITH. Evolves via `evolve_code` when new patterns are discovered.*
