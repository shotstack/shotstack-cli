# Shotstack agent skill

An [Agent Skill](https://agentskills.io) that teaches coding agents to make videos with the [Shotstack CLI](https://www.npmjs.com/package/@shotstack/cli): compose an edit, validate it, look at its frames, preview it in Studio and render it. It works with Claude Code, Codex, Cursor, Copilot, Gemini CLI and other agents that read the standard.

```sh
npx skills add shotstack/shotstack-cli
npm install -g @shotstack/cli
```

The skill lives in [`skills/shotstack/`](./skills/shotstack/). Each release of `@shotstack/cli` updates it here, so the skill always documents the CLI version it names. The CLI's own source isn't published here; install it from npm.

## Shotstack MCP server

Prefer MCP? The hosted server at `https://mcp.shotstack.io/` lets Copilot, Claude, Cursor, ChatGPT and other clients compose an edit, preview it in an inline Studio editor, and render videos, images and audio in the cloud. There's nothing to install: add the URL as a remote (HTTP) MCP server and sign in with your Shotstack account. Use the Sandbox key to test for free. In VS Code, add this to `.vscode/mcp.json`:

```json
{ "servers": { "shotstack": { "type": "http", "url": "https://mcp.shotstack.io/" } } }
```

Then ask, for example: "Make a 15-second vertical promo from these photos with bold captions." Docs: https://shotstack.io/docs/guide/agents/mcp-server/

Found a problem? Run `shotstack feedback`, or [open an issue](https://github.com/shotstack/shotstack-cli/issues/new?template=bug.yml).
