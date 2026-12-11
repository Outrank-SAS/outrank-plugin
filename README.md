# Outrank plugin

The official [Outrank](https://www.outrank.so) plugin for Grok Build and Claude Code, by Outrank SAS.

It connects your coding agent to Outrank's hosted MCP server, so the agent can run your site's organic growth:

- **Keyword plans**: find and schedule the keywords worth writing about.
- **Articles**: generate SEO articles and publish them to WordPress, Webflow, Framer, Shopify, Notion, Next.js and more.
- **Improvements**: refresh published pages that lose clicks, based on Google Search Console data.
- **Search Console**: clicks, queries, pages, indexing and keyword cannibalization.
- **Internal linking and backlinks**: linking targets, the backlink exchange and the Outrank Marketplace.
- **SEO research**: domain overview, competitors, keyword gap and live Google results.
- **Hosted blog**: a free blog on outrankblog.com or your own domain.

## What is in this plugin

| Component | Path | Purpose |
|---|---|---|
| MCP server | `.mcp.json` | The hosted server at `https://www.outrank.so/api/mcp` |
| Skill | `skills/outrank/SKILL.md` | How to use the tools: order of calls, costs, what needs the user's yes |

There are no hooks, commands, scripts or local binaries. Nothing runs on your machine besides the agent's MCP client.

## Install

**Grok Build**

Install it from the [Grok Build Directory](https://grok-build.directory), or add this repository as a plugin source.

**Claude Code**

```
/plugin marketplace add Outrank-SAS/outrank-plugin
/plugin install outrank@outrank
```

**Any other MCP client** (Cursor, Codex, VS Code, Gemini CLI, Claude, ChatGPT): add `https://www.outrank.so/api/mcp` as a remote MCP server.

## Sign in

The first time the agent uses a tool, your browser opens outrank.so. Sign in with your Outrank account and click Allow. Anything that spends money or publishes on your site needs your explicit yes.

No account yet? Start on [https://www.outrank.so](https://www.outrank.so).

## Network endpoints and credentials

- `https://www.outrank.so/api/mcp`: the MCP server. Every tool call goes there.
- Credentials: the OAuth access token issued at sign-in. The plugin reads no files, environment variables or secrets from your machine.

## Links

- Website: [https://www.outrank.so](https://www.outrank.so)
- Support: support@outrank.so

## License

MIT, see [LICENSE](LICENSE).
