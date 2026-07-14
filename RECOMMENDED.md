# Recommended installs

The pack bundles the skills that ship as plain files. These next tools are heavier - MCP servers, harnesses, and dashboards - so they are linked, not copied. Install the ones you want from their own repos. Each keeps its own license.

## MCP servers

Wire the official baseline servers first (see `mcp/starter.mcp.json` for a ready config):

- **filesystem / git / memory / fetch / sequential-thinking** - the official reference servers. https://github.com/modelcontextprotocol/servers
- **context7** - live, version-pinned library docs in your prompt (kills hallucinated APIs). https://github.com/upstash/context7
- **github-mcp-server** - repos, issues, PRs, Actions from the agent. https://github.com/github/github-mcp-server
- **playwright-mcp** - browser automation and visual checks. https://github.com/microsoft/playwright-mcp
- **mem0** - a memory layer for agents. https://github.com/mem0ai/mem0
- **claude-mem** - persistent context across sessions. https://github.com/thedotmack/claude-mem
- **browser-use** - let an agent drive the web. https://github.com/browser-use/browser-use

## Harnesses and setups (bigger commitment)

- **gstack** - Garry Tan's full Claude Code setup. https://github.com/garrytan/gstack
- **claude-code-templates** - CLI to install agents/commands/hooks/MCP. https://github.com/davila7/claude-code-templates
- **ruflo** - multi-agent meta-harness. https://github.com/ruvnet/ruflo

## Research and DX

- **last30days** - research any topic across Reddit/X/YouTube/HN and the web. https://github.com/mvanhorn/last30days-skill
- **obsidian-second-brain** - turn an Obsidian vault into an AI-first second brain. https://github.com/eugeniughelbur/obsidian-second-brain
- **ccstatusline** - a rich Claude Code statusline (context %, cost, usage). https://github.com/sirmalloc/ccstatusline
- **Claude-Code-Usage-Monitor** - real-time usage with warnings. https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor

## Discovery

- **awesome-mcp-servers** - a big catalog of MCP servers. https://github.com/punkpeye/awesome-mcp-servers
