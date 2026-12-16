# 001 - Install agentgateway

In this lab you register an app in Microsoft Entra ID, then start agentgateway in Docker. The gateway does three jobs for VS Code:

- It serves OpenAI and Anthropic models on one OpenAI-compatible endpoint, `http://localhost:4000/v1/chat/completions`, behind a gateway API key.
- It serves an MCP server on `http://localhost:4000/mcp`. The upstream is the public DeepWiki MCP server, and the gateway only lets a request through with a valid Entra token that carries the `mcp.admin` app role.
- It publishes the OAuth discovery documents and a client registration endpoint, so VS Code can find Entra and sign you in by itself.

## Pre-requisites

- Docker is running
- An agentgateway Enterprise license key
- An OpenAI API key and an Anthropic API key
- Rights in your Entra tenant to create an app registration and assign app roles

## Lab Objectives

- Create an Entra app registration with an API scope, an app role, and the redirect URIs VS Code uses
- Write the agentgateway configuration
- Run agentgateway in Docker
- Check the LLM endpoint and the MCP endpoint with `curl`

## Step 1: Register an app in Entra ID

VS Code signs in to Entra as this app, and agentgateway checks tokens issued for it. Do these steps in the [Microsoft Entra admin center](https://entra.microsoft.com).

1. Open **App registrations** (type it in the search bar at the top of the admin center) and click **New registration**.
   - Name: `agentgateway-mcp`
   - Supported account types: **Accounts in this organizational directory only**
   - Leave Redirect URI empty for now and click **Register**.
2. On the app's **Overview** page, copy the **Application (client) ID** and the **Directory (tenant) ID**. You need both in Step 2.
3. Go to **Expose an API**.
   - Next to **Application ID URI**, click **Add** and accept the default, `api://<client-id>`.
   - Click **Add a scope**. Scope name: `mcp_access`. Who can consent: **Admins and users**. Fill in the display names and descriptions with anything you like, then click **Add scope**.
4. Go to **App roles** and click **Create app role**.
   - Display name: `MCP Admin`
   - Allowed member types: **Users/Groups**
   - Value: `mcp.admin`
   - Click **Apply**.
5. Go to **Authentication**, click **Add a platform**, and choose **Mobile and desktop applications**. Add these two custom redirect URIs, then click **Configure**:

   ```
   http://127.0.0.1/
   https://vscode.dev/redirect
   ```

   VS Code listens on `http://127.0.0.1:<random port>/` while you sign in. Entra ignores the port on loopback addresses for this platform type, so the first entry covers every port VS Code picks. The second entry is VS Code's fallback when the loopback method fails.

   If you will also try Cursor ([lab 005](005-cursor-gateway-models-mcp.md)), add Cursor's two redirect URIs on the same platform:

   ```
   cursor://anysphere.cursor-mcp/oauth/callback
   http://localhost:8787/callback
   ```
6. Go to **Manifest** and make sure the access token version is 2. In the manifest JSON, find `"requestedAccessTokenVersion"` under `"api"`, set it to `2`, and click **Save**. agentgateway checks for the v2.0 issuer, `https://login.microsoftonline.com/<tenant-id>/v2.0`.
7. Give yourself the role. Open **Enterprise applications** (search for it the same way), open `agentgateway-mcp`, click **Users and groups > Add user/group**, pick your user, pick the **MCP Admin** role, and click **Assign**.

> **Note:** Without step 7 the Entra sign-in still works, but the gateway will not pass your MCP requests to DeepWiki. Its authorization rule only allows tokens whose `roles` claim contains `mcp.admin`.

Optional: if you have the Azure CLI, check the app from the terminal. Replace the ID with your client ID.

```bash
az ad app show --id <your-client-id> \
  --query '{uris:identifierUris, tokenVersion:api.requestedAccessTokenVersion, scopes:api.oauth2PermissionScopes[].value, roles:appRoles[].value, redirects:publicClient.redirectUris}' \
  -o json
```

Expected output (if you added Cursor's redirect URIs, they are in the `redirects` list too):

```json
{
  "redirects": [
    "https://vscode.dev/redirect",
    "http://127.0.0.1/"
  ],
  "roles": [
    "mcp.admin"
  ],
  "scopes": [
    "mcp_access"
  ],
  "tokenVersion": 2,
  "uris": [
    "api://<your-client-id>"
  ]
}
```

## Step 2: Set your environment variables

Put your values in the shell you will run Docker from. The gateway reads these when it starts, so none of your secrets go in the config file.

```bash
export ENTERPRISE_AGENTGATEWAY_LICENSE_KEY="<your-license-key>"
export OPENAI_API_KEY="<your-openai-key>"
export ANTHROPIC_API_KEY="<your-anthropic-key>"
export ENTRA_TENANT_ID="<your-directory-tenant-id>"
export ENTRA_CLIENT_ID="<your-application-client-id>"
```

Create the API key that VS Code will use to call the gateway. Any random string works.

```bash
export AGW_API_KEY="agw-$(openssl rand -hex 16)"
echo "$AGW_API_KEY"
```

Copy the key that prints. You paste it into VS Code in lab 002.

## Step 3: Write the gateway configuration

Create a folder for the gateway and write `config.yaml` into it.

```bash
mkdir -p agentgateway
cat > agentgateway/config.yaml <<'EOF'
gateways:
  default:
    port: 4000

llm:
  gateways: default
  models:
  # Any model name that starts with openai/ goes to OpenAI.
  - name: openai/*
    provider: openai
    params:
      apiKey: "$OPENAI_API_KEY"
    transformation:
      model: llmRequest.model.stripPrefix("openai/")
  # Any model name that starts with anthropic/ goes to Anthropic.
  - name: anthropic/*
    provider: anthropic
    params:
      apiKey: "$ANTHROPIC_API_KEY"
    transformation:
      model: llmRequest.model.stripPrefix("anthropic/")
      # VS Code always sends temperature and top_p. Current Claude models
      # reject temperature, so the gateway removes both fields.
      temperature: "null"
      top_p: "null"
  policies:
    # Callers must send "Authorization: Bearer <AGW_API_KEY>".
    apiKey:
      mode: strict
      keys:
      - key: "$AGW_API_KEY"
        metadata:
          name: vscode
        allowedModels:
        - openai/*
        - anthropic/*
    # Replace email addresses in prompts before they leave your network.
    guardrails:
      request:
      - regex:
          action: mask
          rules:
          - builtin: email

mcp:
  gateways: default
  targets:
  - name: deepwiki
    mcp:
      host: https://mcp.deepwiki.com/mcp
  policies:
    # Every MCP request needs a valid Entra access token.
    mcpAuthentication:
      provider:
        entra: {}
      issuer: "https://login.microsoftonline.com/$ENTRA_TENANT_ID/v2.0"
      jwks:
        url: "https://login.microsoftonline.com/$ENTRA_TENANT_ID/discovery/v2.0/keys"
      audiences:
      - "$ENTRA_CLIENT_ID"
      - "api://$ENTRA_CLIENT_ID"
      clientId: "$ENTRA_CLIENT_ID"
      resourceMetadata:
        resource: http://localhost:4000/mcp
        scopesSupported:
        - "api://$ENTRA_CLIENT_ID/mcp_access"
        bearerMethodsSupported:
        - header
    # The token must also carry the mcp.admin app role.
    authorization:
      rules:
      - allow: '"mcp.admin" in jwt.roles'
EOF
```

The heredoc is quoted (`<<'EOF'`), so your shell writes `$OPENAI_API_KEY` and the other names into the file as written. agentgateway replaces them with the environment variables when it starts.

Before you start the gateway, check the file. This uses the same image and fetches your tenant's signing keys, so it also catches a wrong tenant ID.

```bash
docker run --rm \
  -v "$PWD/agentgateway:/config" \
  -e OPENAI_API_KEY -e ANTHROPIC_API_KEY -e AGW_API_KEY \
  -e ENTRA_TENANT_ID -e ENTRA_CLIENT_ID \
  us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0 \
  -f /config/config.yaml --validate-only
```

Expected output:

```
Configuration is valid!
```

## Step 4: Start agentgateway

```bash
docker run -d --name agentgateway \
  -p 4000:4000 \
  -v "$PWD/agentgateway:/config" \
  -e ENTERPRISE_AGENTGATEWAY_LICENSE_KEY \
  -e OPENAI_API_KEY -e ANTHROPIC_API_KEY -e AGW_API_KEY \
  -e ENTRA_TENANT_ID -e ENTRA_CLIENT_ID \
  us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0
```

The image reads `/config/config.yaml` by default. Check that it loaded:

```bash
docker logs agentgateway 2>&1 | grep "loaded config"
```

Expected output (your timestamp differs):

```
2026-12-11T20:29:53.207522Z	info	state_manager	loaded config from File("/config/config.yaml")
```

> **Note:** The gateway watches `config.yaml`. When you edit the file, it reloads without a restart, and the same `loaded config` line appears in the logs again.

## Step 5: Check the LLM endpoint

A request without the gateway key is rejected:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:4000/v1/chat/completions \
  -H 'content-type: application/json' \
  -d '{"model":"openai/gpt-5.4","messages":[{"role":"user","content":"hi"}]}'
```

Expected output:

```
401
```

With the key, OpenAI answers:

```bash
curl -s http://localhost:4000/v1/chat/completions \
  -H "authorization: Bearer $AGW_API_KEY" \
  -H 'content-type: application/json' \
  -d '{"model":"openai/gpt-5.4","messages":[{"role":"user","content":"Say hi in 3 words."}]}' \
  | jq -r '.choices[0].message.content'
```

Expected output (the wording varies):

```
Hi there, friend.
```

Anthropic answers through the same endpoint and the same key. This request sends `temperature` and `top_p` like VS Code does, to show that the gateway strips them:

```bash
curl -s http://localhost:4000/v1/chat/completions \
  -H "authorization: Bearer $AGW_API_KEY" \
  -H 'content-type: application/json' \
  -d '{"model":"anthropic/claude-sonnet-5-5","temperature":0.1,"top_p":1,"messages":[{"role":"user","content":"Say hi in 3 words."}]}' \
  | jq -r '.choices[0].message.content'
```

Expected output (the wording varies):

```
Hello, lovely human!
```

Now check the email guardrail. The model only sees a placeholder:

```bash
curl -s http://localhost:4000/v1/chat/completions \
  -H "authorization: Bearer $AGW_API_KEY" \
  -H 'content-type: application/json' \
  -d '{"model":"openai/gpt-5.4-mini","messages":[{"role":"user","content":"Repeat exactly: my email is jane.doe@example.com"}]}' \
  | jq -r '.choices[0].message.content'
```

Expected output:

```
my email is <EMAIL_ADDRESS>
```

## Step 6: Check the MCP endpoint

Without a token, the gateway answers 401 and tells the client where to find the OAuth details. This header is what VS Code reads in lab 003.

```bash
curl -s -i -X POST http://localhost:4000/mcp \
  -H 'content-type: application/json' -d '{}' \
  | grep -i -E '^HTTP|www-authenticate'
```

Expected output:

```
HTTP/1.1 401 Unauthorized
www-authenticate: Bearer resource_metadata="http://localhost:4000/.well-known/oauth-protected-resource/mcp"
```

The protected resource document names the scope VS Code will ask Entra for:

```bash
curl -s http://localhost:4000/.well-known/oauth-protected-resource/mcp | jq .
```

Expected output:

```json
{
  "resource": "http://localhost:4000/mcp",
  "authorization_servers": [
    "http://localhost:4000/mcp"
  ],
  "mcp_protocol_version": "2025-06-18",
  "resource_type": "mcp-server",
  "bearer_methods_supported": [
    "header"
  ],
  "scopes_supported": [
    "api://<your-client-id>/mcp_access"
  ]
}
```

The authorization server document points VS Code at the gateway's own endpoints. The gateway passes sign-in to Entra and answers client registration with your Entra client ID, because Entra does not support dynamic client registration.

```bash
curl -s http://localhost:4000/.well-known/oauth-authorization-server/mcp \
  | jq '{issuer, authorization_endpoint, token_endpoint, registration_endpoint}'
```

Expected output:

```json
{
  "issuer": "http://localhost:4000/mcp",
  "authorization_endpoint": "http://localhost:4000/.well-known/oauth-authorization-server/mcp/authorize",
  "token_endpoint": "http://localhost:4000/.well-known/oauth-authorization-server/mcp/token",
  "registration_endpoint": "http://localhost:4000/.well-known/oauth-authorization-server/mcp/client-registration"
}
```

The gateway is ready. Next: [002 - Add the gateway models to VS Code](002-vscode-gateway-models.md).
