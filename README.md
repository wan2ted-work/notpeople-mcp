<img src="logo.png" width="96" alt="NotPeople">

# NotPeople MCP servers

Remote MCP servers from [NotPeople](https://notpeople.ai), an influencer marketing agency for X, and
[Celebex](https://celebex.notpeople.ai), its marketplace of X creators. All three are hosted: there is
nothing to install or run, you add a URL to your MCP client.

| Server | Endpoint | Access | MCP Registry name |
|---|---|---|---|
| NotPeople Tools | `https://notpeople.ai/mcp` | free, no key | `ai.notpeople/site` |
| NotPeople MCP | `https://aicb.notpeople.ai/mcp` | paid, API key | `ai.notpeople/mcp` |
| Celebex | `https://celebex.notpeople.ai/mcp` | free, no key | `ai.notpeople/celebex` |

The `server.json` of each server is in [`servers/`](servers).

## NotPeople Tools MCP: free, no key
Streamable HTTP: `https://notpeople.ai/mcp`

Free X (Twitter) and Reddit tools: X shadowban check, X monetization check (the four reasons X pauses
Original Content Rewards), X influencer (KOL) audit, Reddit shadowban check, thread unroll, post data,
X character count and a hidden-character detector. Same tools as https://notpeople.ai/tools.

    claude mcp add --transport http notpeople-tools https://notpeople.ai/mcp

Tools: check_x_shadowban, check_x_monetization, check_x_kol, check_reddit_shadowban, unroll_x_thread,
get_post, count_x_characters, find_hidden_characters, get_pricing, list_articles, get_article,
get_mcp_access, apply_to_network.

## NotPeople MCP: paid, API key
Streamable HTTP: `https://aicb.notpeople.ai/mcp`

An AI growth agent for your own X account, used from Claude Code, Codex or Grok Build. It finds trends,
plans what to post and who to reply to, drafts posts and threads in your voice, and posts through a
local browser node you control. You approve every post. It reads X, Reddit, Threads, Instagram,
TikTok, LinkedIn, YouTube and Google.

3-day free trial, then Lite $39/mo or Pro $99/mo. Get a key: https://notpeople.ai/mcp/setup

    claude mcp add --transport http notpeople https://aicb.notpeople.ai/mcp --header "Authorization: Bearer $NOTPEOPLE_KEY"
    codex mcp add notpeople --url https://aicb.notpeople.ai/mcp --bearer-token-env-var NOTPEOPLE_KEY
    grok mcp add --transport http notpeople https://aicb.notpeople.ai/mcp --header "Authorization: Bearer $NOTPEOPLE_KEY"

## Celebex MCP: free, no key
Streamable HTTP: `https://celebex.notpeople.ai/mcp`

Celebex is a marketplace of X creators in AI, crypto and tech who set their own prices for sponsored
posts. The public endpoint lets an agent search the open catalogue, read a creator's card with prices
and views, and plan a campaign for a budget. It only reads: payment and approval of posts stay with a
person on the site.

    claude mcp add --transport http celebex https://celebex.notpeople.ai/mcp

Tools: celebex_refs, celebex_catalogue, celebex_creator, celebex_budget_plan.

Brands that sign in get more tools (listing creators, building a campaign) at
`https://celebex.notpeople.ai/mcp/account`, with OAuth and their Celebex login.

## Try before you connect
Each server has a Glama connector page, where you can browse its tools, see the quality score and call
the server from the online MCP Inspector:

- NotPeople Tools: https://glama.ai/mcp/connectors/ai.notpeople/not-people-tools
- NotPeople MCP: https://glama.ai/mcp/connectors/ai.notpeople.aicb/not-people-mcp
- Celebex: https://glama.ai/mcp/connectors/ai.notpeople/celebex

## Links
- NotPeople: https://notpeople.ai · tools: https://notpeople.ai/tools · setup: https://notpeople.ai/mcp/setup
- Celebex: https://celebex.notpeople.ai · https://celebex.notpeople.ai/llms.txt
