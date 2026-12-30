# MCP Servers

Central registry of approved MCP servers.

## Tokens and secrets

Store all manually supplied MCP tokens and secrets in the `pi-mcp` Doppler project. Use your `dev_personal` config for personal credentials. Never hardcode secrets in this registry or in Pi configuration; reference them with environment variable placeholders like `${VAR_NAME}`. For servers that use browser-based OAuth, let the MCP client manage the OAuth tokens instead of copying them to Doppler.

Start Pi with the MCP credentials loaded:

```sh
doppler run --project pi-mcp --config dev_personal -- pi
```

---
## github
GitHub's official remote MCP server for repositories, issues, and pull requests.

- **Scope:** Global or per-project
- **Transport:** Streamable HTTP
- **Env vars needed:** `GITHUB_PERSONAL_ACCESS_TOKEN` (GitHub personal access token)

```json
{
  "github": {
    "type": "http",
    "url": "https://api.githubcopilot.com/mcp/",
    "headers": {
      "Authorization": "Bearer ${GITHUB_PERSONAL_ACCESS_TOKEN}"
    }
  }
}
```

**Codex CLI**

```sh
codex mcp add github --url https://api.githubcopilot.com/mcp/ --bearer-token-env-var GITHUB_PERSONAL_ACCESS_TOKEN
```

---
## todoist
Todoist's official remote MCP server for tasks, projects, and templates. See the [Todoist setup guide](https://www.todoist.com/help/todoist/todoist-and-ai/connect-todoist-to-an-ai-assistant-xMSzFfHng).

- **Scope:** Global or per-project
- **Transport:** Streamable HTTP
- **Authentication:** Browser-based OAuth; no API token or Doppler secret needed

```json
{
  "todoist": {
    "type": "http",
    "url": "https://ai.todoist.net/mcp"
  }
}
```

**Pi CLI**

```sh
pi mcp add todoist --url https://ai.todoist.net/mcp
pi mcp login todoist
```

Choose **Read-only** on Todoist's consent screen unless Pi needs to make changes. Run `/reload` in an existing Pi session after setup.

**Google Antigravity** ([MCP docs](https://antigravity.google/docs/mcp/))

1. In the Antigravity app, open **Plugins → Installed → MCP Servers** and click **Add MCP Server → + Custom**.
2. Enter `https://ai.todoist.net/mcp` as the **Server URL**, name the server `todoist`, and leave **OAuth client** set to **Automatic**. Click **Add**.
3. Click **Authenticate** next to Todoist and complete the browser flow. Choose **Read-only** unless Antigravity needs to edit tasks. If prompted, paste the authorization code back into Antigravity.

If editing the config directly, add `todoist` under the existing `mcpServers` object in `~/.gemini/config/mcp_config.json` without replacing other entries:

```json
{
  "mcpServers": {
    "todoist": {
      "serverUrl": "https://ai.todoist.net/mcp"
    }
  }
}
```
