# 003 - Connect the MCP server with Entra sign-in

In this lab you add the gateway's MCP endpoint to VS Code. VS Code finds out from the gateway that it needs a token, signs you in to Entra in your browser, and then sends that token with every MCP request. You do not copy any client ID, secret or token into VS Code.

## Pre-requisites

- Labs [001](001-install-agentgateway.md) and [002](002-vscode-gateway-models.md) are done
- Your Entra user has the **MCP Admin** app role (lab 001, Step 1, item 7)

## Lab Objectives

- Add the gateway MCP server to the workspace
- Sign in with Entra from VS Code
- Have the agent call an MCP tool through the gateway

## Step 1: Add the MCP server

VS Code reads workspace MCP servers from a file named `.mcp.json` at the root of the folder you opened. Create it:

```bash
cat > ~/my-agent/.mcp.json <<'EOF'
{
  "mcpServers": {
    "agentgateway": {
      "type": "http",
      "url": "http://localhost:4000/mcp",
      "tools": ["*"]
    }
  }
}
EOF
```

There is no `headers` or token in this file. The gateway tells VS Code how to get a token, as you saw in lab 001, Step 6.

> **Note:** Older guides put MCP servers in `.vscode/mcp.json` under a `servers` key. If you have that file, VS Code 1.150 lists it under **Migrations** in the Copilot Customizations view, and **Migrate...** moves the server to `.mcp.json`.

## Step 2: Sign in

Open the Command Palette (**Cmd+Shift+P** or **Ctrl+Shift+P**) and run **MCP: List Servers**. The `agentgateway` server shows **Authentication required**. VS Code already called the gateway, got the 401, and read the discovery documents. Select `agentgateway`.

![MCP: List Servers showing agentgateway with Authentication required](images/13-mcp-auth-required.png)

Choose **Authenticate** in the list of actions.

![agentgateway server actions with Authenticate](images/14-mcp-authenticate.png)

VS Code opens your default browser and shows this notice while it waits:

![Authenticating notice in VS Code](images/15-mcp-browser-opened.png)

In the browser, sign in with the Entra account that has the **MCP Admin** role. If your browser already has a Microsoft session for that tenant, this step may finish by itself without a prompt.

![Microsoft sign-in page](images/16-entra-sign-in.png)

The first time, Entra may also ask you to consent to the `mcp_access` permission. Accept it. When the browser shows that the sign-in is finished, go back to VS Code.

Run **MCP: List Servers** again. `agentgateway` now shows **Running**.

![MCP: List Servers showing agentgateway Running](images/17-mcp-running.png)

The gateway log shows each step of the sign-in:

```bash
docker logs --since 5m agentgateway 2>&1 | grep -E 'well-known|url.path=/mcp' | grep -o -E 'url.path=[^ ]+|http.response.status_code=[0-9]+' | paste - -
```

Expected output, at the end of the list. VS Code may repeat the first 401 and the discovery calls a few times before you click **Authenticate**.

```
url.path=/mcp	http.response.status_code=401
url.path=/.well-known/oauth-protected-resource/mcp	http.response.status_code=200
url.path=/.well-known/oauth-authorization-server/mcp	http.response.status_code=200
url.path=/.well-known/oauth-authorization-server/mcp/client-registration	http.response.status_code=201
url.path=/.well-known/oauth-authorization-server/mcp/authorize	http.response.status_code=302
url.path=/.well-known/oauth-authorization-server/mcp/token	http.response.status_code=200
url.path=/mcp	http.response.status_code=200
url.path=/mcp	http.response.status_code=200
```

In order: the first MCP call has no token and gets 401. VS Code reads the two discovery documents and registers as a client (the gateway answers with your Entra client ID). It sends your browser to the authorize endpoint, which redirects to Entra (302). After you sign in, it trades the code for a token (200), and from then on MCP calls succeed (200).

## Step 3: Let the agent use the tools

Open a new chat: Command Palette, **Chat: New Chat**. Make sure the mode at the bottom of the chat box is **Agent**, and pick **Claude Sonnet 5.5 (agentgateway)** in the model picker. Then send:

```
Use the agentgateway MCP ask_question tool on the agentgateway/agentgateway repo to find out what agentgateway is. Answer in 3 short bullets.
```

The model asks to run the **Ask Wiki Question** tool (`ask_wiki_question`) from the `agentgateway` MCP server. Check the input and click **Allow Once**. The arrow next to the button has **Allow in this Session**, **Allow in this Workspace** and **Always Allow**, so you do not have to approve every call.

![Tool approval for Ask Wiki Question](images/18-tool-approval.png)

The agent answers from DeepWiki. The line under the answer shows which model did the work: **Custom Endpoint/agentgateway/Claude Sonnet 5.5 (agentgateway)**.

![Agent answer using the MCP tool and Claude through agentgateway](images/19-agent-answer-claude.png)

Switch the model picker to **GPT-5.4 (agentgateway)** and ask something else. The same MCP server and the same sign-in work with either model.

```
Use the agentgateway MCP ask_question tool on the agentgateway/agentgateway repo: which LLM providers does agentgateway support? Answer in 3 short bullets.
```

![Agent answer using the MCP tool and GPT-5.4 through agentgateway](images/20-agent-answer-gpt.png)

Check the gateway log for the tool call. The log line carries the Entra user's subject from the token, so you can see who called which tool.

```bash
docker logs --since 2m agentgateway 2>&1 | grep 'tools/call' | grep -o -E 'http.response.status_code=[0-9]+|jwt.sub=[^ ]+|gen_ai.tool.name=[^ ]+' | tail -3
```

Expected output (your `jwt.sub` differs):

```
http.response.status_code=200
jwt.sub=<your-entra-subject-id>
gen_ai.tool.name=ask_wiki_question
```

> **Note:** Avoid the `read_wiki_contents` tool for large repos. It returns the whole wiki in one response, and for a big repo that is more than the gateway's default 2 MiB response buffer, so the call fails. `ask_wiki_question` and `read_wiki_structure` return small answers. See [troubleshooting.md](troubleshooting.md).

Next: [004 - Create a custom agent](004-vscode-custom-agent.md).
