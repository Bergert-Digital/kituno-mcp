# Kituno MCP server

Your AI builds custom tools for your team in [Kituno](https://kituno.com). Kituno gives each tool login, shared data, sharing, email and a phone app, and your AI can keep working with the data.

This repository holds only the connection file for MCP clients. Kituno is a hosted remote MCP server: there is nothing to install or run.

| | |
|---|---|
| Server URL | `https://kituno.com/api/mcp` (Streamable HTTP) |
| Authentication | OAuth 2.1 with dynamic client registration. No API key: you sign in with your Kituno account. Sign-up is free. |
| Official MCP Registry | `com.kituno/kituno` |
| Setup guide | https://kituno.com/connect-agent?ref=github |

## What it does

Kituno is a workspace your AI builds to fit your team. Every tool has exactly what you need, no more and no less. All in one place, with one login and easy sharing.

Connect Kituno, then ask your AI for the tool your team needs: a client onboarding tracker, a booking page, a shared to-do list. Your AI writes the code, and Kituno checks it, keeps every version and runs it at its own address. Each tool gets sign-in, roles, shared data, email, schedules and push notifications. Your team opens it in the browser or in the Kituno app on iOS and Android.

With this server, your AI can:

- Create a tool, or start from one in the Kituno tool catalog.
- Check the code, and save each change as a version that you can undo.
- Publish a tool to you alone or to your whole team.
- Read, search and update the data in your tools, for example to import a list or fix many rows at once.
- Plan and apply a change to stored data when a new version changes its shape.

Your tools share one workspace, so a contact in your CRM can also show up in your tasks. The tools share this data without any setup.

## Connect

Most clients take the server URL directly. The file [.mcp.json](.mcp.json) in this repository is the configuration for clients that read one:

```json
{
  "mcpServers": {
    "kituno": {
      "url": "https://kituno.com/api/mcp"
    }
  }
}
```

- **Claude (desktop or web):** Customize › Connectors › Add › Add custom connector, URL `https://kituno.com/api/mcp`. Or find Kituno in the Claude connectors directory.
- **Claude Code:** `claude mcp add --transport http kituno https://kituno.com/api/mcp`
- **Grok Build (formerly Cursor):** [Add to Grok Build](https://cursor.com/install-mcp?name=Kituno&config=eyJ1cmwiOiJodHRwczovL2tpdHVuby5jb20vYXBpL21jcCJ9), or copy `.mcp.json` into your project.
- **Other clients:** https://kituno.com/connect-agent?ref=github has the steps for each.

The first call opens a Kituno sign-in in your browser. You approve what your AI may do, and you can remove connected agents at any time in Kituno under Settings › Account › Connected agents.

## Example prompts

1. Build a tracker for client onboarding tasks in Kituno, for my team.
2. In my Kituno to-do list, add three tasks for next week.
3. In my Kituno to-do list, add a due date to each task.
4. Import this CSV of contacts into my Kituno CRM.

## Links

- Website: https://kituno.com
- Help articles: https://kituno.com/docs
- Privacy policy: https://kituno.com/privacy
- Terms: https://kituno.com/terms
- Support: support@kituno.com
- Security: security@kituno.com

Kituno is made by BergBytes GmbH ([legal notice](https://kituno.com/legal-notice)).
