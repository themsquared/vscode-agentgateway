# 005 - Use the same gateway from Cursor

> **Status: not yet tested end to end.** The gateway side of this lab is the same configuration that labs 001 to 003 tested. The Cursor steps were written for Cursor 3.32 from its settings labels and its MCP config format, and nobody has clicked through them yet. If a step doesn't match what you see, check [Known differences to watch for](#known-differences-to-watch-for) and the gateway log first.

Cursor can use the same agentgateway as VS Code: the same API key for the models, and the same Entra sign-in for the MCP server. You don't change anything in the gateway config. Two things are different from VS Code:

- Cursor calls your custom models from Cursor's servers. VS Code calls `localhost:4000` from your machine. Cursor sends the request to its own backend, and the backend calls the base URL you set. A `localhost` address points at Cursor's servers, so the gateway needs a public HTTPS address for the model part.
- Cursor uses its own OAuth redirect URIs for MCP sign-in, so the Entra app needs two more entries.

MCP calls still go from Cursor on your machine to the gateway, so the MCP server can stay at `http://localhost:4000/mcp`.

## Pre-requisites

- Lab [001](001-install-agentgateway.md) is done and the gateway is running
- Cursor's redirect URIs are on the Entra app (lab 001, Step 1, item 5)
- Cursor is installed, and you're signed in to a Cursor account
- The `AGW_API_KEY` value from lab 001
- A way to give the gateway a public HTTPS address. This lab uses a [Cloudflare quick tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/trycloudflare/) (`brew install cloudflared`). If your gateway already has a public hostname, use that.

## Lab Objectives

- Give the gateway a public HTTPS address
- Add the gateway models in Cursor with the gateway API key
- Add the gateway MCP server to Cursor and sign in with Entra
- Have the Cursor agent call a tool through the gateway

## Step 1: Give the gateway a public HTTPS address

Open a new terminal and start a quick tunnel to the gateway:

```bash
cloudflared tunnel --url http://localhost:4000
```

After a few seconds it prints a line like this, with a random name:

```
https://<random-words>.trycloudflare.com
```

Leave this terminal open. The tunnel stops when you press **Ctrl+C**.

> **Important:** Anyone who has this URL can reach your gateway. The gateway still rejects model calls without your `AGW_API_KEY` and MCP calls without an Entra token, but don't share the URL, and stop the tunnel when you finish this lab. Quick tunnels are for testing. For a team, give the gateway a real hostname.

In your first terminal, save the URL:

```bash
export AGW_PUBLIC_URL="https://<random-words>.trycloudflare.com"
```

Check that the gateway answers through the tunnel. Without the key:

```bash
curl -s -o /dev/null -w '%{http_code}\n' "$AGW_PUBLIC_URL/v1/chat/completions" \
  -H 'content-type: application/json' -d '{}'
```

Expected output:

```
401
```

With the key:

```bash
curl -s "$AGW_PUBLIC_URL/v1/chat/completions" \
  -H "authorization: Bearer $AGW_API_KEY" \
  -H 'content-type: application/json' \
  -d '{"model":"openai/gpt-5.4-mini","messages":[{"role":"user","content":"Say hi in 3 words"}]}' \
  | jq -r '.choices[0].message.content'
```

Expected output: a short greeting from the model.

> **Note:** If `cloudflared` fails with `status 429`, Cloudflare is rate limiting quick tunnels. Wait a few minutes and try again. If the URL prints but `curl` says `Could not resolve host`, give it a minute for DNS, or stop the tunnel and start a new one.

## Step 2: Add the gateway models in Cursor

1. Open the `~/my-agent` folder from lab 002 in Cursor (**File > Open Folder...**).
2. Open **Cursor Settings** and go to **Models**.
3. Under the API keys section, turn on **OpenAI API Key** and paste your `AGW_API_KEY` value. Cursor sends this key to the base URL in the next step, so it is the gateway key, not an OpenAI key.
4. Turn on **Override OpenAI Base URL** and enter your tunnel URL followed by `/v1`, for example `https://<random-words>.trycloudflare.com/v1`.
5. Click **Add Custom Model** and add `openai/gpt-5.4`. Do it again for `anthropic/claude-sonnet-5-5`. Make sure both are switched on in the model list.

The model names are the same ones VS Code sends in lab 002. The `openai/` or `anthropic/` prefix tells the gateway which provider to call, and the gateway removes the prefix before it calls the provider.

Open a new chat in the Agent panel, pick `openai/gpt-5.4`, and send:

```
Say hello through the gateway in five words.
```

Confirm that the request went through the gateway:

```bash
docker logs --since 2m agentgateway 2>&1 | grep 'chat/completions' | grep -o -E 'http.response.status_code=[0-9]+|gen_ai.request.model=[^ ]+' | tail -2
```

Expected output:

```
http.response.status_code=200
gen_ai.request.model=gpt-5.4
```

Switch the model to `anthropic/claude-sonnet-5-5` and send the prompt again. The log then shows `gen_ai.request.model=claude-sonnet-5-5`. The `temperature` and `top_p` transformation from lab 001 applies to Cursor's requests too.

If the log shows nothing at all, Cursor's servers never reached the gateway. Check the base URL in Step 2, item 4, and that the tunnel terminal is still running.

## Step 3: Add the MCP server and sign in

Cursor reads project MCP servers from `.cursor/mcp.json` in the folder you opened. Create it:

```bash
mkdir -p ~/my-agent/.cursor
cat > ~/my-agent/.cursor/mcp.json <<'EOF'
{
  "mcpServers": {
    "agentgateway": {
      "url": "http://localhost:4000/mcp"
    }
  }
}
EOF
```

Like the VS Code `.mcp.json` in lab 003, this file has no token. The gateway tells Cursor where to sign in.

1. Open **Cursor Settings** and go to **Tools & MCPs**.
2. The `agentgateway` server shows **Needs Authentication**. Click it to start the sign-in.
3. Your browser opens the Microsoft sign-in page. Sign in with the user that has the **MCP Admin** role.
4. The browser hands control back to Cursor. If the browser asks to open Cursor, allow it.
5. Back in **Tools & MCPs**, `agentgateway` shows as ready with the three DeepWiki tools.

Check the sign-in in the gateway log:

```bash
docker logs --since 5m agentgateway 2>&1 | grep -E 'well-known|url.path=/mcp' | grep -o -E 'url.path=[^ ]+|http.response.status_code=[0-9]+' | paste - -
```

Expected output, at the end of the list. It is the same sequence as lab 003:

```
url.path=/mcp	http.response.status_code=401
url.path=/.well-known/oauth-protected-resource/mcp	http.response.status_code=200
url.path=/.well-known/oauth-authorization-server/mcp	http.response.status_code=200
url.path=/.well-known/oauth-authorization-server/mcp/client-registration	http.response.status_code=201
url.path=/.well-known/oauth-authorization-server/mcp/authorize	http.response.status_code=302
url.path=/.well-known/oauth-authorization-server/mcp/token	http.response.status_code=200
url.path=/mcp	http.response.status_code=200
```

If the authorize call shows 302 but the token call never appears, Entra rejected Cursor's redirect URI. Check that both Cursor URIs are on the **Mobile and desktop applications** platform of the Entra app.

## Step 4: Call a tool from the Cursor agent

Open a new chat in the Agent panel, pick `anthropic/claude-sonnet-5-5`, and send:

```
Use the agentgateway MCP ask_wiki_question tool on the agentgateway/agentgateway repo to find out what agentgateway is. Answer in 3 short bullets.
```

Cursor asks before it runs the tool. Check the input and approve it. The agent answers from DeepWiki.

Check the tool call in the gateway log:

```bash
docker logs --since 2m agentgateway 2>&1 | grep 'tools/call' | grep -o -E 'http.response.status_code=[0-9]+|jwt.sub=[^ ]+|gen_ai.tool.name=[^ ]+' | tail -3
```

Expected output (your `jwt.sub` differs):

```
http.response.status_code=200
jwt.sub=<your-entra-subject-id>
gen_ai.tool.name=ask_wiki_question
```

## VS Code and Cursor side by side

| | VS Code (labs 002 to 004) | Cursor (this lab) |
|---|---|---|
| Where models are added | **Chat: Manage Language Models** > Custom Endpoint | **Cursor Settings** > **Models** > OpenAI API Key, Override OpenAI Base URL, Add Custom Model |
| Who calls the gateway for models | VS Code on your machine | Cursor's servers |
| Gateway URL for models | `http://localhost:4000/v1/chat/completions` | A public HTTPS URL plus `/v1` |
| MCP config file | `.mcp.json` | `.cursor/mcp.json` |
| Who calls the gateway for MCP | VS Code on your machine | Cursor on your machine |
| Entra redirect URIs | `http://127.0.0.1/`, `https://vscode.dev/redirect` | `cursor://anysphere.cursor-mcp/oauth/callback`, `http://localhost:8787/callback` |

## Known differences to watch for

These come from Cursor community reports, not from a run of this lab. Check the gateway log first: it shows which path Cursor called and why the gateway answered the way it did.

- **The chat hangs and the gateway log is empty.** Cursor's servers can't reach the base URL. `localhost` and private addresses never work for the model part. Use the public URL from Step 1.
- **The log shows `url.path=/v1/responses`.** Some Cursor versions send OpenAI Responses API requests for some models in Agent mode. Look at the status code next to the path, and try the same model in Ask mode to compare.
- **The Claude model fails while the GPT model works.** Cursor may treat model names that contain `claude` differently from other custom models. Check whether the request reached the gateway at all, and what status the log shows.
- **The MCP sign-in loops or Entra shows a consent screen every time.** Some tenants block user consent. An admin can grant consent for the `agentgateway-mcp` app once in **Enterprise applications > Permissions**.
- **The override changes more than the custom models.** **Override OpenAI Base URL** applies to every request Cursor makes with the OpenAI key. Turn it off when you finish this lab.

## Cleanup

1. Stop the tunnel: press **Ctrl+C** in the `cloudflared` terminal.
2. In **Cursor Settings > Models**, turn off **Override OpenAI Base URL** and **OpenAI API Key**, and remove the two custom models.
3. Remove the MCP server:

   ```bash
   rm ~/my-agent/.cursor/mcp.json
   ```

4. If you don't need Cursor anymore, remove its two redirect URIs from the Entra app (**Authentication > Mobile and desktop applications**).
