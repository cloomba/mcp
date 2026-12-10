# Cloomba MCP server

[Cloomba](https://cloomba.com) is an event platform: people run communities, publish events, sell tickets and check guests in. Its remote MCP server lets an AI assistant do that work with you: create and update your events, see who has registered, check guests in, and find public events in a city.

```
https://mcp.cloomba.com
```

- **Hosted by Cloomba.** You add the address to your client; nothing runs on your machine.
- **Transport:** Streamable HTTP.
- **Sign-in:** OAuth, with your Cloomba account. The assistant acts as you and reaches what you reach on Cloomba.
- **Registry name:** `com.cloomba/mcp` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.cloomba/mcp).

This repository holds the server's public documentation. The server itself runs as part of Cloomba.

## Configure

### GitHub Copilot in VS Code

Run **MCP: Add Server** from the Command Palette, choose HTTP and enter `https://mcp.cloomba.com`.

Or add the server to `.mcp.json` at the root of your workspace, or to `~/.copilot/mcp-config.json` for every workspace:

```json
{
  "mcpServers": {
    "cloomba": {
      "type": "http",
      "url": "https://mcp.cloomba.com"
    }
  }
}
```

### Claude

Open Cloomba in [Claude's directory](https://claude.ai/directory/cloomba) and click **Connect**.

### Claude Code

```sh
claude mcp add --transport http cloomba https://mcp.cloomba.com
claude mcp login cloomba
```

### Cursor

In `mcp.json`:

```json
{
  "mcpServers": {
    "cloomba": {
      "url": "https://mcp.cloomba.com"
    }
  }
}
```

### Any other client

Add `https://mcp.cloomba.com` as a remote server with OAuth. The client finds the sign-in by itself.

### Signing in

The client opens a Cloomba page in your browser. Sign in if asked, check that the page names your client, and click **Allow**. To disconnect it later, open **Connected assistants** in your [profile settings](https://cloomba.com/me).

## Use

Ask in your own words:

- "Create a meetup next Thursday at 18:00 at the city library in Bratislava, for up to 40 people."
- "Who has registered for my workshop on Saturday?"
- "Approve the open join requests for the book club."
- "Check in Anna Horváth."
- "Add a talk by Peter at 19:00 to the agenda, with a short bio."
- "Ask guests for their T-shirt size when they register."
- "What's on in Bratislava this weekend?"

Joining an event, buying a ticket and cancelling a registration happen on the event's page. The assistant gives you the link.

## Tools

| Group | Reads | Changes |
| --- | --- | --- |
| Events | a calendar's events, one event, its ticket types, photos and videos, files and updates, the cover library | create, update, set the cover |
| Agenda and credits | sessions, speakers and sponsors | add and update sessions and credits |
| Registration questions | an event's questions | add, update, reorder |
| Guests | the guest list, one guest by their ticket | check in, undo a check-in, approve or reject a join request |
| Communities and people | communities, a community's page and events, its people | — |
| You | your profile, your events, your communities | — |
| Public events | search by city, dates, category and language | — |
| Cloomba's pages | help and info pages | — |

Your client reads the full list, with each tool's input schema, from `tools/list`. Every tool says whether it only reads or also changes data, so a client can ask you before a change.

Guests' and members' contact details are returned only when a call asks for them.

## Documentation and support

- [Cloomba MCP server](https://cloomba.com/help/mcp-server): transport, OAuth, tools and errors in detail
- [Use Cloomba from an AI assistant](https://cloomba.com/help/ai-assistants): the step-by-step guide
- [Privacy Policy](https://cloomba.com/legal/privacy)
- Questions and problems: [support@cloomba.com](mailto:support@cloomba.com)
