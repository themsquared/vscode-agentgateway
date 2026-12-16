# Build a VS Code agent on agentgateway

> 📖 **Read the write-up:** [VS Code Agents on agentgateway: Custom Models and Entra MCP](https://webofmike.com/vscode-agent-agentgateway/)

This repo shows, one click at a time, how to set up an AI agent in Visual Studio Code where every model call and every tool call goes through [agentgateway](https://agentgateway.dev).

When you finish, you will have:

- GPT-5.4 and Claude Sonnet 5.5 in the VS Code chat model picker, both served by agentgateway with one gateway API key. VS Code never sees your OpenAI or Anthropic keys.
- An MCP server in VS Code that is protected by Microsoft Entra ID. VS Code signs you in with OAuth, and agentgateway checks your token and your app role before it forwards any tool call.
- A custom agent (`.agent.md` file) that uses a gateway model and the gateway's MCP tools.

Every screenshot in this guide came from a real run on VS Code 1.150 against the gateway configuration in [001-install-agentgateway.md](001-install-agentgateway.md).

## How it fits together

```
                         +---------------------------------------------+
                         |          agentgateway (Docker, :4000)       |
  VS Code                |                                             |
  +-----------------+    |  /v1/chat/completions                       |      +-----------+
  | Chat / Agent    |----+--> API key check --> guardrails ----------->+----->| OpenAI    |
  |                 |    |   (Bearer agw key)   (mask emails)          |      +-----------+
  | model picker:   |    |                                             |      +-----------+
  |  GPT-5.4        |    |                                        +--->+----->| Anthropic |
  |  Claude Sonnet  |    |                                             |      +-----------+
  |                 |    |  /mcp                                       |
  | MCP client      |----+--> Entra JWT check --> mcp.admin role ----->+----->  DeepWiki MCP
  +-----------------+    |                                             |      (mcp.deepwiki.com)
          |              |  /.well-known/oauth-*  (discovery + DCR)    |
          |              +---------------------------------------------+
          |
          |  browser sign-in (OAuth 2.1 + PKCE)
          v
  +-----------------+
  | Microsoft Entra |
  +-----------------+
```

## Labs

Do these in order. Each lab ends with a check, so you know it worked before you move on.

| Lab | What you do | Time |
|-----|-------------|------|
| [001 - Install agentgateway](001-install-agentgateway.md) | Register an app in Entra ID, then run agentgateway in Docker with OpenAI, Anthropic and an Entra-protected MCP server | 20 min |
| [002 - Add the gateway models to VS Code](002-vscode-gateway-models.md) | Add GPT-5.4 and Claude Sonnet 5.5 to VS Code as a Custom Endpoint | 10 min |
| [003 - Connect the MCP server with Entra sign-in](003-vscode-mcp-entra-oauth.md) | Add the gateway MCP server, sign in with Entra, and have the agent call a tool | 10 min |
| [004 - Create a custom agent](004-vscode-custom-agent.md) | Write an `.agent.md` file that pins a gateway model and the gateway MCP tools | 5 min |
| [005 - Use the same gateway from Cursor](005-cursor-gateway-models-mcp.md) (optional, not yet tested) | Point Cursor at the same gateway models and the same Entra-protected MCP server | 15 min |

If something goes wrong, see [troubleshooting.md](troubleshooting.md). Every error we hit while building this guide is there, with the fix.

## What you need

- macOS, Linux, or Windows with WSL2
- Docker
- [VS Code](https://code.visualstudio.com/) 1.150 or newer. GitHub Copilot Chat ships with it. You do not need a paid Copilot plan or a GitHub sign-in to use your own models.
- An agentgateway Enterprise license key
- An OpenAI API key and an Anthropic API key
- A Microsoft Entra ID tenant where you can create an app registration and assign app roles
- `curl` and `jq`
- Optional: the Azure CLI (`az`), to check your Entra app from the terminal
- Optional, for lab 005: [Cursor](https://cursor.com/) signed in to a Cursor account, and [`cloudflared`](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/trycloudflare/) or another way to give the gateway a public HTTPS address
