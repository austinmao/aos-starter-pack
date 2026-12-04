# Attio

Connect in the Pipeline bot's chat.

1. Preferred: add Attio's hosted MCP server as a custom connection: `https://mcp.attio.com/mcp`. The owner signs in with Attio (OAuth). Writes ask for confirmation.
2. If custom servers are refused: the Composio plugin's Attio toolkit, owner signs in through Composio.
3. Last resort: an Attio access token (Workspace settings, Developers, new integration, scopes: records read/write, lists read/write, object configuration read) saved in the Grok Bot Vault when Pipeline asks.

Shape: People and Companies objects; a "Leads" list whose status attribute holds the Stage values; the contract fields as attributes on People.

Read-only test: list the workspace's objects and lists, and the 10 newest People.
