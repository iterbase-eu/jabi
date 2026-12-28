<a href="https://jabi.app/?from=github"><img src="https://jabi.app/media/jabi-share-1.png" alt="Point and talk, don't type. A web page on a tablet with a box around a price and an arrow to a button."></a>

# Jabi

Your coding agent shows you its work on your phone, on your tablet or in the browser. You draw on it and talk. The agent gets your marks, close-ups and words back, and makes the changes.

This repository holds only the connection. Jabi itself is a hosted MCP server at `https://mcp.jabi.app/mcp` and is not open source.

## Connect your agent

You need a Jabi account. You can create it when you sign in. Paste the commands into a terminal, not into your agent.

| Agent | On your computer |
| --- | --- |
| Claude Code | `claude mcp add --scope user --transport http jabi https://mcp.jabi.app/mcp`<br>`claude mcp login jabi` |
| Codex | `codex mcp add jabi --url https://mcp.jabi.app/mcp` |
| Grok Build (Cursor) | The button on [jabi.app/cursor](https://jabi.app/cursor?from=github) |
| VS Code | The button on [jabi.app/vscode](https://jabi.app/vscode?from=github) |
| Antigravity | The steps on [jabi.app/antigravity](https://jabi.app/antigravity?from=github) |
| Another agent | Tell it: `Install Jabi MCP by following https://jabi.app/install` |

Your browser opens. Sign in or create an account, then press Authorize.

No terminal? Choose Desktop app on [jabi.app/claude](https://jabi.app/claude?from=github) or [jabi.app/codex](https://jabi.app/codex?from=github).

### Or as a plugin for Claude Code

Use this instead of the two commands in the table:

```sh
claude plugin marketplace add iterbase-eu/jabi
claude plugin install jabi@jabi
claude mcp login plugin:jabi:jabi
```

## Try it

Open the [Jabi app](https://jabi.app/download?from=github) or [my.jabi.app](https://my.jabi.app) and sign in with the same account. Close your agent and open it again. Then type this to it:

```
Use jabi_practice
```

A practice screen opens in Jabi. Draw on it and send it. Your agent tells you what you marked.

## What to say

| You say | What happens |
| --- | --- |
| Send it to Jabi | Your agent sends a screenshot of what you are working on. |
| Send 3 designs to Jabi | You see them side by side and pick the best one. |
| Build my sketch from Jabi | Your agent builds the screen that you drew before in the Jabi app with + New Sketch. |

## Questions

[jabi.app/support](https://jabi.app/support) · [Privacy](https://jabi.app/privacy) · [Terms](https://jabi.app/terms) · support@jabi.app

Made by [Iterbase](https://iterbase.eu). The files in this repository are under the [MIT License](LICENSE).
