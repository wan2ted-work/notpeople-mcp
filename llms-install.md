# Installing the NotPeople MCP servers

These are remote servers. Nothing is downloaded or run locally.

## NotPeople Tools (free)
Add a remote MCP server named `notpeople-tools`, transport streamable HTTP, URL `https://notpeople.ai/mcp`.
No API key is needed.

## Celebex (free)
Add a remote MCP server named `celebex`, transport streamable HTTP, URL `https://celebex.notpeople.ai/mcp`.
No API key is needed.

## NotPeople MCP (paid)
Add a remote MCP server named `notpeople`, transport streamable HTTP, URL `https://aicb.notpeople.ai/mcp`,
with the header `Authorization: Bearer <key>`. The user mints the key themselves after signing in at
https://notpeople.ai/mcp/setup. Do not invent a key; ask the user for it.
