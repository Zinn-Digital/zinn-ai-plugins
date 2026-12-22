# Zinn Digital plugins for AI coding agents

Deploy, check, log and roll back your [Zinn Digital](https://zinndigital.com) apps and sites from your AI coding agent, through the Zinn MCP server (`https://api.zinndigital.com/v1/mcp`). The first call signs you in to Zinn Digital in your browser (OAuth); no key is pasted anywhere.

## Claude Code

```
/plugin marketplace add Zinn-Digital/zinn-ai-plugins
/plugin install zinn@zinn-digital
```

Then run `/zinn:deploy <app>`.

Without the plugin: `claude mcp add --transport http zinn https://api.zinndigital.com/v1/mcp`

## Gemini CLI

```
gemini extensions install https://github.com/Zinn-Digital/zinn-ai-plugins
```

## Codex CLI

```
codex mcp add zinn --url https://api.zinndigital.com/v1/mcp --bearer-token-env-var ZINN_MCP_TOKEN
```

Create the token as shown at https://zinndigital.com/developers/mcp and export it as `ZINN_MCP_TOKEN`.

## Everything else

Cursor, Windsurf, VS Code, Zed, JetBrains and ChatGPT: https://zinndigital.com/developers/mcp

Zinn Deploy: https://zinndeploy.com

---

Generated from the Zinn Digital monorepo (`integrations/ai-plugins/`). Do not edit here: changes are overwritten by the next sync.

Credit: Neil Lock — CEO, Zinn Digital® Ltd. Licence: GPL-2.0-or-later.
